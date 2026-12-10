import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# Sécuriser une architecture industrielle

Une entreprise possède une ligne de production automatisée comprenant :
* Un réseau informatique d'entreprise (`10.10.0.0/16`) hébergeant notamment le serveur **MES**.
* Un automate **Siemens S7-1200** pilotant un **variateur de vitesse** via **Modbus TCP**.
* Une **IHM** locale et un **PC de supervision (SCADA)**.
* Un **PC de maintenance** interne et un accès distant utilisé par un **prestataire externe**.

L'architecture actuelle est entièrement plate : tous les équipements sont raccordés sur un même switch non administrable sans aucun filtrage.

```mermaid
flowchart TB
    IT["Réseau informatique IT<br/>(10.10.0.0/16)"]
    SW["Switch industriel (Réseau plat)"]
    PLC["Automate S7-1200"]
    VFD["Variateur de vitesse"]
    HMI["IHM"]
    SCADA["PC supervision"]
    MAINT["PC maintenance"]
    EXT["Prestataire distant"]

    IT --- SW
    SW --- PLC
    SW --- VFD
    SW --- HMI
    SW --- SCADA
    SW --- MAINT
    EXT --- IT
```

## Analyse des risques
1. Identifiez **trois vulnérabilités majeures** dans cette architecture et expliquez leur impact potentiel sur la disponibilité ou la sûreté physique de la ligne.
2. Sachant que l'automate et le variateur communiquent en **Modbus TCP**, quel risque spécifique engendre le fait que le réseau IT soit directement relié au même switch ?

## Conception de l'architecture segmentée
Proposez une nouvelle architecture respectant les principes de la norme **IEC 62443** :
1. Définissez un plan de découpage en **VLAN** et **sous-réseaux IP** (Commande, Supervision, DMZ industrielle, IT).
2. Représentez la nouvelle architecture sous forme de schéma en intégrant les **pare-feu**, les **serveurs relais / de rebond** en DMZ et la connexion sécurisée du prestataire.

<details>
<summary>Solution</summary>

## Analyse des risques
1. **Vulnérabilités :** Absence totale de segmentation (réseau plat IT/OT), accès distant du prestataire arrivant directement sur le réseau sans sas de contrôle, protocoles industriels exposés sans authentification.
2. **Risque spécifique Modbus TCP :** Ce protocole circule en clair et sans authentification. Un poste bureautique compromis sur le réseau IT peut envoyer directement une trame d'écriture (code fonction `0x06`) sur le port `502` du variateur ou de l'automate pour modifier une consigne de vitesse ou arrêter la ligne.

## Plan d'adressage et architecture cible
* **VLAN 10 (`192.168.10.0/24`) — Zone Commande :** Automate S7-1200 (`192.168.10.10`), Variateur (`192.168.10.11`).
* **VLAN 20 (`192.168.20.0/24`) — Zone Supervision :** PC SCADA (`192.168.20.10`), IHM (`192.168.20.11`), PC Maintenance local (`192.168.20.20`).
* **VLAN 99 (`172.16.99.0/24`) — DMZ Industrielle :** Serveur relais OPC UA (`172.16.99.10`), Serveur de rebond / Bastion (`172.16.99.20`).
* **Accès prestataire :** Tunnel **VPN + MFA** aboutissant uniquement sur le **serveur de rebond en DMZ** (aucun accès IP direct vers les VLAN 10 et 20).
</details>
