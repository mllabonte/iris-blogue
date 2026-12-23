---
title: "Faire avancer IRIS par étapes"
description: "Ce que la remise de la 0.3 m’a appris sur Git et comment j’ai organisé les issues, les essais et la publication de la 0.4."
---

À la remise du jalon 2, j’avais une question toute simple. Quelle version d’IRIS est-ce que je donne au prof ? Ma demande de fusion (PR) s’appelait **IRIS v1.0**. Je savais très bien que je n’étais pas rendu à la 1.0. Pourtant, je pouvais déjà installer IRIS sur un poste et m’en servir.

## Ce qui a bien fonctionné

### Reprendre la livraison de la 0.3

J’ai pu livrer une version intermédiaire, la **0.3**. J’ai repris la PR ouverte, changé son titre et précisé ce qu’elle contenait. Elle visait déjà la bonne branche, `main`. Les quatre issues liées à la PR se sont fermées à la fusion. Je pouvais retrouver ce qui avait changé dans les repères du plan, les modèles de commutateurs, la validation du brassage et les droits. [PR #56](https://github.com/mllabonte/iris/pull/56)

Après la dernière mise à jour du schéma de données, j’ai posé le tag `v0.3.0` sur le commit de la remise. J’ai ainsi pu donner un lien au prof et continuer à travailler sans que la version qu’il allait corriger change entre-temps. [Version remise au jalon 2](https://github.com/mllabonte/iris/releases/tag/v0.3.0)

Pour la 0.3, le tag m’a donné un point de repère précis. Pour la 0.4, je voulais pouvoir retrouver aussi facilement le travail qui avait mené à la version publiée.

### De l’issue à la version 0.4

J’ai commencé par rattacher les plans aux pavillons. J’ai ensuite traité séparément les noms de piles en double, la suppression des fiches sans référence et le regroupement des piles par pavillon. Ces changements sont devenus trois issues du même jalon. Dans Projects, le périmètre m’indiquait à quelle partie d’IRIS appartenait chaque issue et le statut me disait où j’en étais. [Jalon IRIS v0.4](https://github.com/mllabonte/iris/milestone/6)

Pour chaque issue, j’ai repris `main` à jour et travaillé sur une branche dédiée. Codex a programmé le changement et lancé les tests. J’ai fait mon essai local avant de donner le feu vert à la fusion. La mention `Fixes #…` dans la PR fermait l’issue à la fusion. On vérifiait ensuite le statut **Done** dans Projects, on revenait sur `main` et on supprimait la branche intégrée. Après le bogue #67, j’ai dû revenir supprimer sa branche. J’ai gardé ce nettoyage dans la routine des issues suivantes. [PR du bogue #67](https://github.com/mllabonte/iris/pull/69) · [PR de la suppression #68](https://github.com/mllabonte/iris/pull/71) · [PR du regroupement #70](https://github.com/mllabonte/iris/pull/72)

Pour #12, le premier sélecteur fonctionnait. En l’essayant, j’ai vu que les trois champs occupaient une rangée au-dessus du plan. J’ai demandé à Codex de les remplacer par un menu dans l’en-tête pour garder plus de place au plan. Le changement est resté dans la même issue jusqu’à ce que je valide le menu. Les deux PR permettent de suivre les étapes, du rattachement d’un plan à son pavillon jusqu’à son ouverture dans le menu. [PR du rattachement #53](https://github.com/mllabonte/iris/pull/66) · [PR du sélecteur #12](https://github.com/mllabonte/iris/pull/73)

Ce qui m’a simplifié le travail, c’est de pouvoir terminer chaque issue après son essai. Quand j’ai préparé la 0.4, le jalon regroupait déjà les cinq changements prévus et les PR montraient ce qui avait été vérifié. J’ai repris cette liste pour les notes de version, puis posé un seul tag sur le commit qui réunissait le tout. [Publication IRIS v0.4.0](https://github.com/mllabonte/iris/releases/tag/v0.4.0)

Pour comprendre ce qui avait changé dans ma façon de préparer une version, il faut revenir au moment où j’ai dû établir le contenu de la 0.3.

## Le moment difficile

Plusieurs sujets avaient avancé dans la même branche. En filtrant les issues par jalon, j’en retrouvais deux dans la 1.0 qui étaient déjà livrées dans la 0.2. Il a fallu retourner dans l’historique pour vérifier à quel moment j’avais réglé le retrait d’une prise et le problème de zoom sur le plan. [Issue #8](https://github.com/mllabonte/iris/issues/8) · [Issue #37](https://github.com/mllabonte/iris/issues/37)

Même après la remise, en ouvrant VS Code, je me suis demandé pourquoi j’étais encore sur `iris-v1`. Qu’est-ce que j’avais commencé à programmer pour la 1.0 ? En comparant la branche avec `main`, j’ai trouvé un seul commit de plus. Il résumait dans un document les travaux que j’envisageais pour la suite.

J’ai conservé une copie de ce commit et supprimé les deux branches devenues inutiles, `iris-v1` et `iris-v0.2`, sur mon poste et sur GitHub. Le travail de la 0.2 était déjà intégré à `main`. Je peux toujours retrouver les versions livrées à partir de leurs tags.

### Ce que je cherchais dans Git et GitHub

Quand je disais que ma PR « visait la 1.0 », je mélangeais deux questions. Dans quelle branche est-ce que je vais intégrer mon travail ? Dans quelle version est-ce que je vais le livrer ? La première réponse est restée `main` tout le long. La deuxième a changé en cours de route.

| Élément | La question que je me pose | Exemple dans IRIS |
| --- | --- | --- |
| **Issue** | Qu’est-ce que je veux pouvoir faire et comment vais-je le vérifier ? | #53 limite le choix des piles au pavillon du plan. |
| **Périmètre** | Quelles issues me permettent d’arriver au même résultat ? | « Choisir un plan par pavillon » regroupe #53 et #12. |
| **Statut** | Où en est le travail ? | Une issue peut être prête à réaliser (*Todo*) et encore sans version prévue. |
| **Jalon GitHub** (*milestone*) | Qu’est-ce que je prévois de livrer ensemble ? | J’ai rattaché les quatre issues #59 à #62 à la 0.3. |
| **Branche** | Où est-ce que je travaille sur ce changement ? | J’ai créé `issue-12_selection-plans-par-lieu` à partir de `main` pour programmer le sélecteur. |
| **Commit** | Qu’est-ce que j’ai enregistré à cette étape ? | Je peux retrouver la modification du schéma et lire les différences avec la révision précédente. |
| **Push** | Qu’est-ce que j’ai envoyé sur GitHub ? | Si je pousse une correction sur la même branche, elle apparaît dans la PR ouverte. |
| **Pull request** (PR) | Qu’est-ce que je propose d’intégrer ? | La PR #56 rassemble les changements, les vérifications et les liens vers les quatre issues. |
| **Fusion** | Quand ces changements sont-ils entrés dans `main` ? | La fusion de la PR #56 a aussi fermé les quatre issues liées. |
| **Tag** | Quel état exact du dépôt ai-je retenu ? | `v0.3.0` pointe sur le commit qui inclut la dernière révision du schéma. |
| **Release GitHub** | Où peut-on retrouver la version publiée et lire ce qu’elle contient ? | J’ai donné au prof le lien vers la publication associée à `v0.3.0`. |

En regardant l’historique de la 0.3, j’ai trouvé un exemple qui m’a aidé à comprendre la différence entre la fusion et la publication. Si j’avais posé le tag au moment de la fusion, la dernière révision du schéma aurait manqué à la remise.

```text
c3af470   Fusion de la PR #56 dans main
    ↓
7e95cc7   Dernière révision du schéma de données
    ↓
v0.3.0    Tag sur 7e95cc7 → publication sur GitHub
```

## Ce que je ferais différemment

Pour une prochaine version, je commencerais par remettre les issues en ordre. C’est ce travail de préparation qui m’a permis de choisir ce que je voulais livrer ensemble en 0.4.

### Reprendre les issues une par une

Je pensais au départ que j’avais seulement quelques jalons à corriger. Finalement, j’ai pratiquement recommencé la planification depuis le début. Au moment de faire le ménage, j’avais **59 issues dans le tableau, dont 21 terminées**. Si je m’étais limité aux issues ouvertes, j’aurais eu de la difficulté à déterminer ce qui restait réellement à faire. [Tableau GitHub Projects d’IRIS](https://github.com/users/mllabonte/projects/1)

J’ai repris le tableau en plusieurs passes.

1. **Revenir à la première version utilisable.** Qu’est-ce qu’IRIS me permettait déjà de faire ? Ajouter une prise, empêcher une double affectation et retrouver la prise sur le plan. J’ai regroupé ces trois issues dans le périmètre *Noyau*.
2. **Comparer les demandes avec le logiciel.** Je croyais avoir réglé l’ajustement de la position d’une prise. En relisant les critères, j’ai vu que j’avais amélioré le déplacement d’une prise existante. Il me restait à permettre l’ajustement du repère provisoire pendant l’ajout, avant même que la prise soit enregistrée. [Issue #59](https://github.com/mllabonte/iris/issues/59) · [Issue #42](https://github.com/mllabonte/iris/issues/42)
3. **Revoir les regroupements.** J’avais classé les ajouts selon qu’ils étaient requis, souhaités ou à faire plus tard. Ça m’aidait peu à choisir les changements qui allaient ensemble. Même en les regroupant par sujet, j’ai dû m’y reprendre. Retirer une prise, repérer deux étiquettes identiques et consulter l’historique d’une prise étaient dans le même groupe. Je pouvais pourtant livrer chacun de ces résultats séparément.
4. **Établir l’ordre de réalisation.** Pour chaque groupe, je me suis demandé ce qui devait déjà fonctionner pour que je puisse essayer la suite. J’ai aussi relevé les règles qu’il me restait à préciser avant de programmer.
5. **Revoir les versions prévues.** J’ai conservé les jalons des livraisons passées et retiré ceux que j’avais attribués d’avance aux issues ouvertes. Je peux maintenant préparer une issue sans avoir à deviner si elle sortira dans la 0.4, la 0.5 ou la 1.0.

Cette reprise du tableau m’a permis de mettre en pratique la nouvelle méthode. Je pouvais choisir une issue dont le résultat était clair, ouvrir sa branche, vérifier le résultat, puis retrouver son état dans Projects. Quand venait le temps de publier, le jalon me donnait la liste des changements que j’avais validés.

### Dans quel ordre est-ce que je m’y prendrais ?

Sur le plan, mon premier geste serait de sélectionner un pavillon. J’aurais donc eu le réflexe de commencer par le sélecteur, l’issue #12. Mais comment est-ce que je peux demander à IRIS de me montrer les plans d’un pavillon si je ne lui ai jamais indiqué à quel pavillon appartient chaque plan ?

> **D’abord #53.** Rattacher chaque plan à son pavillon. Au moment d’ajouter une prise, vérifier qu’IRIS me propose uniquement les piles de ce pavillon.
>
> **Ensuite #12.** Choisir le campus, le pavillon et l’étage. Vérifier que les bonnes prises apparaissent quand je passe d’un plan à l’autre.
>
> **#46 peut attendre.** J’ai déjà deux plans pour faire l’essai. Je peux donc vérifier le parcours avant de développer l’importation d’un nouveau fond.

C’est en faisant cet exercice que j’ai pu donner un sens au périmètre **Choisir un plan par pavillon**. J’ai retenu ce parcours pour la 0.4 et rattaché les deux issues à ce jalon. [Issue #53](https://github.com/mllabonte/iris/issues/53) · [Issue #12](https://github.com/mllabonte/iris/issues/12) · [Issue #46](https://github.com/mllabonte/iris/issues/46)

## Deux conversations qui documentent la démarche

La conversation sur la 0.4 montre comment j’ai préparé une branche, essayé l’interface et demandé une retouche avant de fusionner. [Une issue à la fois jusqu’à IRIS 0.4]({{ '/articles/une-issue-a-la-fois-jusqua-iris-0-4/' | relative_url }})

L’entretien blanc m’a donné une autre façon de revenir sur le projet. J’ai expliqué les décisions du schéma en partant de gestes concrets sur le plan et dans l’inventaire. [Défendre le schéma d’IRIS à l’oral]({{ '/articles/defendre-le-schema-iris/' | relative_url }})

## Les décisions et les problèmes que je retiens

Le suivi du brassage m’a donné un exemple de ce qui peut arriver quand une décision écrite en base change les choix encore possibles à l’écran. J’ai repris les scénarios de doublons à partir des relevés, des écarts et du brassage enregistré. [Le même numéro sur deux ports]({{ '/articles/le-meme-numero-sur-deux-ports/' | relative_url }})

J’ai aussi documenté le déploiement initial et la manière de rapprocher un import et un brassage déjà saisi. [ADR 005 · Premier déploiement avec Docker et SQLite](https://github.com/mllabonte/iris/blob/main/docs/adr/005-premier-deploiement-docker-sqlite.md) · [ADR 006 · Importer les raccordements](https://github.com/mllabonte/iris/blob/main/docs/adr/006-importer-les-raccordements.md)

Pour la 0.5, j’ai essayé de remplacer le fond du Niveau 2 après avoir rogné le haut de la page. Le nouveau cadrage pouvait déplacer l’apparence des murs sous les prises déjà placées. J’ai retenu un alignement du nouveau fond sur le repère de l’étage, avec une comparaison avant son activation, pour garder les coordonnées des prises. [ADR 007 · Valider un fond de plan avant son activation](https://github.com/mllabonte/iris/blob/main/docs/adr/007-valider-le-remplacement-d-un-fond-de-plan.md)

Avant la 0.4, j’ai aussi dû vérifier ce que contenait l’ancienne branche `iris-v1` avant de repartir de la version remise. Cet épisode relie mes premières hésitations sur la publication à la décision de travailler par issue. [Repartir de main après la remise de la 0.3]({{ '/articles/repartir-de-main-apres-la-0-3/' | relative_url }})
