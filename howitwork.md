Analyse du fonctionnement de khal
---------------------------------

Ce document reprend les différentes investigations pour essayer de comprendre
le fonctionnement du logiciel, que ce soit du point de vue de l'utilisateur
ou du développeur.

## L'écosystème autour de khal

![Schéma des briques logicielles](./imgs/webcal_srv.svg)

Khal a besoin de deux autres éléments pour fonctionner :

 - un serveur de calendrier (au format webcal)
 - un logiciel assurant la synchronisations des élément *'dav'*.

Le schéma ci-dessus reprend les interactions entre ces différents
éléments. Khal assure la mise en cache des événements dans une base
**SQLite** afin d'accélérer le traitement des informations pour l'affichage.

## Analyse du fonctionnement de khal

### La configuration du logiciels

Elle est assurée par [`configobj`][l_configobj], une bibliothèque Python
permettant l'interprétation avancée de fichier de configuration de type
`ini`. Il est par exemple possible de définir un fichier de spécification
définissant précisément les sections, les clefs et les valeurs attendues.

#### Les sources

Tout ce qui a attrait au chargement et à l'interprétation de la configuration se
trouve dans `./source/khal/settings/` :

 - `./source/khal/settings/settings.py` : source permettant le chargement et
     l'interprétation des paramètres de configuration.
 - `./source/khal/settings/khal.spec` : le modèle de configuration.
 - `./source/khal/settings/utils.py` : contient tout un tas de fonctions utiles
     pour tester les valeurs de type particulier données dans le fichier de
     configuration. S'utilise avec un objet de type [`validate`][l_validate].

[l_configobj]:https://configobj.readthedocs.io/en/latest/configobj.html
[l_validate]:https://configobj.readthedocs.io/en/latest/validate.html

### Le cœur du code

Les objets de base de khal sont définis dans le répertoire
`./source/khal/khalendar/`.

#### Le backend SQLite

Afin d'accélérer le fonctionnement du logiciel, notamment la lecture
des évènements, khal intègre les éléments trouvés dans les vdirs
dans une base de données `SQLite`. L'ensemble des fonctions permettant
d'interroger la base ou d'y ajouter des informations sont dans le fichier
`./source/khal/khalendar/ backend.py`.

### Ajout d'un évènement en ligne de commande

Lors d'un ajout d'un évènement en ligne de commande, une suite d'actions
est effectuée par khal. Nous allons tenter de suivre l'enchaînement des
fonctions pour les détailler ici. Voici un exemple de commande valide :

```
khal new -a Personnel 19.10. 8:00 évènement
```
#### Appel de `_get_cli()` via le `__main__` dans le source  `./cli.py`

 - Construit les commandes et les arguments via `click`
 - **@global_options** construit `config`, le chemin du fichier de conf de khal
 - la fonction `cli()` est appelée par défaut
   - `prepare_context()` construit `ctx.obj["conf_path"] = config`
   - `prepare_context()` construit `ctx.obj["conf"]` en appelant 
       `get_conf(config)`. Contient toute la configuration.

#### Appel de `controller.newfromstring()` via `new_func()` (`controller.py`) depuis `_get_cli.new()`

Notre commande `khal new` fait entrer dans la fonction `_get_cli.new()`.

`new_func` (instance de `controller.newfromstring()`) est appelée en passant
en premier paramètre `build_collection()`. Cette fonction retourne une
instance de `khalendar.CalendarCollection` qui contient la collection des
calendriers sélectionnées pour la commande en cours d'exécution, ainsi
que les méthodes pour écrire / mettre à jour / supprimer dans la base de
données et dans les vdirs.

 - `khalendar.CalendarCollection` est le premier argument de `new_func()`
 - Appel de `parse_datetime.eventinfofstr()` (`parse_datetime.py`)
   - Appel de `guessrangefstr()` (`parse_datetime.py`)

Le retour de `parse_datetime.eventinfofstr()` est stocké dans la variable
**info**. Elle contient les informations concernant le nouvel evènement entré en
ligne de commande, parsées et calculées. Par exemple, pour la ligne

```
khal new -a Personnel 19.10. 8:00 évènement
```

la valeur de **info** sera `('19.10.', '8:00', 'évènement')`

## Les tests

Khal est "livré" avec un ensembles de tests afin de vérifier le bon
fonctionnement des différent objets et fonctions du logiciel. Les tests
unitaires sont réalisés avec l'aide de [`pytest`][l_pytest] et les tests
de compatibilités avec [`tox`][l_tox].

[l_pytest]:https://pytest.org/en/latest/
[l_tox]:https://tox.readthedocs.io/en/latest/

### Tox

Il est possible de limiter les tests réalisés par `tox` via la ligne de
commande. On évite de lancer toute la batterie de tests juste pour une
modification mineure, par exemple :

```
tox -e py36 tests/cli_test.py
```

 - `-e` : specifie l'environnement de test, ici Python 3.6 (`py36`)
 - `tests/cli_test.py` spécifie les paramètres passés à pytest lors de son
     invocation par tox. 

### pytest

`pytest` est une bibliothèque Python permettant de réaliser des tests
unitaires. Dans le cas de `khal`, ils se trouvent dans le répertoire `tests/`.

les infos se trouvent dans doc/source/hacking.rst

`pip3 install pytest`

### limiter les tests à exécuter.

pour exécuter l'ensemble des test, il suffit de le lancer à la racine du
dépôt.  Mais il est possible de lancer une batterie de tests en particulier :

```
py.test tests/cli_test.py
```

Il est aussi possible de specifier un test en particulier à l'intérieur
d'un fichier de test en rajoutant le nom de la fonction après le nom du
fichier après `::`. Par exemple

```
py.test tests/cli_test::test_configure_no_vdir
```
