# Chapitre 5 : Téchnologie Ethernet

Ethernet est la technologie Lan la plus utilisée aujourd'hui. Elle se positionne sur la couche liaison de données et prends en charge des bandes passantes de 10, 100, 1.000, 10.000, 40.000 et 100.000 Mbit/s. Cette norme définit un protocole de la couche 2 et 3 et se divise en deux sous-couches:

* **LLC** qui gère la communication entre les couches supérieures et inférieures. Cette couche est tout a fait logicielle et indépendante du matériel.
* **MAC** La sous-couche inférieure, elle est mise en oeuvre au niveau matériel des cartes réseau de la machine.

Ethernet fut créé en 1973 et n'a cessé d'évoluer pour augmenter sa bande passante et devenir plus flexible.

## Sous-couche MAC

Cette sous couche à deux objectifs:
* Encapsuler les données
* Contrôler l'accès au support.

Cette sous couche en charge de l'encapsulation gère donc 

* **La délimitation des trames** permettant la synchronisation de l’émetteur avec le récepteur.
* **L'adressage** physique de la trame.
* **Détection des erreurs**

La sous couche gère aussi l’accès au support et vérifie ainsi la disponibilité de celui ci et les éventuelles collisions.

### Structure de trame

La trame ethernet se présente comme suit, sa taille peut varier entre 64 et 1.518 octets et toute trame plus petite ou plus grande sera interprétée comme un fragment de collision.

Une trame plus grande que 1.500 octets est considérée comme une trame "Jumbo" ou "Baby giant frames"

|Préambule|Adresse de destination|Adresse source|Type|Données|Contrôle de trame|
|---------|----------------------|--------------|----|-------|----------------|
|8 octets|6 octets|6 octets|2 octets|46 a 1.500 octets|4 octets|

* **Préambule** Délimiteur de trame (SFD) utilisé pour synchroniser l’émetteur avec le récepteur
* **Adresse MAC de destination** L'identifiant physique du destinataire permettant une mono-diffusion, multidiffusion ou une diffusion
* **Adresse MAC source** L'identifiant d'origine de la trame
* **EtherType** Un champ identifiant le protocole de la source précédente
* **Données** Les données encapsulés de la couche supérieur
* **Fin de trame (FCS)** Permettant de détecter les erreurs de trame et de la terminer

> Exemple : Quelques types de protocoles : 
> * 0x800 pour IPv4
> * 0x86DD pour IPv6
> * 0x806 pour ARP

### Adresse MAC

L'hexadécimale est le système d’écriture des adresses MAC et des adresses IP. Il se présente comme une système de nombre de 0 a 9 et de A a F dont les équivalences sont faites dans le tableau ci dessous.

On représente une adresse MAC en regroupant les caractères hexadécimaux par paire et en les séparant par des `-` ou des `:` ou bien par le regroupement par 4 et la séparation par des `.`

> Exemple :
> 00-05-9A-3C-78-00
> 00:05:9A:3C:78:00
> 0005.9A3C.7800

Une adresse MAC est constituée de deux parties de 24 Bits, l'une définie par la IEEE et propre a chaque constructeur et une autre laissée au choix du constructeur. Ainsi, on est assuré qu'une adresse MAC est unique au niveau mondial. Ce système est appelé *OUI* pour Organizationally Unique Identifier.

Le plus souvent l'adresse MAC est gravée dans la mémoire morte de la carte réseau, elle est ainsi dite rémanente (BIA). On peut toutefois la changer logiciellement dans le système d'exploitation. Lors du démarrage, cette adressé rémanente est stockée dans la mémoire vive pour être utilisée.

Quand un paquet atteint la carte réseau, la carte réseau compare l'adresse MAC de destination par rapport a celle stockée en mémoire vive et interprète le paquet s'il est la destination.

Les commutateurs utilisent deux types de méthodes pour transférer les trames vers le port associé :

* **Cut-Through** Achemine la trame avant qu'elle ne soit complètement lue et ne contrôle pas les erreurs; dans la variante fast-forward, les donnes sont immédiatement transmises et cela peut poser certains problèmes mais permet un fort débit;La seconde variant Fragment-free consiste a stocker les 64 premier octets avant de conclure a un port vers lequel communiquer et procéder a un petit check des erreurs de trames
* **Store and Forward** Enregistre la trame dans la mémoire et pendant que la trame est en train d’être enregistrée, le commutateur décide du port vers lequel acheminer la trame et procède a un test de redondance cyclique (CRC) en analysant l'en-queue de la trame pour vérifier que la trame et valide pour ne pas engorger le réseau de données invalides.

Pour permettre une bonne transmission, les commutateurs sont munis de mémoire tampons pouvant être de deux types :

* **Axé sur les ports** Les trames sont stockées dans les files d'attente associés à chaque port entrant et sortant; les donnes sont transmises des que le port se libère
* **Mémoire partagée** Une seul mémoire reprend toutes les trames et le port de destination est alloué dynamiquement

Le protocole ethernet peut fonctionner en semi-duplex ou en duplex intégral, lors d'une connexion au commutateur ou un autre périphérique, les deux périphériques échangent pour choisir le meilleur moyen de transmission en fonction du système offrant la meilleur bande passante. Si on ne s'accorde pas on risque beaucoup de collisions sur le canal provenant du système en semi-duplex.

Un autre point sur lequel s'accorder est le type de câble utilisé. Pour éviter une configuration, on utilise le système Auto-MDIX permettant, par de multiples échanges entre commutateur et autre périphérique de conclure au type de câble utilisé et ainsi de modifier les configurations en conséquence.

## ARP

Si l'adresse IP de destination n'appartiens pas au réseau actuel, la machine l'envoie automatiquement a la passerelle, une machine de couche 3 permettant de faire la liaison avec un réseau distant.

Pour résoudre les adresse MAC a partir de l'adresse IP d'un périphérique, il consulte la table de mappage contenu dans sa mémoire vive. Si l'adresse MAC correspondante n'est pas présente, il envoie une requête ARP sur le réseau.

Une requête ARP contiens dans son corps, soit l'adresse IP cible soit l'adresse MAC cible dont il faut compléter le couple. Et la trame ethernet de ce type de requête contient en en-tête :

* **L'adresse MAC de diffusion** permettant à chacun de répondre
* **L'adresse MAC source** de la machine émettrice
* **Le type de trame** soit 0x806 dans le cas d'une requête ARP

Apres cette requête seul la machine correspondant a l'IP renseignée dans le corps répond avec l'adresse IP de l’expéditeur et son adresse MAC. Et s'accompagne d'une trame ethernet standard de mono-diffusion avec le type ARP. Des que le périphérique émetteur reçoit la réponse il l'ajout à sa table de mappage et envoie la trame prévue.

Les entrées de la table de mappage sont rapidement effacés si elles ne sont pas utilisés depuis un certains temps mais cela dépends du système d'exploitation.

Pour afficher la table de mappage on peut utiliser la commande `show ip arp` sur les appareils cisco ou `arp -a` sur windows.

Si de nombreuses demandes ARP sont diffusés en même temps sur un réseau a faible bande passante cela peut inonder le réseau, mais ce genre de perte de performances reste minimes.

Certains pirates peuvent se faire passer pour un autre périphérique en répondant à certaines requètes ARP qui ne lui sont pas destinées et ainsi empoisonner la table de mappage du périphérique.