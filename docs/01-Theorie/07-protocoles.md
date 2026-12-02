# Les protocoles  industriels

### Les acteurs d'un système automatisé

Pour bien comprendre les échanges de données sur un réseau industriel, il est essentiel d'identifier le rôle des principaux équipements que l'on rencontre sur le terrain :

* **Le capteur (et l'actionneur)** : C'est l'interface directe avec le processus physique. Le **capteur** convertit une grandeur physique (température, pression, position, présence d'une pièce) en un signal électrique ou numérique exploitable (comme un transducteur relié à un CAN/ADC). À l'inverse, l'**actionneur** (vérin, électrovanne, relais) agit physiquement sur la machine à partir d'un ordre électrique.
* **L'automate programmable industriel (API / PLC)** : C'est le « cerveau » temps réel de la machine. Semblable à un microcontrôleur industriel durci, il lit l'état des capteurs, exécute un programme logique en boucle très rapide (quelques millisecondes) et pilote les actionneurs.
* **Le variateur de vitesse (ou *drive*)** : C'est un équipement d'électronique de puissance (onduleur/redresseur) chargé de piloter précisément la vitesse, le couple ou la position d'un moteur électrique en modulant la fréquence et la tension d'alimentation (MLI / PWM). Sur le réseau, il reçoit des consignes de l'automate (ex. : « tourner à 1500 tr/min ») et lui renvoie ses mesures (courant consommé, température, défauts).
* **L'IHM (Interface Homme-Machine)** : C'est l'écran tactile local situé directement sur la machine. Il permet à l'opérateur de démarrer ou d'arrêter le cycle, de modifier des paramètres (ex. : température cible) et de visualiser les alarmes immédiates.
* **Le système de supervision (SCADA)** : C'est un logiciel centralisé (exécuté sur un PC ou un serveur en salle de contrôle) qui surveille et pilote l'ensemble d'une usine ou d'une ligne de production complète. Il collecte les données de plusieurs automates pour afficher des synoptiques globaux, archiver l'historique de production dans des bases de données et gérer les alarmes critiques.

### Modèles et modes de communication

Avant d'étudier chaque protocole, il est utile de distinguer la manière dont les équipements s'organisent et s'échangent les informations sur le réseau.

#### Architecture des rôles

* **Point-à-point** : Liaison directe dédiée entre **deux équipements uniquement** (ex. : un capteur relié à un port d'un maître IO-Link). Il n'y a pas de partage du câble avec d'autres appareils, donc pas d'adressage complexe nécessaire.
* **Maître-Esclave (*Master-Slave*)** : Un seul équipement (le **maître**, généralement l'automate) contrôle entièrement la communication. Les autres équipements (les **esclaves**, comme les capteurs ou variateurs) ne parlent **jamais d'eux-mêmes** : ils attendent que le maître les interroge pour répondre. *(Note : ce principe est identique aux bus électroniques internes comme SPI ou I2C).*
* **Multi-maître** : Plusieurs équipements sur le même bus ont le droit de prendre l'initiative d'émettre un message dès que la ligne est libre (ex. : bus CAN). Cela nécessite un mécanisme pour gérer les priorités si deux maîtres parlent en même temps.
* **Client-Serveur** : Modèle hérité de l'informatique (similaire au fonctionnement d'un navigateur web avec un site). Le **client** envoie une requête pour lire ou écrire une donnée, et le **serveur** (qui héberge les données, comme un automate ou un compteur) lui renvoie une réponse. Contrairement au modèle maître-esclave strict, plusieurs clients peuvent interroger un même serveur.

#### Rythme des échanges

* **Communication cyclique** : Les données sont échangées **automatiquement à intervalle fixe et régulier** (par exemple toutes les 5 millisecondes), que la valeur ait changé ou non. Ce mode est indispensable pour le pilotage en temps réel d'une machine (lecture continue des capteurs et envoi des consignes aux moteurs) et permet de détecter immédiatement si un équipement est débranché.
* **Communication acyclique (ou événementielle)** : Les données sont transmises **uniquement à la demande** ou lorsqu'un événement particulier survient (ex. : lecture d'un paramètre de configuration lors de la mise en service, remontée d'une alarme de surchauffe). Cela évite d'encombrer le réseau avec des informations qui changent rarement.


### Pourquoi utiliser des protocoles industriels ?

Dans un système automatisé, les différents équipements doivent échanger des informations :

- Un capteur transmet une mesure à un automate.
- Un automate commande un variateur de vitesse.
- Un automate échange des données avec une IHM.
- Un système de supervision récupère les informations de plusieurs automates.
- Un système informatique récupère les données de production.

Ces échanges nécessitent des règles communes : c'est le rôle des protocoles de communication.

Un protocole définit notamment :

- La manière de représenter les informations.
- La structure des messages échangés.
- Les règles d'émission et de réception.
- La manière d'identifier les équipements ou les données.
- Les mécanismes de contrôle et de détection des erreurs.
- L'organisation des échanges entre les équipements.

:::info
Deux équipements ne peuvent communiquer correctement que s'ils utilisent des mécanismes de communication compatibles : support physique, protocole, configuration et représentation des données.
:::

### Classification des réseaux industriels

Tous les réseaux industriels ne répondent pas aux mêmes besoins. On peut distinguer plusieurs familles selon les équipements concernés et les informations échangées.

| Famille | Équipements concernés | Besoin principal | Exemples |
|---|---|---|---|
| Bus capteur/actionneur | Capteurs, actionneurs, E/S déportées | Échanges simples avec les équipements de terrain | IO-Link, AS-i |
| Bus de terrain | Automates, variateurs, robots, périphériques | Coordination des équipements d'automatisme | CANopen, PROFIBUS DP |
| Réseau industriel Ethernet | Automates, IHM, supervision, systèmes informatiques | Échanges de données et intégration des systèmes | PROFINET, Modbus TCP, OPC UA |

Cette classification permet de comprendre que les contraintes varient selon le niveau d'utilisation du réseau.

Par exemple :

- Un capteur transmet généralement une quantité limitée d'informations.
- Un variateur échange des consignes, des mesures et des informations de diagnostic avec un automate.
- Un système de supervision récupère des données provenant de plusieurs équipements.

Les critères de choix d'un réseau dépendent donc de l'application.

### Critères de choix d'un réseau industriel

Plusieurs critères doivent être pris en compte :

| Critère | Explication |
|---|---|
| Débit | Quantité de données pouvant être transmise pendant une durée donnée |
| Temps de réaction | Délai entre l'émission d'une information et sa réception |
| Déterminisme | Capacité à garantir un délai de communication prévisible |
| Nombre de nœuds | Nombre d'équipements pouvant être connectés |
| Distance | Distance maximale entre les équipements |
| Topologie | Organisation physique des équipements et des liaisons |
| Robustesse | Capacité à fonctionner dans un environnement industriel perturbé |
| Diagnostic | Possibilité de détecter et d'identifier les défauts de communication |
| Coût | Coût des équipements, du câblage et de la maintenance |

:::tip
Le réseau le plus rapide n'est pas nécessairement le plus adapté. Le choix dépend avant tout des besoins de l'application : quantité de données, temps de réaction, distance, nombre d'équipements et contraintes environnementales.
:::

## Les bus de terrain

Les bus de terrain permettent de faire communiquer les équipements d'automatisation : automates, variateurs, robots, modules d'entrées/sorties et équipements intelligents.

Ils sont conçus pour répondre aux contraintes spécifiques des systèmes industriels.

### Le bus CAN

#### Présentation

Le bus CAN (*Controller Area Network*) est un bus de communication série initialement développé pour l'industrie automobile.

Il permet à plusieurs équipements de communiquer sur un même support physique, sans nécessiter une liaison individuelle entre chaque paire d'équipements.

Il est également utilisé dans différents domaines industriels et systèmes embarqués.

#### Caractéristiques physiques

Le bus CAN utilise une transmission différentielle sur deux conducteurs :

- CAN_H (*CAN High*).
- CAN_L (*CAN Low*).

La transmission différentielle améliore la résistance aux perturbations électromagnétiques.

Le réseau utilise généralement une topologie en bus, avec une résistance de terminaison de 120 Ω à chaque extrémité de la ligne.

```mermaid
flowchart LR
    T1["120 Ω"] --- N1["Nœud CAN 1"]
    N1 --- N2["Nœud CAN 2"]
    N2 --- N3["Nœud CAN 3"]
    N3 --- T2["120 Ω"]

    subgraph BUS["Bus CAN : CAN_H et CAN_L"]
        N1
        N2
        N3
    end
```

#### Principe de communication

Contrairement à une communication maître-esclave classique, le bus CAN est un réseau multi-maître : plusieurs équipements peuvent prendre l'initiative d'émettre un message.

Chaque message possède un identifiant qui permet notamment de définir sa priorité.

Lorsqu'au moins deux équipements souhaitent transmettre simultanément, un mécanisme d'arbitrage détermine lequel peut poursuivre son émission.

#### Arbitrage par priorité

Le bus CAN utilise un mécanisme d'arbitrage bit à bit basé sur les états dominant et récessif.

- L'état dominant correspond au bit logique 0.
- L'état récessif correspond au bit logique 1.
- Un bit dominant prévaut sur un bit récessif.

Chaque équipement transmet son identifiant tout en surveillant l'état du bus.

Si un équipement transmet un bit récessif mais observe un bit dominant, il comprend qu'un autre équipement possède une priorité supérieure. Il arrête alors son émission et réessaiera ultérieurement.

Pour le CAN classique, l'identifiant numérique le plus faible possède la priorité la plus élevée.

**Exemple simplifié :**

Deux équipements souhaitent transmettre simultanément :

| Équipement | Identifiant binaire |
|---|---|
| A | `01001000` |
| B | `01100000` |

Les deux équipements commencent à transmettre.

À la première position où les identifiants diffèrent :

- A transmet un bit dominant (`0`).
- B transmet un bit récessif (`1`).
- Le bus présente l'état dominant.
- B détecte qu'il a perdu l'arbitrage et interrompt son émission.
- A poursuit sa transmission.

L'arbitrage ne détruit pas le message de l'équipement prioritaire : il peut poursuivre son émission sans devoir recommencer depuis le début.

:::info
L'identifiant CAN ne représente pas nécessairement l'adresse du destinataire. Il identifie principalement le message et détermine sa priorité. Plusieurs équipements peuvent recevoir et exploiter un même message.
:::

#### Détection des erreurs

Le bus CAN intègre plusieurs mécanismes de détection des erreurs :

- Erreur de bit : le bit observé sur le bus ne correspond pas au bit transmis.
- Erreur CRC : le contrôle de redondance cyclique ne correspond pas au contenu reçu.
- Erreur de bit stuffing : une règle de codage n'est pas respectée.
- Erreur de format : la structure de la trame n'est pas conforme.

Lorsqu'une erreur est détectée, un équipement peut émettre une trame d'erreur pour signaler le problème.

Le protocole prévoit également une gestion des erreurs répétées. Un équipement qui rencontre trop d'erreurs peut être progressivement isolé de la communication.

#### Types de trames CAN

Le protocole CAN classique définit notamment :

| Type de trame | Rôle |
|---|---|
| Trame de données | Transporte les informations |
| Trame de requête | Demande la transmission d'une trame de données |
| Trame d'erreur | Signale une erreur détectée sur le bus |
| Trame de surcharge | Permet de signaler qu'un équipement a besoin d'un délai supplémentaire |

### CANopen

CANopen est un protocole de communication de niveau supérieur basé sur le bus CAN.

Il définit notamment la manière dont les équipements organisent et échangent leurs données.

Quelques mécanismes importants :

- **Dictionnaire d'objets** : structure normalisée permettant d'accéder aux paramètres et aux données d'un équipement.
- **PDO (Process Data Object)** : échange de données de processus, généralement utilisé pour les informations nécessaires au fonctionnement de l'automatisme.
- **SDO (Service Data Object)** : accès aux paramètres et à la configuration des équipements.
- **NMT (Network Management)** : gestion des états et du fonctionnement des équipements du réseau.

CAN fournit donc le support de communication et les mécanismes de transmission, tandis que CANopen définit une organisation commune des données et des services.

### PROFIBUS DP

PROFIBUS (*PROcess FIeld BUS*) est une famille de protocoles de communication industriels.

PROFIBUS DP (*Decentralized Peripherals*) est utilisé pour communiquer avec des périphériques d'automatisation décentralisés.

Il permet notamment de relier :

- Des automates programmables.
- Des modules d'entrées/sorties déportées.
- Des variateurs de vitesse.
- Des équipements de terrain.

Caractéristiques générales :

- Transmission série, généralement sur liaison RS-485 pour PROFIBUS DP.
- Organisation des échanges autour d'un ou plusieurs maîtres.
- Échanges cycliques de données de processus.
- Échanges complémentaires pour la configuration et le diagnostic.

Dans une configuration classique, un maître de classe 1 échange cycliquement avec les équipements esclaves.

### Comparaison CAN, CANopen et PROFIBUS DP

| Caractéristique | CAN | CANopen | PROFIBUS DP |
|---|---|---|---|
| Nature | Bus de communication | Protocole basé sur CAN | Bus de terrain |
| Support physique typique | Paire différentielle | Paire différentielle CAN | RS-485 |
| Organisation | Multi-maître | Multi-maître basé sur CAN | Maître et périphériques |
| Organisation des données | Messages identifiés | Dictionnaire d'objets, PDO, SDO | Données de processus et diagnostics |
| Usage | Communication entre équipements | Automatisation et équipements embarqués | Périphérie d'automatisation |

## Les méthodes d'accès au support de communication

Plusieurs équipements peuvent être connectés à un même réseau. Il faut donc définir comment ils peuvent transmettre leurs informations.

Cette organisation est appelée méthode d'accès au média.

### Interrogation cyclique (polling)

Dans une organisation maître-esclave, le maître interroge successivement les équipements.

Exemple :

1. Le maître interroge le variateur 1.
2. Le variateur 1 transmet ses informations.
3. Le maître interroge le variateur 2.
4. Le variateur 2 transmet ses informations.
5. Le cycle recommence.

```mermaid
sequenceDiagram
    participant M as Maître
    participant V1 as Variateur 1
    participant V2 as Variateur 2

    M->>V1: Requête
    V1-->>M: Réponse
    M->>V2: Requête
    V2-->>M: Réponse
    Note over M,V2: Le cycle recommence
```

Cette organisation permet au maître de contrôler l'ordre des échanges.

Elle est notamment associée au fonctionnement classique de PROFIBUS DP.

### Multiplexage temporel

Le multiplexage temporel consiste à attribuer des intervalles de temps à différents équipements.

Chaque équipement transmet pendant la période qui lui est attribuée.

Cette organisation permet de prévoir les moments de transmission et de limiter les conflits d'accès au support.

### Arbitrage par priorité

Dans certains réseaux, plusieurs équipements peuvent commencer à transmettre simultanément.

Un mécanisme d'arbitrage permet de déterminer quel équipement peut poursuivre son émission.

Le bus CAN utilise ce principe : les identifiants des messages déterminent leur priorité.

### CSMA/CD et Ethernet

CSMA/CD signifie *Carrier Sense Multiple Access / Collision Detection*.

Dans les anciens réseaux Ethernet partagés :

- Un équipement vérifie si le support est libre.
- Il commence à transmettre si aucun autre équipement n'émet.
- Si plusieurs équipements transmettent simultanément, une collision peut se produire.
- Les équipements interrompent alors leur transmission et réessaient après un délai aléatoire.

Ce mécanisme est principalement associé à l'ancien Ethernet partagé en mode half-duplex.

:::warning
Les réseaux Ethernet commutés full-duplex actuels ne fonctionnent pas selon ce mécanisme de détection de collisions. Il ne faut donc pas en déduire que l'Ethernet industriel moderne est nécessairement indéterministe.
:::

## Ethernet industriel

Ethernet est aujourd'hui largement utilisé dans les réseaux industriels.

Il permet de relier les automates, les IHM, les systèmes de supervision et différents équipements intelligents.

L'utilisation d'Ethernet dans l'industrie permet notamment :

- D'utiliser une technologie de communication largement répandue.
- De faciliter l'intégration avec les réseaux informatiques.
- De bénéficier de débits élevés.
- De connecter de nombreux types d'équipements.
- De simplifier les échanges entre systèmes industriels et informatiques.

Cependant, les besoins de l'automatisation imposent parfois des contraintes particulières : temps de cycle, déterminisme, synchronisation et disponibilité.

Plusieurs protocoles ont donc été développés pour répondre à ces besoins.

### Modbus TCP

#### Présentation

Modbus est un protocole industriel utilisé pour échanger des données entre équipements.

Modbus TCP est une adaptation de Modbus utilisant TCP/IP et Ethernet.

Il permet notamment de communiquer entre :

- Un automate et un système de supervision.
- Un automate et un équipement de mesure.
- Un PC industriel et un équipement compatible Modbus TCP.

Modbus TCP utilise le port TCP 502.

#### Organisation client-serveur

Dans Modbus TCP, un équipement client envoie une requête à un serveur.

Le serveur traite la demande et renvoie une réponse.

```mermaid
sequenceDiagram
    participant C as Client Modbus
    participant S as Serveur Modbus

    C->>S: Requête de lecture
    Note over C,S: Lecture d'un registre
    S-->>C: Réponse contenant la valeur
    C->>S: Requête d'écriture
    S-->>C: Confirmation
```

#### Organisation des données

Modbus utilise différentes catégories de données :

| Catégorie | Description | Accès |
|---|---|---|
| Coils | Bits de sortie | Lecture et écriture |
| Discrete Inputs | Bits d'entrée | Lecture |
| Input Registers | Registres d'entrée de 16 bits | Lecture |
| Holding Registers | Registres de maintien de 16 bits | Lecture et écriture |

Un registre Modbus contient généralement 16 bits.

**Exemple :**

Un équipement mesure une température de 23,5 °C.

Il peut transmettre la valeur 235 dans un registre, avec une convention indiquant que la valeur doit être divisée par 10.

Le système qui reçoit la valeur doit connaître cette convention pour interpréter correctement la mesure.

:::info
Modbus définit les fonctions de lecture et d'écriture ainsi que l'organisation des données. La signification physique d'un registre (température, vitesse, pression...) dépend de la documentation de l'équipement.
:::

### PROFINET

#### Présentation

PROFINET est un protocole de communication industriel basé sur Ethernet.

Il est particulièrement utilisé dans les systèmes d'automatisation industrielle.

Il permet de connecter :

- Des automates programmables.
- Des modules d'entrées/sorties déportées.
- Des variateurs.
- Des robots.
- Des IHM et équipements de supervision.

#### Organisation des équipements

PROFINET distingue notamment :

- **IO Controller** : équipement qui pilote les échanges, généralement un automate.
- **IO Device** : équipement de terrain qui échange ses données avec le contrôleur.
- **IO Supervisor** : équipement utilisé pour les fonctions de configuration, d'ingénierie et de diagnostic.

```mermaid
flowchart TD
    A["IO Supervisor<br/>PC d'ingénierie"] --> B["Switch Ethernet industriel"]
    B --> C["IO Controller<br/>Automate"]
    C --> D["IO Device<br/>Entrées / sorties"]
    C --> E["IO Device<br/>Variateur"]
    C --> F["IO Device<br/>Robot"]
```

#### Échanges cycliques et acycliques

PROFINET permet différents types d'échanges :

- **Échanges cycliques** : transmission régulière des données de processus, par exemple les états des entrées/sorties ou les consignes d'un variateur.
- **Échanges acycliques** : transmission ponctuelle de paramètres, de diagnostics ou d'informations de configuration.

#### Temps réel

PROFINET propose plusieurs mécanismes de communication :

- **RT (Real Time)** : communication adaptée aux échanges cycliques de l'automatisation.
- **IRT (Isochronous Real Time)** : communication avec synchronisation renforcée, destinée aux applications nécessitant des contraintes temporelles plus strictes.

:::warning
Même si PROFINET utilise Ethernet, toutes ses communications ne passent pas nécessairement par TCP/IP. Certaines communications temps réel RT et IRT utilisent directement des trames Ethernet de niveau liaison.
:::

### Comparaison Modbus TCP et PROFINET

| Caractéristique | Modbus TCP | PROFINET |
|---|---|---|
| Support | Ethernet | Ethernet |
| Transport | TCP/IP | Selon le type de communication |
| Organisation | Client-serveur | IO Controller / IO Devices |
| Données | Registres et bits | Données de processus, paramètres et diagnostics |
| Échanges cycliques | Possibles par interrogation répétée | Prévus pour les échanges de processus |
| Temps réel | Dépend de l'architecture et du réseau | RT et IRT selon les besoins |
| Usage typique | Échanges de données entre équipements compatibles | Automatisation industrielle et périphérie décentralisée |

## Protocoles d'interopérabilité et communication avec les équipements intelligents

### OPC UA

OPC UA (*Open Platform Communications Unified Architecture*) est un standard de communication industrielle destiné à faciliter l'échange de données entre équipements et applications de différents fabricants.

Il est notamment utilisé pour connecter :

- Des automates programmables.
- Des systèmes SCADA.
- Des applications informatiques industrielles.
- Des systèmes MES ou d'autres applications de gestion de production.

OPC UA ne se limite pas à transmettre des valeurs numériques.

Il permet de représenter des informations structurées avec leur contexte.

Par exemple, au lieu de transmettre uniquement la valeur `23.5`, un équipement peut fournir :

- La valeur mesurée : 23,5.
- La grandeur : température.
- L'unité : °C.
- L'identification du capteur.
- Un horodatage.
- Des informations de qualité de mesure.

OPC UA propose également des mécanismes de sécurité :

- Authentification.
- Gestion des certificats.
- Chiffrement.
- Signature des messages.
- Gestion des droits d'accès.

Dans une utilisation classique, OPC UA repose sur une architecture client-serveur. Il existe également des mécanismes de communication de type Publish/Subscribe.

### IO-Link

IO-Link est une technologie de communication point-à-point destinée aux capteurs et actionneurs intelligents.

Elle permet de connecter un capteur ou un actionneur à un maître IO-Link.

```mermaid
flowchart LR
    A["Capteur intelligent"] <-->|"IO-Link"| B["Maître IO-Link"]
    B <-->|"Réseau industriel"| C["Automate"]
```

IO-Link permet notamment de transmettre :

- Les données de processus.
- Les paramètres du capteur.
- Les informations de diagnostic.
- Les événements signalés par l'équipement.

Exemple : un capteur de proximité IO-Link peut transmettre son état de détection, mais également des informations de diagnostic et des paramètres de configuration.

:::info
IO-Link n'est pas un réseau Ethernet industriel. Il s'agit d'une liaison série point-à-point entre un maître et un équipement.
:::

### Comparaison OPC UA et IO-Link

| Caractéristique | OPC UA | IO-Link |
|---|---|---|
| Usage principal | Échange de données entre systèmes et équipements | Communication avec les capteurs et actionneurs |
| Organisation | Client-serveur ou Publish/Subscribe | Maître / Device |
| Type de données | Données structurées et contextualisées | Données de processus, paramètres et diagnostics |
| Niveau d'utilisation | Automatisation et intégration des systèmes | Terrain |
| Exemple | Automate vers supervision | Capteur intelligent vers automate via un maître |

### Fiabilité et détection des erreurs de transmission

En milieu industriel, les perturbations électromagnétiques générées par les moteurs, les variateurs ou les relais peuvent altérer les signaux électriques et inverser un ou plusieurs bits lors d'une transmission.

#### Détection plutôt que correction

Contrairement aux transmissions spatiales ou radio qui utilisent des *codes correcteurs d'erreurs* (capables de reconstruire mathématiquement des bits perdus), les réseaux industriels utilisent quasi exclusivement des mécanismes de **détection d'erreurs**.

Reconstruire une donnée corrompue demande du temps de calcul et alourdit les trames. En automatisme temps réel, il est beaucoup plus rapide et plus sûr de **rejeter immédiatement une trame invalide** et d'attendre le cycle suivant (quelques millisecondes plus tard) ou de déclencher une retransmission.

#### Un mécanisme principalement matériel (Couches 1 et 2)

La vérification de l'intégrité des données est gérée au plus bas niveau (généralement directement par le matériel : contrôleur CAN, périphérique UART ou carte Ethernet), avant même que le programme de l'automate ne traite l'information :

| Protocole | Couche OSI | Mécanisme de détection | Comportement en cas d'erreur |
|---|---|---|---|
| **CAN / CANopen** | Couche 2 | **CRC-15**, *bit stuffing* et contrôle de forme | Signalement immédiat par une **trame d'erreur** collective et retransmission automatique. |
| **PROFIBUS DP** | Couches 1 & 2 | **Bit de parité** (UART) + somme de contrôle (**FCS**) | La trame est ignorée ; le maître détecte l'absence de réponse (*timeout*) et réinterroge l'esclave. |
| **PROFINET RT/IRT** | Couche 2 | **FCS Ethernet (CRC-32)** en fin de trame | Le contrôleur Ethernet détruit silencieusement la trame ; la valeur est mise à jour au cycle suivant. |
| **Modbus TCP** | Couches 2 & 4 | **CRC-32** (Ethernet) + **Checksum TCP** | La couche TCP détecte l'erreur ou la perte et gère automatiquement la retransmission du paquet. |
| **IO-Link** | Couches 1 & 2 | **Bit de parité** (UART) + **Checksum (6 bits)** | La trame est ignorée et répétée lors du cycle de communication suivant. |

:::info
Sur un réseau Ethernet (PROFINET, Modbus TCP), un équipement défectueux qui envoie des trames corrompues voit simplement ses paquets détruits par le switch. Sur un bus CAN, la détection est collective : n'importe quel nœud qui observe un bit erroné sur la ligne peut invalider la trame en cours pour l'ensemble du réseau.
:::


## Synthèse : choisir un protocole selon l'application

Les différents protocoles présentés ne sont pas directement interchangeables. Ils répondent à des besoins différents.

| Protocole | Domaine d'utilisation | Caractéristique principale |
|---|---|---|
| CAN | Systèmes embarqués et industriels | Bus multi-maître avec arbitrage par priorité |
| CANopen | Équipements utilisant CAN | Organisation normalisée des données et services |
| PROFIBUS DP | Automatisation industrielle | Communication cyclique avec périphériques |
| Modbus TCP | Équipements Ethernet compatibles | Communication client-serveur basée sur TCP/IP |
| PROFINET | Automatisation industrielle | Communication Ethernet avec mécanismes temps réel |
| OPC UA | Intégration des systèmes industriels | Échange de données structurées et contextualisées |
| IO-Link | Capteurs et actionneurs intelligents | Communication point-à-point |

### Exemple d'architecture industrielle

Considérons une machine automatisée composée :

- D'un automate programmable.
- De plusieurs capteurs intelligents.
- De deux variateurs de vitesse.
- D'une IHM.
- D'un système de supervision.

Une architecture possible pourrait être :

```mermaid
flowchart TD
    SCADA["Supervision / SCADA"]
    HMI["IHM"]
    PLC["Automate programmable"]
    SW["Switch Ethernet industriel"]
    V1["Variateur 1"]
    V2["Variateur 2"]
    M["Maître IO-Link"]
    S1["Capteur intelligent 1"]
    S2["Capteur intelligent 2"]

    SCADA <-->|"OPC UA ou Modbus TCP"| SW
    HMI <-->|"Communication industrielle"| SW
    SW <--> PLC
    PLC <--> V1
    PLC <--> V2
    PLC <--> M
    M <--> S1
    M <--> S2
```

Les protocoles et technologies représentés sont des exemples de choix possibles. Leur utilisation effective dépend des interfaces disponibles sur les équipements et de leur compatibilité.