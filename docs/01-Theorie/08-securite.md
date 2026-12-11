import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# Sécurité industrielle

## De l'usine isolée à l'usine connectée : les enjeux de la cybersécurité OT

Historiquement, les réseaux industriels (OT - Operational Technology) fonctionnaient en vase clos, isolés du monde extérieur grâce à des protocoles propriétaires et des liaisons série dédiées (RS-485, bus CAN). Aujourd'hui, la généralisation d'Ethernet et des besoins de l'Industrie 4.0 (supervision centralisée, télémaintenance, remontée des données vers le MES ou le Cloud) a fait tomber cette barrière. Si cette interconnexion avec les réseaux informatiques d'entreprise (IT - Information Technology) optimise la production, elle expose désormais les automates et équipements de terrain à des menaces informatiques dont les conséquences dépassent largement le cadre numérique : au-delà du vol de données ou de l'arrêt financier d'une chaîne de montage, une altération des consignes d'un procédé peut endommager physiquement les machines, voire mettre en danger la sécurité des opérateurs.
Sécuriser un environnement industriel impose toutefois de composer avec des contraintes radicalement différentes de celles de l'informatique de bureau :

| Critère | Informatique d'entreprise (IT) | Environnement industriel (OT) |
| :--- | :--- | :--- |
| **Priorité absolue** | Confidentialité des données | Disponibilité et sûreté physique |
| **Temps de réaction** | Tolérance aux latences (quelques secondes) | Contraintes temps réel strictes (quelques ms) |
| **Durée de vie** | 3 à 5 ans | 15 à 30 ans (équipements obsolètes non patchables) |
| **Mises à jour** | Fréquentes et automatisées | Rares, planifiées lors des arrêts de maintenance |

:::info Le défi de la sécurité des réseaux industriels
En informatique classique, face à une attaque, on isole ou on redémarre un serveur. Dans une usine, couper brutalement la communication d'un automate ou bloquer un flux temps réel peut provoquer un arrêt d'urgence dangereux. La cybersécurité industrielle consiste donc à protéger les installations sans jamais compromettre leur continuité de service ni leur déterminisme.
:::

## Les objectifs de la cybersécurité (CIA + Sûreté)

En sécurité des systèmes d'information, la protection repose sur trois piliers fondamentaux regroupés sous l'acronyme anglais CIA (Confidentiality, Integrity, Availability). Si l'informatique de bureau (IT) place généralement la confidentialité au sommet de ses priorités, l'industrie (OT) inverse cet ordre en privilégiant avant tout la disponibilité, l'intégrité et la sûreté physique (Safety) :

| Pilier | Définition | Enjeu concret en milieu industriel (OT) | Exemple technique |
| :--- | :--- | :--- | :--- |
| **Disponibilité** (*Availability*) | Garantir l'accès continu aux systèmes et aux données en temps voulu. | Maintenir la production 24/7 et respecter les temps de cycle des automates. | Éviter une saturation du réseau (attaque par déni de service) qui bloquerait les échanges cycliques PROFINET. |
| **Intégrité** (*Integrity*) | Empêcher toute altération non autorisée des données, programmes ou configurations. | S'assurer que la machine exécute exactement le comportement prévu par l'ingénieur. | Empêcher la modification malveillante du programme d'un API ou des registres de consigne d'un variateur. |
| **Confidentialité** (*Confidentiality*) | Restreindre l'accès aux informations aux seules personnes ou machines autorisées. | Protéger le savoir-faire industriel et les accès aux équipements critiques. | Chiffrer les échanges (ex. : TLS avec OPC UA) et protéger l'accès aux recettes de fabrication. |
| **Sûreté** (*Safety*) | Prévenir les dommages matériels, environnementaux ou humains. | Garantir qu'une défaillance ou attaque informatique ne crée pas de danger physique. | Empêcher la désactivation à distance d'une boucle d'arrêt d'urgence ou la surchauffe d'un réacteur. |

:::tip À retenir : la règle AIC en industrie
Contrairement au monde informatique classique (C-I-A), l'automaticien raisonne souvent en A-I-C (Availability – Integrity – Confidentiality), toujours subordonné à la sûreté de fonctionnement (Safety). Une machine à l'arrêt (perte de disponibilité) ou exécutant une mauvaise consigne (perte d'intégrité) a un impact immédiat sur l'atelier, bien avant la fuite d'un fichier confidentiel.
:::

## Menaces et vulnérabilités des réseaux industriels

Pour sécuriser une installation, il est essentiel de distinguer deux notions complémentaires :
* **La vulnérabilité** est une **faiblesse intrinsèque** du système (une faille logicielle, une mauvaise configuration ou un protocole non sécurisé).
* **La menace** est l'**action ou l'événement** (malveillant ou accidentel) qui exploite cette vulnérabilité pour porter atteinte à l'installation.

### Les vulnérabilités spécifiques au monde OT

Contrairement à un serveur informatique récent, une installation industrielle accumule souvent des faiblesses structurelles liées à son historique et à ses contraintes matérielles :

* **Protocoles « ouverts » par conception :** La majorité des protocoles historiques (Modbus TCP, PROFIBUS DP, PROFINET RT) ont été conçus pour la performance et la simplicité, **sans aucune authentification ni chiffrement**. N'importe quel équipement connecté sur le même réseau peut lire les capteurs ou envoyer une commande d'écriture à un automate. À l'inverse, seuls les standards modernes orientés Industrie 4.0 comme **OPC UA** intègrent nativement des mécanismes de sécurité (certificats X.509, signature et chiffrement des échanges), à condition d'être correctement activés lors du déploiement.
* **Matériel ancien (*Legacy*) :** Des automates ou des postes de supervision (ex. : anciens PC sous Windows 7 ou XP) restent en exploitation pendant 15 à 20 ans sans recevoir de correctifs de sécurité.
* **Architecture réseau plate :** L'absence de cloisonnement entre le réseau bureautique (IT) et l'atelier (OT) permet à un incident informatique classique de se propager directement jusqu'aux machines.
* **Hygiène numérique et accès distants :** Mots de passe par défaut conservés sur les équipements (interfaces web d'automates ou de switchs), télémaintenance permanente non filtrée ou branchement libre de clés USB et PC portables de prestataires.

### Panorama des principales menaces et scénarios d'attaque

Le tableau suivant croise les menaces les plus fréquentes en industrie avec les vulnérabilités qu'elles exploitent et leur impact concret :

| Menace | Vecteur / Vulnérabilité exploitée | Scénario d'impact en atelier |
| :--- | :--- | :--- |
| **Rançongiciel (*Ransomware*)** | Réseau plat (IT ↔ OT), PC de supervision non mis à jour. | Chiffrement des postes SCADA et des serveurs d'historisation : perte totale de visibilité et arrêt de la ligne. |
| **Injection de commandes** | Absence d'authentification des protocoles (ex. : écriture de registres Modbus TCP). | Un attaquant ou un équipement non autorisé envoie une consigne aberrante à un variateur de vitesse. |
| **Compromission par support amovible** | Port USB actif sur une IHM ou un PC de maintenance, absence d'antivirus. | Introduction d'un logiciel malveillant lors d'une mise à jour de programme automate par un technicien externe (scénario type *Stuxnet*). |
| **Saturation réseau (*DoS*)** | Boucle réseau accidentelle, tempête de diffusion (*broadcast*) ou trafic IT excessif sur le bus OT. | Perte du déterminisme : les trames temps réel (PROFINET) arrivent hors délai et déclenchent la mise en défaut des axes. |
| **Accès distant abusif** | Connexion télémaintenance ouverte en permanence avec identifiants partagés. | Prise de contrôle à distance de l'automate en dehors des heures d'intervention prévues. |

:::warning L'illusion de la « sécurité par l'isolement » (*Air Gap*)
On considère souvent à tort qu'un réseau industriel est protégé parce qu'il n'est pas relié directement à Internet. En pratique, l'isolement total n'existe presque jamais : le branchement ponctuel d'un PC portable de maintenance, une clé USB infectée ou une passerelle de télémaintenance suffisent à introduire une menace au cœur de l'atelier.
:::

## Architecture et principes de protection d'un réseau industriel

Puisque les protocoles industriels historiques (**Modbus TCP**, **PROFINET RT**, **PROFIBUS**) n'intègrent ni authentification ni chiffrement par conception - toute personne ayant accès au câble peut lire les mesures ou forcer l'écriture d'une sortie - la sécurisation repose avant tout sur le **cloisonnement de l'architecture réseau** et le **filtrage strict des flux**.

### Segmentation réseau : VLAN vs Sous-réseau IP

La segmentation consiste à découper un réseau unique (« réseau plat ») en plusieurs zones isolées afin d'empêcher la propagation d'un incident et de contrôler qui peut parler à qui. Pour la mettre en œuvre, il faut distinguer deux notions souvent confondues qui opèrent à des niveaux différents du modèle OSI :

| Notion | Niveau OSI | Support / Identifiant | Rôle technique |
| :--- | :--- | :--- | :--- |
| **VLAN** (*Virtual LAN*) | **Couche 2** (Liaison / Switch) | Étiquette **IEEE 802.1Q** (ID de 1 à 4094) dans la trame Ethernet | Découpe logiquement un même switch physique en plusieurs réseaux indépendants. Deux équipements dans des VLAN différents **ne peuvent pas communiquer directement**, même s'ils sont branchés côte à côte. |
| **Sous-réseau IP** | **Couche 3** (Réseau / Routeur) | Adresse IP + **Masque** (ex. : `192.168.10.0/24`) | Organise l'adressage logique. Pour passer d'un sous-réseau IP à un autre, les paquets doivent obligatoirement traverser un **routeur** (ou un pare-feu). |

#### Pourquoi associer les deux ?
* **Un sous-réseau IP sans VLAN** sur un même switch n'offre aucune sécurité : il suffit à un intrus de changer manuellement l'adresse IP de son PC pour rejoindre le réseau des automates.
* **Un VLAN sans routage** isole totalement les trames au niveau matériel (Couche 2). En associant **1 VLAN = 1 Sous-réseau IP**, on force obligatoirement tout échange entre deux zones à passer par un équipement de niveau 3 (**routeur ou pare-feu**) capable d'inspecter et de filtrer le trafic.

#### Exemple de plan d'adressage segmenté

| Zone fonctionnelle | VLAN ID | Sous-réseau IP | Équipements raccordés |
| :--- | :---: | :--- | :--- |
| **VLAN Commande (OT)** | `VLAN 10` | `192.168.10.0/24` | Automates (API), variateurs, îlots E/S déportées |
| **VLAN Supervision (OT)** | `VLAN 20` | `192.168.20.0/24` | Serveur SCADA, IHM locales |
| **VLAN Maintenance** | `VLAN 30` | `192.168.30.0/24` | PC de programmation, passerelle de télémaintenance |

### Les pare-feu industriels et le filtrage des protocoles

Un **pare-feu (*firewall*)** se place à la frontière entre deux sous-réseaux (et donc entre deux VLAN) pour contrôler les flux selon une politique de **liste blanche** (*tout ce qui n'est pas explicitement autorisé est bloqué*).

Il analyse les paquets selon deux niveaux :
1. **Filtrage classique (Couches 3 et 4) :** Contrôle les adresses IP source/destination, le protocole de transport (TCP/UDP) et le numéro de port (ex. : port **TCP 502** pour Modbus TCP).
2. **Inspection applicative approfondie (*DPI – Deep Packet Inspection*) :** Indispensable en milieu OT. Comme Modbus TCP ou PROFINET circulent en clair, un pare-feu industriel est capable d'ouvrir la trame applicative pour vérifier le **code fonction**. Il peut ainsi autoriser un serveur SCADA à **lire** des registres (`0x03`), tout en lui interdisant d'**écrire** dans l'automate (`0x06` / `0x10`).

#### Exemple de table de règles de filtrage

Supposons que le serveur SCADA (`192.168.20.10`) doive relever les mesures de l'automate (`192.168.10.50`) en Modbus TCP, tandis que le réseau informatique de l'entreprise (`10.10.0.0/16`) tente d'accéder directement à l'automate :

| Règle | Source | Destination | Protocole / Port | Détail DPI (Applicatif) | Action | Justification |
| :---: | :--- | :--- | :--- | :--- | :---: | :--- |
| **1** | `192.168.20.10` (SCADA) | `192.168.10.50` (API) | `TCP / 502` | Lecture seule (`0x03`, `0x04`) | **AUTORISER** | Remontée des mesures vers la supervision. |
| **2** | `192.168.20.10` (SCADA) | `192.168.10.50` (API) | `TCP / 502` | Écriture (`0x06`, `0x10`) | **BLOQUER** | Empêche un SCADA compromis de modifier les consignes. |
| **3** | `10.10.0.0/16` (IT) | `192.168.10.0/24` (OT) | `Tous` | - | **BLOQUER** | Aucun accès direct autorisé depuis la bureautique. |
| **4** | `Toutes` | `Toutes` | `Tous` | - | **BLOQUER** | Règle implicite de blocage par défaut (*Deny All*). |

:::tip Pourquoi ajouter parfois un « BLOQUER » explicite avant la fin ?
En production, un ingénieur peut ajouter une règle **BLOQUER** explicite en tête de table (par exemple sur les codes d'écriture Modbus `0x06`/`0x10`) afin d'activer une **journalisation avec alerte** spécifique : si ce compteur s'incrémente, cela signifie qu'un équipement tente d'altérer les registres de l'automate.
:::

### La DMZ industrielle (Zone Démilitarisée)

Lorsque le réseau informatique de l'entreprise (**IT**, par exemple un logiciel MES ou ERP) doit récupérer les données de production de l'atelier (**OT**), **il ne faut jamais ouvrir de flux direct entre les deux mondes**, même à travers un pare-feu. On intercale alors une **DMZ industrielle**.

Techniquement, une DMZ est un **VLAN et un sous-réseau IP dédiés** (ex. : `VLAN 99` - `172.16.99.0/24`), encadrés par deux interfaces pare-feu distinctes (ou deux pare-feu physiques). Elle héberge des **serveurs relais** (serveur OPC UA, serveur d'historisation de données, serveur de rebond pour la maintenance) qui rompent toute connexion directe :

```mermaid
flowchart TB
    IT["Réseau Bureautique IT<br/>(VLAN 100 - 10.10.0.0/16)"]
    FW1["Pare-feu IT / DMZ"]
    DMZ["DMZ Industrielle (VLAN 99 - 172.16.99.0/24)<br/>Serveur OPC UA / Historien / Rebond"]
    FW2["Pare-feu DMZ / OT"]
    OT["Réseau Atelier OT<br/>(VLAN 10 & 20 - 192.168.x.0/24)"]

    IT <-->|"Flux 2 : Lecture seule<br/>(OPC UA chiffré TLS)"| FW1
    FW1 <--> DMZ
    DMZ <--> FW2
    FW2 <-->|"Flux 1 : Collecte interne<br/>(Initiée vers l'OT)"| OT
```

:::tip Pourquoi privilégier OPC UA dans la DMZ industrielle ?
Contrairement à Modbus TCP qui transmet des registres en clair, **OPC UA** est idéal pour traverser la frontière entre la DMZ et le réseau IT car il embarque nativement :
* **L'authentification mutuelle** par certificats numériques (X.509) entre le serveur et le client ;
* **La signature des messages** (garantissant l'intégrité des consignes et mesures) ;
* **Le chiffrement AES** des données en transit (confidentialité).
:::

#### Fonctionnement en deux temps (Rupture protocolaire)
1. **Flux OT → DMZ :** Le serveur situé dans la DMZ (ou un collecteur côté OT) récupère les données auprès de l'automate ou du SCADA et les stocke dans sa base locale.
2. **Flux IT → DMZ :** Les utilisateurs ou logiciels du réseau bureautique interrogent uniquement le serveur de la DMZ (idéalement via **OPC UA sécurisé par certificats et chiffrement TLS**). Si un ordinateur de bureau est infecté par un rançongiciel, l'attaquant reste bloqué au niveau de la DMZ et n'a aucune route réseau vers les automates.

:::info Serveur relais vs Serveur de rebond (*Jump Host*)
Dans une DMZ industrielle, on distingue deux types d'intermédiaires qui empêchent toute connexion IP directe entre l'IT et l'OT :
* **Le serveur relais de données (pour les logiciels) :** Un serveur (ex. : passerelle OPC UA ou base de données *Historian*) qui stocke localement les mesures remontées de l'atelier afin que les applications bureautiques viennent les consulter sans jamais toucher aux automates.
* **Le serveur de rebond / *Bastion* (pour les techniciens) :** Un poste de travail sécurisé installé dans la DMZ contenant les logiciels de programmation (ex. : TIA Portal). Le prestataire prend le contrôle à distance de ce poste (affichage déporté), et c'est uniquement depuis ce poste maîtrisé que la connexion vers l'automate est établie.
:::

### Contrôle des accès et sécurisation de la télémaintenance

La segmentation réseau doit être complétée par une gestion stricte des identités et des interventions externes :

* **Moindre privilège et comptes nominatifs :** Bannir les comptes partagés (ex. : identifiant unique `admin` connu de toute l'équipe). Chaque opérateur ou technicien dispose d'un compte individuel avec les droits strictement nécessaires à sa fonction (ex. : lecture seule sur l'IHM pour un opérateur, modification de programme réservée aux automaticiens).
* **Architecture sécurisée d'accès distant :** Un prestataire externe ne doit jamais disposer d'une connexion directe permanente sur le réseau OT. L'intervention suit un protocole en trois étapes :
  1. **Tunnel chiffré (VPN) avec authentification forte (MFA) :** Le prestataire établit un VPN chiffré jusqu'à la **DMZ industrielle** (et non directement dans l'atelier).
  2. **Poste de rebond (*Bastion*) :** Il prend le contrôle d'un PC virtuel situé dans la DMZ qui contient les logiciels métiers (exemple TIA Portal de Siemens), ce qui permet d'enregistrer la session et d'empêcher tout transfert de fichiers malveillants depuis son propre PC.
  3. **Activation temporaire :** La liaison entre la DMZ et l'automate concerné n'est activée par l'équipe locale que pendant la durée exacte de l'intervention.

## Maintien en condition de sécurité (Exploitation OT)

La meilleure architecture réseau devient inefficace si l'exploitation quotidienne de l'atelier n'est pas maîtrisée. En milieu industriel, quatre pratiques opérationnelles sont indispensables :

| Domaine | Règle d'or en milieu OT | Mise en œuvre concrète |
| :--- | :--- | :--- |
| **Sauvegardes et reprise** | Pouvoir restaurer la ligne en moins d'une heure après un incident. | Sauvegarder systématiquement les programmes automates, projets IHM/SCADA, paramètres variateurs et configurations de switchs sur un support **hors ligne (déconnecté du réseau)** et tester régulièrement la restauration. |
| **Gestion des correctifs (*Patching*)** | Ne jamais appliquer de mise à jour automatique « à chaud ». | Valider d'abord la compatibilité matérielle/logicielle avec le constructeur, tester sur un banc d'essai si possible, sauvegarder l'état initial et déployer uniquement lors d'un **arrêt planifié**. |
| **Durcissement des postes (*Hardening*)** | Réduire la surface d'attaque des PC SCADA et consoles de maintenance. | Verrouiller physiquement ou logiciellement les **ports USB**, désactiver les services réseau inutiles, restreindre les droits administrateur et interdire la navigation web ou la messagerie sur les postes d'atelier. |
| **Surveillance passive du trafic** | Détecter toute anomalie sans perturber le temps réel. | Utiliser des sondes de détection d'intrusion OT (IDS passifs connectés sur un port miroir *SPAN* du switch) pour repérer l'apparition d'une adresse MAC inconnue, un scan de ports ou une commande d'écriture Modbus inhabituelle. |