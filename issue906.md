Issue 906 : Uneven tab application per calendar in `khal calendar`
------------------------------------------------------------------

Lors de l'utilisation d'un 'template' personnalisé pour l'affichage d'une ligne
d'événement contenant une tabulation, l'alignement des élément après celle-ci 
avec `khal calendar` est cassé.

## Recherche  de l'origine du problème

Je suspecte un problème avec l'affichage des couleurs. En effet les tabulation
aligne toujours parfaitement les éléments de même couleur. Le problème se pose
seulement avec `khal calendar` mais ne se produit pas avec `khal list`. Il est à
noter que passer l'affichage en monochrome ne résout pas le problème (`khal
--no-color calendar`)

En déroullant la pelote, j'ai fini par isoler la fonction à l'origine du bug :
`color_wrap(text, width=70):` dans le fichier `utils.py`. Celle-ci prend en
compte les caractères non affichés (réservés au terminal comme les informations
de couleurs.).

## Premier essai de résolution

J'ai donc modifié l'appel de la fonction `wrap()` afin qu'elle ne procède pas au
traitement des tabulations :

```diff
@@ -84,7 +84,8 @@ def color_wrap(text, width=70):
     that code to the next line
     """
     # TODO we really want to ignore all SGR codes when measuring the width
-    lines = wrap(text, width)
+    lines = wrap(text, width, expand_tabs=False, replace_whitespace=False)
+    import pudb;pu.db
     for num, _ in enumerate(lines):
         sgr = find_unmatched_sgr(lines[num])
         if sgr:
```

Cette solution fonctionne bien mais introduit un nouveau bug : Le comptage des
caractères afin de calculer au mieux l'agencement du texte est faux et en
fonction de la taille de la ligne à afficher et de celle de la fenêtre du
terminal, des renvoi de lignes non désirés apparaissent.

![Bug d'affichage de khal (à gauche) suite à la modificiation des options de
`wrap()`](./imgs/906_khal_bug.png)

La capture ci-dessus illustre bien le problème introduit par la modification : à
gauche l'affichage avec la correction et à gauche la version normale.
