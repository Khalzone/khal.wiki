Journal de travail
------------------

## Ajout d'une première fonctionnalité

Nous allons ajouter une première fonctionnalité à `khal` : définir une option
permettant de spécifier la durée par défaut d'un évènement. Cette demande est
présente dans le bugtracker du projet sous le numéro [#805][l_bug805]

La modification soit être fait dans plusieurs fichiers ce que nous alors
détailler ci dessous. 

### la configuration

L'idée est de permetre à l'utilisateur de choisir la durée par défault des
évènements de type `float` (actuellement une heure) et de type
`loc`(actuellement une journée). La fonction nécessitant les paramètres se
trouve dans le fichier `parse_datetime.py`. Dans le code de celle-ci, on voit
bien que les paramètres sont au format `datetime.timedelta` 

```python
def guessrangefstr(daterange, locale, adjust_reasonably=False,
                   default_timedelta_date=dt.timedelta(days=1),
                   default_timedelta_datetime=dt.timedelta(hours=1),
                   ):
```

L'idée serait donc d'ajouter dans le fichier de spécification des éléments de
configuration `settings/khal.spec` deux lignes pour définir les valeurs par
défaut.

Ce pourrait être

```
default_event_duration = "hours=1, minutes=20"
default_allday_duration = 2
```

 - `default_event duration` définissant la durée par défaut d'un événement au
     format `string` devant être validé par une fonction spécifique via un 
     `validator`
 - `default_allday_duration` définissant le nombre de jour par défaut d'un 
     événement de type "toute la journée". C'est un simple nombre entier

Les fichiers à modifier seraient donc : 


 - `settings/khal.spec` pour ajouter les éléments de configuration.
 - `settings/settings.py` pour y ajouter la fonction de validation de
     `default_event_duration`

[l_bug805]:https://github.com/pimutils/khal/issues/805

![test](~/licence/PROJET/modif_duration.jpeg)

## Synchro vdirsyncer

Une piste pour une autre demande de fonctionnalité à `khal` : mettre à jour le
caldav depuis khal.  Demande présente de manière récurrente : [#865][1_bug865]
, [#145][1_bug145] , [#700][1_bug700].

[1_bug865]:https://github.com/pimutils/khal/issues/865
[1_bug145]:https://github.com/pimutils/khal/issues/145
[1_bug700]:https://github.com/pimutils/khal/issues/700
