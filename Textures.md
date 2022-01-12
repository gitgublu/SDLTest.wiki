## Les textures
### Dans le fichier de niveau

toutes les textures que vous allez utiliser dans votre niveau (à part les textures spatiales comme celles de l'interface qui sont automatiquement chargés dans un tableau) sont chargés à partir de la liste de texture du niveau. Cette liste comprend autant de chemins qu'indiqué dans l'entête et se situe juste après cette dernière. Voici un exemple:
1. `maplv1.bmp//textures...`
2. `man.bmp`
3. `man-1.bmp`
4. `man-off.bmp`
5. `man-off-1.bmp`
6. ...

Les chemins sont relatifs à l'exécutable et tout fichier se situant dans un dossier nom_du_dossier situé dans le dossier parent de l'exécutable aura pour chemin: nom_du_dossier/nom_du_fichier .

### Textures animées

Les textures animées sont utiliser sur les entités et planètes pour donner une sorte d'impression de mouvement sur pace de l'objet. Elles se composent de 3 valeurs:
* l'index de la texture où commence l'animation (l'index est relatif à la liste de texture. Les textures prennent des index croissants au fur et à mesure que l'on descend dans la liste. ! La première texture prend l'index 0 !).
* L'index initiale de la texture de l'entité l'entité.
* L'index final à partir duquel le moteur revient à la première et recommence.

Par exemple, pour la texture animée:

1. `1`
2. `2`
3. `4`

Le moteur assignera dans l'ordre ces textures à votre entité:

1. 2
2. 3
3. 4
4. 1
5. 2
6. 3
7. et ainsi de suite...

### Créer ses propres textures pour SDLTest

Tout d'abord, il faut savoir que le moteur ne lit que les bitmap (format bmp). Le canal alpha est admis sur toutes les textures. Ensuite, tout dépend de l'objet que vous voulez texturer. Si c'est:
#### Une entité ou une planète:
Pour une texture d'entité/planète, les dimensions sont libres mais:
* Plus votre image prend de pixels, plus elle en prendra dans le jeu.
* Les dimensions habituelles sont de 64X64 pour les entités
#### Une carte:
Sachez tout d'abord que, dans la mesure où vous voulez créer une carte, la transparence est inutile puisqu'il n y a rien derrière la carte. Ensuite les dimensions d'une carte sont tout à fait libres. Or la taille de votre carte est aussi celle de l'arène. Les dimensions définiront donc d'une certaine façon la difficulté du niveau (pour un niveau de types "restez dans l'arène").
#### Une image de début ou fin de niveau:
Si vous voulez créer un tel type d'image, sachez que ces images prennent entièrement la taille de l'écran. Les dimensions sont libres mais si elles sont inférieurs à celles de l'écran, l'image sera étirée. Le canal alpha n'est pas recommandé pour ce type d'image.
#### Tout autre type d'image d'interface:
Il n'est pas recommander de retoucher l'interface. Or si vous désirez le faire quand même, sachez que les dimensions sont restreintes et qu'il vous faudra les respecter. Tout agrandissement sera compensé par un rapetissement à l'écran et réciproquement.