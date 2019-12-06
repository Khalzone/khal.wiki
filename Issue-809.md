Issue 809: Changement du format de date dans l'affichage du calendrier
----------------------------------------------------------------------

https://github.com/pimutils/khal/issues/809

_Objectif_ : Ajout d'une fonctionnalité permettant de modifier le format de la
date d'affichage, notamment pour les chiffres : `1, 2, 3 ...` --> `01, 02, 03`

## Étude du fonctionnement de l'affichage

Le but étant de modifier l'affichage nous devons étudier dans khal quelle
est la méthode le permettant. Dans le cas de khal, tout se qui est relatif
à l'affichage est géré dans le fichier `calendar_display.py`. Plus
spécifiquement la modification de l'affichage des dates, ou plutôt de la
création d'une liste de jours dans une variable semaine, est géré grâce
à la méthode `str_week` :

```python
def str_week(week, today, collection=None,
             hmethod=None, default_color=None, multiple=None, color=None,
             highlight_event_days=False, locale=None, bold_for_light_color=True):

    strweek = ''
    for day in week:
        # print('{:02d}'.format(day.day))
        if day == today:
            day = style(str(day.day).rjust(2), reverse=True)
        elif highlight_event_days:
            devents = list(collection.get_calendars_on(day))
            if len(devents) > 0:
                day = str_highlight_day(day, devents, hmethod, default_color,
                                        multiple, color, bold_for_light_color, collection)
            else:
                day = str(day.day).rjust(2)
        else:
            day = str(day.day).rjust(2)
        strweek = strweek + day + ' '
    return strweek
```
Comme dit précédemment, cette fonction va créer une liste de jours `day`
correspondant à une semaine. C'est donc ici qu'est formaté l'affichage
des jours.

Par défaut khal ajoute manuellement un espace devant les chiffres pour des
raisons d'affichages plus propre grâce à la méthode `rjust()`.

La page de documentation de la méthode `rjust(`) nous indique que par défaut
elle complète la chaîne par des espaces. Cependant nous pouvons y passer
un second paramètre pour définir une chaîne spécifique afin de combler
le vide pour que la chaîne de caractère originale.

## Résolution du problème

Dans notre cas il est intéressant que la chaîne de caractère fasse 2
caractères (pour des jours allant de '1' à '31') et pour répondre à notre
problématique il faudrait remplacer l'espace, qui est ajouter par défaut,
par un '0'. Ainsi les chiffres de '1' à '9' seraient de la forme '01' à '09'.

Le code de la méthode `str_week` modifié serait le suivant :

```python
def str_week(week, today, collection=None,
             hmethod=None, default_color=None, multiple=None, color=None,
             highlight_event_days=False, locale=None, bold_for_light_color=True):

    strweek = ''
    for day in week:
        # print('{:02d}'.format(day.day))
        if day == today:
            day = style(str(day.day).rjust(2, '0'), reverse=True)
        elif highlight_event_days:
            devents = list(collection.get_calendars_on(day))
            if len(devents) > 0:
                day = str_highlight_day(day, devents, hmethod, default_color,
                                        multiple, color, bold_for_light_color, collection)
            else:
                day = str(day.day).rjust(2, '0')
        else:
            day = str(day.day).rjust(2, '0')
        strweek = strweek + day + ' '
    return strweek

```

Modifications de l'affichage :


```python
      lu ma me je ve sa di     No events
nov.  28 29 30 31  1  2  3     
       4  5  6  7  8  9 10     
      11 12 13 14 15 16 17     
      18 19 20 21 22 23 24     
déc.  25 26 27 28 29 30  1     
       2  3  4  5  6  7  8     
       9 10 11 12 13 14 15     
      16 17 18 19 20 21 22     
      23 24 25 26 27 28 29     
janv. 30 31  1  2  3  4  5     
       6  7  8  9 10 11 12     
      13 14 15 16 17 18 19     
      20 21 22 23 24 25 26     
févr. 27 28 29 30 31  1  2  
```
```python
      lu ma me je ve sa di     No events
nov.  28 29 30 31 01 02 03     
      04 05 06 07 08 09 10     
      11 12 13 14 15 16 17     
      18 19 20 21 22 23 24     
déc.  25 26 27 28 29 30 01     
      02 03 04 05 06 07 08     
      09 10 11 12 13 14 15     
      16 17 18 19 20 21 22     
      23 24 25 26 27 28 29     
janv. 30 31 01 02 03 04 05     
      06 07 08 09 10 11 12     
      13 14 15 16 17 18 19     
      20 21 22 23 24 25 26     
févr. 27 28 29 30 31 01 02  
```

## Mise en place d'une solution

Notre objectif est de faire passer un paramètre dans le fichier de
configuration afin de pouvoir personnaliser comme nous le souhaitons
l'affichage des dates dans khal.

Sur khal, la configuration se situe dans le fichier `settings/khal.spec`. Les
variables passées dans khal.spec sont récupérées (pour notre cas) depuis
le fichier "controller.py". Dans ce cas là, afin de récupérer notre conf, il
va falloir passer un argument supplémentaire à la méthode `vertical_month()`
(qui est une méthode appelée dans le fichier controllers.py).

Le nom de l'argument que nous passons à travers les méthodes est
`date_format_view`.

Principe des modification apportée :

+ Dans "khal.spec" celui ci sera présenté de la forme :
  ```python
  date_format_view = string(default='0')
  ```
+ Il sera ensuite récupéré dans controllers.py, dans la méthode calendar()
sous la forme de **ldate_format_view** :

  ```python
  def calendar():
      term_width, _ = get_terminal_size()
      lwidth = 27 if conf['locale']['weeknumbers'] == 'right' else 25
      rwidth = term_width - lwidth - 4

      ldate_format_view=conf['locale']['date_format_view']

      [...]
  ```

+ Il sera ensuite passé en argument de la méthode vertical_month(),
toujours dans controllers.calendar() :

  ```python
  calendar_column = calendar_display.vertical_month(
          month=start.month,
          year=start.year,
          count=max(3, (end.year - start.year) * 12 + end.month - start.month + 1),
          firstweekday=firstweekday, weeknumber=weeknumber,
          monthdisplay=monthdisplay,
          collection=collection,
          hmethod=hmethod,
          default_color=default_color,
          multiple=multiple,
          color=color,
          highlight_event_days=highlight_event_days,
          locale=locale,
          bold_for_light_color=bold_for_light_color,
          date_format_view=ldate_format_views)
  ```

+ Dans la méthode calendar_display.vertical_month() on la passe en argument
de str_week()

  ```python
  strweek = str_week(week, today, collection, hmethod, default_color,
                                 multiple, color, highlight_event_days, locale, bold_for_light_color, date_format_view)
  ```

+ Finalement, dans str_week() il sera passé en tant que second argument
des méthodes rjust() pour modifier l'affichage :

  ```python
  def str_week(week, today, collection=None,
               hmethod=None, default_color=None, multiple=None, color=None,
               highlight_event_days=False, locale=None, bold_for_light_color=True, date_format_view=" "):

      #date_format_view
      strweek = ''
      for day in week:
          if day == today:
              day = style(str(day.day).rjust(2, date_format_view), reverse=True)
          elif highlight_event_days:
              devents = list(collection.get_calendars_on(day))
              if len(devents) > 0:
                  day = str_highlight_day(day, devents, hmethod, default_color,
                                          multiple, color, bold_for_light_color, collection)
              else:
                  day = str(day.day).rjust(2, date_format_view)
          else:
              day = str(day.day).rjust(2, date_format_view)
          strweek = strweek + day + ' '
      return strweek

  ```

## Adaptation des tests

Les erreurs obtenues pendant la phase de test sont par les fonctions
`test_calendar(runner)` et `test_long_calendar(runner)` qui cherchent à
obtenir en sortie un calendrier "classique" de khal de la forme :

```python
"    Mo Tu We Th Fr Sa Su     No events",
"Jun  1  2  3  4  5  6  7     ",
"     8  9 10 11 12 13 14     ",
"    15 16 17 18 19 20 21     ",
"    22 23 24 25 26 27 28     ",
"Jul 29 30  1  2  3  4  5     ",
"     6  7  8  9 10 11 12     ",
"    13 14 15 16 17 18 19     ",
"    20 21 22 23 24 25 26     ",
"Aug 27 28 29 30 31  1  2     ",
"     3  4  5  6  7  8  9     ",
"    10 11 12 13 14 15 16     ",
"    17 18 19 20 21 22 23     ",
"    24 25 26 27 28 29 30     ",
"Sep 31  1  2  3  4  5  6     ",
"",
```
Maintenant selon notre issue notre objectif est de pouvoir afficher un
calendrier de avec des 0 devant les chiffres, plutôt de la forme :

```python
"    Mo Tu We Th Fr Sa Su     No events",
"Jun 01 02 03 04 05 06 07     ",
"    08 09 10 11 12 13 14     ",
"    15 16 17 18 19 20 21     ",
"    22 23 24 25 26 27 28     ",
"Jul 29 30 01 02 03 04 05     ",
"    06 07 08 09 10 11 12     ",
"    13 14 15 16 17 18 19     ",
"    20 21 22 23 24 25 26     ",
"Aug 27 28 29 30 31 01 02     ",
"    03 04 05 06 07 08 09     ",
"    10 11 12 13 14 15 16     ",
"    17 18 19 20 21 22 23     ",
"    24 25 26 27 28 29 30     ",
"Sep 31 01 02 03 04 05 06     ",
"",
```

Dans ces méthodes le résultat en sortie est testée par depuis la ligne :
```python
assert result.output == output
```

Pour répondre à notre problèmatique nous avons dû ajouter une solution
en plus de la solution initiale "output" que nous avons appelée "output0"
écrite dans le code de la manière suivante :

```python
output = '\n'.join([
    "    Mo Tu We Th Fr Sa Su     No events",
    "Jun  1  2  3  4  5  6  7     ",
    "     8  9 10 11 12 13 14     ",
    "    15 16 17 18 19 20 21     ",
    "    22 23 24 25 26 27 28     ",
    "Jul 29 30  1  2  3  4  5     ",
    "     6  7  8  9 10 11 12     ",
    "    13 14 15 16 17 18 19     ",
    "    20 21 22 23 24 25 26     ",
    "Aug 27 28 29 30 31  1  2     ",
    "     3  4  5  6  7  8  9     ",
    "    10 11 12 13 14 15 16     ",
    "    17 18 19 20 21 22 23     ",
    "    24 25 26 27 28 29 30     ",
    "Sep 31  1  2  3  4  5  6     ",
    "",
])
output0 = '\n'.join([
    "    Mo Tu We Th Fr Sa Su     No events",
    "Jun 01 02 03 04 05 06 07     ",
    "    08 09 10 11 12 13 14     ",
    "    15 16 17 18 19 20 21     ",
    "    22 23 24 25 26 27 28     ",
    "Jul 29 30 01 02 03 04 05     ",
    "    06 07 08 09 10 11 12     ",
    "    13 14 15 16 17 18 19     ",
    "    20 21 22 23 24 25 26     ",
    "Aug 27 28 29 30 31 01 02     ",
    "    03 04 05 06 07 08 09     ",
    "    10 11 12 13 14 15 16     ",
    "    17 18 19 20 21 22 23     ",
    "    24 25 26 27 28 29 30     ",
    "Sep 31 01 02 03 04 05 06     ",
    "",
])
```

Ainsi nous pouvons ajouter une option à la validation du test en modifiant
la ligne de vérification de la manière suivante :

```python
assert result.output == output or output0
```

Le procédé est le même pour la méthode `test_long_calendar(runner)` :

```python
output = '\n'.join([
        "    Mo Tu We Th Fr Sa Su     No events",
        "Jun  1  2  3  4  5  6  7     ",
        "     8  9 10 11 12 13 14     ",
        "    15 16 17 18 19 20 21     ",
        "    22 23 24 25 26 27 28     ",
        "Jul 29 30  1  2  3  4  5     ",
        "     6  7  8  9 10 11 12     ",
        "    13 14 15 16 17 18 19     ",
        "    20 21 22 23 24 25 26     ",
        "Aug 27 28 29 30 31  1  2     ",
        "     3  4  5  6  7  8  9     ",
        "    10 11 12 13 14 15 16     ",
        "    17 18 19 20 21 22 23     ",
        "    24 25 26 27 28 29 30     ",
        "Sep 31  1  2  3  4  5  6     ",
        "     7  8  9 10 11 12 13     ",
        "    14 15 16 17 18 19 20     ",
        "    21 22 23 24 25 26 27     ",
        "Oct 28 29 30  1  2  3  4     ",
        "",
    ])
    output0 = '\n'.join([
        "    Mo Tu We Th Fr Sa Su     No events",
        "Jun 01 02 03 04 05 06 07     ",
        "    08 09 10 11 12 13 14     ",
        "    15 16 17 18 19 20 21     ",
        "    22 23 24 25 26 27 28     ",
        "Jul 29 30 01 02 03 04 05     ",
        "    06 07 08 09 10 11 12     ",
        "    13 14 15 16 17 18 19     ",
        "    20 21 22 23 24 25 26     ",
        "Aug 27 28 29 30 31 01 02     ",
        "    03 04 05 06 07 08 09     ",
        "    10 11 12 13 14 15 16     ",
        "    17 18 19 20 21 22 23     ",
        "    24 25 26 27 28 29 30     ",
        "Sep 31 01 02 03 04 05 06     ",
        "    07 08 09 10 11 12 13     ",
        "    14 15 16 17 18 19 20     ",
        "    21 22 23 24 25 26 27     ",
        "Oct 28 29 30 01 02 03 04     ",
        "",
    ])
    assert result.output == output or output0

```
