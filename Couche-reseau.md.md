# Chapitre 6 : Couche réseau

## Protocole IP

La couche réseau manipule des paquets et s'occupe de :

* **L'adresse des périphériques finaux** permettant de les localiser sur le réseau
* **L'encapsulation** des données du PDU de la couche précédente avec des informations comme l'adresses IP source et destination
* **Le routage** permettant de diriger les informations dans la bonne direction sur le réseau
* **La désencapsulation** d'un paquet arrivant sur la machine du réseau

Le protocole IP est un protocole sans connexion (qui n'effectue pas de connexion avec la destination avant d'envoyer le paquet), ne permet pas de suivre les paquets et donc ne permet pas de gérer la bonne livraison de celui-ci. 
Enfin, il est indépendant du support sur lequel il est utilisé mais adapte la taille de ses paquets en fonction de celui ci. L'en tête IP ne contiens pas beaucoup d'informations a pars les adresses IP de la source et de la destination.

### En têtes IPv4

Les en-têtes d'un paquet IPv4 sont les suivants :

* **version** (4 Bits) La version de IP utilisée (ici `0100`)
* **Service différenciés** (8 Bits) Donne la priorité à certains paquets
* **Time-To-Live (TTL)** (8 Bits) Permet de limiter la durée de vie d'un paquet; des qu'un paquet est traité par un routeur, il diminue de 1 (par exemple un paquet envoyé avec TTL=20, après passage du premier routeur TTL=19)
* **Protocole** (8 Bits) Le protocole utilisé par la couche précédente
* **Adresse IP source** L'adresse IP de la machine émettrice du paquet
* **Adresse IP de destination** L'adresse IP de la machine a qui le paquet est destiné

> Exemple de protocoles :
> * *ICMP* 1
> * *TCP* 2
> * *UDP* 17

### Limites

Aujourd'hui, le protocole IPv4 fait face a plusieurs limites. Tout d’abord, les adresse IP disponibles vont venir à manquer due a l'augmentation du nombre d'appareils connectés. Les tables de routage des routeurs réseau se remplissent de plus en plus et cela provoque une augmentation des ressources nécessaires. Pour éviter d'exposer un réseau entier, le système de NAT est mis en place et empêche d'avoir une adresse IP publique de bout en bout.

## IPv6

Pour résoudre les problèmes de l'IPv4, l'IPv6 fut créée permettant un espace d'adressage sur 128 bits au lieu de 32 qui permet de créer 340 Unidécilions d'adresses. Un traitement plus efficaces des paquets et l'inutilité du système de NAT due au grand nombre d'adresses IP.

Par rapport a l'IPv4, les en-têtes on été modifiés pour les simplifier. Ainsi on conserve le champ de version, le champ d'adresse source et l'adresse de destination mais on modifie les position de certains et on en supprime d'autres. Ainsi, le protocol IPv6 offre :

* Un format d'en-tête simplifié
* Davantage de données utiles
* Une architecture réseau hiérarchique
* Une configuration automatique des adresses
* Plus besoin de NAT

### En-têtes

* **Version** (4 bits)
* **Classe de trafic** (8 bits) Permet de donner une priorité au paquet
* **Étiquetage de flux** (20 bits) permet de spécifier que tout les paquet qui portent la même étiquette de flux doivent être traités de la même manière
* **Longueur des données utiles** (16 bits)
* **En-tête suivant** (8 bits) Indique le type de données transporté par le paquet
* **Limite du nombre de fronçons** (8 bits) représente le TTL
* **Adresse source**
* **Adresse de destination**

## Routage

Pour communiquer, une machine peut envoyer des données a elle même par une adresse de bouclage; a un hôte local sur le même réseau qu'elle ou a un hôte distant au travers de la passerelle par défaut.

La passerelle par défaut est la machine permettant d'acheminer le trafic sur un réseau distant, il dispose d'une adresse IP sur les deux réseaux et permet de transmettre les données de l'un sur l'autre.

Chaque hôte sur le réseau dispose d'un table de routage sur chacune de ses interfaces permettant de conclure si le paquet à envoyer est sur le réseau local ou non.

La table de routage d'un routeur permet d'associer un réseau a une interface. Ce réseau peut être découvert automatiquement ou bien configuré manuellement.

Dans le cas d'un réseau local directement connecté à une interface, une ligne de cette table de routage se compose de la lettre `C` lors d'une découverte automatique ou `L` lors d'une configuration manuelle. Suivi de l'adresse IP et du masque du réseau concerné et enfin l'interface sur laquelle est associée ce réseau.

Une ligne de routage d'un réseau distant se compose des élément suivants dans l'ordre :

* **Origine de la route** La méthode utilisée pour découvrir le réseau,`S` pour une route statique,`D` pour Enhaced Interior Gateway Routing Protocol, ou `O` pour Open Shortest Path First
* **Réseau de destination** le réseau vers lequel les paquets peuvent être routés
* **Distance administrative** Un chiffre permettant de vérifier la fiabilité d'une route, plus le chiffre est faible, plus la route est fiable
* **M étrique** Une valeur permettant de donner un valeur pour atteindre le réseau, une valeur faible sera préférée
* **Tronçon suivant** L'adresse vers le réseau local au routeur permettant d'atteindre le réseau spécifié
* **Horodatage de la route** permettant de spécifier a quel moment la route fut maintenu pour la dernière fois
* **Interface de sortie** Interface vers laquelle envoyer le paquet pour aller dans cette route

## Routeurs

Les routeurs ne sont que des ordinateurs composés d'un système d'exploitation (IOS), d'un processeur, de mémoire vive et de mémoire morte.

* **La mémoire vive** permet de stocker ponctuellement des informations rapidement
* **La mémoire morte** Contiens les données ne pouvant être modifiés (sauf par Cisco bien sur)
* **La mémoire vive non volatile** utilisée comme stockage permanent du fichier de configuration `startup-config`
* **Mémoire flash** Mémoire non volatile contenant le système et les journaux de log
* **Module d’intégration avancée** permettant de décharger le processeur des actions importantes en temps comme la cryptographie

Lors du démarrage, le système compris dans la mémoire flash est chargé dans la mémoire vive ainsi que la fichier de configuration global. Le démarrage s’effectue selon le processus suivant

1. **Exécution des tests POST et chargement du programme de démarrage** un diagnostique technique et d'alimentation du routeur suivi du chargement du système dans la RAM
2. **Chargement de IOS**
3. **Localisation et chargement du fichier de configuration**

Pour voir la version de cisco IOS en cours il faut taper la commande `show version`

## Configuration d'un routeur

La configuration d'une interface passe par plusieurs commandes executés depuis la configuration globale.

```
# On entre dans le mode de configuration d'interfaces
interface gigabitethernet 0/0
# On configure le réseau de l'interface
ip address 192.168.10.1 255.255.255.0
# On configure la passerelle par défaut
ip default-gateway 192.168.10.50
# On donne une déscription pour l'interface
description Link to LAN-10
# On (re)démarre l'interface
no shutdown
```

On peut alors vérifier sa configuration avec l'une des commandes

* `show ip interface brief` Affiche un apperçu des interfaces
* `show ip route` Affiche la table de routage
* `show interfaces` Affiche les statistiques des interfaces
* `show ip interface` Affiche les statistiques IPv4 des interfaces


