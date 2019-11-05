## Ajout de deux themes de couleur paramétrés par variables
**simply**

Quatre variables permettent de modifier l'ensemble des paramètres existants du theme.
Avec les couleurs **nommées** dans le gestionnaire de fenetre le theme d'ikhal reste donc cohérent avec le thème choisi pour la console.

**colors256**

Le theme colors256 introduit un fonctionnement différent et est pour l'instant destiné à l'utilisation dev.
Quatre variables permettent de modifier l'ensemble des paramètres existants avec un code 256 couleurs.
L'utilisation d'un code 256 couleurs plutot qu'un nom de couleur entraine comportement différent d'urwid.

**Interet du 256colors**

L'utilisation des couleurs nommées rends difficile d'identifier les champs et textes impactés par urwid. Tandis que l'introduction d'un code 256 couleurs le permet car c'est ce code couleur qui est appliqué indépendamment du theme console.
Le theme colors256 est une option destinée à permettre la consolidation de la colorisation aujourd'hui incomplète d'ikhal.