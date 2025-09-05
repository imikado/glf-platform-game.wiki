# Interface général

<img width="1059" height="614" alt="image" src="https://github.com/user-attachments/assets/081d05c0-b21c-4286-b4ad-68c182cffb81" />

On voit dans menu de gauche 
un arbre d’objets

ON peut remarquer avec l’icone 
À quoi ils correspondent
Mais on va regarder ça en détail après

# zoom sur l'arbre de noeuds

<img width="225" height="360" alt="image" src="https://github.com/user-attachments/assets/31d75a1a-27c9-4f3d-a01f-07701b9f0519" />

**Player**
Le type de noeud ici est characterBody2D: c’est un type d’objet de godot qui gère deja plein de chose pour les personnages en général

Notamment la colission, on y revient juste après

**AnimationPlayer**
Comme son nom l’indique, cet objet va permettre de gérer les differentes animation de la scène, que ce soit de jouer un défilement d’image ou un déplacement d’un objet

**Sprite2D**
C’est l’objet qui gère les images dans Godot, on a plein de propriété qui vont nous permettre ensuite de géré les animations, texture..

**hit/collistionShape2D**
Dans godot on peut avoir des objets zones, et y attacher une forme pour définir son périmètre d’aciton, et ainsi au moment de detecter qu’un autre objet entre dans ce 
Périmètre d’éxecuter du code

**CollissionShape2d**
Je disait sur Player qu’on avait la gestion des collisions intégrées à l’objet racine, ici “characterBody2d”, nommé “Player”
Cet objet représente la forme qui representera la zone de colision pour notre héros

**StateMachine**
On aura un chapitre dédiée dessus, ce qu’on appelle en français une “machine à état”, permet de gerer pas mal de choses en fonction de cet “état/status” du personnage 
à un instant T
On petu lire ici: idle : il fait rien, walking: il marche, use-magic-stick: il utilise sa baguette magique
et en fonction du status à cet instant on va définir ce qu’il a le droit de faire ou non à ces moments là

Mais j’y reviendrais en détail plus tard

# AnimationPlayer
## Intro

<img width="964" height="390" alt="image" src="https://github.com/user-attachments/assets/a3dc29bc-d1f7-409f-8354-5635f62b4d2b" />

En cliquant sur cet objet, on peut voir, en bas un block d'édition de ces animations, on va voir comment elle fonctionne en détail
Pour information, vous avec [ici](https://docs.godotengine.org/fr/4.x/tutorials/animation/introduction.html) la doc officiel de Godot sur animationPlayer,
Dans cette doc je vais juste expliquer ce qui nous interesse dans ce jeu

Dans le menu déroulant vous voyez plusieurs entrées 
- Reset
- idle
- use-magick-stick
- ..
- walking
Elles correspondent aux animations présentes ici pour notre player: attente, marcher, utiliser son baton magique..

On a ici 2 types d'animation: 
- uniquement animation de l'image
- animation de l'image + activation d'une zone de colision pour l'utilisation du baton

## Animation de l'image uniquement
Pour animer notre personnage: donner l'impression qu'il marche par exemple, on utilise une techno éprouvée, celle utilisé par les premiers dessin animée où on enchain des images les unes apres les autres, donnant cette impression d'animation

Pour les jeux vidéos, vous avez peut etre deja entendu parlé de "sprite" ce sont des images contenant plusieurs déclinaison de l'objet animé, ici notre personnage

En selectionnant dans le menu déroulant "walking" vous voyez l'abre des élements concernés par cette animation précisément

<img width="752" height="252" alt="image" src="https://github.com/user-attachments/assets/80f6463a-61d3-49a0-a712-dc3cf007846f" />

Vous voyez que l'objet racine est Sprite2D qui est l'image du personnage
et vous voyez en dessous plusieurs lignes permettant de modifier dans cette timeline le/les propriétés
Sur la sous ligne "texture", cliquer que le petit losance blanc qui est positionnée à la première seconde, et vous verrez dans le paneau de droite, onglet "inspector" 

<img width="477" height="375" alt="image" src="https://github.com/user-attachments/assets/7c2a1656-a540-4793-99b9-2d568503af9e" />

Vous voyez plusieurs éléments:
- Time: pour indiquer à quel seconde on a cette modification de la propriété
- Value: ici , comme on est sur la texture, vous voyez la totalité de l'image utilisée dans ce sprite*
- Easing: pas pertinent ici

>*dans cette image vous voyez que c'est comme j'indiquais avant la meme image en plusieurs déclinaision à plusiuers étapes de l'animation

Cette meme image est un export dans Krita avec le plugin https://github.com/imikado/kritaSpritesheetManager
Il permet d'exporter une animation sous forme de sprite: mettant les déclinaisons les unes à coté des autres, de gauche à droite
Donc ici on indique: on va faire une animation en utilisant tel texture, vous pouvez changer celle ci en glissant une image sur cet icone de texture, ou en cliquant sur la ptite fleche , selectionnant load et choisir l'image .png de votre choix

Ensuite vous avez une ligne "hframes"
Ici, vous n'avez encore qu'une seule valeur modifiée, comme pour texture, et en cliquant sur le ptit losange blanc, vous voyez en valeur 3
on indique que cette image contient 3 animations, il faudra donc la diviser en 3 de taille égales

Enfin vous avez "frame"
La c 'est le cour de cette animation, on va toutes les N secondes décidée de positionner comme un masque sur la Nème partie de l'image
la vous ne voyez pas de losange blanc, mais des ptits carrés représentant justement ce "morceau" de l'animation
et en cliquant sur chaque carré, à droite, dans l'inspecteeur vous verrez 0, puis 1, puis 2.. (en informatique: on commence à compter à partir de zéro)

Vous pouvez tester cette animation avec les boutons en haut de ce bloc: carré pour stopper, triangle pour lecture..
comme ceci vous pouvez déplacer les ptits carrés pour éloigner les changements d'image pour rendre l'animation plus ou moins saccadés/fluide
Ca permet egalement à partir d'un jeu de N déclinaisons de les alterner à son souhait

## Animation de l'image + activation d'une zone de collision

ON a vu précedement la partie animation, selectionnez l'animation "use-magick-stick"
Vous voyez, ça ressemble à la précedente avec une partie en plus concernant l'objet "magickStick"

<img width="547" height="361" alt="image" src="https://github.com/user-attachments/assets/74250e5f-ae8f-43a8-8f8c-ce4093fa05c1" />

En plus d'animer l'image avec une autre image (celle utilisant le baton), on va activer au moment de l'impact une zone pour detecter si on touche un enemi
Vous voyez que l'on a sous 


 


