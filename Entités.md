## Les entités

Les entités constituent tout les objets en mesure de bouger dans l'espace de la carte de votre jeu. Les entités sont crées par un script qui lit la liste d'entités de votre fichier. Comme pour les textures, le nombre d'entités doit être renseigné dans l'entête. La liste d'entité se situe juste après celle des textures. Une entité est définie par plusieurs variables qu'il vous faudra initialiser dans la liste. Tout d'abord une texture animée doit être définie. Elle représente la texture initiale de l'entité. Exemple:
1. `3`
2. `3`
3. `4`

Ensuite, il vous faudra renseigner le type d'entité que vous voulez initialiser:
* 0 pour "autre"
* 1 pour "planète"
* 2 pour "fusée en attente du décollage"
* 3 pour "trophée"
* 4 pour "niveau"
* 5 pour "OVNI agressif"
* 6 pour "boulet laser"

Le paramètre suivant est binaire (0 pour non, 1 pour oui) et indique au moteur si il faut faire correspondre les pressions des flèches à des ajouts de vitesse sur l'entité. Autrement dit, ce paramètre indique si l'entité est dirigée par le joueur ou non.

La ligne d'en dessous indique combien doit ajouter le moteur à la vitesse de l'entité si elle est dirigée par le joueur(elle doit être définie même si l'entité n'est pas dirigée par le joueur)

Deux textures animées suivent si l'entité est conduite par le joueur(mais pas dans le cas contraire). Elle correspondent à la texture qui s'affiche quand les réacteurs sont allumés ou éteints. La 1ère correspond à on et la 2ème à off. Exemple:
1. `1//tex on`
2. `1`
3. `2`
4. `3//tex off`
5. `3`
6. `3`

Le paramètre suivent renseigne l'angle initial de la texture de l'entité.

Les deux suivent sont des vecteurs et consternent respectivement la position et la vitesse. Exemple
1. `300//pos:x`
2. `1400//pos:y`
3. `0//vitesse:x`
4. `0//vitesse:y`

la définition d'entité se termine par une dernière valeur qui est habituellement le niveau de carburent.

### Exemple d'entité
1. `3//texture`
2. `3`
3. `4`
4. `0//type`
5. `1//dirigé par le joueur?(1 donc oui)`
5. `1//incrément de vitesse`
6. `1//texture on`
7. `1`
8. `2`
9. `3//texture off`
10. `3`
11. `3`
12. `100//angle`
13. `300//pos`
14. `1400`
15. `0//vitesse`
16. `0`
17. `100//carburent`