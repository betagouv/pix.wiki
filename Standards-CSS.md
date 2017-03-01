## Organisation

Les fichiers de style doivent être situés dans le répertoire `pix/live/app/styles`.



## SaSS + Ember = ember-cli-sass

Nous utilisons [SaSS](http://sass-lang.com/) pour nous aider à produire du code CSS maintenable et performant.

L'intégration de SaSS avec Ember.js se fait via l'addon [ember-cli-sass](https://github.com/aexmachina/ember-cli-sass).

Les fichiers de styles doivent porter l'extension `.scss`.

## BEM

Nous respectons les conventions de nommage de la méthodologie CSS [BEM](http://getbem.com/).

Historiquement, le projet a été initié sans réelles conventions de nommage / structuration. Il est possible de trouver du code non-BEMifié. La bonne pratique est de BEMifier (dans la mesure du raisonnable / pragmatique) le CSS legacy.

## Nesting

Nous avons convenu d'utiliser la fonctionnalité nesting de classe CSS offerte par SaSS dans 2 cas : 

- les media queries
- les pseudo-classes

