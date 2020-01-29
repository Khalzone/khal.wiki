Issue 860: Erreurs aléatoires pendant les tests
-----------------------------------------------

Étrangement, des erreurs sont retournées aléatoirement concernant le
`khal/khalendar_test.py`. Cette erreur a déjà été rencontrée sur le
projet `khal`: [#860][l_bug860].

[l_bug860]:https://github.com/pimutils/khal/issues/860

## ArchLinux

Il se trouve que le bug se rencontre dans notre groupe sur une machine
ArchLinux, exactement comme dans la page du projet. Nous allons donc essayer
de reproduire ce bug.

### Reproduction du bug

Nous allons essayer de reproduire le bug dans des environnements virtuels. Nous
allons pour cela utiliser `docker` avec une image de base `archlinux`,
sur laquelle nous allons installer `khal` de trois manières différentes
(afin de lancer les tests et observer si les erreurs se reproduisent ou non):

- En construisant le paquet depuis le PKGBUILD
- En téléchargeant le paquet depuis les mirroirs Archlinux
- En construisant le paquet depuis les sources

#### Construction du paquet depuis le fichier PKGBUILD

Un `PKGBUILD` est un fichier décrivant la manière de construire un paquet
dans ArchLinux. Il s'agit d'un fichier **bash** qui comporte généralement
trois parties:

- des variables donnant des informations sur le paquet (dépendances,
version, etc.)
- `build()` qui permet de compiler le programme à partir des sources
- `check()` qui réalise les tests
- `package()` qui construit le paquet, (choisit les dossier /bin, construit les
`man`, installe les fichiers de LICENCE, ...)

Le `PKGBUILD` de `khal` est accessible
[ici](https://git.archlinux.org/svntogit/community.git/plain/trunk/PKGBUILD?h=packages/khal)

On remarque déjà que l'issue [#860][l_bug860] y est déjà référencée,
dans la fonction `check()`...

Construisons donc une image `docker` basée sur l'image `archlinux`...

```bash
FROM archlinux

RUN pacman -Syyu --noconfirm

RUN pacman -S --noconfirm fakeroot sudo grep binutils make awk

RUN useradd -ms /bin/bash khalinstaller

RUN chmod 640 /etc/sudoers

RUN echo "khalinstaller ALL=(ALL) NOPASSWD:ALL" >> /etc/sudoers

USER khalinstaller

RUN cd /home/khalinstaller \
	&& mkdir khal \
	&& cd khal \
	&& curl https://git.archlinux.org/svntogit/community.git/plain/trunk/PKGBUILD?h=packages/khal > PKGBUILD \
	&& makepkg -si --noconfirm

RUN khal --version
```

Vérifions maintenant le déroulement de la construction de l'image

https://asciinema.org/a/e1lFY1pTMX1vA5NYPwUROMQh9

On voit bien que les tests normalement problématiques passent tout à fait...

```bash
tests/khalendar_test.py::TestCalendar::test_create PASSED                [ 46%]
tests/khalendar_test.py::TestCalendar::test_new_event PASSED             [ 46%]
tests/khalendar_test.py::TestCalendar::test_sanity PASSED                [ 46%]
tests/khalendar_test.py::TestCalendar::test_db_needs_update PASSED       [ 47%]
tests/khalendar_test.py::TestVdirsyncerCompat::test_list PASSED          [ 47%]
tests/khalendar_test.py::TestCollection::test_default_calendar PASSED    [ 47%]
tests/khalendar_test.py::TestCollection::test_empty PASSED               [ 48%]
tests/khalendar_test.py::TestCollection::test_insert PASSED              [ 48%]
tests/khalendar_test.py::TestCollection::test_insert_d PASSED            [ 48%]
tests/khalendar_test.py::TestCollection::test_insert_d_no_value PASSED   [ 49%]
tests/khalendar_test.py::TestCollection::test_get PASSED                 [ 49%]
tests/khalendar_test.py::TestCollection::test_change PASSED              [ 50%]
tests/khalendar_test.py::TestCollection::test_update_event PASSED        [ 50%]
tests/khalendar_test.py::TestCollection::test_newevent PASSED            [ 50%]
tests/khalendar_test.py::TestCollection::test_modify_readonly_calendar PASSED [ 51%]
tests/khalendar_test.py::TestCollection::test_search PASSED              [ 51%]
tests/khalendar_test.py::TestCollection::test_search_recurrence_id_only PASSED [ 51%]
tests/khalendar_test.py::TestCollection::test_search_recurrence_id_only_multi PASSED [ 52%]
tests/khalendar_test.py::TestCollection::test_delete_two_events PASSED   [ 52%]
tests/khalendar_test.py::TestCollection::test_invalid_timezones PASSED   [ 52%]
tests/khalendar_test.py::TestCollection::test_multi_uid_vdir PASSED      [ 53%]
tests/khalendar_test.py::TestDbCreation::test_create_db PASSED           [ 53%]
tests/khalendar_test.py::TestDbCreation::test_failed_create_db PASSED    [ 53%]
tests/khalendar_test.py::test_event_different_timezones PASSED           [ 54%]
tests/khalendar_test.py::test_default_calendar PASSED                    [ 54%]
tests/khalendar_test.py::test_only_update_old_event PASSED               [ 54%]
tests/khalendar_test.py::test_birthdays PASSED                           [ 55%]
tests/khalendar_test.py::test_birthdays_29feb PASSED                     [ 55%]
tests/khalendar_test.py::test_birthdays_no_year PASSED                   [ 55%]
```

Essayons de reproduire ce bug autrement...

#### Téléchargement depuis les mirroirs ArchLinux

Construisons un `Dockerfile` qui va installer `khal` depuis les mirroirs
ArchLinux:

```bash
FROM archlinux

RUN pacman -Syyu --noconfirm

RUN pacman -S --noconfirm

RUN khal --version
```

La construction:

https://asciinema.org/a/evfi2ZxPPlYKL3sZEVsVJNFvV

Encore une fois, tout à l'air de bien se dérouler... Reconstruisons le
tout depuis les sources...

#### Construction depuis les sources

( en cours... )

## Difficultés

Pour l'instant il est très difficile de construire un environnement de tests
satisfaisant avec docker. Beaucoup d'erreurs différentes sont rencontrées selon
les cas.

- Impossible de gérer les versions différentes de `python` avec `pyenv`. (`tox`
ne sait pas faire le lien avec `pyenv` dans le venv)
- Les `py.test` renvoie une erreur `unsupported local setting`
- Compiler les versions de `python` directement confronte à une absence de
module SSL qui permettrait avec `tox` de télécharger les dépendances nécessaires
à l'exéution des tests

Pour l'instant, ce bug est mis de côté...
