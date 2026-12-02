import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# Adressage IPv4

## Calcul d'adressage

Pour chacun des problèmes, complétez la fiche.
Présentez les calculs nécessaires, notamment le calcul de l'adresse réseau et celui des limites du sous-réseau.

### Fiche de calcul à compléter

Pour chaque problème, indiquez :

| Information à déterminer | Réponse |
|---|---|
| Adresse IP donnée | |
| Masque fourni (décimal et préfixe) | |
| Nombre de bits d'hôte (`32 - préfixe`) | |
| Nombre d'hôtes utilisables (`2^bits hôte - 2`) | |
| Adresse du sous-réseau | |
| Première adresse hôte utilisable | |
| Dernière adresse hôte utilisable | |
| Adresse de diffusion | |
<!-- | Masque du réseau de départ retenu | |
| Nombre de bits empruntés | |
| Nombre de sous-réseaux (`2^bits empruntés`) | | -->

### Problème 1

- Adresse IP : `172.30.1.33`
- Masque : `255.255.255.0`

Complétez une fiche de calcul.

### Problème 2

- Adresse IP : `172.30.1.33`
- Masque : `255.255.255.252`

Complétez une fiche de calcul.

:::warning Vérification particulière
Vérifiez si l'adresse IP fournie est réellement une adresse hôte utilisable dans le sous-réseau obtenu. Une adresse peut appartenir à un sous-réseau tout en étant son adresse réseau ou son adresse de diffusion.
:::

### Problème 3

- Adresse IP : `192.192.10.234`
- Masque : `255.255.255.0`

Complétez une fiche de calcul.

### Problème 4

- Adresse IP : `172.17.99.71`
- Masque : `255.255.0.0`

Complétez une fiche de calcul.

### Problème 5

- Adresse IP : `192.168.3.219`
- Masque : `255.255.255.0`

Complétez une fiche de calcul.

### Problème 6

- Adresse IP : `192.168.3.219`
- Masque : `255.255.255.252`

Complétez une fiche de calcul.

:::warning Vérification particulière
Comme pour le problème 2, vérifiez si l'adresse fournie est une adresse hôte utilisable ou une adresse réservée du sous-réseau.
:::

### Solutions des exercices

Vous trouverez ci-dessous les fiches complétées ainsi que le détail des calculs binaires pour chaque problème. Essayez de résoudre les exercices par vous-même avant de déplier les corrections.

<details>
<summary><strong>Problème 1 (172.30.1.33 / 255.255.255.0)</strong></summary>

| Information à déterminer | Réponse |
|---|---|
| Adresse IP donnée | `172.30.1.33` |
| Masque fourni (décimal et préfixe) | `255.255.255.0` (`/24`) |
| Nombre de bits d'hôte (`32 - préfixe`) | `8` (`32 - 24`) |
| Nombre d'hôtes utilisables (`2^bits hôte - 2`) | `254` (`2^8 - 2`) |
| Adresse du sous-réseau | `172.30.1.0` |
| Première adresse hôte utilisable | `172.30.1.1` |
| Dernière adresse hôte utilisable | `172.30.1.254` |
| Adresse de diffusion | `172.30.1.255` |

**Détail des calculs :**
* Le masque `/24` fixe les trois premiers octets (`172.30.1`). Le calcul s'effectue uniquement sur le 4e octet.

</details>

<details>
<summary><strong>Problème 2 (172.30.1.33 / 255.255.255.252)</strong></summary>

| Information à déterminer | Réponse |
|---|---|
| Adresse IP donnée | `172.30.1.33` |
| Masque fourni (décimal et préfixe) | `255.255.255.252` (`/30`) |
| Nombre de bits d'hôte (`32 - préfixe`) | `2` (`32 - 30`) |
| Nombre d'hôtes utilisables (`2^bits hôte - 2`) | `2` (`2^2 - 2`) |
| Adresse du sous-réseau | `172.30.1.32` |
| Première adresse hôte utilisable | `172.30.1.33` |
| Dernière adresse hôte utilisable | `172.30.1.34` |
| Adresse de diffusion | `172.30.1.35` |

**Détail des calculs (sur le 4e octet) :**
* Le pas (step en anglais) du sous-réseau : `256 - 252 = 4`. Les sous-réseaux avancent de 4 en 4 (`0, 4, 8, ..., 32, 36`).
    * Le premier sous-réseau à des adresses de `172.30.1.0` à `172.30.1.3`
    * Le deuxième sous-réseau à des adresses de `172.30.1.4` à `172.30.1.7`
    * Le troisième sous-réseau à des adresses de `172.30.1.8` à `172.30.1.11`
    * ...
    * Le neuvième sous-réseau à des adresses de `172.30.1.32` à `172.30.1.35`
* On peut trouver l'adresse du sous réseau en observant les adresses de l'hôte et du masque en binaire :
  * IP (`33`) : `0010 0001`
  * Masque (`252`) : `1111 1100`
  * **ET logique entre les octets du masque et de l'hôte :** `0010 0000` = `32` → `172.30.1.32`
* **Adresse de diffusion :** `32 + 4 - 1 = 35` → `172.30.1.35`

:::tip Vérification particulière
L'adresse `172.30.1.33` se situe entre `.32` (réseau) et `.35` (diffusion). **Elle est donc bien une adresse hôte utilisable**.
:::

</details>

<details>
<summary><strong>Problème 3 (192.192.10.234 / 255.255.255.0)</strong></summary>

| Information à déterminer | Réponse |
|---|---|
| Adresse IP donnée | `192.192.10.234` |
| Masque fourni (décimal et préfixe) | `255.255.255.0` (`/24`) |
| Nombre de bits d'hôte (`32 - préfixe`) | `8` (`32 - 24`) |
| Nombre d'hôtes utilisables (`2^bits hôte - 2`) | `254` (`2^8 - 2`) |
| Adresse du sous-réseau | `192.192.10.0` |
| Première adresse hôte utilisable | `192.192.10.1` |
| Dernière adresse hôte utilisable | `192.192.10.254` |
| Adresse de diffusion | `192.192.10.255` |

**Détail des calculs :**
* Le masque `/24` fige les trois premiers octets (`192.192.10`).

</details>

<details>
<summary><strong>Problème 4 (172.17.99.71 / 255.255.0.0)</strong></summary>

| Information à déterminer | Réponse |
|---|---|
| Adresse IP donnée | `172.17.99.71` |
| Masque fourni (décimal et préfixe) | `255.255.0.0` (`/16`) |
| Nombre de bits d'hôte (`32 - préfixe`) | `16` (`32 - 16`) |
| Nombre d'hôtes utilisables (`2^bits hôte - 2`) | `65 534` (`2^16 - 2`) |
| Adresse du sous-réseau | `172.17.0.0` |
| Première adresse hôte utilisable | `172.17.0.1` |
| Dernière adresse hôte utilisable | `172.17.255.254` |
| Adresse de diffusion | `172.17.255.255` |

**Détail des calculs :**
* Le masque `/16` fige uniquement les deux premiers octets (`172.17`). La partie hôte s'étend sur les 3e et 4e octets.

</details>

<details>
<summary><strong>Problème 5 (192.168.3.219 / 255.255.255.0)</strong></summary>

| Information à déterminer | Réponse |
|---|---|
| Adresse IP donnée | `192.168.3.219` |
| Masque fourni (décimal et préfixe) | `255.255.255.0` (`/24`) |
| Nombre de bits d'hôte (`32 - préfixe`) | `8` (`32 - 24`) |
| Nombre d'hôtes utilisables (`2^bits hôte - 2`) | `254` (`2^8 - 2`) |
| Adresse du sous-réseau | `192.168.3.0` |
| Première adresse hôte utilisable | `192.168.3.1` |
| Dernière adresse hôte utilisable | `192.168.3.254` |
| Adresse de diffusion | `192.168.3.255` |

**Détail des calculs :**
* Le masque `/24` fige les trois premiers octets (`192.168.3`).

</details>

<details>
<summary><strong>Problème 6 (192.168.3.219 / 255.255.255.252)</strong></summary>

| Information à déterminer | Réponse |
|---|---|
| Adresse IP donnée | `192.168.3.219` |
| Masque fourni (décimal et préfixe) | `255.255.255.252` (`/30`) |
| Nombre de bits d'hôte (`32 - préfixe`) | `2` (`32 - 30`) |
| Nombre d'hôtes utilisables (`2^bits hôte - 2`) | `2` (`2^2 - 2`) |
| Adresse du sous-réseau | `192.168.3.216` |
| Première adresse hôte utilisable | `192.168.3.217` |
| Dernière adresse hôte utilisable | `192.168.3.218` |
| Adresse de diffusion | `192.168.3.219` |

**Détail des calculs (sur le 4e octet) :**
* Le pas du sous-réseau : `256 - 252 = 4`. Multiple de 4 inférieur ou égal à 219 : `216` (`4 × 54`).
* En binaire :
  * IP (`219`) : `1101 1011`
  * Masque (`252`) : `1111 1100`
  * **ET logique entre les octets du masque et de l'hôte :** `1101 1000` = `216` → `192.168.3.216`
* **Adresse de diffusion :** `216 + 4 - 1 = 219` (ou en binaire : `1101 1011`) → `192.168.3.219`

:::danger Vérification particulière
**Attention :** L'adresse `192.168.3.219` n'est **pas** une adresse hôte utilisable ! Ses deux bits d'hôte sont à `1` (`11` en binaire), ce qui en fait l'**adresse de diffusion (broadcast)** du sous-réseau `192.168.3.216/30`. Elle ne peut pas être attribuée à une interface réseau.
:::

</details>

## Conception d'un plan d'adressage IPv4

Une petite entreprise possède le bloc d'adresses `192.168.1.0/24`. Elle souhaite mettre en place deux réseaux locaux reliés par deux routeurs.
Le réseau local de R1 doit accueillir 15 hôtes. Celui de R2 doit accueillir 30 hôtes. Une liaison relie directement les deux routeurs.
Le schéma ci-dessous représente les trois segments IP à adresser. Les détails physiques (type de câble, port exact du PC) ne sont pas nécessaires pour cette activité.

![Topologie du réseau](../../static/img/topologie-adressage-ipv4.png)

<!-- ```mermaid
flowchart LR
    PC1["PC1"] --- LAN1["LAN de R1"]
    LAN1 --- R1["Routeur R1"]
    R1 ---|"Liaison inter-routeurs"| R2["Routeur R2"]
    R2 --- LAN2["LAN de R2"]
    LAN2 --- PC2["PC2"]
``` -->

### Tâche 1 - Découper le bloc d'adresses

Le bloc disponible est `192.168.1.0/24`.
Les segments à adresser sont :

| Segment | Besoin |
|---|---:|
| LAN connecté à R1 | 15 hôtes |
| LAN connecté à R2 | 30 hôtes |
| Liaison entre R1 et R2 | 2 interfaces, une à chaque extrémité |
| **Total** | **3 sous-réseaux** |

Le cahier des charges impose des sous-réseaux **de taille égale**. 

Répondez aux questions :

1. Combien de sous-réseaux faut-il prévoir ?
2. Combien de bits doivent rester pour les hôtes afin de disposer d'au moins 30 adresses hôtes utilisables ?
3. Quel est le préfixe CIDR correspondant ?
4. Quel est le masque en notation décimale pointée ?
5. Combien d'adresses totales et d'adresses hôtes utilisables contient chaque sous-réseau ?
6. Combien de sous-réseaux de cette taille peut-on obtenir dans le bloc `/24` ?

Respectez impérativement les affectations suivantes :

1. Le **deuxième sous-réseau** est attribué au LAN de R1.
2. Le **troisième sous-réseau** est attribué à la liaison entre R1 et R2.
3. Le **quatrième sous-réseau** est attribué au LAN de R2.

Complétez le tableau :

| Segment | Adresse réseau / préfixe | Première adresse hôte | Dernière adresse hôte | Diffusion |
|---|---|---|---|---|
| 1er sous-réseau (non attribué) | | | | |
| LAN R1 (2e sous-réseau) | | | | |
| Liaison R1–R2 (3e sous-réseau) | | | | |
| LAN R2 (4e sous-réseau) | | | | |

### Tâche 2 - Attribuer les adresses aux interfaces

Appliquez les consignes suivantes :

1. Attribuez la première adresse hôte utilisable du deuxième sous-réseau à l'interface LAN de R1.
2. Attribuez la dernière adresse hôte utilisable du deuxième sous-réseau à PC1.
3. Attribuez la première adresse hôte utilisable du troisième sous-réseau à l'interface série de R1.
4. Attribuez la dernière adresse hôte utilisable du troisième sous-réseau à l'interface série de R2.
5. Attribuez la première adresse hôte utilisable du quatrième sous-réseau à l'interface LAN de R2.
6. Attribuez la dernière adresse hôte utilisable du quatrième sous-réseau à PC2.

<!-- :::warning Correction d'une incohérence dans l'énoncé d'origine
Le document Cisco attribue PC1 à la dernière adresse hôte du « troisième sous-réseau », alors que ce troisième sous-réseau est simultanément réservé à la liaison série R1–R2. Ces deux affectations se contredisent.

Dans cette version, PC1 reçoit donc la dernière adresse hôte du **deuxième sous-réseau**, c'est-à-dire le LAN de R1. Cette correction permet de conserver les trois segments et les affectations des routeurs sans chevauchement.
::: -->

#### Tableau d'adressage à compléter

| Équipement | Interface | Adresse IP / préfixe | Masque | Passerelle par défaut |
|---|---|---|---|---|
| R1 | Interface LAN | | | Sans objet |
| R1 | Interface série vers R2 | | | Sans objet |
| R2 | Interface LAN | | | Sans objet |
| R2 | Interface série vers R1 | | | Sans objet |
| PC1 | Carte réseau | | | |
| PC2 | Carte réseau | | | |

Pour les PC, la passerelle par défaut est l'adresse de l'interface LAN du routeur présent sur le même sous-réseau.

<!-- ### Tâche 4 - Comprendre les limites de la connectivité

1. PC1 peut-il communiquer avec sa passerelle sans qu'un routage entre les deux routeurs soit nécessaire ? Expliquez.
2. PC2 peut-il communiquer avec sa passerelle sans qu'un routage entre les deux routeurs soit nécessaire ? Expliquez.
3. Les routeurs peuvent-ils communiquer directement sur leur liaison série si les interfaces sont correctement adressées et activées ?
4. PC1 peut-il communiquer avec PC2 uniquement grâce aux adresses IP attribuées aux interfaces ?
5. Quel mécanisme faut-il ajouter pour permettre aux deux LAN de communiquer ?

:::tip À retenir
Une adresse IP correcte ne suffit pas à assurer la communication entre des réseaux différents. Les routeurs doivent aussi disposer d'une information de routage vers les réseaux distants (routes statiques ou protocole de routage).
::: -->


### Solutions de l'exercice

<details>
<summary><strong>Tâche 1 : Découpage du bloc d'adresses</strong></summary>

Comme les sous-réseaux doivent être **de taille égale**, il faut dimensionner chaque sous-réseau en fonction du besoin le plus élevé, soit **30 hôtes** (LAN de R2).

1. **Nombre de sous-réseaux à prévoir :** **3 sous-réseaux** (LAN R1, LAN R2 et liaison R1–R2).
2. **Nombre de bits d'hôte (h) :** Il faut trouver la plus petite puissance de 2 telle que $2^h - 2 \ge 30$.
   * Avec $h = 4$ bits : $2^4 - 2 = 14$ hôtes (insuffisant).
   * Avec $h = 5$ bits : $2^5 - 2 = 30$ hôtes (exactement le besoin).
   * Il faut donc conserver **5 bits pour la partie hôte**.
3. **Préfixe CIDR :** $32 - 5 =$ **`/27`** 
    * Au départ, le bloc attribué à l'entreprise est 192.168.1.0/24, les 8 bits du dernier octet (les bits n° 25 à 32) sont disponibles pour adresser les hôtes.
    * avec ce masque de sous-réseau **`/27`** on emprunte $27 - 24 = 3$ bits à ce dernier octet
    * pour créer les sous-réseaux, on déplace la frontière entre la partie réseau et la partie hôte de 3 positions vers la droite (de /24 à /27)
    * il reste moins d'adresses disponibles pour les hôtes.
4. **Masque en décimal pointé :** **`255.255.255.224`**
   * En binaire sur le 4e octet : `1110 0000` ($128 + 64 + 32 = 224$).
5. **Capacité de chaque sous-réseau :**
   * **32 adresses totales** ($2^5$) par sous-réseau (le pas entre chaque sous-réseau est de 32).
   * **30 adresses hôtes utilisables** ($32 - 2$, en retirant l'adresse réseau et l'adresse de diffusion).
6. **Nombre total de sous-réseaux disponibles dans le `/24` :** $2^3 =$ **8 sous-réseaux** de 32 adresses (de `.0` à `.224` par pas de 32).


Le découpage en `/27` génère **8 sous-réseaux** de 32 adresses. Seuls les sous-réseaux 2 à 4 sont utilisés pour le plan d'adressage actuel.
Les sous-réseaux 5 à 8 restent en réserve pour de futures extensions.

| Segment / Affectation | Adresse réseau / préfixe | Première adresse hôte | Dernière adresse hôte | Diffusion |
|---|---|---|---|---|
| 1er sous-réseau *(non attribué)* | `192.168.1.0/27` | `192.168.1.1` | `192.168.1.30` | `192.168.1.31` |
| **LAN R1 (2e sous-réseau)** | `192.168.1.32/27` | `192.168.1.33` | `192.168.1.62` | `192.168.1.63` |
| **Liaison R1–R2 (3e sous-réseau)** | `192.168.1.64/27` | `192.168.1.65` | `192.168.1.94` | `192.168.1.95` |
| **LAN R2 (4e sous-réseau)** | `192.168.1.96/27` | `192.168.1.97` | `192.168.1.126` | `192.168.1.127` |
| 5e sous-réseau *(en réserve)* | `192.168.1.128/27` | `192.168.1.129` | `192.168.1.158` | `192.168.1.159` |
| 6e sous-réseau *(en réserve)* | `192.168.1.160/27` | `192.168.1.161` | `192.168.1.190` | `192.168.1.191` |
| 7e sous-réseau *(en réserve)* | `192.168.1.192/27` | `192.168.1.193` | `192.168.1.222` | `192.168.1.223` |
| 8e sous-réseau *(en réserve)* | `192.168.1.224/27` | `192.168.1.225` | `192.168.1.254` | `192.168.1.255` |

:::note Pourquoi le 1er sous-réseau (`192.168.1.0/27`) n'est-il pas attribué ?
Le premier sous-réseau (appelé historiquement *subnet zero*, car tous ses bits de sous-réseau sont à `0`) possède exactement la même adresse réseau (`192.168.1.0`) que le réseau global d'origine (`192.168.1.0/24`).

* **Raison historique :** Les anciens protocoles de routage ne transmettaient pas le masque de sous-réseau, ce qui créait une ambiguïté entre le réseau global et le premier sous-réseau. L'utilisation du *subnet zero* était donc déconseillée.
* **Aujourd'hui :** Les protocoles modernes transmettent systématiquement le masque, ce qui permet d'utiliser ce premier sous-réseau sans aucun problème.
:::

:::info Pour aller plus loin
On constate que sur la liaison point-à-point R1–R2 (`192.168.1.64/27`), seules 2 adresses sont utilisées sur les 30 disponibles (28 adresses inutilisées). C'est la limite du découpage à taille fixe, qui justifie l'utilisation ultérieure du **VLSM** (masque de sous-réseau à longueur variable).
:::

</details>

<details>
<summary><strong>Tâche 2 : Tableau d'adressage des interfaces</strong></summary>

| Équipement | Interface | Adresse IP / préfixe | Masque | Passerelle par défaut |
|---|---|---|---|---|
| R1 | Interface LAN | `192.168.1.33/27` | `255.255.255.224` | Sans objet |
| R1 | Interface série vers R2 | `192.168.1.65/27` | `255.255.255.224` | Sans objet |
| R2 | Interface LAN | `192.168.1.97/27` | `255.255.255.224` | Sans objet |
| R2 | Interface série vers R1 | `192.168.1.94/27` | `255.255.255.224` | Sans objet |
| PC1 | Carte réseau | `192.168.1.62/27` | `255.255.255.224` | `192.168.1.33` |
| PC2 | Carte réseau | `192.168.1.126/27` | `255.255.255.224` | `192.168.1.97` |

</details>
