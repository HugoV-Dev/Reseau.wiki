# Chapitre 4 : Accès réseau

## Couche physique

Apres la segmentation et la formation des trames par la couche liaison de données, la couche physique transmet individuellement les trames sur la canal de communication puis les signaux reçu par le destinataire qui reconstitue les trames et le désencapsule pour les interpréter.

Il existe 3 formes élémentaires de supports physiques :

* **Câble en cuivre** impulsions électriques
* **Câble à fibre optique** variations de lumière
* **Sans fil** variations de transmission d'hyperfréquence

Organismes de normalisation : 

* ISO (International standrards Organization)
* TIA/EIA (Telecomunication industry association/Electronic industries association)
* IUT (Union international des télécommunication)
* ANSI (American National standards institute)...

3 grandes fonctions de la couche physique:

* Composants physiques en charge de transmettre le signal (ports ethernet, les câbles...).
* Codage permettant de convertir le flux de données dans une suite de variations compréhensible par les deux extrémités du canal de transmission.
* La méthode de signalisation permettant de représenter un 1 ou un 0 dans le canal de transmission

### Bande passante & Débit


La bande passante est la capacité du support à transporter les données. C'est la quantité de données pouvant circuler sur une certaine période. (exprimée en Kbit/s, e, Mbit/s ou en Gbit/s)

Elle varie selon les propriétés du support physique et les technologies choisis pour signaler ou détecter les signaux.

Le débit est une mesure effectuée par la mesure de la quantité de données échangée durant une certaine durée. 
Il n’atteint pas souvent la bande passante estimée car il varie selon :

* La qualité du trafic
* Le type de trafic
* La latence crée par le nombre de périphériques sur le réseau (temps nécessaire pour les données pour aller d'un endroit à un autre).

Le *Débit applicatif* mesure quand a lui le débit utilisable et exclue la surcharge de trafic du réseau par l’établissement de connexion ou les accusés de réception.

## Cuivre

Le support en cuivre est bon marché mais pose des problèmes de perturbations: Un courant électrique peut être perturbé par 2 façons principales: 

* **Interférences électromagnétiques (EMI) et les interférences radioélectriques (RFI)** Ces interférences produites par des agents extérieurs peuvent modifier le signal; on peut contrer ce phénomène par le blindage des câbles réseaux. 
* **Diaphonie** Un phénomène ou deux câbles conjoints se perturbent; on peut contrer ce phénomène par la torsade des câbles.

Plus un câble est long plus il est sujet aux perturbations, il ne doit donc pas être long.

Il existe 3 principaux supports en cuivre :

* **UTP (paires torsadées non blindés)** Le type de câble le plus rependu terminé par une connexion RJ-45; il se compose de 4 paires de fils entourés d'une gaine
* **STP (Paires torsadés blindées)** Plus cher que UTP avec même caractéristiques mais un filet de métal en plus qui, correctement mis a la terre, permet de contrer les interférences extérieurs.
* **Coaxial** Tends a se faire remplacer par les câbles à paire torsadés, câble conducteur + blindage séparés par une gaine; 
Encore utilisés dans les connexion sans fil ou de câble internet

Ils présentent des risques de sécurité en matière d'incendie due a la faible protection de ceux ci mais aussi électriques dans le cas d'un dysfonctionnement ou de la foudre.

### UTP

Ils n'ont pas de protections contre les perturbations extérieurs donc:

* **Annulation** Par le couplage des fils qui ont un champ magnétique inverse, on arrive a annuler leurs perturbations et celles de l’extérieur.
* **Nombre de torsades** On varie le nombre de torsade par pair de fils sur chacune des paires du câble.

Les câbles sont divisés en catégories permettant un plus ou moins gros débit

|Catégorie|Débit|
|---------|-----|
|3|<100 Mbit/s|
|5|100 Mbit/s|
|5e et 6|1000 Mbit/s|
|6e|10 Gbit/s|

Les câbles UTP sont souvent terminés par des connecteurs RJ-45 qui doivent être de bonne qualité pour permettre de bonne performances.

On choisit les câbles en fonction de leur organisations internes, on a donc :

* **Câble ethernet droit** Le câble le plus utilisé et présente la même configuration des deux cotés; On l'utilise pour connecter un hôte a un périphérique réseau; On retrouve alors deux connecteurs T568A.
* **Câble ethernet croisé** Moins utilisé et présente des câbles inverses d'un coté et de l'autre; On l'utilise pour connecter deux appareils similaires; On y retrouve alors les deux connecter, un de chaque cotés.
* **Câble inversé** Réservé à Cisco, il permet une communication entre le port série d'une machine et le port console d'un routeur.

### Fibre Optique

La fibre optique est un fil pur et transparent de la taille d'un cheveux humain. Les données sont codées par des impultions lumineuses. On utilise la fibre optique pour relier des périphériques réseaux le plus souvent car elle permet des débits très important qu'elle est la seul a pouvoir supporter.

La technologie de fibre optique est actuellement utilisée dans :

* Les réseaux d'entreprise
* La technologie FTTH (Fiber to the home)
* Les réseaux de longue distance
* Les réseaux sous marins

La fibre optique se compose :

* D'un **cœur** transmettant la lumière
* D'une **enveloppe** Fonctionnant comme un miroir réfléchissant la lumière du cœur
* D'un **tampon** protégeant le cœur
* D'un **renforcement** évitant l’étirement de la fibre
* D'une **gaine** prote gant le tout

Signaux envoyés le biais d'une DEL ou d'un laser. 
Deux types de câbles de fibre optique:

* **(SMF) Fibre Monomode** Le cœur est réduit et le laser est utilisé pour transmettre les donnés, la lumière passe de manière droite dans le cœur et ainsi empêche la dispersion; on l'utilise pour le transport de longue distance (100 Km minimum) car cette technologie est coûteuse
* **(MMF) Fibre Multimode** Le cœur est plus large et utilise une DEL pour envoyer le signal; la lumière est réfléchie sur l'enveloppe et permet une transmission moins coûteuse mais une dispersion plus importante; elle offre un débit de 10GBit/s sur 550 mètres maximum.

Types de connecteurs spécifiques :

* **ST** L'un des premiers connecteurs produits, il se connecte a l'aide d'une baïonnette à tourner
* **SC** Un connecteur de forme carrée se clipsant pour vérifier la connexion
* **LC** Une version réduite du connecteur SC
* **LC bidirectionnel** Dispose de deux connecteurs pour une connexion bidirectionnel

Une fibre optique est monodirectionnel, il est ainsi requis de connecter deux fibres.

La fibre optique est utilisée sur des installation qui nécessitent un fort trafic comme les point d'entrée pour entreprise mais on utilise plutôt un réseau en cuivre pour disperser de maniéré individuelle les accès au réseau car la technologie de fibre est encore trop coûteuse et difficile à maintenir.

### Sans fil

Réseau qui se déploie rapidement avec les nouveaux périphériques et nouveaux usages. 
La communication sans fil:
* Impose une zone de couverture rétreinte
* Interférences plus présentes
* Sécurité moins importante
* Support partagé par de multiples appareils pouvant être surchargé.

Les bits doivent être codés sur un signal radio et implique un matériel spécifique pour émettre et recevoir ce type de connexion.

Nous allons traiter ici les normes sans fil de courte ou moyenne portée soit : 

* **WiFi** La technologie WLAN se basant sur le protocole CSMA/CA; La carte réseau commence par écouter avant d’émettre pour éviter toute collision
* **Bluetooth** Une technologie de réseau personnel (SAN) utilisant un protocole de jumelage et permettant une communication sur 100m maximum
* **WiMax** Une technologie sans fil se basant sur une topologie point-à-multipoint pour fournir l’accès au réseau

Mettre en place un réseau local sans fil implique de mettre en place certains systèmes:
* Point d’accès sans fil 
* Carte sans fil sur chaque hôte
* Les équipements doivent être choisis avec soins sans quoi pour éviter les incompatibilités

## Couche Liaison de données

La cohue liaison de données doit :

* Accepter et encapsuler les paquets de la couche 3
* Préparer les donnes pour la transmission physique
* Échanger les trames entre les nœuds
* Recevoir et désencapsuler les paquets pour les couches supérieures
* Détecter les erreurs

La couche se divise en deux sous couches :

* **Sous couche LLC (Logical Link Control)** Qui place les informations dans la trame final et indique le protocole utilisé pour la transmission
* **Sous couche d’accès au support (MAC)** définis les processus pour accéder aux supports réseaux et gère les différentes technologies.

????????????????????????

La trame de la couche 2 est amené a changé des que la trame quitte un réseau spécifique au travers d'un routeur. 
Il est aussi possible que les protocoles utilisés pour la transmission ne soit pas IP mais les données restent les mêmes. 
Ainsi, la trame de la couche 2 est renouvelée à chaque tronçon de réseau qu'elle traverse. 
Des qu'une trame arrive sur un appareil de couche 3, il désencapsule la trame de couche 2 puis la réencapsule selon le protocol utilisé pour trasmettre les données sur le tronçon suivant.

Ce sont L'IEE, l'UIT, l'ISO et l'ANSi qui norment les trames de couche 2.

## Topologies

Pour accèder au réseau, la sous couche MAC (acces réseau) met en place des rêgles permettant a chacun d'envoyer et de recevoir des données sans collision. Ces regles dépendent de la topologie du réseau et du système de partage du spport physique.

La topologie d'un réseau est son organisation des périphériques qu'il contiens. On peut en différencier deux représentations :

* **Topologie physique** montrant les relations physiques des péripheriques entre eux par des cables
* **Topologie logique** montrant les relations entre les noeuds du réseau et la ménière par laquelle ils communiquent. On represente alors des connexion virtuelles entre les noeuds du réseau.

### Topologies WAN

* **Poit à point** La topologie la plus simple composée d'une connexion permanente entre deux points; Le système n'ayant pas a verifier que l'hote recherché soit bien connecté, leprotocol de transmission peut etre tres simple
* **Point à point logique** Sensiblement la même que le point a point physique sauf que la liaison n'est pas physique mais au travers d'un réseau, ce qui ne change pas la topologie car les deux machines sont spécifiquement connèctés entre elles
* **Hub and Spoke** La version WAN de la topologie LAN en étoile. Un point central conncete un certain nombre de point périphériques.
* **Maillée** Une topologie permettant une haute disponibilité mais impliquant que chacun des points 

![Topologies WAN](img/topologiesWAN.png)

### Topologies LAN

* **Étoile** Chacue périphérique final est relié à un périphérique intermedietre central; Cette topologie présente une facilité de mise en place et d'evolution; elle est donc tres utilisée
* **Étoile étendue** Dans un système étendue, les périphériques intermédières sont reliés entre eux et constituent chacun un point centrale d'un ensemble en étoile
* **Bus** Une topologie ou tout les périphériques sont relés entre eux dans une chaine qui se termine sur des bouchons de terminaison; Les commutateurs ne sont, ici, pas nécéssaires; La topologie en bus etait tres utilisée il y a quelques années pour leur facilité d'installation et d'utilisation
* **Anneau** Chacun des hotes est relié a son voisin, ce qui forme un anneau et ainsi n'on pas besoin d'être terminés; cette topologie est utilisée dans les réseau FDDI (Fiber Distribued Data Interface) et Token Ring.

![Topologies LAN](img/topologiesLAN.png)

Dans chaque réseau la communication peut se faire selon deux types d'organisation : 

* **Communication en mode Semi-Duplex** Utilisé sur les anciens réseaux et les réseaux sans fil, les hotes peuvent communiquer dans les deux sens mais pas en simultané
* **Communication en mode Duplex Integral** Les deux périphériques peuvent converser dans les deux sans simultanement en prenant en compte qu'ils ont toujours l'autorisation de communiquer

Chacun des hotes doit ensuitAccès avec gestion des conflits Accès avec gestion des conflits e savoir quand il peut envoyer des données su rle réseau car une seul trame peut circuler a la fois sur un même réseau. On peut alors mettre en place un **Acces controlé** ou chacun des hotes emet quand c'est son tour. Ce type d'echange etait utilisé dans les réseau token rings mais est peu éfficace. On peut alors utiliser une système de **gestion des conflits** autorisant tout les hotes a emettre a tout moment mais prends des mesure pour éviter les colisisions comme dans le protocol ethernet.

Sur un réseau semi-duplex, on met en place un système de gestion des conflits *CSMA/CD*. dans ce système, chaque carte réseau vérifie avant chaque émission qu'aucune émission n'est deja en cours. L'emission commence sensuite. Comme l'adresse de destination est spécifiée, toutes la mcachines ne possèdant pas cette adresse ne prennent pas en compte la trame. Si une collision viens a se produir, les carte réseau la détecte et envoie un signal avertissant qu'il faut renouveler l'envoie. Une alternative est le système *CSMA/CA* dans lequel, chacun des hotes essayent d'eviter la colision en estimant le temps requis pour transmettre les données. 

## Trame

La couche liaison de données encapsule les données précédemment encapsulés par les autres couches dans une trame composé d'en-têtes, des données et d'une queue de bande. Tout les protocoles de cette couche suivent ce système, seul diffère la taille de ces éléments en fonction de l'environnement. En effet, plus des informations sont successible d'être perdues plus il faut d'informations pour les reconstituer et ainsi de plus grands en-têtes et donc un débit moins important.

L'encapsulation des données par la couche 2 s'appelle le *verouillage de la trame*. Cette trame contiens diverses informations comme montré dans la figure suivante.

![Verouillage de la trame](img/verrtrame.png)

* **Indication de début et de fin** Elles permettent d'identifier le début et la fin de la trame. Tant que la fin n'est pas atteinte, le déstinataire attends d'autres données.
* **Adressage** Le noeud source et de destination
* **Type** Le protocol de couche 3 utilisé dans les données
* **Contrôle** Une zone prévue pour vérifier la qualité du service de réseau et utilisé pour donner la priorité a certains méssages
* **Detection des érreurs** un champ permettant de verifier qu'uncune érreur n'est survenue

Les Trames diffère selon le protocole de couche 2 utilisé en fonction de l'emplacement du réseau et de son étendue. Ainsi on peut retrouver :

* Ethernet
* 802.11 sans fil
* PPP (Point-To-Point protocol)
* HDLC
* FrameRelay