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
- Fond d'écran avec personnages ligotés dans un dungeon

**Ce que l’interacteur entend :**
- Musique d'ambiance sombre
- Respiration lente


### Tableau des actions
| Verbe d’action | Condition / contexte | Effet visuel | Effet sonore | Effet interactif |
| -- | -- | -- | -- | -- |
|  Appuie   |   Tout le monde appuie en même temps sur la bouton indiqué  |  La première cinématique se lance   |  Bruit de bip   |  Lancement de la cinématique de début de jeu   |


## Scène #2 : Cinématique de départ

![](../media/image/menu.png)

**Ce que l’interacteur voit :**
- Dungeon sombre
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


## Scène #3 : Jeu multijoueur - Chambre des chutes
 
![](https://img.itch.zone/aW1nLzIyMDY4NjI2LnBuZw==/original/g2F1pB.png)
 
**Ce que l’interacteur voit :**
- Les personnages que les joueurs pilotent sont disposés au quatre coins d'une salle miteuse. Le plancher est composé de tuiles noires et blanches.
- La vie des joueurs est présente lorsque le mini jeu commence mais elle disparait au moment que les joueurs gagnent contrôle de leur personnage.
- Une petite animation en 3 images qui se bouclent est affichée et elle signale aux joueurs qu'ils se serviront de leur joystick dans ce mini-jeu.
- Un compteur de 3 se fait au milieu de l'écran pour signifier que le mini jeu est sur le point de démarer.
 

**Ce que l’interacteur entend :**
- La vibration de la structure dans laquelle les joueurs se trouvent.
- Les bruits causés par les tuiles qui tombent et le bruit de celles-cis qui attérissent.

 
### Tableau des actions
| Verbe d’action | Condition / contexte | Effet visuel | Effet sonore | Effet interactif |
| -- | -- | -- | -- | -- |
|  JoyStick   |   Les joueurs doivent se promener sur les tuiles et ne pas rester immobile sur une tuile tremblante  |  L'écran tremble à chaque fois qu'une tuile tombe  |  Bruits des tuiles tremblantes et son à l'impact suite à la chute de ces tuiles + bruits de pas des personnages   |  Dès que le chronomètre est passé, le jeu s'arrête et les vies apparaissent pour prendre compte de ceux qui ont réussi et ceux qui ont échoués   |


## Scène #4 : Cinématique joueur éliminé

![](https://i.ytimg.com/vi/wYdoUoEOWrs/maxresdefault.jpg)

**Ce que l’interacteur voit :**
- Dungeon sombre
- Personnages ligotés à des chaises
- Bombes avec nombres de vies

**Ce que l’interacteur entend :**
- Musique stridente
- Respiration lente
- Bruit de bip des bombes

### Tableau des automatisations
| Déclenchement | Effet visuel | Effet sonore | Effet interactif |
| -- | -- | -- | -- |
|  Fin du mini jeu & joueur éliminé  |  Personnage perds une vie sur la bombe   |  Musique stridente avec respiration et bruit de bip  |  Aucun   |


## Scène #5 : Menu de victoire / fin
 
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
