Issue 904: Erreurs dans les tests avec certaines bibliothèques
--------------------------------------------------------------

## Nouvelles erreurs lors des tests

Lors de nouvelles installations du projet `khal` (installées en
décembre/janvier), de nouvelles erreurs sont apparues lors des tests, même avec
la branche master de `khal` non modifiée:

```
platform linux -- Python 3.5.3, pytest-5.3.2, py-1.8.1, pluggy-0.13.1
collected 290 items                                                                                              

tests/backend_test.py ..............................                                                       [ 10%]
tests/cal_display_test.py .....xxx.                                                                        [ 13%]
tests/cli_test.py ....F........x.........................                                                  [ 26%]
tests/configwizard_test.py .                                                                               [ 27%]
tests/controller_test.py ..F.........                                                                      [ 31%]
tests/event_test.py ............................................                                           [ 46%]
tests/icalendar_test.py ....                                                                               [ 47%]
tests/khalendar_test.py .............................                                                      [ 57%]
tests/khalendar_utils_test.py .......................................                                      [ 71%]
tests/parse_datetime_test.py ...............................................                               [ 87%]
tests/settings_test.py ............                                                                        [ 91%]
tests/terminal_test.py ...                                                                                 [ 92%]
tests/utils_test.py .......                                                                                [ 95%]
tests/vdir_test.py X..                                                                                     [ 96%]
tests/vtimezone_test.py ...                                                                                [ 97%]
tests/ui/test_calendarwidget.py ...                                                                        [ 98%]
tests/ui/test_editor.py F...                                                                               [ 99%]
tests/ui/test_widgets.py .                                                                                 [100%]
```

Après quelques recherches, il s'avère que ces erreurs apparaisssent à cause de
deux dépendances qui ont de nouvelles versions: `freezegun` et `urwid`

## freezegun

Les erreurs générées par `cli_test.py` et `controller_test.py` appraissent avec
la version `0.13.3` de `freezegun`.

`freezegun` est une bibliothèque qui permet de simuler une date et des horaires
pour le système. Elle est donc très pratique dans le cadre de `khal` pour ses
tests, afin de tester des sorties en fonction d'évènements ajoutés dans un
calendrier. Voici la comparaison des sorties avec `freezegun==0.13.3` et
`freezegun==0.13.2`

### `tests/cli_test.py:192`

`freezegun==0.13.2`

```
> /home/simon/dev/khal/source/tests/cli_test.py(194)test_notstarted()
-> assert result.output == \
(Pdb) print(result.output)
Today, 01.06.2015
↔ long event
14:00-18:00 four hour event
16:00-17:00 one hour event
Tomorrow, 02.06.2015
↔ long event
↦ two day event
10:00-13:00 three hour event
Wednesday, 03.06.2015
↔ long event
↔ two day event
```

`freezegun==0.13.3`

```
/home/simon/dev/khal/source/tests/cli_test.py(194)test_notstarted()
-> assert result.output == \
(Pdb) print(result.output)
Today, 01.06.2015
17:00-17:00 four hour event
17:00-17:00 one hour event
17:00-17:00 three hour event
Tomorrow, 02.06.2015
→17:00 four hour event
→17:00 one hour event
→17:00 three hour event
Wednesday, 03.06.2015
→17:00 four hour event
→17:00 one hour event
→17:00 three hour event
```

### git bisect

`git bisect` est une fonctionnalité de `git` qui permet de découvrir quel commit
a introduit un bug (basée sur une [méthode de dichotomie](https://fr.wikipedia.org/wiki/M%C3%A9thode_de_dichotomie))

Après application de cette méthode, il s'avère que c'est [ce
commit](https://github.com/spulec/freezegun/commit/56712394976b12b5ab5054f4eb4bf09ec6c582e6)
précis qui pose problème...


