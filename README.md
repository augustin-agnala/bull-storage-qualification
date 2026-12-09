# Qualification du stockage d'une plateforme XCP-ng : 100 VM, une commande

Outil en ligne de commande qui crée jusqu'à 100 VM de test, mesure leur accès simultané au stockage partagé, produit le rapport et nettoie tout, sans intervention.

![Étude de cas](https://img.shields.io/badge/type-étude_de_cas-334155)
![XCP-ng](https://img.shields.io/badge/XCP--ng-Xen_Orchestra-0369A1)
![Terraform](https://img.shields.io/badge/IaC-Terraform_+_Ansible-7B42BC)
![fio](https://img.shields.io/badge/mesure-fio-15803D)

![Déroulé d'une campagne](docs/diagrams/deroule-campagne.svg)

> **English summary.** Case study of a storage qualification tool for a VATES platform (XCP-ng and Xen Orchestra): one command creates an isolated test zone with Terraform, boots up to 100 diskless AlmaLinux 9 VMs over iPXE, runs synchronised fio tests over five storage paths (routed NFS, direct jumbo NFS, NFS re-export, NFS SR, iSCSI SR), validates completeness and simultaneity, generates an HTML report and tears everything down. Also covered: high-availability proofs of concept (keepalived, Pacemaker, PostgreSQL and MongoDB replication), ZFS replication backup and a 166,000-page DokuWiki migration. The code belongs to Bull and is not published.

## Vue d'ensemble

Mission de stage de fin d'études chez Bull SAS (Angers, février à août 2026), prolongée en intérim en décembre 2026.

Bull fabrique à Angers des serveurs de calcul BullSequana. Pour les qualifier, chaque banc de test utilise une station physique qui démarre les serveurs par le réseau (PXE) et lance les tests. L'équipe Méthodes et Tests étudie le passage de ces stations en machines virtuelles sur une plateforme VATES (XCP-ng et Xen Orchestra).

| Avant | Après |
|---|---|
| ![Avant](docs/diagrams/architecture-avant.svg) | ![Après](docs/diagrams/architecture-apres.svg) |

En virtuel, des dizaines de stations partagent le même stockage. Question posée à l'outil : quand N machines virtuelles sollicitent le stockage en même temps, que reçoit chacune, et quel chemin d'accès est le meilleur ? Le périmètre qualifié est le système complet vu depuis les VM : réseau, hyperviseur, protocole (NFS, iSCSI), serveur de stockage et ses disques.

## Points clés

- **Une commande, `bench`** : réseau de test isolé sur un VLAN dédié, VM station (DHCP, TFTP, HTTP, iPXE), jusqu'à 100 VM cibles, tests de disque, collecte, rapport, puis destruction de tout ce qui a été créé.
- **Infrastructure as code** : Terraform (fournisseur Xen Orchestra) crée la zone, la station et les cibles ; cloud-init et Ansible configurent la station par scénario ; un état Terraform isolé par run permet plusieurs zones en parallèle.
- **Image AlmaLinux 9 en mémoire** construite par l'outil (`dnf --installroot`, squashfs, initrd dracut `dmsquash-live`), démarrée par iPXE, sans dépendance aux images internes du site.
- **Cinq chemins d'accès au stockage** comparés dans les mêmes conditions.
- **Mesure auto-contrôlée** : départ commun des tests sur toutes les VM, horloges recalées, contrôle de complétude et de simultanéité, verdict par test, réglage du stockage restauré dans tous les cas.
- **Rapport généré** (HTML autonome, CSV, graphiques) : débit et IOPS totaux, IOPS par VM, équité entre VM, latences p50, p99 et p99,9, VM affamées, activité du stockage.
- **Haute disponibilité et reprise** : preuves de concept SSH, PostgreSQL et MongoDB derrière un seul lancement Terraform + Ansible, sauvegarde par réplication ZFS vers un second serveur de stockage.
- **Migration du wiki de l'équipe** (DokuWiki, 166 716 pages).

## Architecture

### Scénarios d'accès au stockage

![Scénarios d'accès au stockage](docs/diagrams/scenarios-stockage.svg)

| N° | Scénario | Ce qui est qualifié |
|---|---|---|
| 1 | Routage par la station | le coût d'une passerelle (routage et NAT) entre les VM et le stockage |
| 2 | Direct | le chemin réseau le plus court, sur un réseau dédié en trames Jumbo |
| 3 | Re-export NFS | le coût d'un relais : la station est le seul client NFSv4.2 du stockage et sert les VM en NFSv3 |
| 4 | SR NFS | le disque virtuel fourni par XCP-ng sur un dépôt de stockage NFS (fichier VHD) |
| 5 | SR iSCSI | le disque virtuel fourni par XCP-ng sur un dépôt de stockage iSCSI (LVM) |

Les scénarios 1 à 3 mesurent un accès fichier depuis la VM ; les scénarios 4 et 5 tranchent entre NFS et iSCSI pour les disques des VM.

### Protocole de mesure

- **VM sans disque système** : les cibles tournent en mémoire, seule la mesure écrit sur le stockage testé.
- **fio** sur chaque cible, fichier de test de 1 Go **pré-rempli de données aléatoires**, accès direct (`--direct=1`).
- **Quatre tests** : lecture et écriture séquentielles en blocs de 1 Mo, lecture et écriture aléatoires en blocs de 16 ko, profondeur 4 ; 15 s de montée non mesurée puis 60 s mesurées.

| Biais possible | Parade de l'outil |
|---|---|
| Les VM ne tournent pas vraiment ensemble | instant de départ commun envoyé à chaque VM, horloges recalées sur la station (écart toléré 1 s), simultanéité calculée sur les départs et durées réels |
| Des VM sans résultat faussent les totaux | complétude contrôlée : au moins 95 % des VM avec un résultat valide |
| Lire du vide ou des données compressibles | fichier pré-rempli de données aléatoires |
| Mesurer le cache de la VM | `--direct=1` |
| Mesurer la mémoire du serveur de stockage au lieu de ses disques | mode « disques » (cache de données coupé pendant le run) ; part des lectures servies par le cache relevée et signalée |
| Le réglage d'écriture synchrone change le résultat | réglage choisi au lancement, appliqué, vérifié, puis remis à son état d'origine, y compris après une erreur |
| Ne plus savoir avec quel code un résultat a été produit | empreinte du code et copie de la configuration dans chaque run |

Un test est **valide** si au moins 95 % des VM ont un résultat et si elles ont tourné ensemble au moins 90 % de la fenêtre mesurée ; sinon il est marqué « à prendre avec prudence », avec la raison. Seuls des tests valides, mesurés dans les mêmes conditions, sont comparés.

Format de configuration illustratif (inventé, distinct de celui de Bull) : [exemples/campagne.exemple.yaml](exemples/campagne.exemple.yaml).

### Haute disponibilité et reprise

![Haute disponibilité et reprise](docs/diagrams/ha-pra.svg)

- **SSH** : deux nœuds derrière une adresse virtuelle keepalived. Clés d'hôte et répertoires personnels sur un partage NFS : le client retrouve la même identité serveur après bascule. Les deux nœuds démarrent en BACKUP, priorités égales et `nopreempt` : une seule bascule par incident (les scripts d'origine, à priorités inégales, basculaient deux fois). Scripts manuels remplacés par un rôle Ansible idempotent.
- **Bases de données, deux nœuds** : PostgreSQL et MongoDB, données sur stockage partagé ; Pacemaker et Corosync gèrent un groupe (adresse virtuelle, montage, service) et garantissent qu'une seule instance écrit.
- **Bases de données, trois nœuds** : réplication par le moteur (réplication en continu de PostgreSQL, replica set MongoDB), le troisième nœud tranchant en cas de partition.
- **Déploiement** : Terraform crée les VM (14 pour le laboratoire des bases, clients de test compris), génère l'inventaire et lance le playbook ; chaque laboratoire a son environnement, son inventaire et son adresse virtuelle.
- **Sauvegarde et amorce de PRA** : un second serveur de stockage (6 disques de 18 To) reçoit par réplication ZFS les jeux de données du stockage principal et des machines. Utilisé en conditions réelles lors d'une migration du contrôleur de disques : sauvegarde complète avant l'opération, puis restauration.

### Incidents diagnostiqués

| Symptôme | Cause | Correctif |
|---|---|---|
| Sur 50 VM en écriture simultanée, une partie tombe à zéro opération en aléatoire avec NFSv4.2, réseau et disques au repos | gestion d'état de NFSv4 (sessions et baux recréés en boucle sous charge), après exclusion du réseau, des disques et des threads du serveur par les compteurs NFS, files de réception et état des processus ; mécanisme exact non prouvé à 100 % | NFSv3 pour les cibles, re-export (scénario 3) quand NFSv4 est exigé vers le stockage |
| Deux campagnes plus anciennes faussées | montage NFS raté sans erreur visible | contrôle du montage avant chaque test |
| Au-delà d'une cinquantaine de VM en scénario 1, départs par vagues et moitié des résultats manquants (blocage à 43 sur 100) | les clients NFS ouvrent leurs connexions depuis des ports privilégiés ; le NAT de la station n'en laissait que 424 pour environ 800 connexions (100 VM à 8 connexions) | règle nftables de traduction explicite sur toute la plage 1 à 1023, soit 127 VM au plus à 8 connexions, avertissement au-delà ; validé à 100 VM |
| Tests figés au bout de 15 minutes sur la carte du réseau Jumbo branchée à chaud | le gestionnaire réseau de l'image cherchait un DHCP pendant 900 secondes, puis effaçait l'adresse fixe | carte sortie de sa gestion (`nmcli device set <carte> managed no`) avant de poser l'adresse, avec vérification bloquante |

### Migration du wiki

Remplacement du wiki DokuWiki de l'équipe, resté sur une version de 2020.

- Déploiement par Terraform et cloud-init ; script d'installation relançable sans risque (PHP 8.3, dernière version de DokuWiki, thème bootstrap3).
- Données existantes (166 716 pages, dont une grande partie de journaux de tests générés, et 31 811 médias) lues directement sur le stockage réseau, pour une bascule en une étape.
- Les 41 extensions recensées sur l'ancien wiki installées une par une, retirées automatiquement si elles cassent le site ; habillage et script maison de l'ancien thème repris.
- Caches, index et verrous sur le disque local de la VM : posé sur le stockage partagé, le cache gardait des pages générées avant l'installation des extensions.

## Stack

| Domaine | Outils |
|---|---|
| Virtualisation | XCP-ng, Xen Orchestra (API), dépôts de stockage NFS et iSCSI |
| Infrastructure as code | Terraform (fournisseur Xen Orchestra), Ansible, cloud-init |
| Démarrage réseau | iPXE, DHCP, TFTP, HTTP, dracut (`dmsquash-live`), squashfs, AlmaLinux 9 |
| Stockage | NAS ZFS (TrueNAS SCALE), NFSv3 et NFSv4.2, iSCSI, LVM, réplication ZFS |
| Réseau | VLAN, trames Jumbo, routage et NAT (nftables, firewalld), NetworkManager |
| Mesure | fio, pssh, capteurs du serveur de stockage (`zpool iostat`, statistiques du cache) |
| Rapport | Python (HTML autonome, CSV, graphiques), Bash, systemd |
| Haute disponibilité | keepalived (VRRP), Pacemaker, Corosync, PostgreSQL, MongoDB |
| Wiki | DokuWiki, PHP 8.3 |

## Structure du dépôt

```
.
├── README.md
├── docs/
│   ├── diagrams/     sources Graphviz (.dot) et SVG : avant/après, déroulé, scénarios, HA
│   ├── charts/       graphiques des résultats (SVG générés à partir des chiffres de docs/data)
│   └── data/         chiffres réels en CSV
└── exemples/
    └── campagne.exemple.yaml   format de configuration inventé, pour illustrer l'approche
```

## Résultats

### Campagne complète à 100 VM

Run du 02/12/2026 : 100 VM (4 vCPU, 8 Go), 5 scénarios, 4 tests, écriture synchrone au réglage standard, mode « chemin ». **Les 20 tests sont valides : 100 VM sur 100 avec un résultat, simultanéité 100 %.**

![Débit séquentiel](docs/charts/run-debit-sequentiel.svg)

![Opérations aléatoires](docs/charts/run-iops-aleatoire.svg)

| Scénario | Lecture séq. (Mo/s) | Écriture séq. (Mo/s) | Lecture aléat. (IOPS) | Écriture aléat. (IOPS) | p99 écriture aléat. (ms) | CoV lecture aléat. |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 Routage | 4 651 | 1 194 | 167 469 | 36 699 | 31,3 | 2,6 % |
| 2 Direct | 11 439 | 1 234 | 245 419 | 37 120 | 31,1 | 1,0 % |
| 3 Re-export | 3 364 | 1 238 | 57 494 | 49 072 | 73,9 | 0,3 % |
| 4 SR NFS | 8 269 | 2 076 | 181 586 | 21 242 | 56,9 | 18,7 % |
| 5 SR iSCSI | 3 004 | 1 931 | 108 810 | 36 967 | 41,7 | 35,9 % |

- **Accès fichier (1 à 3)** : Direct nettement en tête en lecture ; la passerelle routée coûte environ 60 % du débit séquentiel ; le re-export s'effondre en lecture aléatoire, le relais devient le goulot. En écriture séquentielle, les trois plafonnent au même niveau (environ 1,2 Go/s) : la limite est côté stockage.
- **Disques virtuels (4 et 5)** : le SR NFS lit mieux, le SR iSCSI écrit mieux en aléatoire (37 k contre 21 k IOPS, p99 plus bas). L'équité se dégrade nettement (CoV de 18 à 36 %) : selon l'hôte, une VM reçoit beaucoup plus ou beaucoup moins que sa voisine. Cause à établir (placement, files par hôte) avant toute conclusion.
- **Portée** : en mode « chemin », toutes les lectures sont servies par la mémoire du serveur de stockage, et le stockage de test était rempli à 89 %. Ces chiffres classent les chemins entre eux sur l'environnement de test ; ils ne disent ni ce que donneraient les disques, ni ce que donnera la production. Une seule passe de 60 s par test ne mesure pas l'endurance.

### NFSv3 contre NFSv4.2

![NFSv3 contre NFSv4.2](docs/charts/nfs-v3-v4.svg)

Avec 50 VM : 1 162 MiB/s en écriture séquentielle en NFSv3 contre 104 MiB/s en NFSv4.2, et 19 VM affamées sur 50 en écriture aléatoire en NFSv4.2 contre aucune en NFSv3. Décision : NFSv3 pour les cibles.

### Démarrage des cibles

![Démarrage des cibles](docs/charts/demarrage-cibles.svg)

Avec l'image AlmaLinux 9 construite par l'outil, le démarrage de 100 cibles jusqu'au SSH passe de 158 à 119 s en médiane (p95 de 199 à 160 s). Construction de l'image sur site : 2 min 38 (squashfs de 170 Mo) ; campagne complète d'un scénario à 100 cibles : 27 min. Débits fio identiques avec les deux images ; chaque cible n'a besoin que de 2 Go de mémoire et 2 vCPU.

### Haute disponibilité

Bascule de l'accès SSH en moins de 5 secondes, sans perte au ping. La session SSH en cours est coupée ; reconnexion immédiate sur la même adresse, avec la même identité serveur et les mêmes fichiers. Les trois preuves de concept (SSH, PostgreSQL, MongoDB) se déploient derrière un même lancement Terraform.

## État du projet

- Code de l'outil propriété de Bull, non publié. Aucun nom de machine, aucune adresse ni aucun détail interne du site ; schémas redessinés de façon générique.
- Décembre 2026 (intérim) : revue complète de la première version, corrections, nouvelle image des cibles, cadrage du profil de production.
- Résultats valables pour l'environnement de test (lectures servies par le cache, stockage rempli à 89 %) ; mode « disques » et endurance non couverts par la campagne publiée.
- Écarts d'équité des SR NFS et iSCSI non expliqués à ce jour.

## Mon rôle

- Conception, développement et exploitation de l'outil de qualification, seul, en lien avec l'équipe Méthodes et Tests.
- Preuves de concept de haute disponibilité et sauvegarde par réplication ZFS.
- Migration du wiki de l'équipe, à la demande du responsable.

---

Tous droits réservés. Étude de cas publiée à titre de portfolio ; le code de l'outil appartient à Bull SAS et n'est pas diffusé.
