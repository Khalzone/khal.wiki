Changement des couleurs de ikhal à travers le fichier de config
---------------------------------------------------------------



Ajout de deux themes de couleur 
-------------------------------



ikhal interface text and highlight same color #395
https://github.com/pimutils/khal/issues/395








**[#705](https://github.com/pimutils/khal/issues/705)**

## Situation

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

## Contribution envisagée

### Documentation

Ajouter d'un asciiart pour aider à la compréhension. des parametres de couleurs et leur impact dans ikhal.
* Dans le fichier de configuration pour les utilisateurs.  
* Dans le source colors.py pour les contributeurs.  

### Paramètres pilotés

Création de 3-4 parametres intermédiaires dont la valeur serait pilotée par le fichier de configuration. (cela parait peu interessant de lui demander de modifier les 29 parametres actuels)

### Création de deux nouveaux thèmes

Deux thèmes avec des parametres triés et classés (certains semblent exister en doublon, d'autres ne jamais être utilisés) 

#### Thème user

Ce thème remplace les valeurs nommées des couleurs par les 3-4 parametres indiqués dans le fichier de configuration.

#### Thème 256-colors

ce thème est plus lourdement modifié pour pouvoir transmettre des valeurs 256 couleurs à urwid.
Les quatre variables sont associées à un code 256 couleurs.  
L'utilisation d'un code 256 couleurs plutot qu'un nom de couleur entraine comportement différent d'urwid :
les couleurs définies ne sont pas impactées par le choix de thème de couleur de console.

![](http://pidie.pizzacoca.fr/redmine/attachments/download/229/mode_256couleurs.jpeg)


### Interrogations pour l'instant restées sans réponses.

> cohérence avec l'orientation de khal ? (introspection en cours sur une autre rendu graphique que urwid.
> Il existe des parametres non utilisés 
> Pas de retour des mainteneurs au sujet des couleurs.

Un premier proof of concept a été proposé aux mainteneurs plutot que de bouffer du temps dessus.

### Doc

* **khal/settings/khal.spec** définit les themes disponibles dans
**khal/ui/colors.py** et désigne celui utilisé par défaut.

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

### Points durs

* Pas mal de modifs sur trois fichiers. Encore des incertitudes sur le code.
* Trouver les éléments impactés par les 29 paramètres des thèmes de color.py