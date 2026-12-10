import useBaseUrl from '@docusaurus/useBaseUrl';

# Les protocoles  industriels

### Les acteurs d'un système automatisé

Pour bien comprendre les échanges de données sur un réseau industriel, il est essentiel d'identifier le rôle des principaux équipements que l'on rencontre sur le terrain :

* **Le capteur (et l'actionneur)** : C'est l'interface directe avec le processus physique. Le **capteur** convertit une grandeur physique (température, pression, position, présence d'une pièce) en un signal électrique ou numérique exploitable. À l'inverse, l'**actionneur** (vérin, électrovanne, relais) agit physiquement sur la machine à partir d'un ordre électrique.
* **L'automate programmable industriel (API / PLC)** : C'est le « cerveau » temps réel de la machine. Il lit l'état des capteurs, exécute un programme logique en boucle très rapide (quelques millisecondes) et pilote les actionneurs.
* **Le variateur de vitesse (ou *drive*)** : C'est un équipement d'électronique de puissance (onduleur/redresseur) chargé de piloter précisément la vitesse, le couple ou la position d'un moteur électrique. Sur le réseau, il reçoit des consignes de l'automate (ex. : « tourner à 1500 tr/min ») et lui renvoie ses mesures (courant consommé, température, défauts).
* **L'IHM (Interface Homme-Machine)** : C'est l'écran tactile local situé directement sur la machine. Il permet à l'opérateur de démarrer ou d'arrêter le cycle, de modifier des paramètres (ex. : température cible) et de visualiser les alarmes immédiates.
* **Le système de supervision (SCADA)** : C'est un logiciel centralisé (exécuté sur un PC ou un serveur en salle de contrôle) qui surveille et pilote l'ensemble d'une usine ou d'une ligne de production complète.
* **Le MES (*Manufacturing Execution System*)** : C'est le logiciel de gestion de la production situé entre l'atelier (automates) et la gestion d'entreprise (ERP). Il assure la traçabilité des produits, le suivi des ordres de fabrication, le contrôle qualité et le calcul de la performance des machines en temps réel.


### Modèles et modes de communication

Avant d'étudier chaque protocole, il est utile de distinguer la manière dont les équipements s'organisent et s'échangent les informations sur le réseau.

#### Architecture des rôles

* **Point-à-point** : Liaison directe dédiée entre **deux équipements uniquement** (ex. : un capteur relié à un port d'un maître IO-Link). Il n'y a pas de partage du câble avec d'autres appareils, donc pas d'adressage complexe nécessaire.
* **Maître-Esclave** : Un seul équipement (le **maître**, généralement l'automate) contrôle entièrement la communication. Les autres équipements (les **esclaves**, comme les capteurs ou variateurs) ne parlent **jamais d'eux-mêmes** : ils attendent que le maître les interroge pour répondre.
* **Multi-maître** : Plusieurs équipements sur le même bus ont le droit de prendre l'initiative d'émettre un message dès que la ligne est libre. Cela nécessite un mécanisme pour gérer les priorités si deux maîtres parlent en même temps.
* **Client-Serveur** : Modèle hérité de l'informatique (utilisé par exemple en Modbus TCP ou OPC UA). Contrairement au Maître-Esclave où un seul maître contrôle tout le bus, plusieurs clients (ex. : un automate et une IHM) peuvent interroger simultanément un même serveur (ex. : un capteur intelligent) à la demande.

#### La topologie des réseaux

La **topologie réseau** désigne l'arrangement des différents éléments d'un réseau de communication (nœuds, câbles, équipements d'interconnexion). Elle s'analyse sous deux angles :

* **La topologie physique** : l'agencement réel et matériel des câbles et des équipements.
* **La topologie logique** : la manière dont les données circulent réellement entre les nœuds, indépendamment du câblage physique.

##### Topologie en Bus (Bus)
Tous les équipements sont reliés à un même câble central (le *bus* ou *backbone*) terminé par des bouchons à ses extrémités pour éviter la réflexion du signal.
* **Avantages :** Simple et peu coûteuse en câblage.
* **Inconvénients :** Une coupure sur le câble principal paralyse tout le réseau ; risque élevé de collisions de données.

<img src={useBaseUrl('/img/BusNetwork.svg')} alt="Topologie en bus" width="400" />

##### Topologie en Étoile (Star)
Chaque appareil est connecté individuellement à un nœud central (un *switch* ou un *hub*). C'est la topologie la plus répandue dans les réseaux locaux (LAN) modernes.
* **Avantages :** Facile à administrer ; la panne d'un câble n'affecte qu'un seul appareil.
* **Inconvénients :** Dépendance totale au nœud central (point de défaillance unique).

<img src={useBaseUrl('/img/StarNetwork.svg')} alt="Topologie en bus" width="400" />

##### Topologie en Anneau (Ring)
Les nœuds sont connectés les uns aux autres en boucle fermée. Les données circulent dans un sens unique, chaque machine jouant le rôle de répéteur jusqu'au destinataire.
* **Avantages :** Temps d'accès prévisible, pas de collision.
* **Inconvénients :** La panne d'un seul nœud peut interrompre la boucle (sauf en cas de double anneau redondant).

<img src={useBaseUrl('/img/RingNetwork.svg')} alt="Topologie en bus" width="400" />

##### Topologie Maillée (Mesh)
Les nœuds sont interconnectés par de multiples liaisons. Elle peut être **complète** (chaque nœud est relié à tous les autres) ou **partielle**.
* **Avantages :** Très haute tolérance aux pannes grâce à la redondance des chemins (utilisée pour le cœur d'Internet et les réseaux sans fil).
* **Inconvénients :** Coût et complexité de câblage très élevés en maillage complet.

<img src={useBaseUrl('/img/NetworkTopology-FullyConnected.png')} alt="Topologie en bus" width="400" />

#### Rythme des échanges

* **Communication cyclique** : Les données sont échangées **automatiquement à intervalle fixe et régulier** (par exemple toutes les 5 millisecondes), que la valeur ait changé ou non. Ce mode est indispensable pour le pilotage en temps réel d'une machine (lecture continue des capteurs et envoi des consignes aux moteurs) et permet de détecter immédiatement si un équipement est débranché.
* **Communication acyclique (ou événementielle)** : Les données sont transmises **uniquement à la demande** ou lorsqu'un événement particulier survient (ex. : lecture d'un paramètre de configuration lors de la mise en service, remontée d'une alarme de surchauffe). Cela évite d'encombrer le réseau avec des informations qui changent rarement.

#### Les méthodes d'accès au support de communication

Lorsqu'un même câble (support physique partagé) relie plusieurs équipements, une règle stricte est nécessaire pour organiser la parole et éviter les conflits électriques. En architecture réseau, cette organisation s'appelle la **méthode d'accès au média** (*MAC – Medium Access Control*).

On distingue quatre grandes familles de mécanismes dans l'industrie :

##### Interrogation cyclique (*Polling*)

Dans une organisation centralisée de type **Maître-Esclave**, un équipement unique (le maître) dirige les échanges et interroge successivement chaque périphérique (esclave). Un esclave n'émet jamais de sa propre initiative.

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

* **Avantage :** Déterminisme total (le temps de cycle est connu et maîtrisé).
* **Application :** C'est le principe fondamental utilisé par **PROFIBUS DP**.

##### Multiplexage temporel (*TDMA*)

Le multiplexage temporel consiste à découper le temps en intervalles fixes (*time slots*) attribués à chaque équipement. Chacun transmet uniquement pendant la fenêtre temporelle qui lui est réservée.

* **Avantage :** Aucune collision possible et parfaite prévisibilité des échanges.
* **Application :** Utilisé dans certains bus déterministes (protocoles Ethernet temps réel).

##### Arbitrage par priorité (*CSMA/CA*)

Dans cette approche décentralisée (**multi-maître**), tout équipement peut commencer à transmettre dès que le bus est libre. Si plusieurs équipements démarrent simultanément, un mécanisme matériel d'arbitrage bit à bit départage les messages selon leur niveau de priorité, sans détruire le message le plus prioritaire.

* **Avantage :** Grande réactivité face aux événements urgents sans dépendre d'un maître central.
* **Application :** C'est le cœur du fonctionnement du **bus CAN** (et par extension de **CANopen**).

##### Détection de collision (*CSMA/CD*) et Ethernet

*CSMA/CD* signifie *Carrier Sense Multiple Access / Collision Detection*. Dans les anciens réseaux Ethernet partagés (utilisant des concentrateurs / *hubs*) :

- Un équipement écoute le câble pour vérifier s'il est libre avant d'émettre.
- Si deux équipements émettent au même instant, une **collision** électrique se produit et détruit les trames.
- Les équipements stoppent leur émission et attendent un délai aléatoire avant de réessayer.

:::warning Ethernet historique vs Ethernet industriel moderne
Le mécanisme CSMA/CD (et son caractère aléatoire) est lié à l'ancien Ethernet partagé en mode *half-duplex*. Les réseaux **Ethernet commutés *full-duplex*** actuels (utilisant des *switchs*) éliminent les collisions physiques et permettent, avec des couches logicielles adaptées, de construire des réseaux industriels parfaitement déterministes (PROFINET, EtherCAT).
:::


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

### Classification des réseaux industriels

Tous les réseaux industriels ne répondent pas aux mêmes besoins. On peut distinguer plusieurs familles selon les équipements concernés et les informations échangées.

| Famille | Équipements concernés | Besoin principal | Exemples |
|---|---|---|---|
| Bus capteur/actionneur | Capteurs, actionneurs| Échanges simples avec les équipements de terrain | IO-Link, AS-i |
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

<img src={useBaseUrl('/img/can_bus.jpg')} alt="Topologie en bus" width="400" />


#### Principe de communication

Contrairement à une communication maître-esclave classique, le bus CAN est un réseau multi-maître : plusieurs équipements peuvent prendre l'initiative d'émettre un message.
Chaque message possède un identifiant qui permet notamment de définir sa priorité.
Lorsqu'au moins deux équipements souhaitent transmettre simultanément, un mécanisme d'arbitrage détermine lequel peut poursuivre son émission.

#### Arbitrage par priorité et structure d'une trame CAN

Le bus CAN utilise un mécanisme d'arbitrage bit à bit basé sur les états dominant et récessif :

- L'état **dominant** correspond au bit logique `0`.
- L'état **récessif** correspond au bit logique `1`.
- Un bit dominant prévaut physiquement sur un bit récessif.

Chaque équipement qui souhaite émettre commence par transmettre l'identifiant de son message tout en surveillant en permanence l'état électrique du bus.

Si un équipement transmet un bit récessif (`1`) mais observe un bit dominant (`0`) sur le bus, il comprend qu'un autre équipement transmet un message de priorité supérieure. Il arrête alors immédiatement son émission, passe en mode écoute, et réessaiera plus tard.

Pour le CAN classique, **l'identifiant numérique le plus faible possède la priorité la plus élevée** (puisqu'il commence par davantage de zéros dominants).

:::info L'identifiant n'est pas une adresse
En protocole CAN, l'identifiant ne désigne pas un équipement précis, mais la **nature et la priorité du message** (ex. : *urgence freinage* vs *température moteur*).
:::

##### Où se situent l'identifiant et les données utiles dans la trame ?

L'arbitrage n'a lieu que tout au début de la communication. Une fois l'identifiant transmis, l'équipement gagnant est seul à parler sur le bus et enchaîne directement avec le reste de la trame, qui contient le message réel (les données utiles).

Voici l'organisation chronologique d'une **trame CAN standard (CAN 2.0A)** complète, transmise de gauche à droite :

| Champ | 1. SOF | **2. Identifiant (Arbitrage)** | 3. Contrôle | **4. Données (Message utile)** | 5. Sécurité & Fin |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Exemple binaire** | `0` | **`01001000011`** + `0` | `000001` | **`00011001`** *(ex: 25 °C)* | CRC, ACK, EOF |
| **Taille** | 1 bit | **11 bits** (+ 1 bit RTR) | 6 bits | **0 à 8 octets** (0 à 64 bits) | 25 bits |

- **1. SOF (*Start of Frame*) :** Un bit dominant (`0`) qui signale le début d'une trame et synchronise tous les équipements du réseau.
- **2. Zone d'arbitrage (Identifiant + RTR) :** Contient les **11 bits d'identifiant** (ou 29 bits en CAN étendu) suivis du bit `RTR` (`0` pour une trame de données). **C'est uniquement durant cette phase que les équipements sont en compétition.**
- **3. Champ de contrôle :** Indique notamment la taille des données à venir via le code *DLC* (ici `0001` = 1 octet).
- **4. Champ de données (le message) :** Contient l'information utile (de 0 à 8 octets). L'équipement vainqueur de l'arbitrage est désormais seul à émettre ; tous les autres lisent cette valeur.
- **5. Sécurité et fin de trame :**
  - **CRC (16 bits) :** Contrôle d'erreur permettant de vérifier l'intégrité du message.
  - **ACK (2 bits) :** Accusé de réception envoyé par les autres nœuds du bus si la trame est valide.
  - **EOF (*End of Frame*, 7 bits) :** Marque la fin de la trame et libère le bus.

##### Exemple simplifié d'arbitrage

Deux équipements souhaitent transmettre simultanément un message (identifiants simplifiés sur 8 bits pour l'exemple) :

| Équipement | Identifiant binaire |
|---|---|
| A | `01001000` |
| B | `01100000` |

Les deux équipements commencent à transmettre bit par bit, de la gauche vers la droite :

1. **1ᵉʳ bit :** A et B envoient `0` (dominant). Le bus est à `0`.
2. **2ᵉ bit :** A et B envoient `1` (récessif). Le bus est à `1`.
3. **3ᵉ bit (première différence) :**
   - **A** transmet un bit dominant (`0`).
   - **B** transmet un bit récessif (`1`).
   - Le bus prend l'état **dominant (`0`)**.
   - **B** détecte une différence entre ce qu'il envoie et l'état du bus : il perd l'arbitrage et interrompt son émission.
   - **A** poursuit sa transmission sans interruption.

L'arbitrage est **non destructif** : le message de l'équipement prioritaire n'est pas altéré et continue son chemin sans devoir recommencer depuis le début.

#### Détection et gestion des erreurs

La robustesse du bus CAN repose sur 5 mécanismes de contrôle simultanés (4 au niveau du bit/trame et 1 au niveau de la réception). Dès qu'un nœud détecte une anomalie, il interrompt immédiatement la communication en cours.

##### Les mécanismes de détection

- **Erreur de bit (*Bit Error*) :**
  - **Principe :** Tout équipement qui émet sur le bus relit simultanément l'état électrique réel des fils (`CAN_H` / `CAN_L`). Si le bit lu est différent du bit envoyé, une erreur est détectée.
  - **Exceptions normales :** Ce contrôle est désactivé pendant la **phase d'arbitrage** (où perdre face à un bit dominant est normal) et pendant le **slot ACK** (où l'émetteur envoie un `1` et attend de lire un `0` de la part des récepteurs).

- **Erreur de bit stuffing (*Stuff Error*) :**
  - **Règle de codage :** Le bus CAN n'ayant pas de fil d'horloge séparé, les équipements se resynchronisent sur les fronts (transitions `0→1` ou `1→0`). Pour éviter une perte de synchronisation lors d'une longue suite de bits identiques, l'émetteur insère automatiquement un bit inverse (dit *bit de stuffing*) dès qu'il envoie **5 bits consécutifs de même polarité**. Les récepteurs suppriment ce bit automatiquement.
  - **Détection :** Si un équipement observe **6 bits identiques consécutifs** dans la zone codée de la trame (du `SOF` jusqu'au champ `CRC` inclus), la règle est violée et une erreur est levée.

- **Erreur CRC (*CRC Error*) :**
  - **Principe :** L'émetteur calcule une signature mathématique sur 15 bits (polynôme générateur) à partir de tous les bits utiles de la trame (du `SOF` aux `Données`) et l'insère dans le champ CRC.
  - **Détection :** Chaque récepteur effectue le même calcul à la volée. Si le résultat calculé diffère du CRC reçu, la trame a été altérée (par exemple par un parasite électromagnétique) et est rejetée.

- **Erreur de format (*Form Error*) :**
  - **Principe :** Certains bits de la trame ont une valeur fixe obligatoire pour délimiter les champs (ex. : le délimiteur de CRC, le délimiteur d'ACK et les 7 bits de fin de trame `EOF` doivent impérativement être à l'état récessif `1`).
  - **Détection :** Si un bit dominant (`0`) est lu à l'un de ces emplacements fixes, la structure de la trame est jugée invalide.

- *(Complément)* **Erreur d'acquittement (*ACK Error*) :**
  - Si l'émetteur ne lit pas de bit dominant (`0`) durant le créneau `ACK`, cela signifie qu'aucun équipement n'a reçu correctement le message (câble coupé, nœud isolé ou trame corrompue).

##### Réaction : la trame d'erreur (*Error Frame*)

Lorsqu'un équipement détecte l'une de ces erreurs, il n'attend pas la fin du message :

1. Il émet immédiatement un **drapeau d'erreur** (*Error Flag*) composé de **6 bits dominants consécutifs (`000000`)**.
2. Cette suite de 6 zéros viole volontairement la règle du *bit stuffing*.
3. Tous les autres équipements du réseau détectent à leur tour cette violation, envoient eux-mêmes un drapeau d'erreur, et **invalident la trame en cours**.
4. Une fois le bus revenu au repos (après un délimiteur de 8 bits récessifs), l'émetteur d'origine tentera automatiquement de retransmettre son message.

#### Types de trames CAN

Le protocole CAN classique définit notamment :

| Type de trame | Rôle |
|---|---|
| Trame de données | Transporte les informations |
| Trame de requête | Demande la transmission d'une trame de données |
| Trame d'erreur | Signale une erreur détectée sur le bus |
| Trame de surcharge | Permet de signaler qu'un équipement a besoin d'un délai supplémentaire |

### Des bus de terrain aux protocoles applicatifs

Le protocole **CAN** standard (couches 1 et 2 du modèle OSI) est extrêmement fiable pour transporter jusqu'à 8 octets d'un point A à un point B. Cependant, **il ne définit pas le sens des données transportées** : il transporte une enveloppe fermée sans en préciser le contenu. 

Dans l'industrie, si un automate de marque A veut piloter un variateur de marque B, il faut une langue commune (la couche 7 Application) pour savoir quel octet correspond à la vitesse, comment configurer l'équipement ou comment le démarrer. C'est le rôle des protocoles de niveau supérieur comme **CANopen**, ou des bus de terrain complets comme **PROFIBUS DP**.

### CANopen : l'intelligence applicative au-dessus du CAN

**CANopen** est un protocole de couche haute (couche Application) qui s'appuie sur la couche physique et la liaison de données du bus CAN. Il apporte la standardisation et l'interopérabilité nécessaires à l'automatisation.

**Ce qu'il apporte en plus du CAN pur :**

- **Dictionnaire d'objets (*Object Dictionary*) :** C'est le cœur de CANopen. Chaque paramètre d'un équipement (vitesse, température, configuration) est rangé dans une table normalisée avec un index précis. C'est une table mémoire normalisée présente dans chaque équipement, semblable à un annuaire où chaque paramètre possède une adresse unique (**Index** sur 16 bits + **Sous-index** sur 8 bits).

  **Exemple concret sur un variateur de vitesse (profil moteur CiA 402) :**

  | Index | Sous-index | Paramètre | Accès | Exemple de valeur | Rôle |
  | :--- | :---: | :--- | :---: | :---: | :--- |
  | `0x1008` | `0x00` | Nom de l'équipement | Lecture seule (`RO`) | `"Drive-X200"` | Identification du matériel |
  | `0x6040` | `0x00` | Mot de commande | Lecture/Écriture (`RW`) | `0x000F` | Démarrer / Arrêter le moteur |
  | `0x6042` | `0x00` | Vitesse cible | Lecture/Écriture (`RW`) | `1500` (tr/min) | Consigne envoyée par l'automate |
  | `0x6044` | `0x00` | Vitesse réelle | Lecture seule (`RO`) | `1498` (tr/min) | Mesure renvoyée par le capteur |

  *Intérêt industriel :* Si l'automate écrit `1500` à l'index `0x6042`, le moteur tourne à 1500 tr/min. Si le variateur est remplacé par celui d'un autre fabricant respectant le même profil CANopen, l'adresse `0x6042` reste identique : aucune modification du programme de l'automate n'est nécessaire.
C'est une table mémoire normalisée présente dans chaque équipement, semblable à un annuaire où chaque paramètre possède une adresse unique (**Index** sur 16 bits + **Sous-index** sur 8 bits).

- **PDO (*Process Data Object*) :** Échange rapide et sans acquittement applicatif des données temps réel (ex. : lecture d'un capteur, envoi d'une consigne moteur), utilisant directement l'efficacité des trames CAN de 8 octets.
- **SDO (*Service Data Object*) :** Canal de configuration et de diagnostic. Contrairement au CAN pur limité à 8 octets, le protocole SDO permet de transférer des paramètres volumineux (fichiers, courbes) en les découpant automatiquement sur plusieurs trames CAN.
- **NMT (*Network Management*) :** Permet à un nœud superviseur de piloter le cycle de vie des équipements du réseau (démarrage, arrêt, mise en veille, réinitialisation).

**En résumé :** CAN fournit le transport sécurisé des bits, tandis que CANopen organise la signification des données et le comportement des machines.

##### Comment CANopen utilise-t-il les trames CAN ? (Encapsulation)

CANopen ne modifie pas la structure matérielle ni le format électrique du bus CAN : il utilise les trames CAN standards (11 bits d'identifiant et **8 octets maximum de données utiles**) comme de simples enveloppes de transport.

Selon la taille et l'urgence de l'information, CANopen organise les **8 octets du message utile CAN** de trois manières différentes :

```text
Trame CAN standard :
┌─────┬──────────────────┬──────────┬─────────────────────────────────────┬──────────┐
│ SOF │ Identifiant CAN  │ Contrôle │     Message utile CAN (8 octets)    │ CRC/ACK  │
└─────┴──────────────────┴──────────┴──────────────────┬──────────────────┴──────────┘
                                                       │
                    ┌──────────────────────────────────┴──────────────────────────────────┐
                    ▼                                                                     ▼
    [1. Mode temps réel : PDO]                                         [2. Mode configuration : SDO]
    1 seule trame CAN ultra-rapide                                     1 ou plusieurs trames CAN
┌─────────┬─────────┬─────────────────┐               ┌──────────┬────────────┬──────────┬──────────────┐
│ Oct.0-1 │ Oct.2-3 │     Oct.4-7     │               │ Octet 0  │ Octets 1-2 │ Octet 3  │  Octets 4-7  │
├─────────┼─────────┼─────────────────┤               ├──────────┼────────────┼──────────┼──────────────┤
│ Mot de  │ Vitesse │  Autres valeurs │               │ Commande │   Index    │ Sous-idx │    Valeur    │
│ commande│ (1500)  │    mappées      │               │ (Écrire) │  (0x6042)  │  (0x00)  │    (1500)    │
└─────────┴─────────┴─────────────────┘               └──────────┴────────────┴──────────┴──────────────┘
```

1. **Échange rapide en 1 trame (PDO) :** Les données temps réel sont placées directement à la suite dans les 8 octets, sans adresse ni en-tête supplémentaire (l'identifiant CAN suffit à savoir de quelles données il s'agit). Tout tient en une seule trame.
2. **Accès ponctuel au dictionnaire (SDO court) :** Pour lire ou écrire un paramètre précis, CANopen utilise les 4 premiers octets du message utile comme un formulaire (`Commande` + `Index` + `Sous-index`) et place la donnée dans les 4 octets restants.
3. **Transfert de données volumineuses (SDO segmenté sur plusieurs trames) :** Si une donnée dépasse 4 octets (par exemple le nom complet de l'équipement `"Drive-X200-V2.4"` à l'index `0x1008`, ou un fichier de configuration), **CANopen la découpe automatiquement en morceaux de 7 octets**. Il expédie alors plusieurs trames CAN successives (le 1ᵉʳ octet de chaque trame servant à numéroter les paquets) jusqu'à ce que le récepteur ait reconstitué l'ensemble du message.



### PROFIBUS DP : la philosophie cyclique et déterministe

**PROFIBUS** (*PROcess FIeld BUS*) est une famille de bus de terrain industriels très répandue dans l'automatisation manufacturière (usines, lignes d'assemblage). Sa variante **PROFIBUS DP** (*Decentralized Peripherals*) est conçue pour relier un automate programmable (API) à ses périphériques de terrain (modules d'entrées/sorties déportées, variateurs de vitesse, capteurs intelligents).

:::caution Indépendance vis-à-vis du bus CAN
Contrairement à CANopen, **PROFIBUS DP n'utilise pas le protocole CAN**. Il repose sur une couche physique **RS-485**. Sur un bus RS-485, deux équipements ne peuvent pas émettre simultanément sans provoquer de collision électrique : l'accès au bus est donc strictement dirigé par un **Maître**.
:::

#### Architecture Maître-Esclave et passage de jeton

Alors que le CAN fonctionne sur un mode multi-maître événementiel (chaque nœud parle quand il en a besoin), PROFIBUS DP organise les échanges de manière centralisée :

- **Maître de classe 1 (ex. : Automate programmable) :** C'est le chef d'orchestre. Il interroge chaque équipement esclave l'un après l'autre selon une liste cyclique fixe. À chaque tour de scrutin, le maître envoie les sorties (consignes) à l'esclave, et l'esclave répond immédiatement avec ses entrées (mesures) et son état de diagnostic.
- **Esclaves (Capteurs, actionneurs, variateurs) :** Ils sont purement passifs. Ils possèdent une adresse unique (de `1` à `125`) et n'émettent jamais d'eux-mêmes : ils ne font que répondre aux requêtes du maître.
- **Maître de classe 2 (ex. : Console de programmation, IHM) :** Équipement de diagnostic ou de supervision qui se connecte temporairement pour configurer les esclaves ou lire des alarmes (échanges acycliques).
- **Multi-maîtres (*Token Passing*) :** Si plusieurs automates partagent le même câble, ils se passent un **jeton logiciel** (*Token*) à tour de rôle. Seul le maître qui détient le jeton a le droit d'interroger ses esclaves pendant un temps imparti.

#### Couche physique RS-485 et structure des échanges

Pour répondre aux contraintes des grandes usines, PROFIBUS DP mise sur la vitesse et la capacité de transport :

- **Support physique :** Paire torsadée blindée d'impédance **150 Ω** (contre 120 Ω pour le CAN), équipé de résistances de terminaison actives aux deux extrémités.
- **Débit et distance :** De **9,6 kbit/s** (jusqu'à 1 200 m sans répéteur) jusqu'à **12 Mbit/s** (sur 100 m maximum).
- **Trames longue capacité :** Contrairement au CAN limité à 8 octets utiles, une trame PROFIBUS DP peut transporter jusqu'à **244 octets de données d'entrée et 244 octets de données de sortie** en un seul échange.

#### Intégration matérielle : les fichiers GSD

À l'image des profils et dictionnaires d'objets de CANopen, PROFIBUS DP standardise l'intégration des équipements grâce aux **fichiers GSD** (*General Station Description*) :

- Chaque fabricant fournit un fichier texte `.gsd` décrivant les caractéristiques de son appareil (vitesses supportées, nombre d'octets d'entrées/sorties, codes d'erreur).
- L'automaticien importe ce fichier dans le logiciel de l'automate pour reconnaître instantanément le périphérique et réserver automatiquement les bonnes zones mémoire dans le cycle d'échange.


### Comparaison : CAN, CANopen et PROFIBUS DP

| Caractéristique | CAN (classique) | CANopen | PROFIBUS DP |
| :--- | :--- | :--- | :--- |
| **Couches couvertes (OSI)** | Physique & Liaison (1-2) | Application (7) sur base CAN | Physique, Liaison & Application (1, 2, 7) |
| **Support physique** | Paire torsadée différentielle | Paire torsadée différentielle (CAN) | Paire torsadée différentielle (**RS-485**) |
| **Débit maximal** | 1 Mbit/s | 1 Mbit/s | **12 Mbit/s** |
| **Taille des données / trame** | **0 à 8 octets** | 0 à 8 octets (PDO) ou fragmenté (SDO) | **Jusqu'à 244 octets** |
| **Accès au bus** | Multi-maître (arbitrage CSMA/CA) | Multi-maître (arbitrage CAN) | **Maître-Esclave** (scrutation cyclique) |
| **Organisation des données** | Identifiants bruts non normalisés | **Dictionnaire d'objets** normalisé | Trames cycliques + fichiers **GSD** |
| **Domaine privilégié** | Automobile, systèmes embarqués | Machines spéciales, robotique, médical | Usines, lignes de production, automatisme |

### Quand choisir CANopen ou PROFIBUS DP dans un projet ?

En pratique, le choix entre **CANopen** et **PROFIBUS DP** ne dépend pas de la "puissance" brute du protocole, mais de l'**architecture de la machine ou de l'usine** à concevoir.

| Critère du projet | Privilégier **CANopen** | Privilégier **PROFIBUS DP** |
| :--- | :--- | :--- |
| **Type d'application** | **Machine autonome ou embarquée** (robot mobile, véhicule spécial, ascenseur, équipement médical, nacelle). | **Ligne de production industrielle** étendue avec de nombreux îlots d'entrées/sorties et variateurs. |
| **Intelligence répartie** | Les équipements doivent **communiquer directement entre eux** sans passer obligatoirement par un automate central. | Tout est piloté par un **automate programmable (API) central** qui supervise l'ensemble du processus. |
| **Type de trafic** | **Événementiel et réactif** : idéal quand une alarme urgente doit couper le système immédiatement (arbitrage prioritaire). | **Cyclique et déterministe** : idéal quand l'automate doit lire/écrire des centaines d'entrées/sorties à cadence fixe. |
| **Volume de données** | Petits paquets de données (quelques octets par capteur ou axe moteur). | Gros volumes de données par équipement (jusqu'à **244 octets** par esclave, ex. : variateurs complexes, analyseurs). |
| **Coût et électronique** | **Très économique** : la plupart des microcontrôleurs industriels (STM32, PIC, ESP32…) intègrent nativement un contrôleur CAN ; un simple transceiver suffit. | **Plus coûteux** : nécessite souvent un circuit ASIC dédié ou une carte coupleur spécifique pour gérer le protocole et le débit de 12 Mbit/s. |

#### Règle de décision rapide pour l'ingénieur

- **Choisissez CANopen** si vous concevez une **carte électronique sur mesure** ou une **machine compacte/embarquée** où le coût matériel, la simplicité du câblage (2 fils + 120 Ω) et la réactivité aux événements prioritaires sont primordiaux.
- **Choisissez PROFIBUS DP** si vous intégrez une **installation d'automatisme lourde** autour d'un automate industriel (type Siemens S7) nécessitant un rafraîchissement cyclique garanti à haute vitesse (jusqu'à 12 Mbit/s) sur de nombreux périphériques.

:::tip Ouverture vers l'industrie moderne (Ethernet industriel)
Aujourd'hui, bien que CANopen et PROFIBUS DP restent massivement présents dans le parc industriel installé, les nouvelles installations à très haut débit migrent progressivement vers leurs équivalents basés sur **Ethernet industriel** : **PROFINET** (successeur de PROFIBUS) et **EtherCAT** ou **CANopen over EtherCAT (CoE)**, qui conservent les mêmes concepts applicatifs (fichiers GSD, Dictionnaire d'objets) tout en atteignant des débits de 100 Mbit/s à 1 Gbit/s.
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

### Modbus TCP : la simplicité du monde IP

#### Présentation et principe d'encapsulation

Créé à l'origine en 1979 pour les liaisons série RS-485 (**Modbus RTU**), Modbus est le protocole le plus simple et le plus universel de l'industrie. **Modbus TCP** est son adaptation aux réseaux Ethernet modernes : il consiste simplement à **encapsuler une trame Modbus classique à l'intérieur d'un segment TCP/IP** (port **TCP 502**).

```text
Trame Ethernet / TCP / IP :
┌────────────────┬────────────┬────────────┬───────────────────────────────────────┐
│ En-tête Eth.   │ En-tête IP │ En-tête TCP│         Trame Modbus TCP (ADU)        │
└────────────────┴────────────┴────────────┴───────────────────┬───────────────────┘
                                                               │
                                  ┌────────────────────────────┴────────────────────────────┐
                                  ▼                                                         ▼
                    ┌──────────────────────────┐                              ┌──────────────────────────┐
                    │   En-tête MBAP (7 oct.)  │                              │   Données Modbus (PDU)   │
                    │ (ID transaction, taille) │                              │ Code Fonction + Registres│
                    └──────────────────────────┘                              └──────────────────────────┘
```

Contrairement à Modbus RTU sur RS-485, Modbus TCP n'inclut pas de champ CRC à la fin de la trame Modbus, car l'intégrité des données est déjà garantie par la couche Ethernet et TCP).

Il est massivement utilisé pour relier :
- Un automate (API) et un système de supervision (SCADA) ou une IHM.
- Un automate et des équipements de mesure (compteurs d'énergie, centrales de mesure, capteurs intelligents).
- Un PC industriel et des îlots d'entrées/sorties déportées.

#### Architecture Client-Serveur (Multi-accès)

Contrairement à PROFIBUS DP (strictement Maître-Esclave sur bus partagé), Modbus TCP exploite la souplesse de TCP/IP pour fonctionner en mode **Client-Serveur** :

- **Le Client** (ex. : automate, SCADA) ouvre une connexion TCP sur le **port 502** et envoie une requête de lecture ou d'écriture.
- **Le Serveur** (ex. : compteur électrique, variateur) traite la demande et renvoie les données demandées.
- **Avantage majeur :** Un même serveur Modbus TCP peut répondre **simultanément à plusieurs clients** (par exemple, l'automate lit la puissance électrique pendant que le logiciel SCADA archive les consommations).

```mermaid
sequenceDiagram
    participant C as Client Modbus (API / SCADA)
    participant S as Serveur Modbus (Port 502)

    C->>S: Requête Lecture (Code 0x03 : Lire Registre 100)
    S-->>C: Réponse (Valeur = 235)
    C->>S: Requête Écriture (Code 0x06 : Écrire Registre 200 = 1500)
    S-->>C: Confirmation d'écriture
```

#### Organisation de la mémoire interne et accès par trame

Contrairement au bus CAN qui envoie des messages identifiés sans structure mémoire imposée, un serveur Modbus range ses variables internes dans **4 tables mémoire distinctes** (un peu comme 4 tiroirs séparés dans le microcontrôleur), classées selon la taille de la donnée (1 bit ou 16 bits) et le droit d'accès (Lecture seule ou Lecture/Écriture) :

| Table mémoire | Taille | Accès | Code fonction utilisé dans la trame | Usage typique |
| :--- | :---: | :---: | :---: | :--- |
| **Coils** | 1 bit | Lecture / Écriture | `0x01` (Lire), `0x05` (Écrire) | Commande binaire **Tout Ou Rien** (`0`/`1`) : activer un relais, voyant, marche/arrêt |
| **Discrete Inputs** | 1 bit | Lecture seule | `0x02` (Lire) | État binaire **Tout Ou Rien** (`0`/`1`) : bouton-poussoir, capteur de fin de course, alarme |
| **Input Registers** | 16 bits | Lecture seule | `0x04` (Lire) | Mesure physique brute (température, courant, tension) |
| **Holding Registers** | 16 bits | Lecture / Écriture | `0x03` (Lire), `0x06`/`0x10` (Écrire) | Consignes (vitesse cible), paramètres de configuration |

##### Comment la trame interagit-elle avec cette mémoire ?

La trame Modbus TCP ne transporte jamais toutes ces tables à la fois : elle contient uniquement l'**ordre d'accès** (le *Code fonction*) et l'**adresse de la case** ciblée.

```text
MÉMOIRE INTERNE DU SERVEUR MODBUS (Les 4 tables de variables)
┌────────────────────────────────────────────────────────────────┐
│ 1. Coils (Bits R/W)           : [Bit 0] [Bit 1] [Bit 2]...     │
│ 2. Discrete Inputs (Bits RO)  : [Bit 0] [Bit 1] [Bit 2]...     │
│ 3. Input Registers (16b RO)   : [Reg 0] [Reg 1] [Reg 2]...     │
│ 4. Holding Registers (16b R/W): [Reg 0] [Reg 1] [Reg 2]...     │
└────────────────────────────────────────────────────────────────┘
                               ▲
                               │  La trame cible UNE table et UNE adresse
┌──────────────────────────────┴─────────────────────────────────┐
│ TRAME MODBUS TCP (Message envoyé par le client sur Ethernet)   │
│ [ En-tête MBAP ] + [ Code Fonction: 0x04 ] + [ Adresse: 0x0001]│
└────────────────────────────────────────────────────────────────┘
```

**Exemple concret de lecture et de codage :**

Un capteur de température stocke sa mesure dans la case `1` de sa table **Input Registers**. Un registre Modbus ne contenant que des **entiers bruts sur 16 bits** (`0` à `65535` ou `-32768` à `+32767`), la valeur `23,5 °C` est multipliée par 10 et enregistrée sous la forme de l'entier **`235`**.

1. **Requête du client :** L'automate envoie une trame contenant le code fonction **`0x04`** (*Lire Input Register*) et l'adresse **`1`**.
2. **Réponse du serveur :** Le capteur lit la case correspondante et renvoie la valeur **`235`**.
3. **Interprétation :** L'automate divise `235` par `10` dans son programme pour retrouver `23,5 °C`.

:::info Absence de profils normalisés (Comparaison avec CANopen)
Contrairement à CANopen et son Dictionnaire d'objets standardisé, **Modbus ne définit aucune signification métier aux adresses mémoire**. L'*Input Register* n°1 peut contenir une température chez un fabricant et une vitesse moteur chez un autre. Le développeur doit impérativement consulter la **cartographie mémoire (table Modbus)** fournie dans la documentation de chaque appareil.
:::


#### Couche physique Ethernet et principe d'encapsulation

Créé à l'origine en 1979 pour les liaisons série RS-485 (**Modbus RTU**), Modbus est le protocole le plus simple et le plus universel de l'industrie. **Modbus TCP** est son adaptation aux réseaux informatiques modernes :

- **Couche physique standard :** Contrairement à PROFIBUS DP qui nécessite un câblage RS-485 spécifique (150 Ω), Modbus TCP utilise la **couche physique Ethernet standard (IEEE 802.3)** à 100 Mbit/s ou 1 Gbit/s (câbles à paires torsadées blindées Cat. 5e/6 avec connecteurs RJ45 ou M12 industriels, switchs Ethernet en topologie étoile).
- **Encapsulation TCP/IP :** Alors que PROFIBUS DP place directement ses données dans une trame liaison série légère (sans couche réseau ni transport), Modbus TCP **emballe le message Modbus dans une pile TCP/IP complète** en utilisant le **port TCP 502**.

```text
Comparaison de structure : PROFIBUS DP (direct) vs Modbus TCP (encapsulé)

PROFIBUS DP (Couches 1, 2 et 7 uniquement — très léger) :
┌───────────────┬─────────────────────────────────────────┬──────────┐
│ En-tête Prof. │    Données utiles (jusqu'à 244 oct.)    │   FCS    │
└───────────────┴─────────────────────────────────────────┴──────────┘

Modbus TCP (Encapsulation complète dans Ethernet / IP / TCP) :
┌───────────────┬────────────┬────────────┬──────────────┬───────────┬──────────┐
│ En-tête Eth.  │ En-tête IP │ En-tête TCP│ En-tête MBAP │ PDU Modbus│ FCS Eth. │
│   (14 oct.)   │  (20 oct.) │  (20 oct.) │   (7 oct.)   │(Code+Data)│ (4 oct.) │
└───────────────┴────────────┴────────────┴──────────────┴───────────┴──────────┘
  ◄────────── ~65 octets d'en-têtes réseau et transport ────────────►
```

**Ce qu'il faut retenir de cette structure :**
- **Coexistence réseau :** Grâce aux adresses IP et au port TCP 502, les trames Modbus TCP peuvent cohabiter sur le même câble Ethernet que d'autres services informatiques (serveur web intégré, caméras, transfert de fichiers).
- **Surcharge protocolaire (*Overhead*) :** Pour transporter une simple requête de quelques octets (le *PDU Modbus*), plus de 60 octets d'en-têtes sont ajoutés. Sur un lien à 100 Mbit/s, la bande passante est largement suffisante (jusqu'à **253 octets** de données utiles par trame, soit environ 125 registres de 16 bits), mais le traitement logiciel de la pile TCP/IP demande davantage de ressources au microcontrôleur.
- **Intégrité garantie :** L'en-tête **MBAP** (*Modbus Application Protocol*) identifie la transaction, et le contrôle d'erreur (CRC/FCS) est directement assuré par la trame Ethernet et le protocole TCP.

#### Limites industrielles : pourquoi n'est-il pas temps réel strict ?

Bien que Modbus TCP circule sur des câbles Ethernet rapides (100 Mbit/s ou 1 Gbit/s), **il n'est pas déterministe** en raison de cette encapsulation TCP/IP :

- **Latence variable :** Le protocole **TCP** impose des mécanismes lourds (établissement de connexion, accusés de réception, gestion de flux et retransmissions en cas de perte) ainsi qu'un passage par le système d'exploitation (pile réseau). Cela introduit des délais variables (de quelques millisecondes à plusieurs dizaines de millisecondes).
- **Usage recommandé :** Il est idéal pour la supervision (SCADA), l'acquisition de mesures lentes, la gestion technique du bâtiment (GTB) et le comptage d'énergie, mais **inadapté à la synchronisation d'axes rapides** (où l'on privilégiera des protocoles Ethernet temps réel comme **PROFINET IRT** ou **EtherCAT**, qui contournent les couches IP et TCP).


### PROFINET : la puissance d'Ethernet alliée au déterminisme industriel

#### Présentation et héritage de PROFIBUS

**PROFINET** (*PROcess FIeld NET*) est le standard Ethernet industriel développé par l'organisation *PROFIBUS & PROFINET International (PI)*. Il constitue l'évolution moderne de **PROFIBUS DP** : il en reprend la philosophie cyclique déterministe et la simplicité d'intégration (via des fichiers descriptifs électroniques nommés **GSDML** au format XML), tout en bénéficiant de la vitesse d'Ethernet (**100 Mbit/s** en *Fast Ethernet* industriel full-duplex, voire **1 Gbit/s**).

Il permet d'interconnecter sur un même réseau :
- Des automates programmables (API).
- Des îlots d'entrées/sorties déportées.
- Des variateurs de vitesse et servomoteurs.
- Des robots industriels, caméras de vision et IHM.

#### Organisation des équipements (Rôles)

PROFINET transpose l'architecture de PROFIBUS DP (Maître Classe 1 / Esclave / Maître Classe 2) dans le monde Ethernet :

- **IO Controller** *(équivalent du Maître Classe 1)* : L'automate programmable qui pilote l'installation et orchestre les échanges cycliques.
- **IO Device** *(équivalent de l'Esclave)* : L'équipement de terrain (variateur, îlot E/S, robot) qui reçoit les consignes et renvoie ses mesures.
- **IO Supervisor** *(équivalent du Maître Classe 2)* : Le PC d'ingénierie ou de diagnostic utilisé ponctuellement pour configurer le réseau, paramétrer les appareils ou analyser les pannes.

```mermaid
flowchart TD
    S["Switch Ethernet industriel"]
    A["IO Supervisor<br/>(PC d'ingénierie / Diagnostic)"] <--> S
    C["IO Controller<br/>(Automate API)"] <--> S
    S <--> D["IO Device 1<br/>(Îlot E/S)"]
    S <--> E["IO Device 2<br/>(Variateur)"]
    S <--> F["IO Device 3<br/>(Robot)"]
```

La plupart des équipements PROFINET intègrent directement un switch Ethernet à 2 ports, ce qui permet de les câbler en étoile sur un switch central ou de les chaîner en ligne sans switch externe).

#### Comment PROFINET contourne la lenteur de TCP/IP ? (Modes NRT, RT et IRT)

Comme nous l'avons vu avec Modbus TCP, la pile **TCP/IP** est trop lente et imprévisible pour le pilotage temps réel d'une machine. Pour résoudre ce problème, PROFINET fait cohabiter **trois modes de communication** sur le même câble Ethernet en triant les trames dès leur arrivée sur la carte réseau grâce au champ **EtherType** (2 octets situés dans l'en-tête Ethernet qui identifient le protocole transporté) :

```text
Tri matériel dès l'arrivée sur la carte réseau (via le champ EtherType) :

                        ┌──► EtherType = 0x0800 ──► Pile IP / TCP / UDP ──► Traitement logiciel standard (Mode NRT)
Câble Ethernet ──► Carte réseau
                        └──► EtherType = 0x8892 ──► Court-circuit IP/TCP ──► Traitement direct Couche 2 (Modes RT / IRT)
```

- **Mode Standard / NRT (*Non-Real-Time* — `EtherType 0x0800`) :** Utilise la pile **UDP/IP** et **TCP/IP** classique pour les échanges **acycliques** (paramétrage au démarrage, lecture de diagnostics, serveur web intégré de l'appareil). Ce trafic est souple et routable, mais présente une latence variable (~10 à 100 ms).
- **PROFINET RT (*Real-Time* — `EtherType 0x8892`) :** Utilisé pour les échanges **cycliques** courants de l'automatisme (lecture des capteurs, consignes aux variateurs). Dès que la carte réseau détecte l'*EtherType* `0x8892`, elle **court-circuite complètement les couches IP et TCP** pour livrer les données directement à l'application automate au niveau de la **couche liaison Ethernet (Couche 2)**, avec une priorité maximale (*VLAN Tag IEEE 802.1Q*). Temps de cycle typique : **1 à 10 ms**.
- **PROFINET IRT (*Isochronous Real-Time* — `EtherType 0x8892` + synchronisation matérielle) :** Dédié aux applications ultra-exigeantes (synchronisation d'axes, caméras haute vitesse, robots). En plus de contourner TCP/IP via l'*EtherType* `0x8892`, IRT utilise des **switchs matériels spécifiques (ASIC)** qui réservent des créneaux temporels stricts (*multiplexage temporel*) aux trames prioritaires afin qu'elles ne subissent aucune attente dans les files des switchs. Temps de cycle : **inférieur à 1 ms** (jusqu'à 31,25 µs) avec une gigue (*jitter*) inférieure à **1 µs**.

```text
Comparaison des trames sur un même câble PROFINET (100 Mbit/s Full-Duplex) :

1. Mode NRT (Acyclique : Configuration, Diagnostic, Web)
┌───────────────┬────────────┬───────────────┬───────────────────────────────────┬──────────┐
│ En-tête Eth.  │ En-tête IP │ En-tête TCP/UDP│      Données PROFINET (Acyclique) │ FCS Eth. │
│ (0x0800)      │            │               │                                   │          │
└───────────────┴────────────┴───────────────┴───────────────────────────────────┴──────────┘

2. Modes RT / IRT (Cyclique : Capteurs, Consignes moteurs)
┌───────────────┬────────────────────────────────────────────────────────────────┬──────────┐
│ En-tête Eth.  │      Données Temps Réel PROFINET (Directement en Couche 2)     │ FCS Eth. │
│ (0x8892)      │      (Court-circuite IP et TCP/UDP pour une latence minimale)  │          │
└───────────────┴────────────────────────────────────────────────────────────────┴──────────┘
```

:::tip Le meilleur des deux mondes
Grâce à ce tri par *EtherType*, un ingénieur peut se connecter en **TCP/IP** sur le réseau de la machine (via l'*IO Supervisor*) pour diagnostiquer un variateur ou afficher une page web, **sans jamais perturber ni ralentir les trames temps réel RT/IRT** qui pilotent les moteurs au même instant sur le même câble.
:::

## Synthèse comparative des protocoles industriels

Le tableau suivant récapitule les caractéristiques techniques des quatre grands protocoles étudiés, illustrant le passage progressif des **bus de terrain historiques** (CANopen, PROFIBUS DP) vers les **réseaux Ethernet industriels** (Modbus TCP, PROFINET).

| Critère | **CANopen** | **PROFIBUS DP** | **Modbus TCP** | **PROFINET (RT / IRT)** |
| :--- | :--- | :--- | :--- | :--- |
| **Génération** | Bus de terrain (base CAN) | Bus de terrain série | Ethernet industriel (standard IT) | Ethernet industriel temps réel |
| **Support physique** | Paire torsadée différentielle CAN (120 Ω) | Paire torsadée différentielle **RS-485** (150 Ω) | **Ethernet** IEEE 802.3 (Cat. 5e/6, 100 Ω) | **Ethernet** IEEE 802.3 (Cat. 5e/6, 100 Ω) |
| **Débit maximal** | **1 Mbit/s** | **12 Mbit/s** | **100 Mbit/s – 1 Gbit/s** | **100 Mbit/s – 1 Gbit/s** |
| **Topologie typique** | Bus linéaire (avec terminaisons 120 Ω) | Bus linéaire (avec terminaisons actives) | Étoile (via switchs Ethernet) | Étoile, ligne ou anneau redondant |
| **Architecture / Rôles** | **Multi-maître** (arbitrage bit à bit) | **Maître – Esclave** (scrutation cyclique) | **Client – Serveur** (requête / réponse) | **IO Controller – IO Device** |
| **Encapsulation** | Directement dans trame CAN (Couche 2) | Directement dans trame UART (Couche 2) | Pile complète **Ethernet / IP / TCP** (Port 502) | **Couche 2 directe** (*EtherType* `0x8892`) + IP en NRT |
| **Taille des données utiles** | **8 octets** (PDO) ou fragmenté (SDO) | **Jusqu'à 244 octets** par trame | **Jusqu'à 253 octets** (~125 registres 16 bits) | **Jusqu'à 1440 octets** par trame Ethernet |
| **Déterminisme (Temps réel)** | **Événementiel / Réactif** (priorité par ID) | **Déterministe cyclique** (~1 à 10 ms) | **Non déterministe** (latence TCP variable) | **Déterministe strict** (RT : 1–10 ms / IRT : < 1 ms) |
| **Organisation des données** | **Dictionnaire d'objets** normalisé | Trames cycliques + fichiers **GSD** | 4 tables mémoire brutes (non normalisées) | Trames cycliques + fichiers **GSDML** |
| **Domaine d'application privilégié** | Machines embarquées, robotique mobile, médical | Lignes de production, automatisme manufacturier | Supervision (SCADA), comptage d'énergie, GTB | Automatisation moderne, contrôle d'axes, usine 4.0 |

### Quelle technologie choisir selon le besoin ?

- **Pour une machine autonome, mobile ou une carte électronique sur mesure :** **CANopen** reste incontournable grâce à son faible coût matériel (contrôleur CAN intégré dans la majorité des microcontrôleurs) et sa grande robustesse électrique.
- **Pour relier un automate à des équipements de mesure ou de supervision sans contrainte de milliseconde :** **Modbus TCP** est le choix le plus simple, universel et économique à mettre en œuvre.
- **Pour piloter une ligne de production automatisée avec un temps de cycle garanti :** **PROFINET** (qui remplace progressivement **PROFIBUS DP** sur les nouvelles installations) offre à la fois le déterminisme temps réel (RT/IRT) et l'ouverture au monde informatique (diagnostic TCP/IP sur le même câble).

## Aux extrémités de l'architecture : capteurs intelligents et Industrie 4.0

Les bus de terrain et réseaux Ethernet industriels (CANopen, PROFIBUS DP, PROFINET) assurent le pilotage au cœur des machines. Pour compléter l'architecture d'une usine moderne (Industrie 4.0), deux technologies complémentaires s'imposent aux deux extrémités de la chaîne de communication : **IO-Link** tout en bas (au niveau du capteur) et **OPC UA** tout en haut (vers les serveurs informatiques).

```text
Architecture globale de la communication industrielle :

[ Niveau Informatique / Usine (SCADA, MES, Cloud) ]
                        ▲
                        │  OPC UA (Données structurées, sémantique, cybersécurité)
                        ▼
[ Niveau Contrôle (Automate API) ]
                        ▲
                        │  PROFINET / PROFIBUS / CANopen (Temps réel machine)
                        ▼
[ Niveau Terrain déporté (Maître IO-Link) ]
                        ▲
                        │  IO-Link (Liaison point-à-point 3 fils, 24 V)
                        ▼
[ Capteurs & Actionneurs intelligents ]
```

### OPC UA : l'interopérabilité et la sécurité vers le monde IT

**OPC UA** (*Open Platform Communications Unified Architecture*) est un standard de communication ouvert (indépendant de tout constructeur) conçu pour faire dialoguer les équipements d'atelier avec les systèmes informatiques de l'usine.

Il est notamment utilisé pour connecter :
- Des automates programmables (API) de marques différentes entre eux.
- Des systèmes de supervision (**SCADA**) et des **IHM**.
- Des logiciels de gestion de production (**MES**), bases de données ou serveurs **Cloud**.

#### De la donnée brute (Modbus) à la donnée structurée (OPC UA)
Contrairement à un protocole bas niveau comme **Modbus TCP** qui ne transmet qu'un registre brut sans contexte (ex. : l'entier `235`), OPC UA transporte un **modèle d'information complet et auto-décrit**. Pour une simple mesure de température, le serveur OPC UA fournit un objet structuré contenant :
- **La valeur mesurée :** `23.5` (en virgule flottante réelle)
- **La grandeur et l'unité :** Température, `°C`
- **L'identification :** Nom et numéro de série du capteur
- **L'horodatage :** Date et heure précises de la mesure
- **L'état de qualité :** Indication si la mesure est valide ou si le capteur est en défaut

#### Cybersécurité intégrée
Les anciens protocoles industriels (Modbus TCP, PROFIBUS) ne possédaient aucun mécanisme de sécurité. OPC UA intègre nativement les standards de cybersécurité modernes :
- **Authentification** des utilisateurs et des équipements via des **certificats numériques (X.509)**.
- **Chiffrement** des échanges (TLS) pour empêcher l'espionnage sur le réseau.
- **Signature des messages** pour garantir que les consignes n'ont pas été altérées.
- **Gestion fine des droits d'accès** (lecture seule pour un opérateur, écriture autorisée pour la maintenance).

*Architecture :* OPC UA fonctionne principalement en mode **Client-Serveur** sur TCP/IP, mais propose également un mode **Publish/Subscribe (PubSub)** permettant de diffuser efficacement des données vers le Cloud (via MQTT ou UDP) ou d'atteindre des performances temps réel avec **Ethernet TSN** (*Time-Sensitive Networking*, une évolution déterministe de l'Ethernet standard).

### IO-Link : la communication point-à-point avec le terrain

**IO-Link** (norme IEC 61131-9) est une technologie de communication bidirectionnelle **point-à-point** conçue pour connecter les capteurs et actionneurs intelligents au réseau industriel.

```mermaid
flowchart LR
    A["Capteur intelligent<br/>(Câble 3 fils M12, max 20m)"] <-->|"IO-Link (Point-à-point)"| B["Maître IO-Link<br/>(Passerelle terrain)"]
    B <-->|"PROFINET / EtherCAT / CANopen"| C["Automate (API)"]
```

#### Caractéristiques électroniques et matérielles
- **Câblage standard économique :** IO-Link ne nécessite pas de câble blindé coûteux. Il utilise un **câble capteur standard à 3 fils non blindé** (alimentation `L+` 24 V, masse `L-` 0 V, et un fil de signal `C/Q`) avec connecteurs **M12 ou M8** classiques, sur une distance maximale de **20 mètres**.
- **Rétrocompatibilité (Mode SIO) :** Un port IO-Link peut fonctionner soit en communication numérique série (signaux commutant entre 0 V et 24 V à 4,8 kbit/s, 38,4 kbit/s ou **230,4 kbit/s**), soit comme une entrée/sortie **Tout Ou Rien (TOR)** classique.
- **Fichier IODD :** Tout comme les fichiers GSD en PROFIBUS, chaque capteur IO-Link est livré avec un fichier descriptif **IODD** (*IO Device Description*) qui permet à l'automate de reconnaître automatiquement ses paramètres.

#### Ce qu'il apporte par rapport à un capteur classique
Alors qu'un capteur analogique (4–20 mA) ou TOR classique ne transmet qu'une seule information dans un seul sens, IO-Link échange simultanément **4 types de données** :
1. **Données de processus (cycliques) :** La mesure principale (ex. : distance en mm, état de détection).
2. **Paramètres de configuration (acycliques) :** L'automate peut reconfigurer le capteur à distance (ex. : changer le seuil de détection lors d'un changement de série sur la chaîne de production, ou copier automatiquement les réglages vers un capteur neuf après une panne).
3. **Informations de diagnostic :** État de santé interne (ex. : lentille optique encrassée, surchauffe interne, rupture de fil).
4. **Événements :** Alertes ponctuelles remontées immédiatement à l'automate.

:::info Rôle de passerelle
IO-Link n'est **pas un bus de terrain ni un réseau Ethernet** : chaque capteur possède son propre câble dédié jusqu'au **Maître IO-Link** (liaison point-à-point). C'est ce Maître IO-Link qui joue le rôle de traducteur en regroupant les données de 4 à 16 capteurs pour les envoyer à l'automate via **PROFINET**, **EtherCAT**, **CANopen** ou **Modbus TCP**.
:::


## Vue d'ensemble : la pyramide des communications dans l'usine

Le tableau comparatif précédent opposait les **bus de terrain et réseaux de contrôle** utilisés au cœur des machines. En intégrant désormais **IO-Link** (au plus près du capteur) et **OPC UA** (vers les serveurs informatiques), on obtient une vision complète de la chaîne de communication industrielle, structurée par niveaux :

| Technologie | Niveau / Rôle | Support physique & Topologie | Architecture & Accès | Débit & Temps réel | Points forts clés |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **IO-Link** | **Terrain ultime** (Capteur ↔ Maître) | Câble 3 fils non blindé (24 V, max 20 m) — **Point-à-point** | Maître – Esclave (scrutation cyclique) | Jusqu'à **230,4 kbit/s** (cyclique ~2 ms selon taille des données) | Câblage standard M12 économique, diagnostic capteur, fichiers **IODD**. |
| **CANopen** | **Machine / Embarqué** (Cartes, axes, capteurs) | Paire différentielle CAN (120 Ω) — **Bus** | **Multi-maître** (arbitrage par priorité) | Jusqu'à **1 Mbit/s** (événementiel très réactif) | Faible coût matériel (intégré aux µC), **Dictionnaire d'objets** normalisé. |
| **PROFIBUS DP** | **Atelier / Ligne** (API ↔ Périphériques) | Paire différentielle **RS-485** (150 Ω) — **Bus** | **Maître – Esclave** (scrutation cyclique) | Jusqu'à **12 Mbit/s** (déterministe cyclique) | Longues distances, trames jusqu'à 244 octets, fichiers **GSD**. |
| **Modbus TCP** | **Supervision / Mesure** (API ↔ SCADA / Compteurs) | **Ethernet** IEEE 802.3 (100 Ω) — **Étoile** | **Client – Serveur** (Port TCP 502) | **100 Mbit/s – 1 Gbit/s** (**Non déterministe**) | Simplicité universelle, ouvert, idéal pour comptage et supervision lente. |
| **PROFINET** | **Atelier moderne** (API ↔ Axes, robots, E/S) | **Ethernet** IEEE 802.3 (100 Ω) — **Étoile / Anneau** | **IO Controller – IO Device** (*EtherType* `0x8892`) | **100 Mbit/s – 1 Gbit/s** (**Déterministe** RT / **Isochrone** IRT) | Court-circuite TCP/IP pour le temps réel (< 1 ms), diagnostic IP simultané. |
| **OPC UA** | **Usine 4.0 / IT** (API ↔ MES / Cloud) | **Ethernet** / Réseaux IP — **Étoile / Routé** | **Client – Serveur** ou **Pub/Sub** | Dépend du réseau IP (orienté données structurées) | **Interopérabilité** totale, données auto-décrites (unités), **cybersécurité** native. |

### Comment ces protocoles cohabitent-ils dans une usine moderne ?

Dans une installation industrielle actuelle, il est tout à fait courant de voir **3 ou 4 de ces protocoles fonctionner ensemble** en cascade :
1. Un capteur intelligent communique en **IO-Link** avec un boîtier d'entrées/sorties déportées (Maître IO-Link).
2. Ce boîtier et les variateurs de vitesse dialoguent en temps réel avec l'automate via **PROFINET** (ou **CANopen** dans une machine compacte).
3. L'automate lit en parallèle les compteurs électriques de l'atelier via **Modbus TCP**.
4. Enfin, l'automate expose toutes les données de production (avec unités, horodatage et sécurité) vers le logiciel de supervision et le serveur de l'usine via **OPC UA**.
