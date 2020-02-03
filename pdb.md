Utiliser pdb / ipdb
-------------------

pdb permet de debugger plus facilement son programme Python, il permet de faire
facilement de l'introspection, du pas à pas etc.

## Les commandes

Une fois le point d'arrêt atteint, il est possible de réaliser plusieurs
actions via des commandes.

### Commande générales

 - `help`(`h`) : afficher l'aide

### Pile d'exécution

 - `where` (`w`) : affiche la pile d'exécution
 - `list` (`l`) : affiche les lignes entourant l'instruction en cours. Il est
     possible d'afficher une liste plus longue avec `ll`. Il est aussi possible
     de spécifier les lignes du fichier courant à afficher avec la commande
     `list <ligne_debut>,<lignes_fin)`
 - `up` (`u`) : remonte dans le contexte parent
 - `down` (`d`) : descend dans le contexte enfant

### Contrôle d'exécution

 - `continue` (`c`) : continue l'execution normale du programme jusqu'au
     prochain point d'arrêt.
 - `next` (`n`) : continue l'exécution jusqu'à la prochaine ligne de la
     fonction courante.
 - `step` (`s`) : continue l'exécution jusqu'à prochaine instruction.
     Contrairement à `step`, `next` s'arrête après le retour de la fonction
     appelée.
 - `return` (`r`) : continue l'exécution jusqu'à la prochaine exécution `return`

---

Une documentation plus complète est disponible
[ici](https://docs.python.org/3/library/pdb.html) en Anglais


### Pudb

Il existe aussi [pudb](https://pypi.org/project/pudb/) qui tourne ... avec urwid \o/

Taper **?** pour avoir les infos sur les commandes


```python
import pudb ; pu.db # pu.db est le breakpoint
```