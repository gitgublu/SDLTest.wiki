### Les textures

toutes les textures que vous allez utiliser dans votre niveau (à part les textures spatiales comme celles de l'interface qui sont automatiquement chargés dans un tableau) sont chargés à partir de la liste de texture du niveau. Cette liste comprend autant de chemins qu'indiqué dans l'entête et se situe juste après cette dernière. Voici un exemple:
1. `maplv1.bmp//textures...`
2. `man.bmp`
3. `man-1.bmp`
4. `man-off.bmp`
5. `man-off-1.bmp`
6. ...

Les chemins sont relatifs à l'exécutable et tout fichier se situant dans un dossier nom_du_dossier situé dans le dossier parent de l'exécutable aura pour chemin: nom_du_dossier/nom_du_fichier .