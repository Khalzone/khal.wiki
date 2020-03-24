Changement des couleurs de ikhal à travers le fichier de config
---------------------------------------------------------------

**https://github.com/pimutils/khal/issues/705**

Les schémas de couleurs ne donnent pas satisfaction.

> Colors color theme should be changeable through the color theme.
> This should be easily doable by literal_evaling a string and adding it to
the selected color theme (as urwid iterates over the palette list and later
attributes overwrite earlier ones with the same name).
> Proper documentation might be an issue.

## Traduction

_Les couleurs du theme couleur devraient etre modifiables dans/au travers
du thème de couleur._
_Ceci devrait etre facilement réalisable en plaçant une variable de type
et en l'ajoutant dans le thème désiré._
_(comme urwid itere au-dessus de la liste de la palette et après attribue
par-dessus les précédentes avec le même nom)_
_Une documentation plus propre peut etre une solution_

## Interprétation

Le mainteneur évoque deux points dans cette issue.
Le premier est d'ajouter la possibilité pour l'utilisateur de choisir son thème de couleur via le fichier de configuration.
Le deuxième est de documenter :)

## Contribution 

L'ajout d'un paramètre modifiable par l'utilisateur via l'enrichissement du fichier config est déja une fonctionnalité existante pour d'autres paramètres (chemin des calendriers, format de date ...).
Il s'agit donc de suivre la méthode déja existante au sein du code pour réaliser le travail et c'est pour cette raison que l'issue a été étiquetée "débutant"

Aux options valides du fichier de configuration est associé un dictionnaire.
Seules les informations valides sont récupérées et traitées. (un message d'erreur s'affiche sinon)
Enfin, les valeurs récupérées sont vérifiées par une fonction de la bibliothèque Validator.

Le dictionnaire associé au fichier de configuration est enrichi d'un champ theme 
Le mot theme est associé à une option aux valeurs possibles définies, aussi la fonction is_theme est ajoutée à la bibliothèque utils.py du projet khal afin de vérifier que l'utilisateur a renseigné des valeurs correctes.

La documentation du site est également mise à jour.

## Nota

Nous avons remarqué que les valides des specs des options sont codées 'en dur' dans les fonctions de vérification. 
La question d'aller récupérer ces valeurs directement dans le fichier khal.spec se pose.
Notemment pour faciliter des développements futurs.

