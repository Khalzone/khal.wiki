Issue 805b: Choix de la durée par défaut pour chaque calendrier
---------------------------------------------------------------

Modification de l'issue805 pour permettre de définir des temps par défaut
pour chacun des calendriers définis dans la configuration de khal.

## Implémentation

### Configuration

La première modification concerne le ```khal/settings/khal.spec```. Le réglage
se fait désormais dans la section ```[calendars]```. Le nom des variables reste
le même.

```ini
[calendars]
# Define the defaut duration for an allday event
default_dayevent_duration = timedelta(default='1d')

# Define the default duration for an event
default_event_duration = timedelta(default='1h')
```
### Modification des sources depuis l'issue805

#### build_collection dans khal/cli.py

La configuration des valeurs par défaut étant définie pour chaque calendrier,
l'objet ```khalendar.Collection``` renvoyé par la fonction
```build_collection``` doit contenir les valeurs. La modification porte sur la
boucle qui charge chaque calendrier:

```python
for name, cal in conf['calendars'].items():
  if selection is None or name in selection:
    props[name] = {
      'name': name,
      'path': cal['path'],
      'readonly': cal['readonly'],
      'color': cal['color'],
      'priority': cal['priority'],
      'ctype': cal['type'],
      'default_dayvent_duration': cal['default_dayvent_duration'],
      'default_event_duration': cal['default_event_duration']
    }
```

#### Appel de eventinofstr() dans khal/controllers.py

Lorsque la commande ```new``` est appelée pour ajouter un nouvel évènement,
```parse_datetime.eventinfofstr()``` doit faire appel à la bonne section dans la
configuration, c'est-à-dire à l'option qui est inclue dans la calendrier
sélectionné pour l'ajout d'évènement. Il est déjà passé en paramètre de la
fonction ```new_from_string()``` donc il n'y a plus qu'à le récupérer

```python
def new_from_string(collection, calendar_name, conf, info, location=None,
                    categories=None, repeat=None, until=None, alarms=None,
                    format=None, env=None):
    """construct a new event from a string and add it"""
    info = parse_datetime.eventinfofstr(
        info, conf['locale'],
        conf['calendars'][calendar_name]['default_dayevent_duration'],
        conf['calendars'][calendar_name]['default_event_duration'],
        adjust_reasonably=True, localize=False
    )
```

#### Modification de config_checks() dans khal/settings/utils.py

J'ai remarqué que lors de l'appel de la méthode ```config_checks()```, les
calendriers de ```type = discover``` subissaient un traitement différent.
Ils obtiennent des valeurs par défaut écrites en dur en non pas lues dans le
fichier de configuration. Je n'ai pas bien compris la portée des calendriers
de type ```discover``` pour l'instant mais il me semble intéressant pour
une question de cohérence de définir les valeurs par défaut dans cette
section également.

```python
for vdir in sorted(vdirs_complete):
    calendar = {'path': vdir,
      'color': _get_color_from_vdir(vdir),
      'type': _get_vdir_type(vdir),
      'readonly': False,
      'priority': 10,
      'default_dayevent_duration': '1d',
      'default_event_duration': '1h'
    }
```

## Écriture des tests

### Test de configurations

Le fichier ```tests/settings_test.py``` teste si khal récupère les bons
objets depuis les fichiers de configuration. Deux variables ont été ajoutées
dans le ```khal.spec``` pour chaque durée par défaut, il va donc falloir
adapter certains tests, et même écrire un test afin de savoir si khal
récupère bien les bonnes variables avec les bonnes durées en fonction
des configurations données.

Le commit correspondant est visible
[ici](https://github.com/Khalzone/khal/commit/7c41b71f76808488b623f1a19a273488bfbcd066)

## Parsedatetime

Dans le fichier ```tests/parse_datetime_test.py``` sont écrits les tests
qui concernent toutes les formes différentes qu'est capable de comprendre
**khal** lorsqu'on lui donne des paramètres en ligne de commande, en fonction
de beaucoup d'éléments, notamment:

- Les différents locales
- Si une fin est indiquée à l'évènement ou pas
- Si ce sont des *date* ou des *datetime* indiqués dans la ligne de commande
- etc.

Au début les tests renvoyaient plein d'erreurs, notamment du
au fait que la fonction ```eventinfofrstr()``` attend désormais
les deux paramètres supplémentaires **default_dayevent_duration** et
**default_event_duration**. Les deux paramètres en question ont été
rajoutés avec une valeur par défaut dans l'appel de la fonction des tests.

```python
info = eventinfofstr(' '.join(info), locale,
                         default_dayevent_duration=dt.timedelta(days=1),
                         default_event_duration=dt.timedelta(seconds=3600),
                         adjust_reasonably=True, localize=False)
```


