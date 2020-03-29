Issue 876: "Cannot fin timezone" on import
------------------------------------------

Lors de l'importation d'un fichier `.ics` avec un champs `TZID` ayant comme
valeur `New Zealand Standard Time`, un message de type `warning` apparaît.

## Reproduction

J'ai commencé par reproduire le bug en créant un fichiers ics à importer avec la
timezone posant problème : 

```
BEGIN:VCALENDAR
VERSION:2.0
PRODID:-//PIMUTILS.ORG//NONSGML khal / icalendar //EN
BEGIN:VTIMEZONE
TZID:New Zealand Standard Time
BEGIN:STANDARD
DTSTART;VALUE=DATE-TIME:20191027T020000
TZNAME:CET
TZOFFSETFROM:+0200
TZOFFSETTO:+0100
END:STANDARD
BEGIN:DAYLIGHT
DTSTART;VALUE=DATE-TIME:20200329T030000
TZNAME:CEST
TZOFFSETFROM:+1200
TZOFFSETTO:+1300
END:DAYLIGHT
END:VTIMEZONE
BEGIN:VEVENT
SUMMARY:Test avec une tz différent
DTSTART;TZID=New Zealand Standard Time;VALUE=DATE-TIME:20191120T130000
DTEND;TZID=New Zealand Standard Time;VALUE=DATE-TIME:20191120T143000
DTSTAMP;VALUE=DATE-TIME:20191105T094904Z
UID:PERSOYPOYGVR55JMICVAFVDWWBIKPC9PTAG6SN4B2YT
END:VEVENT
END:VCALENDAR
```

Puis j'essaye de l'importer :

```
$ khal import ~/mirail.ics
warning: Cannot find timezone `Pacific/Auckland` in .ics file, this could be a bug, please report this issue at http://github.com/pimutils/khal/.
20.11. 01:00-20.11. 02:30 Test avec une tz différent
[...]
```

## Investigation

### cheminement dans le code source

Après avoir parcouru le code source de `khal`, j'ai repéré la fonction qui
envoie le message d'alerte : `ics_from_list()` dans le fichier `icalendar.py`.
Cette fonction affiche effectivement le message incriminé, en insérant un point
d'arrêt à l'aide d'`ipdb`, j'ai isolé cette portion de code responsable :

```python
for tzid in needed_tz:
        if str(tzid) in tzs:
            calendar.add_component(tzs[str(tzid)])
        else:
            logger.warning(
                'Cannot find timezone `{}` in .ics file, this could be a bug, '
                'please report this issue at http://github.com/pimutils/khal/.'.format(tzid))
```

Celle-ci compare les fuseaux horaires contenus dans le fichier ics à importer
et les données de celui-ci parsées par le module `icalendar`.

### Identification du problème

Ce n'est pas du côté du code à proprement parler, mais du côté des formats
de fuseau horaire. Il s'avère au'il existe deux format de base de données :

 - le premier utilisé par Microsoft Windows
 - le second aopéle Olson sous le format `<Continent>/<ville>`

Il s'avère que `New Zealand Standard Time` est la version Olson de
`Pacific/Auckland`. En fouillant un peu dans le code d'`icalendar`, j'ai
trouvé un objet `windows_to_olson`. Avec l'aide d'`ipython` j'ai pu
l'inspecter :

```ipython
In [1]: from icalendar import windows_to_olson

In [2]: type(windows_to_olson.WINDOWS_TO_OLSON)
Out[2]: dict

In [3]: windows_to_olson.WINDOWS_TO_OLSON['New Zealand Standard Time']
Out[3]: 'Pacific/Auckland'
```

On voit bien que ce dictionnaire python permet de retrouver le fuseau au format
Olson depuis son nom au format "Windows". Celui-ci est ensuite retourné à khal
via `cal_from_ics()` :

```python
def cal_from_ics(ics):
    try:
        cal = icalendar.Calendar.from_ical(ics)
[...]
```

## Correction

### Test

Pour cette issue en particulier, il est possible de definir un test pour
s'arrurer du bon fonctionnement de la methode. Il est nécessaire de créer un
fichier `ics` à placer dans le répertoire `./ics/` contenant un événement avec un
fuseau horaire au format Windows. L'exécution de la fonction `split_ics` ne
devra retourner aucune alerte.

Le fichier de text à modifier est `./tests/icalendar_test.py`. Il est tout à fait
possible de récupérer les élément de log de la librairie `logging` directement
dans notre test gràce à la fixture `caplog` :

```python
def test_windows_timezone(caplog):
    [...]
    for rec in caplog.records:
        assert rec.levelname != "WARNING"
```

### Modification du code

La modification du code est très succinte et se concentre sur le fichier
`khal/icalendar.py` et la fonction `split_ics()`. Le but est ici de parcourir le
ficher ics à importer et de vérifier s'il y a des timezones au format Windows et
la cas échéant d'ajouter à la variable `needed_tz` sa définition au format Olson
correspondante.

## Proposition de Merge Request.

Une demande d'intégration au code du projet a été faite le 15 janvier. Elle a
éte longuement discutée avec deux mainteneurs du logiciels qui ont permis de
modifier pusieurs fois le code et de l'optimiser.

Son intégration a été faite le 20 mars 2020.
