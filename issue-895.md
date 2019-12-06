Nom de paramètre incorrect dans **khal.ui.widgets**
---------------------------------------------------

Trois fichiers modifiés.

**khal.ui.widgets**
Un parametre incorrect était renseigné dans une des fonctions appelant urwid.
celui-ci a été renommé correctement.

**khal.ui.colors**
Un parametre doublon a été supprimé. -il n'était appelé dans aucune
fonction si ce n'est le test)

**test.ui.test_editor**
l'environnement de test a été également modifié.

Proposition a été faite aux mainteneurs de s'occuper des autres doublons.


