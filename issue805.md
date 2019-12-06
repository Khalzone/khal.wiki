Issue 805: Définir des durées d'évènement par défaut
----------------------------------------------------

## Étude préliminaire à l'implémentation.

La modification soit être fait dans plusieurs fichiers ce que nous alors
détailler ci dessous.

### la configuration

L'idée est de permettre à l'utilisateur de choisir la durée par défaut
des évènements de type `float` (actuellement une heure) et de type
`loc`(actuellement une journée). La fonction nécessitant les paramètres
se trouve dans le fichier `parse_datetime.py`. Dans le code de celle-ci,
on voit bien que les paramètres sont au format `datetime.timedelta`.

```python
def guessrangefstr(daterange, locale, adjust_reasonably=False,
                   default_timedelta_date=dt.timedelta(days=1),
                   default_timedelta_datetime=dt.timedelta(hours=1),
                   ):
```

L'idée serait donc d'ajouter dans le fichier de spécification des éléments
de configuration `settings/khal.spec` deux lignes pour définir les valeurs
par défaut.

Les fichiers à modifier seraient donc : 


 - `settings/khal.spec` pour ajouter les éléments de configuration.
 - `settings/settings.py` pour y ajouter la fonction de validation de nos
     nouveaux paramètres si besoin.

### Modification de la fonction guessrangefstr()

Comme nous l'avons vu plus haut, la fonction à modifier pour prendre en
compte les paramètres demandés. Problèmes cependant : cette fonction
n'as pas accès au dictionnaire reprenant l'ensemble de la configuration,
et ce n'est pas nécessaire à son fonctionnement.

Il va donc falloir rendre donc les paramètres disponibles depuis `_get_cli()`
jusqu'à `guessrangefstr()`.

## Implémentation

### Configuration

Le module Python `ConfigObj` facilite grandement le travail. Rajouter nos
paramètre se fait dans `settings/khal.spec` comme ci-dessous :

```python
# Define the defaut duration for an allday event
default_duration_date = timedelta(default='1d')

# Define the default duration for an event
default_duration_datetime = timedelta(default='1h')
```

 - `default_duration_datetime` définissant la durée par défaut d'un événement 
     au format `timedelta`
 - `default_duration_date` définissant le nombre de jour par défaut d'un 
     événement de type "toute la journée", aussi au format `timedelta`

#### Validation des paramètres

TODO: voir pour créer une fonction pour valider `default_duration_date` afin
que se soir forcément des jours entiers

### Modification des sources

Le dictionnaire de configuration est transmit depuis `cli.new()` à
`new_from_str()`. Lors de la création d'un événement celle-ci appelle
`parse_datetime.eventinfofstr()` mais sans le dictionnaire `conf`
en paramètre.  Il faut dire que ce serait charge inutilement notre
fonction. Nous lui rajoutons donc seulement nos deux paramètres.

De là il suffit de les donner en paramètres de la fonction `guessrangefstr()`
en la modifiant cone suit :

```python
def guessrangefstr(daterange, locale,
                   default_timedelta_date=dt.timedelta(days=1),
                   default_timedelta_datetime=dt.timedelta(hours=1),
                   adjust_reasonably=False,
                   ):
```

