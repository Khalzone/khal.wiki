Journal de travail
------------------

## Ajout d'une première fonctionnalité

Nous allons ajouter une première fonctionnalité à `khal` : définir une option
permettant de spécifier la durée par défaut d'un évènement. Cette demande est
présente dans le bugtracker du projet sous le numéro [#805][l_bug805]

Le journal relatif à cette demande peut être vu [ici](log/issue805.md).

[l_bug805]:https://github.com/pimutils/khal/issues/805

## Synchro vdirsyncer

Une piste pour une autre demande de fonctionnalité à `khal` : mettre à jour le
caldav depuis khal.  Demande présente de manière récurrente : [#865][1_bug865]
, [#145][1_bug145] , [#700][1_bug700].

[1_bug865]:https://github.com/pimutils/khal/issues/865
[1_bug145]:https://github.com/pimutils/khal/issues/145
[1_bug700]:https://github.com/pimutils/khal/issues/700

## Couleur par défaut dans ikhal

Changer la ouleur par défaut du theme dark :  

[1_bug633]:https://github.com/pimutils/khal/issues/633

## Création d'une branche issue805b

Il nous a également semblé utile de prévoir une version de [#805][l_bug805]
qui permet toujours de définir la durée par défaut d'un évènement,
mais cette fois-ci laissant la possibilité de la déclarer pour chacun
des calendriers définis dans la configuration. Comme cela nous l'a été
suggéré sur la page de l'issue par **madduck**, nous créerons une PR après
[#805][l_bug805].

La branche correspondante est [#805b][l_bug805b]

[l_bug805b]:https://github.com/khalzone/khal/tree/issue805b

### Erreurs lors des tests

Lors de l'exécution des tests de [#805b][l_bug805b], nous avons rencontré
(uniquement sur une de nos machines) un bug qui a déjà été reporté dans
le projet: [#860][l_bug860]. Nous allons essayer de remonter le problème
et d'en découvrir la source pour éventuellement proposer un correctif.

[l_bug860]:https://github.com/pimutils/khal/issues/860
