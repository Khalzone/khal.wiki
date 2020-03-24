Changement des couleurs de ikhal à travers le fichier de config
---------------------------------------------------------------

**https://github.com/pimutils/khal/issues/705**

Les schémas de couleurs ne donnent pas satisfaction.

> Colors color theme should be changeable through the color theme.
> This should be easily doable by literal_evaling a string and adding it to
the selected color theme (as urwid iterates over the palette list and later
attributes overwrite earlier ones with the same name).
> Proper documentation might be an issue.

Traduction

_Les couleurs du theme couleur devraient etre modifiables dans/au travers
du thème de couleur._
_Ceci devrait etre facilement réalisable en plaçant une variable de type
et en l'ajoutant dans le thème désiré._
_(comme urwid itere au-dessus de la liste de la palette et après attribue
par-dessus les précédentes avec le même nom)_
_Une documentation plus propre peut etre une solution_

## Cheminement 

L'ajout d'un paramètre modifiable par l'utilisateur via l'enrichissement du fichier config est déja une fonctionnalité existante pour d'autres paramètres (chemin des calendriers, format de date ...).
Il s'agit donc de suivre la méthode déja existante au sein du code pour réaliser le travail et c'est pour cette raison que l'issue a été étiquetée "débutant"

Aux options valides du fichier de configuration est associé un dictionnaire.
Seules les informations valides sont récupérées et traitées. (un message d'erreur s'affiche sinon)
Enfin, les valeurs récupérées sont vérifiées par une fonction de la bibliothèque Validator.

Le dictionnaire associé au fichier de configuration est enrichi d'un champ theme 
Le mot theme est associé à une option aux valeurs possibles définies, aussi la fonction is_theme est ajoutée à la bibliothèque utils.py du projet khal afin de vérifier que l'utilisateur a renseigné des valeurs correctes.

La documentation du site est également mise à jour.

## Notes

Les valeurs valides des options sont codées 'en dur' dans les fonctionsd evérification. 
La question de récupérer ces valeurs directement dans le fichier khal.spec se pose pour faciliter des développements futurs.


Le dictionnaire associé au fichier de configuration est enrichi d'un champ theme 
Le mot theme est associé à une option aux valeurs possibles définies tandis que le scouleurs fg* et bg* sont associées à des couleurs.
La fonction de vérification des valeurs existe pour les couleurs mais pas pour le theme, qui la fonctionnalité à apporter.
La fonction is_theme est donc ajoutée à la bibliothèque utils du projet khal.*


Le contenu de ce dictionnaire est vérifié par une fonction de la bibliothèque Validator



### Documentation

Ajouter d'un asciiart pour aider à la compréhension. des parametres de couleurs et leur impact dans ikhal.
* Dans le fichier de configuration pour les utilisateurs.  
* Dans le source colors.py pour les contributeurs.  

### Paramètres intermédiaires

Création de 3-4 parametres intermédiaires dans le fichier de confifuration. (cela ne semble pas pertinent de demander aux utilisateurs s'interresser aux 29 paramètres actuels)

### Création de deux nouveaux thèmes

Deux thèmes avec des paramètres triés et classés (certains semblent être des doublons, d'autres ne jamais être utilisés) 

#### Thème user

Ce thème remplace les valeurs nommées des couleurs par les 3-4 parametres indiqués dans le fichier de configuration.

#### Thème 256-colors

ce thème est plus lourdement modifié pour pouvoir transmettre des valeurs 256 couleurs à urwid.
Les quatre variables sont associées à un code 256 couleurs.  
L'utilisation d'un code 256 couleurs plutot qu'un nom de couleur entraine un comportement différent d'urwid :
les couleurs définies ne sont pas impactées par le choix de thème de couleur de console.
Ce thème a pour avantage de pouvoir piloter finement les couleurs choisies et de pouvoir identifier les champs non colorés.

[[imgs/mode_256couleurs.jpeg]]

### Questions posées

* concernant les parametres apparemment non  utilisés a été posée https://github.com/pimutils/khal/issues/705   
Recherche dans l'historique d'ou viennent ces parametres
git blame khal/ui/colors.py


## Notes de travail en cours

#### Mode 256 couleurs 

* Pas mal de modifs sur trois fichiers. Encore des incertitudes sur le code.
* Trouver les éléments impactés par les 29 paramètres des thèmes de color.py

* **khal/settings/khal.spec** définit les themes disponibles dans **khal/ui/colors.py** et désigne celui utilisé par défaut.

* Un nouveau theme  _colors256_ à khal/ui/colors.py en utilisant le
[codage xterm](https://jonasjacek.github.io/colors/) compatible avec
[urwid](http://urwid.org/) , le moteur de rendu.

**khal/ui/__init__.py** contient  les fonctions apellant urwid ainsi qu'un
descriptif en ASCCI-art de l'interface.

Toutefois ce dernier ne permet pas d'identifier tous les composants colorés
dans khal/ui/colors.py Un descriptif plus parlant rendrait le paramétrage
plus aisé (ascii art évoqué dans le fil de discussion)

La fonction urwid.WidgetWrap.__init__() permet d'appeler les attibuts.
En l'enrichissant avec la fonction urwid.AttrMap() on peut appeler
la couleur souhaitée : exemple : `urwid.WidgetWrap.__init__(self,
urwid.AttrMap(self.pile, 'popupbg'))`


**khal/ui/widget.py**

Dans les classes pour modifier les couleurs

class Choice(urwid.PopUpLauncher):

    234
    urwid.PopUpLauncher.__init__(self, self.button)
    urwid.PopUpLauncher.__init__(self, urwid.AttrMap(self.button, 'alert'))

class ChoiceList(urwid.WidgetWrap):

    urwid.WidgetWrap.__init__(self, urwid.AttrMap(fill, 'popupbg'))
    urwid.WidgetWrap.__init__(self, urwid.AttrMap(fill, 'alert'))

Coquille dans la désignation de la variable de couleur "editfc" ou "edit
focused" ? ne serait-il pas pertinent de n'en utiliser qu'une ?
Question posée au mainteneur.

    395
    - self._original_widget = urwid.AttrMap(EditWidget(*args, **kwargs),
    'edit', 'editf')
    + self._original_widget = urwid.AttrMap(EditWidget(*args, **kwargs),
    'edit', 'edit focused')

#### Sans impact

L'appel des méthodes dans les lignes suivantes ne semble pas avoir d'impact (modification
du parametre de couleur ou introduction de set_attr_map()

**khal/ui/widgets.py**
class ValidatedEdit(urwid.WidgetWrap):

    413 self._original_widget.set_attr_map({None: 'alert'})  # undefined use
    414 self._original_widget.set_focus_map({None: 'alert'}) # undefined use 

 class DurationWidget(urwid.WidgetWrap):

    495 urwid.WidgetWrap.__init__(self, urwid.AttrMap(self.columns,
    'theme color'))

class AlarmsEditor(urwid.WidgetWrap):

    529 urwid.WidgetWrap.__init__(self, urwid.AttrMap(self.columns,
    'theme color'))

class AlarmsEditor(urwid.WidgetWrap):

    547 urwid.WidgetWrap.__init__(self, urwid.AttrMap(self.pile, 'theme
    color'))

class FocusLineBoxWidth(urwid.WidgetDecoration, urwid.WidgetWrap):

    608 urwid.WidgetDecoration.__init__(self, urwid.AttrMap(widget, 'alert-
    for what ?-'))
    609 urwid.WidgetWrap.__init__(self, urwid.AttrMap(self._all, 'for what ?'))

    614 self._all.contents[0] = (self._topline_focus, ('pack- for what ?-',
    None)) 615 inner.contents[0] = (self._vline_focus, ('given- for what ?-',
    1, False)) 616 inner.contents[2] = (self._vline_focus, ('given- for what
    ?-', 1, False)) 617 self._all.contents[2] = (self._bottomline_focus,
    ('pack- for what ?-', None))

class FocusLineBoxColor(urwid.WidgetDecoration, urwid.WidgetWrap):

    - urwid.WidgetWrap.__init__(self, self._all)
    - urwid.WidgetDecoration.__init__(self, widget)
    + urwid.WidgetWrap.__init__(self, urwid.AttrMap(self._all, 'alert'))
    + urwid.WidgetDecoration.__init__(self, urwid.AttrMap(widget, 'alert'))


    659 self._middle.contents[0][0].set_attr_map({None: 'frame focus color'})
    660 self._all.contents[0][0].set_attr_map({None: 'frame focus color'})
    661 self._all.contents[2][0].set_attr_map({None: 'frame focus color'})

    663 self._middle.contents[0][0].set_attr_map({None: 'frame'})
    664 self._all.contents[0][0].set_attr_map({None: 'frame'})
    665 self._all.contents[2][0].set_attr_map({None: 'frame'})

class FocusLineBoxTop(urwid.WidgetDecoration, urwid.WidgetWrap):

    673 
    - urwid.WidgetWrap.__init__(self, self._all)
    + urwid.WidgetWrap.__init__(self, urwid.AttrMap(self._all, 'alert'))
    673
    - urwid.WidgetDecoration.__init__(self, widget)
    + urwid.WidgetDecoration.__init__(self, urwid.AttrMap(widget, 'alert'))