# Issue #705

**[#705](https://github.com/pimutils/khal/issues/705)**

## Situation

Les schémas de couleurs ne donnent pas satisfaction

> Colors color theme should be changeable through the color theme.
> This should be easily doable by literal_evaling a string and adding it to the selected color theme (as urwid iterates over the palette list and later attributes overwrite earlier ones with the same name).
> Proper documentation might be an issue.

Traduction  

_Les couleurs du theme couleur devraient etre modifiables dans/au travers du theme de couleur._
_Ceci devrait etre facilement réalisable en placant une variable de type et en l'ajoutant dans le theme désiré._
_(comme urwid itere au-dessus de la liste de la palette et apres attribue par-dessus les précédentes avec le meme nom)_
_Une documentation plus propre peut etre une solution_

## Contribution envisagée

### Ajout d'un theme incluant des variables en code 256 couleurs

L'idée est d'avoir un theme aux couleurs non influencées par le thème de couleur de la console

![modes couleur](https://cloud.aquilenet.fr/index.php/apps/files_sharing/publicpreview/gAocQQHGx7TKxkB?x=1358&y=314&a=true&file=modes_couleur.jpeg&scalingup=0)

* Avantages
> Possibilité d'identifier les lignes non colorées
> Pouvoir modifier seulement 3 à 4 parametres pour avoir un theme cohérent


* Inconvénient
> Modification de couleur possible uniquement par les sources

* Difficultés
> cohérence avec l'orientation de khal ? (introspection en cours sur une autre rendu graphique que urwid.
> Il existe des parametres non utilisés 
> Pas de retour des mainteneurs au sujet des couleurs.

Un premier proof of concept a été proposé aux mainteneurs plutot que de bouffer du temps dessus.


### Doc

* **khal/settings/khal.spec** définit les themes disponibles dans **khal/ui/colors.py** et désigne celui utilisé par défaut.

* Un nouveau theme  _colors256_ à khal/ui/colors.py en utilisant le [codage xterm](https://jonasjacek.github.io/colors/) compatible avec [urwid](http://urwid.org/) , le moteur de rendu.


**khal/ui/__init__.py** contient  les fonctions apellant urwid ainsi qu'un descriptif en ASCCI-art de l'interface.

Toutefois ce dernier ne permet pas d'identifier tous les composants colorés dans khal/ui/colors.py
Un descriptif plus parlant rendrait le paramétrage plus aisé (ascii art évoqué dans le fil de discussion)

La fonction urwid.WidgetWrap.__init__() permet d'appeler les attibuts. 
En l'enrichissant avec la fonction urwid.AttrMap() on peut appeler la couleur souhaitée :
exemple :
`urwid.WidgetWrap.__init__(self, urwid.AttrMap(self.pile, 'popupbg'))`

### Points durs

Pas mal de modifs sur trois fichiers. Encore des incertitudes sur le code.

Trouver les éléments impactés par les variables dans color.py
* line header
* default_color
* bright
* list
* list focused
* edit focused
* button
* button focused
* weeknumber_right
* weeknumber_left
* alert
* mark
* frame focus
* frame focus color
* frame focus top
* editfc
* editbx
* editcp