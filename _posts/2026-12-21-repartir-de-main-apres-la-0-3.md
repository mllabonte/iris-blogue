---
title: "Repartir de main après la remise de la 0.3"
description: "Comment j’ai retrouvé le point de départ d’IRIS après le jalon 2, vérifié deux anciennes branches et conservé le travail qui s’y trouvait."
---

Le 13 décembre, après la remise du jalon 2, j’ai rouvert IRIS dans VS Code. Le nom de branche affiché était `iris-v1`. La version remise était la **0.3** et j’allais commencer la **0.4**. Avant d’écrire du code, je voulais savoir ce qui avait déjà été enregistré sur cette branche et ce que je risquais de perdre en la supprimant.

Je voulais surtout reprendre le travail avec une méthode plus simple. Je voulais enregistrer chaque changement dans des commits faciles à retrouver, les pousser sur la branche de l’issue, ouvrir une demande de fusion pour essayer et intégrer le changement, puis poser un tag quand la version était prête. Pour appliquer cette méthode dès la première issue de la 0.4, il me fallait savoir de quel commit repartir. Je reviens sur le changement de méthode dans mon bilan du blogue.

{% assign bilan = site.posts | where: 'url', '/articles/faire-avancer-iris-par-etapes/' | first %}
{% if bilan %}
[Faire avancer IRIS par étapes]({{ '/articles/faire-avancer-iris-par-etapes/' | relative_url }})
{% endif %}


## Le 1er décembre · le push qui m’a rendu trop prudent

Pour comprendre pourquoi je me suis retrouvé sur `iris-v1` après la remise, il faut revenir au 1er décembre. J’ai poussé sur `main` du blogue une première version de la transcription sur la clé secrète de Django. Je pensais envoyer mon travail sur GitHub pour le garder à portée de main. GitHub Pages utilisait cette branche pour alimenter le site. Le push a donc aussi mis le texte en ligne alors qu’il était encore en préparation.

### Retrouver ce qui avait été poussé

J’ai d’abord cherché dans le dépôt de l’application. J’avais aussi le nom du fichier légèrement de travers. Avec Codex, j’ai listé les fichiers suivis dans le dépôt du blogue pour retrouver son chemin exact, puis comparé `main` et la branche de brouillon.

```bash
gh api 'repos/mllabonte/iris-blogue/git/trees/main?recursive=1' \
  --jq '.tree[].path | select(test("transcrip|secret"; "i"))'

gh api repos/mllabonte/iris-blogue/compare/main...brouillon-couplage-cohesion \
  --jq '{ahead_by, behind_by}'
```

La comparaison donnait zéro commit d’avance et zéro de retard. Les deux branches pointaient vers le même commit et contenaient la première publication. J’avais donc deux références à corriger.

### Retirer la publication en gardant le billet qui l’accompagnait

J’ai voulu retirer la page du site et sa première version de l’historique des deux branches, tout en gardant le paragraphe sur le déploiement dans *Une prise qui reste*. Un commit de suppression aurait retiré la page lors du prochain déploiement, mais la première version serait restée dans les commits précédents de ces branches.

Avec mon accord, Codex a travaillé dans un clone temporaire. Dans les extraits ci-dessous, `$base` désigne le dernier commit précédant la publication, `$old` le commit où pointaient les deux branches, et `$post` le billet à garder. Il est reparti de `$base` et a récupéré uniquement le billet. Après avoir retiré du billet le lien vers la transcription et enregistré la modification, il a vérifié ce qui avait changé et si le fichier retiré figurait dans le nouvel historique.

```bash
git switch --detach "$base"
git restore --source="$old" -- "$post"

# Après la modification et le commit du billet
git diff --stat "$base" HEAD
git log HEAD --format=%H -- "$transcription"
```

Le diff montrait un seul fichier modifié, le billet. La dernière commande, où `$transcription` désigne le chemin du fichier retiré, ne renvoyait aucun commit. Voici ensuite le push utilisé pour mettre à jour les deux branches. `--force-with-lease` exigeait qu’elles pointent encore vers le commit vérifié, et `--atomic` liait les deux mises à jour pour qu’elles réussissent ensemble.

```bash
git push --atomic \
  --force-with-lease=refs/heads/main:"$old" \
  --force-with-lease=refs/heads/brouillon-couplage-cohesion:"$old" \
  origin HEAD:refs/heads/main HEAD:refs/heads/brouillon-couplage-cohesion
```

Après le redéploiement de GitHub Pages, l’adresse de la page renvoyait une erreur 404. L’historique des deux branches ne listait plus le fichier. Une ancienne comparaison restait pourtant visible dans **Activity → View changes**. La vérification m’a montré qu’il fallait contrôler séparément le site publié, les branches et les anciennes comparaisons de GitHub.

En préparant mes remises pour IRIS, j’ai poussé cette prudence trop loin. Je traitais trop facilement l’envoi du travail sur GitHub comme un geste de livraison. J’attendais d’avoir un gros ensemble de changements avant de les regrouper dans une PR et de préparer une version. Quand j’ai dû établir ce qui faisait réellement partie de la 0.3, plusieurs sujets étaient déjà mêlés et mes noms de branches évoquaient des versions futures. C’est dans ce contexte que j’ai rouvert le projet sur `iris-v1`, sans savoir si cette branche contenait du travail à poursuivre pour la 0.4.

### Le problème Git que j’avais à résoudre

J’avais utilisé le nom `iris-v1` pour préparer du travail futur. À la reprise, VS Code était resté sur cette branche, alors que le point de départ convenu pour la 0.4 était la version qui venait d’être remise. Si je continuais à faire mes commits là où j’étais, les nouvelles modifications partiraient de `ece0579` et emporteraient les notes de conception de la 1.0 avec elles. À l’inverse, si je supprimais la branche sans vérifier son contenu, je perdrais le nom qui me permettait de retrouver ces notes.

Mon erreur a été de me fier au nom de la branche pour savoir où en était le projet. Git avait conservé la branche sur laquelle j’avais travaillé et le commit où je l’avais laissée. Il fallait donc retrouver les deux états, décider ce qui devait rester accessible, puis repartir du bon commit pour la 0.4.

## Avant · une branche de travail et un tag de remise

Je voulais d’abord répondre à une question concrète. Si je quittais `iris-v1`, est-ce que je laissais derrière moi du travail nécessaire à la suite ? Le tag `v0.3.0` me donnait l’état exact remis au prof, même après les prochains changements sur `main`. Il désignait `7e95cc7`, le commit qui contenait la dernière mise à jour du schéma. L’ancienne branche `iris-v1` avançait d’un commit au-delà, jusqu’à `ece0579`. J’ai rejoué les comparaisons avec ces identifiants pour retrouver l’état exact du dépôt de ce jour-là.

![Avant le rangement · HEAD indique iris-v1, qui pointe vers ece0579. main et le tag v0.3.0 pointent vers le commit parent 7e95cc7.]({{ '/assets/incident-git/avant-le-rangement.svg' | relative_url }})

Les identifiants `7e95cc7` et `ece0579` désignent deux commits précis. Les noms de branche et de tag sont des **références** qui pointent vers des commits. Sur mon poste, `HEAD` indique la branche ouverte dans VS Code. La branche `main` existe aussi sur GitHub. Dans mon dépôt local, `origin/main` me donne la dernière position connue de cette branche distante.

Ce que je voyais dans VS Code et sur GitHub correspondait à deux états différents. Sur mon poste, `HEAD` suivait `iris-v1`, au commit `ece0579`. Sur GitHub, la référence que j’utilisais pour retrouver la remise était le tag `v0.3.0`, qui désignait `7e95cc7`. Après un `git fetch origin`, l’état distant devient visible sur mon poste par des références comme `origin/main`. La branche ouverte dans VS Code reste au même endroit. Le choix du point de départ se fait ensuite.

Pour retrouver les changements de branche après coup, je consulte le **reflog**. C’est un journal local que Git tient lorsqu’une référence change. Avec `git reflog show HEAD`, je vois les positions successives de `HEAD`, avec le commit, la date et le geste qui l’a déplacé. Par exemple, chaque changement de branche laisse une ligne. C’est ce qui me permet de retrouver les branches sur lesquelles j’ai travaillé et les commits associés, même si j’ai supprimé ces branches depuis. `git log`, lui, me montre la chaîne de commits qui mène à un point précis.

```text
git rev-parse --short v0.3.0^{}
7e95cc7

git rev-list --left-right --count v0.3.0...ece0579
0    1

git log --oneline v0.3.0..ece0579
ece0579 Documenter le point de départ d’IRIS v1.0

git diff --name-status v0.3.0..ece0579
M    docs/plan-conception.md
```

Avec `rev-parse`, je confirme le commit de la remise. Je compare ensuite les deux historiques avec `rev-list --left-right --count`. Si chaque côté avait eu des commits propres, j’aurais dû examiner le travail des deux côtés avant de choisir comment repartir. Ici, le résultat `0  1` me dit que `iris-v1` contient toute la remise et un seul ajout à examiner.

Il me reste à décider quoi faire de cet ajout. Le titre donné par `log` parle de conception, et `diff --name-status` confirme que seul mon document de conception a changé. Je veux pouvoir relire ces notes plus tard. La 0.4 peut partir de la version remise.

## Décision · conserver les notes puis ranger les branches

Supprimer `iris-v1` allait retirer le nom qui me permettait de retrouver facilement ce commit. J’ai donc gardé une archive Git sur mon poste. Elle me permet de récupérer la branche avec son commit et son historique si je veux reprendre ces notes. Avant le nettoyage, je vérifie que l’archive est utilisable dans mon dépôt. La commande se lance depuis le dépôt, avec le fichier dans le dossier courant ou en lui donnant son emplacement.

Le commit `ece0579` comptait parce qu’il était propre à `iris-v1`. Une fois le nom supprimé sur mon poste et sur GitHub, les tags de version me ramèneraient aux livraisons, donc à des états qui précédaient ces notes. Le reflog m’a servi à retrouver la trace du commit pendant le diagnostic. L’archive me donne un fichier que je peux garder pour le récupérer plus tard, même si cette trace locale expire.

```text
git bundle verify iris-v1-ece0579.bundle

The bundle contains this ref:
ece057966823f274d3cc90022c2f23fbde46703d refs/heads/iris-v1
The bundle requires this ref:
7e95cc795128ea2fb49f8b5db5024aaa164041aa
```

L’archive enregistre la référence `refs/heads/iris-v1` à `ece0579`. Elle s’appuie sur `7e95cc7`, que mon dépôt possède déjà grâce au tag de remise. `verify` contrôle que cette base est présente et que l’archive peut être utilisée dans ce dépôt. Il ne rétablit aucune branche.

![L’archive conserve iris-v1 et ses notes à ece0579. Le tag v0.3.0 permet de retrouver dans le dépôt le commit de base 7e95cc7.]({{ '/assets/incident-git/archive-de-branche.svg' | relative_url }})

Pour `iris-v0.2`, la question change. Si le travail est déjà dans l’historique de la remise, je peux le retrouver par les tags existants. La trace du passage de `iris-v0.2` vers `main` m’a permis de retrouver le commit `3a0e89e` sur lequel j’étais avant de quitter cette branche. Je vérifie avec `merge-base --is-ancestor` que l’historique de la 0.3 contient à la fois ce commit et celui de la version **0.2**.

La version **0.2.0** importe parce qu’elle avait déjà été livrée. Je veux pouvoir reprendre exactement cette version et savoir si ses changements font partie de la 0.3. Je vérifie donc deux références. Le tag `v0.2.0` identifie la livraison. Le commit `3a0e89e` me permet de vérifier le travail que j’avais effectivement laissé sur l’ancienne branche. Ces vérifications m’ont donné la raison de ranger `iris-v0.2` sans faire une deuxième archive.

```bash
git merge-base --is-ancestor 3a0e89e v0.3.0
git merge-base --is-ancestor v0.2.0 v0.3.0
```

Les deux commandes se terminent avec le code `0`. Les tags me donnent donc déjà un moyen de retrouver ce travail. J’ai supprimé les deux anciens noms de branche sur mon poste et sur GitHub pour éviter que l’un d’eux serve à nouveau de point de départ par erreur.

La suppression locale et la suppression sur GitHub sont deux opérations. Je vérifie donc les deux endroits. `git branch --list iris-v1 iris-v0.2` regarde sur mon poste. `git ls-remote --heads origin iris-v1 iris-v0.2` demande directement à GitHub. Les deux commandes renvoient une liste vide.

## Après · une branche pour le premier changement de la 0.4

### Créer la branche pour l’issue #53

L’issue #53 décrit le premier changement de la 0.4. Je veux rattacher chaque plan à un pavillon pour qu’IRIS puisse proposer les bonnes piles de commutateurs quand je crée ou modifie une prise. Je reviens sur `main`, où se trouve le travail déjà intégré, puis j’ouvre la branche `issue-53_plans-et-piles-lies-aux-pavillons`. La branche et `main` pointent alors toutes les deux vers `7e95cc7`. Le journal de `HEAD` me permet de vérifier que j’ai bien changé de branche en partant du commit attendu.

```text
7e95cc7 checkout: moving from iris-v1 to main
7e95cc7 checkout: moving from main to issue-53_plans-et-piles-lies-aux-pavillons
```

### Enregistrer le changement, le pousser et ouvrir la PR

Sur la branche de l’issue, j’enregistre le changement dans le commit `4f41318`. Son parent est `7e95cc7`, le point de départ de la branche. Je pousse la branche sur GitHub pour que le commit soit accessible dans la **PR #66**. Cette demande de fusion compare ma branche de travail à `main`. Elle rassemble le changement et les vérifications au même endroit. Je peux ainsi relire ce qui va entrer dans `main` et essayer le rattachement avant la fusion. [Issue #53](https://github.com/mllabonte/iris/issues/53) · [PR #66](https://github.com/mllabonte/iris/pull/66) · [Commit du changement](https://github.com/mllabonte/iris/commit/4f4131864374102d9a1eecf97bee0a43f09d9831)

### Retrouver ce que la fusion a intégré

Après la fusion de la PR #66, `main` pointe vers `105d857`. Ce commit de fusion a deux parents. Le premier, `7e95cc7`, est la position de `main` juste avant la fusion. Le second, `4f41318`, est le dernier commit de la branche de l’issue. Je peux donc partir de la PR pour retrouver le commit qui contient le changement, puis vérifier à quel moment il est entré dans l’historique de `main`. Le tag `v0.3.0` est resté sur `7e95cc7`, l’état de la remise. [Commit de fusion](https://github.com/mllabonte/iris/commit/105d857d5159e93f9549199188eb4db6d4d3104d) · [Version 0.3 remise](https://github.com/mllabonte/iris/releases/tag/v0.3.0)

![Après la PR 66 · le tag de remise reste sur 7e95cc7 et main pointe vers la fusion 105d857, qui réunit le point de départ et le changement 4f41318.]({{ '/assets/incident-git/repartir-de-main.svg' | relative_url }})

J’avais laissé le nom d’une version future me servir de repère pour le travail en cours. Maintenant, je me sers du tag pour retrouver une livraison et du nom de branche pour retrouver une issue. Avant de supprimer une branche, je vérifie les commits qu’elle seule contient. Pour reprendre le travail, je pars de `main` à jour et je crée une branche pour le prochain changement. [Une issue à la fois jusqu’à IRIS 0.4]({{ '/articles/une-issue-a-la-fois-jusqua-iris-0-4/' | relative_url }})
