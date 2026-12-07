# Scénario

Cette section présente le scénario de l’interactivité du projet.


<!-- Pour chaque étape/scène : une image avec du texte descriptif et une explication de la transition -->

<!--
Éléments du scénarimage
Séquence visuelle
Chaque scène ou séquence du scénarimage doit être clairement illustrée, montrant les éléments visuels qui seront projetés ou affichés. Cette séquence visuelle peut inclure des captures d'écran, des croquis ou des rendus 3D, en fonction des besoins du projet.

Points d'interaction
Le scénarimage dans un cadre interactif inclut les moments où l'utilisateur interagit avec l'installation. Ces points d’interaction doivent être représentés graphiquement pour indiquer comment et quand l’utilisateur influencera la progression du récit ou des effets visuels et sonores.

Évolution du récit
Comme pour le scénario narratif, le scénarimage doit montrer la progression de l’histoire ou de l’expérience au fil des interactions. Il permet de visualiser comment l’installation évolue en fonction des actions de l'utilisateur, avec des embranchements possibles selon ses choix.

Retour visuel et sensoriel
Le scénarimage doit inclure des annotations ou des visuels montrant les réponses visuelles, sonores ou tactiles à chaque interaction. Cela peut inclure des changements d’éclairage, des transitions vidéo, ou des effets sonores qui réagissent aux actions de l’utilisateur.
-->


## Scène #1 : Menu de départ

![](https://th.bing.com/th/id/R.1d79fb07247d6bb2942c22e20301742a?rik=cyr%2fBCiFzamcnQ&riu=http%3a%2f%2fassets2.ignimgs.com%2f2014%2f10%2f30%2fmausoleum-trappng-7f5ff1.png&ehk=%2bQC4yZGjptom6hCrKhrelW1zxC8SphVyDQVEACoRdX8%3d&risl=&pid=ImgRaw&r=0)

**Ce que l’interacteur voit :**
- Titre du projet
- Indication du bouton à appuyer
- Fond d'écran avec personnages ligotés dans un donjon

**Ce que l’interacteur entend :**
- Musique d'ambiance sombre
- Respiration lente


### Tableau des actions
| Verbe d’action | Condition / contexte | Effet visuel | Effet sonore | Effet interactif |
| -- | -- | -- | -- | -- |
|  Tout le monde appuie en même temps sur la bouton indiqué   |  Le menu attends que les joueurs appuient sur un bouton simulatanément pour commencer les jeux  |  La demande d'entrée de controle disparait et l'écran fade au noir   |  Bruit lourd et grave, bruits de chaines, bip des bombes crescendo jusqu'à arrêter lorsque l'écran est complètement noir   |  Unity charge un mini-jeu aléatoire d'une liste   |


## Scène #2 : Cinématique de départ

![](../media/image/image_main-menu.png)

**Ce que l’interacteur voit :**
- Donjon sombre
- Personnages ligotés à des chaises
- Bombes avec nombres de vies

**Ce que l’interacteur entend :**
- Musique stridente
- Respiration
- Cri

### Tableau des automatisations
| Déclenchement | Effet visuel | Effet sonore | Effet interactif |
| -- | -- | -- | -- |
|  Aucun (possibilitée d'appuyer sur un bouton précis pour sauter la cinematique)  |  Animation des personnages ligotés avec bombe   |  Musique stridente avec cri et respiration   | Lancement du premier mini jeu |


## Scène #3 : Chambre des chutes (Mini jeu)
 
![](https://img.itch.zone/aW1nLzIyMDY4NjI2LnBuZw==/original/g2F1pB.png)

**Ce que l’interacteur voit :**
- Les personnages que les joueurs pilotent sont disposés au quatre coins d'une salle miteuse. Le plancher est composé de tuiles noires et blanches.
- La caméra est commune et positionnée en perspective du niveau comme l'image illustré au dessus.
- La vie des joueurs est présente lorsque le mini jeu commence mais elle disparait au moment que les joueurs gagnent contrôle de leur personnage.
- Une petite animation en 3 images qui se bouclent est affichée et elle signale aux joueurs qu'ils se serviront de leur joystick dans ce mini-jeu.
- Un compteur de 3 se fait au milieu de l'écran pour signifier que le mini jeu est sur le point de démarer.


**Ce que l’interacteur entend :**
- Les bruits de pas sur les tuiles que les personnage des joueurs produisent.
- Le grondement des tuiles tout juste avant qu'elles tombent.
- Le bruit des tuiles lorsqu'elles touchent le sol très bas hors de l'écran (5 secondes après qu'elles soient tombées)

### Tableau des actions
| Verbe d’action | Condition / contexte | Effet visuel | Effet sonore | Effet interactif |
| -- | -- | -- | -- | -- |
|  Poussage et Tirage du *joystick*   |  Les joueurs doivent guider leur personnages sur les tuiles qui ne tremblent pas  |  Les personnages se déplacent en fontion des entrés de *joystick*   |  Bruits de pas des personnages qui courent d'une tuile à l'autre   |  Les joueurs qui échouent perdent automatiquement une vie sur leur compteur de vie au coin de l'écran   |
| Appui de la gachette droite | Le joueur peut pousser devant soit (les autres joueurs) | Un joueur qui pousse devant lui crée un petite zone d'effet très visible dans laquelle le modèle 3D tends ses bras | bruit de vent si le joueur qui pousse pousse dans le vide. Bruit de coup de poing cartoon si le joueur connecte sa zone à un autre joueur | le personnage du joueur poussé prends un recul considérable vers la direction poussée |

### Tableau des automatisations
| Déclenchement | Effet visuel | Effet sonore | Effet interactif |
| -- | -- | -- | -- |
|  Le début du mini jeu est déclenché après un décompte sur 3  |  Un décompte de 30 secondes au haut de l'écran   |  Son du compteur à chaque seconde qui s'écoule. Chaque tuile qui tombe doit trembler avant de tomber et ces deux événements font un bruit différent   | Le jeu fige à la fin du compteur et les vies restantes des personnages s'agrandissent pour nous montrer le changement si il a eu lieu. Ensuite, le prochain mini-jeu est lancé. |



## Scène #4 : Cinématique joueur éliminé

![](https://i.ytimg.com/vi/wYdoUoEOWrs/maxresdefault.jpg)

**Ce que l’interacteur voit :**
- Donjon sombre
- Personnages ligotés à des chaises
- Bombes avec nombres de vies

**Ce que l’interacteur entend :**
- Musique stridente
- Respiration lente
- Bruit de bip des bombes

### Tableau des automatisations
| Déclenchement | Effet visuel | Effet sonore | Effet interactif |
| -- | -- | -- | -- |
|  Fin du mini jeu & joueur éliminé  |  Personnage perds une vie sur la bombe   |  Musique stridente avec respiration et bruit de bip  |  Le joueur concerné est illiminé du jeu   |


## Scène #5 : Exploration donjon (Mini jeu)
![](https://img.freepik.com/photos-premium/murs-donjon-medieval-briques-pierre-torches-murs-portes-prison_159446-1628.jpg)
 
**Ce que l’interacteur voit :**
- L'écran est coupé en deux moitiés. Dans chaques ce trouvent un personnage au centre sur lequel la caméra est collée.
- Donjon sombre (On ne peut pas voir l'entièreté de la carte)
- Personnages avec bombes
- Qu'une très petite partie de l'écran est éclairée.
- Les personnages ont tous une petite lanterne qui illumine leurs allentours
- Les joueurs peuvent trouver des torches murales éteintes qu'ils peuvent allumer à la colision avec leur torche.
- Le compteur de temps est invisible dans ce mini jeu mais il utilise le même son que celui dans les autres mini jeux. Le joueur peut donc comprendre qu'il est tout de même appliqué mais il ne peut pas garder un oeil sur celui-ci. Il ne s'affiche qu'au début du mini jeu, son oppacité descend drastiquement après 5 secondes du départ du mini jeu.

**Ce que l’interacteur entend :**
- Bruits de courant d'air et bruits sourds
- Bruit de pas et respiration forte des personnages
- Un décompte qui indique aux joueurs le temps restant au mini jeu


### Tableau des actions
| Verbe d’action | Condition / contexte | Effet visuel | Effet sonore | Effet interactif |
| -- | -- | -- | -- | -- |
|  Pousse le JoyStick   |   Les joueurs se déplacent dans le donjon  |  Nous voyons le joueur bouger de gauche à droite  |  Bruits de pas   |  Le joueur découvre la zone dans laquelle son personnage se trouve.  |
|  Appuie sur le boutton *A*   |   Le personnage du joueur saute  |  Nous voyons le personnage sauter  |  Bruit de pas au saut et bruit de pas à l'attérissage   |  Le joueur progresse dans le niveau. Il peut aussi allumer des torches de cette manière.  |

### Tableau des automatisations
| Déclenchement | Effet visuel | Effet sonore | Effet interactif |
| -- | -- | -- | -- |
|  Début du mini jeu.  |  Un titre au milieu de l'écran indique "*TROUVEZ LES SORTIES*".  |  Décompte qui résonne de plus en plus.  |  Les joueurs peuvent commencer le mini jeu.   |



## Scène #6 : Menu de victoire / fin
 
![](https://t3.ftcdn.net/jpg/00/67/34/76/360_F_67347634_LYka8WgzyCQouxW17GS1wklXlnZcGDiR.jpg)

**Ce que l’interacteur voit :**
- Le personnage du vainceur qui traverse une porte vers de la lumière.
- Tableau de score, liste de mini-jeux et liste d'événements passés durant la partie (Pertes des vies + défaites des perdants).
- Une indication d'appuyer un bouton clignote légèrement au bas de l'écran.
- Lorsque le joueur appuies sur un bouton, l'écran s'illumine en blanc pour faire sa transition vers le menu de départ.

**Ce que l’interacteur entend :**
- Le chant des oiseaux.
- Le grincement de la porte qui balotte un peu.

### Tableau des actions
| Verbe d’action | Condition / contexte | Effet visuel | Effet sonore | Effet interactif |
| -- | -- | -- | -- | -- |
|  Appuie   |   Le joueur vainceur doit appuyer sur un boutton pour recommencer le jeu  |  L'écran devient de plus en plus blanc jusqu'à revenir au menu de départ   |  Chants en coeur qui montent en crescendo   |  Unity charge la scène de départ et l'affiche dès que la transition se termine   |