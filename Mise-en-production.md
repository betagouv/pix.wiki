## Avant-propos

La mise en production d'une nouvelle version de l'application se veut simple, rapide et sécurisée.

Elle se résume à exécuter 3 commandes NPM dédiées, et éditer le fichier CHANGELOG.

Par ailleurs, de nombreux garde-fous peuplent les scripts de livraison, afin de limiter les risques d'erreur lors de la procédure de mise en production.

## 7 étapes

**1/** À la racine du projet (`~`), depuis la branche `dev`, exécuter la commande NPM `release-prepare` avec la version à mettre à jour `minor| major | patch`:

```
$ npm run release:prepare <version>
```

Cette commande récupère toutes les modifications sur la branche `dev`, créée une nouvelle branche de release (ex : "release-4.0.0") et se place dessus.


---

**2/** Ajouter un milestone sur github avec le numéro de version et ajouter les PR qui vont être embarquées.

---

**3/** Éditer le fichier ~/CHANGELOG.md pour ajouter la nouvelle section correspondant aux modifications de code embarquées dans la release, comme dans l'exemple ci-desous : (vous pouvez utiliser les PR Closed du milestone créé au dessus)

```
## 3.0.0 (03/01/2017)

- [#214](https://github.com/sgmap/pix/pull/214) [FEATURE] Affichage du libellé "Correction automatique en cours de développement ;)" dans l'écran de fin d'un test 
- [#213](https://github.com/sgmap/pix/pull/213) [FEATURE] Validation d'une épreuve d'un test adaptatif 
- [#208](https://github.com/sgmap/pix/pull/208) [FEATURE] Ajout de la validation automatique des questions de type QROCm-depsco 
- [#219](https://github.com/sgmap/pix/pull/219) [DOC] Mise à jour de la procédure d'installation dans le README
```
---

**4/** Exécuter la commande NPM `release-perform` : 
 
```
$ npm run release:perform
```

Cette commande pousse les modifications apportées au fichier CHANGELOG (et seulement lui) sur la branche de release. Elle peut être exécutée plusieurs fois de suite si nécessaire.

---

**5/** Exécuter la commande NPM `release-publish` : 
 
```
$ npm run release:publish
```

Cette commande merge la branche `dev` sur `master` et taggue (cf. tags GitHub) la version livrée.

---

**6/** Mettre à jour l'environnement de `preview` utilisé par les producteurs d'épreuves, lancer la commande NPM :

```
$ npm run preview:update
```

**7/** Faire un nettoyage de l'infra (GitHub, Dokku, OVH). Voir la partie [Nettoyage de l'infra](https://github.com/sgmap/pix/wiki/Op%C3%A9rations-de-nettoyage).

**8/** Mettre à jour la colonne "Ready for Prod" dans le board Trello du Sprint 