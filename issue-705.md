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

### Ajout d'un theme 

Pour terminaux 256 couleurs afin d'avoir une maitrise plus fine des couleurs souhaitées

* **khal/settings/khal.spec** défini les themes disponibles dans **khal/ui/colors.py** et désigne celui utilisé par défaut.

* Un nouveau theme  _colors256_ est ajouté à khal/ui/colors.py en utilisant le [codage xterm](https://jonasjacek.github.io/colors/) compatible avec [urwid](http://urwid.org/) , le moteur de rendu.

### Documentation

**khal/ui/__init__.py** contient  les fonctions apellant urwid ainsi qu'un descriptif en ASCCI-art de l'interface.

Toutefois ce dernier ne permet pas d'identifier tous les composants colorés dans khal/ui/colors.py
Un descriptif plus parlant rendrait le paramétrage plus aisé (en attendant l'apparition de variables de couleurs ?)

   +--ClassicView(Pane)---------------------------------------+
   |                                                          |
   | +-CalendarWidget--+ +----EventColumn-------------------+ |
   | |                 | |                                  | |
   | |                 | | +-DListBox---------------------+ | |
   | |                 | | |                              | | |
   | |                 | | | +-DayWalker----------------+ | | |
   | |                 | | | |                          | | | |
   | |                 | | | | +-BoxAdapter-----------+ | | | |
   | |                 | | | | |                      | | | | |
   | |                 | | | | | +-DateListBox------+ | | | | |
   | |                 | | | | | | DateHeader       | | | | | |
   | |                 | | | | | | U_Event          | | | | | |
   | |                 | | | | | |  ...             | | | | | |
   | |                 | | | | | | U_Event          | | | | | |
   | |                 | | | | | +------------------+ | | | | |
   | |                 | | | | +----------------------+ | | | |
   | |                 | | | |       ...                | | | |
   | |                 | | | | +-BoxAdapter-----------+ | | | |
   | |                 | | | | |                      | | | | |
   | |                 | | | | | +-DateListBox------+ | | | | |
   | |                 | | | | | | DateHeader       | | | | | |
   | |                 | | | | | | U_Event          | | | | | |
   | |                 | | | | | |  ...             | | | | | |
   | |                 | | | | | | U_Event          | | | | | |
   | |                 | | | | | +------------------+ | | | | |
   | |                 | | | | +----------------------+ | | | |
   | |                 | | | +--------------------------+ | | |
   | |                 | | +------------------------------+ | |
   | +-----------------+ +----------------------------------+ |
   +----------------------------------------------------------+
