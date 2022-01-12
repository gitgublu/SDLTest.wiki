## Les planètes
Les planètes sont des objets fixes ou non dans l'espace et qui ont la propriété d'avoir une masse et une attraction sur les entités. Le nombre initial de planètes doit, comme les autres objets, être renseigné dans l'entête. Les planètes initialement présentes dans l'espace sont générés par un script qui lit la liste de planètes présente dans votre fichier juste en dessous de la liste des entités.
### Fonctionnement d'une planète
Une planète est en mémoire un groupe de variables qui va être traité tous les tics (normalement 0.1s). Je ne vais pas vous expliquer tout le fonctionnement interne d'une planète SDLTest mais seulement ce qui peut être intéressant. Remarque: Ceci n'est pas essentiel à la création de niveau et peut être passé si cela ne vous intéresse pas. Une planète SDLTest peut être fixe ou en mouvement. Une planète fixe de masse non nul sera traité par le moteur pour ajuster le vecteur de vitesse de chaque entité. Une planète en mouvement est une planète qui est attirée par les autres planètes. Elle peut aussi subir certaines actions normalement réservés aux entités...parce qu'elle est rattaché à une entité! C'est à cela que sert le type planète dans les entités: à rattacher une entité à une planète.
### Créer des planètes dans votre niveau
Une planète est définie par un ensemble de variables qui renseignent le moteur. Commencez la définition des planètes à la suite de celle des entités. La définition d'une planète, comme celle d'une entité, commence par une texture aimée qui correspond à celle que le moteur affichera pour votre planète. Exemple:
1. `1//texture animée...`
2. `2`
3. `2`

La variable suivante est un vecteur qui indique la position initiale de la planète. Exemple:
1. `0//position...`
2. `0`

Ensuite vient une variable indiquant au moteur à partir de quel vitesse une entité entrant en impact avec votre planète explosera.

A la ligne suivante vient la masse de la planète( !cette variable n'est rien d'autre qu'un coefficient de calcul et ne correspond à aucune unité de masse d'aucun système de mesures que ce soit!)

Le paramètre suivent est un binaire (0 pour non, 1 pour oui): il correspond à la réponse à la question "La planète est-elle fixé dans l'espace ou peut elle se mouvoir et être attiré par les autres planètes?"

Ensuite, vous devez renseigner le chemin (relatif à l'exécutable) de la texture qui donnera la forme de la planète et les lieux de collision (souvent une simple copie de la texture de la planète voir le même chemin que cette dernière)

Si vous avez fixé votre planète: *****ARRETEZ VOUS LA pour cette planète*****, sinon, vous devez renseigner un dernier vecteur qui correspond à la vitesse initiale de la planète. Exemple:
1. `10//vitesse:x`
2. `3//vitesse:y`

Ensuite, enchainez sur les autres planètes ou, si vous avez fini, passez aux paramètres de niveau.

### Exemple de planète:
1. `1//texture animée`
2. `2`
3. `2`
4. `0//position`
5. `0`
6. `50//vitesse max avant collision`
8. `600//masse`
9. `0// fixé?(0 donc non)`
10. `planète.bmp//texture de collision`
11. `10//vitesse en x`
12. `3//vitesse en y`

***

* [Retourner à la page principale](https://github.com/gitgublu/SDLTest/wiki)