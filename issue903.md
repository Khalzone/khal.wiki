Test `test_popup()` on `test_editor.py` failed with urwid v. 2.1.0
------------------------------------------------------------------

Lors de la mise à jour d'urwid de la version 2.0.1 à la version 2.1.0, un
message d'erreur apparait lors d'un test.

Il est important de préciser aue seul le test en auestion pose problème, le
logiciel se comporte normalement. 

## Isoler le commit responsable de l'échec

Afin de trouver le code responsable de ce problème, j'ai décidé de réaliser des
test en utilisant `git bisect` pour isoler le commit indroduisant cette
régression dans `test_popup()`

J'ai pour cela installé urwid dans mon environnement virtuel Python en clonant
son dépôt git puis en l'instanllant avec `pip -e ./`.

## Comprendre comment urwid fonctionne

J'ai passé beaucoup de temps à essayer de conprendre le fonctinnement d'Urwid
afin de comprenre en quoi le commit `018509d` rendait le test inopérant.

## Résolution du bug

La résolution de ce bug a été assurée par un autre mainteneur du logiciel en
rajoutant une methode de classe à l'objet `CalendarWidget`.

```python
@classmethod
    def selectable(cls):
        return True
```
