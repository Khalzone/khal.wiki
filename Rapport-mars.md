# Projet ADSILLH 2019/2020 - Rapport de mars

## Choix du projet

Khal a été préféré en raison du langage accessible(python), de sa taille raisonnable, de l'accessibilité des mainteneurs, de sa philosophie (licence libre MIT, non développement pour windows) et de notre interet pour ses fonctionnalites.

**Khal** est un programme de **gestion d'agendas**
en ligne de commande et TUI basé sur les standards de la
[RFC 5545](https://tools.ietf.org/html/rfc5545) (Icalendars).

## Fonctionnalités

**Khal** est capable de:

- Lire et écrire des évènements et des Icalendars dans un dossier.
- Ajouter, modifier et supprimer simplement des évènements, en ligne de
commande et TUI.

**Khal** dépend de la version 3.4 ou supérieure de `python`. Il est
accessible sur la majorité des systèmes d'exploitation à l'exception de
Microsoft Windows.

Les évènements sont enregistrés dans une base de données **SQLite** afin
d'optimiser les traitements.


## Quelques chiffres

- [https://lostpackets.de/khal](https://lostpackets.de/khal)
- [https://github.com/pimutils/khal](https://github.com/pimutils/khal)
- Création du projet en **août 2014**
- Un peu plus de **2000 commits**
- **59 contributeurs**


**Khal** n'est donc pas un très gros projet qui est toutefois développé et
maintenu avec sérieux, rassemblant une communauté restreinte mais active
et fidèle. **Khal** se voit de surcroît être implémenté dans divers
modules pour d'autres logiciels tels que des gestionnaires de bureau ou
barres de tâches.


## Communauté

Khal fait partie de [pimutils](https://pimutils.org),
une petite organisation regroupant actuellement quatre programmeurs et
mainteneurs de projets voués à la gestion d'information personnelle telle
que les contacts, les agendas, les todolists... 

**geier** est le mainteneur principal du projet. Neurophysicien (donc
pas développeur professionnel), il travaille sur le logiciel pendant son
temps libre.

## Ecosystème pimutils

Les programmes faisant partie de **pimutils** n'ont pas les mêmes buts,
mais ont été pensé pour être chacun la pièce d'un écosystème laissant
la maîtrise à l'utilisateur sur ses informations.

![khal dans pimutils](img/pimutils.svg)

### Khal

**Khal**, utilisable de manière autonome dans un environnement local, est aussi
capable de se synchroniser avec des serveurs CalDAV au travers de
[**Vdirsyncer**](https://github.com/pimutils/vdirsyncer).

### Vdirsyncer

**Vdirsyncer** stocke les informations synchronisées dans des
dossiers locaux, au format `.ics` pour les calendiers.

## Tests automatisés

**Khal** est "livré" avec un ensemble de tests, destinés à vérifier le
bon fonctionnement des différents objets et fonctions du logiciel. Les tests
unitaires sont réaliés avec [`pytest`][l_pytest] tandis que les tests de
compatibilité sont réalisés avec [`tox`][l_tox].

[l_pytest]:https://pytest.org/en/latest/
[l_tox]:https://tox.readthedocs.io/en/latest/

# Organisation du travail

## Dépôt git

Une organisation Khalzone a été créée sur Github :
[Khalzone](https://github.com/khalzone) avec des droits mainteneurs équivalents pour chacun.
Nous y avons créé un fork du projet **Khal**. Nos études ont été réalisées sur des branches de cette fourchette et c'est le master qui est proposé en pull request au projet principal.

Lorque nous voulons faire des demandes d'intégration (ou *merge requests*),
nous le faisons via **Khalzone**.

## Outils utilisés

### Git

#### Bisect

`git bisect` est une fonctionnalité de `git` qui permet de découvrir quel commit
a introduit un bug (basée sur une [méthode de dichotomie](https://fr.wikipedia.org/wiki/M%C3%A9thode_de_dichotomie))

### Debug Python

Utiliser pdb / ipdb

#### ipython

#### pdb

pdb permet de debugger plus facilement son programme Python, il permet de faire
facilement de l'introspection, du pas à pas etc.

Les commandes

Une fois le point d'arrêt atteint, il est possible de réaliser plusieurs
actions via des commandes.

Commande générales

- `help`(`h`) : afficher l'aide

Pile d'exécution

- `where` (`w`) : affiche la pile d'exécution
- `list` (`l`) : affiche les lignes entourant l'instruction en cours. Il est
possible d'afficher une liste plus longue avec `ll`. Il est aussi possible
de spécifier les lignes du fichier courant à afficher avec la commande
`list <ligne_debut>,<lignes_fin)`
- `up` (`u`) : remonte dans le contexte parent
- `down` (`d`) : descend dans le contexte enfant

Contrôle d'exécution

- `continue` (`c`) : continue l'execution normale du programme jusqu'au
prochain point d'arrêt.
- `next` (`n`) : continue l'exécution jusqu'à la prochaine ligne de la
fonction courante.
- `step` (`s`) : continue l'exécution jusqu'à prochaine instruction.
Contrairement à `step`, `next` s'arrête après le retour de la fonction
appelée.
- `return` (`r`) : continue l'exécution jusqu'à la prochaine exécution `return`

Une documentation plus complète est disponible
[ici](https://docs.python.org/3/library/pdb.html) en Anglais
Modifier cette section
Pudb

Il existe aussi [pudb](https://pypi.org/project/pudb/) qui tourne ... avec urwid \o/

Taper *?* pour avoir les infos sur les commandes

`import pudb ; pu.db # pu.db est le breakpoint`

## Documentation

Nous avons également créé un [wiki](https://github.com/khalzone/khal/wiki)
sur notre dépôt. Il permet à chacun de documenter ses avancées et de
centraliser les informations lorsque l'un d'entre nous a besoin de s'y
référer.


## Échanges

Ce sont les mails, la messagerie instantanée via un canal Discord et les heures de projet qui ont servi de medias d'échanges.

# Contributions au projet **Khal**

Dans le reste du document, nous pourrons utiliser le mot anglais
**issue**. C'est un terme générique qui n'a pas de traduction équivalente
en français mais qui peut regrouper diverses formes de retours d'expériences
faits par des utilisateurs à la communauté autour du logiciel. (Rapports
de bugs, demandes d'ajout de fonctionnalité,...)

### Légende des contributions

| Code fonctionnel | Passe les tests | Demande d'intégration effectuée | Demande Acceptée! |
|:----------------:|:---------------:|:-------------------------------:|:-----------------:|
|![](img/bk_star.svg){width=20px}|![](img/be_star.svg){width=20px}|![](img/be_star.svg){width=20px}|![](img/gn_star.svg){width=20px}|

### Liste des contributions en cours

| Issue | Objet | Avancée |
|-------|-------|---------|
| #805 | Durée d'évènement par défaut | ![](img/bk_star.svg){width=20px}![](img/be_star.svg){width=20px}![](img/be_star.svg){width=20px}![](img/gn_star.svg){width=20px}|
| #805b | Durée d'évènement par défaut, différente pour chaque agenda |![](img/bk_star.svg){width=20px}![](img/be_star.svg){width=20px} | [](img/gn_star.svg){width=20px}|
| #809 | Affichage et format de dates dans le agenda | ![](img/bk_star.svg){width=20px}![](img/be_star.svg){width=20px} | [](img/gn_star.svg)|
| #860 | Tests unitaires générant des erreurs alétoires sous ArchLinux | |
| #876 | Erreur "Cannot find timezone" à l'importation d'évènements | |
| #395 - #633 - #705 | Gestion des couleurs | |

[l_805]:https://github.com/pimutils/khal/issues/805
[l_809]:https://github.com/pimutils/khal/issues/809
[l_860]:https://github.com/pimutils/khal/issues/860
[l_876]:https://github.com/pimutils/khal/issues/876
[l_395]:https://github.com/pimutils/khal/issues/395
[l_633]:https://github.com/pimutils/khal/issues/633
[l_705]:https://github.com/pimutils/khal/issues/705

[w_805]:https://github.com/khalzone/khal/wiki/issue805
[w_805b]:https://github.com/khalzone/khal/wiki/issue805b
[w_809]:https://github.com/khalzone/khal/wiki/Issue-809
[w_860]:https://github.com/khalzone/khal/wiki/issue860
[w_876]:https://github.com/khalzone/khal/wiki/issue876
[w_395-633]:https://github.com/Khalzone/khal/wiki/issue-395-&-633
[w_705]:https://github.com/khalzone/khal/wiki/issue-705

## Issue 805: Durée d'un évènement par défaut

- [Issue][l_805]
- [Wiki][w_805]

Nous avons commencé par travailler tous ensemble sur une [demande
d'ajout](https://github.com/pimutils/khal/issues/805) de fonctionnalité:
définir des durées d'évènement par défaut.

### Situation de départ

Il existe deux types d'évènements dans khal (mais c'est aussi le cas pour
de nombreux autres systèmes de gestion d'évènements par agenda):

| Type d'évènement | Type de la variable représentant le début et la fin | Valeur par défaut |
|------------------|-----------------------------------------------------|-------------------|
| Avec horaires | `datetime` | 1 heure |
| Sans horaire (seulement des jours) | `date` | 1 jour |

L'idée est donc de fournir aux utilisateurs un moyen de régler eux-mêmes
cette valeur, via le fichier de configuration de **khal**.

### Modifications

Il a donc fallu faire les modifications nécessaires pour permettre l'ajout des
deux options nécessaires dans le fichier de configuration. Ce sont leur valeur
respective qui sera prise lors de la création d'un nouvel évènement, dans le cas
où la durée n'est pas précisée lors de la commande.

```bash
# ~/.config/khal/config

[default]
default_event_duration = '1h30m'
default_day_event_duration = '3d'
```

### État de la modification

La demande de fusion a été validée par le mainteneur principal du projet
khal le **9 novembre 2019**.

### Remarques

Nous avons tous travaillé sur cette première implémentation, ce qui nous
a permis de nous connaître, d'échanger et de découvrir le logiciel tous
ensemble.

Les modifications qui suivent sont le résultat de tâches que nous nous
sommes attribuées de façon plus personnelle, tout en restant en lien et
en communication globale.

## Issue 805b: Durée par défaut d'un évènement, pour chaque agenda

- [Issue][l_805]
- [Wiki][w_805b]

Pour l'instant, la durée des évènements par défaut est définissable
pour l'ensemble de la configuration. Mais **khal** étant destiné à gérer
plusieurs agendas, il nous semble pertinent de pouvoir définir une durée
par défaut pouvant être différente pour chaque agenda.

### Modifications

Il a fallu faire en sorte que les définitions de durée par défaut se
fassent désormais dans la partie qui correspond à chaque agenda et non
plus dans les valeurs par défaut du programme.

```bash
# ~/.config/khal/config

[calendars]

  [[perso]]
  path = ~/.local/share/calendars/perso/
  color = dark green
  default_event_duration = '2h'
  default_dayevent_duration = '3d'

  [[adsillh]]
  path = ~/.local/share/calendars/adsillh/
  color = brown
  default_event_duration = '1h30m'
```

### État de la modification

Le code est fonctionnel, les tests ont été écrits et la fonctionnalité
les passe tous. Il nous reste cependant à restreindre la définition des
durées de journée par défaut à un nombre de jours uniquement, avant de
proposer la fusion.

## Issue 809: Affichage et formats des dates

- [Issue][l_809]
- [Wiki][w_809]

### Objectif

Ajout d'une fonctionnalité permettant de modifier le format de la date
affichée, notamment pour les chiffres: `1, 2, 3 ...` -> `01, 02, 03 ...`

### Modifications

Nous avons du modifier la valeur par défaut inscrite dans le code source que
prend le caractère qui précède un chiffre dans l'afficahge du calendrier (en
l'occurence ici, un espace).

Désormais, les chiffres s'affichent comme voulu.

```bash
      lu ma me je ve sa di     No events
nov.  28 29 30 31 01 02 03     
      04 05 06 07 08 09 10     
      11 12 13 14 15 16 17     
      18 19 20 21 22 23 24  
```

Une fonction a été ajoutée pour définir un caractère personnalisé dans
le fichier de configuration.

### État de la modification

Le code et les tests sont fonctionnels. La demande d'intégration sera
effectuée prochainement.

## Issue 860: Erreurs aléatoires lors des tests sous ArchLinux

- [Issue][l_860]
- [Wiki][w_860]

Sur une de nos machines, il est impossible de lancer les tests unitaires car
ils génèrent des erreurs aléatoires d'une fois sur l'autre.  L'erreur a
déjà été reportée précédemment dans le projet **khal**.

### Modification

Nous en sommes à la reproduction du bug. Nous testons des environnements
différents pour lancer les tests, via des conteneurs `docker` et des
`Dockerfile` adaptés. Nous testons à la fois des distributions et des
méthodes de construction du logiciel différentes (gestionnaire de paquet
de la distribution, gestionnaire de bibliothèques python `pip`, installation
depuis les sources).

### État de la modification

Le bug n'a toujours pas été reproduit à l'heure actuelle.

## Issue 876: "Cannot find timezone" à l'import d'évènement

- [Issue][l_876]
- [Wiki][w_876]

Lors de l'importation d'un fichier `.ics` avec un champ `TZID` ayant comme valeur
`New Zealand Standard Time`, un message de type `warning` apparaît.

### Reproduction

Nous avons repdroduit le bug en créant un fihchier `.ics` à importer avec une
timezone `TZID:New Zealand Standard Time`.

### Identification

Le problème ne vient pas du code à proprement parlé, mais du format des
fuseaux horaires. Il s'avère qu'il existe deux formats de base de données:

- le premier utilisé par Microsoft Windows
- le second appelé Olson sous le format `<Continent>/<Ville>`

**New Zealand Standard Time** est la version Olson de **Pacific/Auckland**.
Dans la bibliothèque python `icalendar`, nous avons trouvé un objet
`windows_to_olson` permettant de retrouver le fuseau horaire au format Olson
depuis son nom au format "Windows".

### Modifications

Il reste encore à implémenter l'utilisation de cet objet dans le code de
**khal** afin de corriger le bug.

## Issues 395, 633 et 705: Gestion des couleurs

- Issues:
  - [395][l_395]
  - [633][l_633]
  - [705][l_705]
- Wiki:
  - [395 & 633][w_395-633]
  - [705][w_705]

Pour certaines configurations, la gestion des couleurs par le moteur de rendu en console urwid provoque des incohérences d'affichage qui rendent l'utilisation de ikhal , l'interface de gestion d'évènements interactive pénible voire impossible (texte et fond de couleurs très proches).  



### Modifications

1. Une première approche souhaitée par des utilisateurs est de corriger la couleur codée par défaut dans les source, ce que nous avons soumis en requête.    
1. Une autre possibilité, plus pérenne est proposée par le mainteneur est de rendre possible le réglage des couleurs par le fichier de configuration avec la création de paramètres intermédiaires (seulement 3 ou 4 au lieu des 29 actuels) et d'un nouveau thème de couleur.    
1. Compatible avec les deux premières possibilité, une option est de proposer une gestion des couleurs par code décimal, ce qui aurait pour conséquence un comportement différent de urwid qui ne se réfèrerait plus aux thèmes de console utilisateur mais au code couleur (cf schéma). Un thème de couleur spécifique serait alors utilisé.

![Mode 256 couleurs](img/mode_256couleurs.jpeg)

# Travail à venir

Pour la suite, nous pensons continuer de travailler sur les améliorations
en cours. Si les choses avancent de façon positive, nous pensons également
nous pencher sur une modification qui demanderait un travail plus conséquent:

[https://github.com/pimutils/khal/issues/865](https://github.com/pimutils/khal/issues/865)

Proposer une intégration de la synchronisation des agendas `vdirsyncer`
directement dans **Khal**.
