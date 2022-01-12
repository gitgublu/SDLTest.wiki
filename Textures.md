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
