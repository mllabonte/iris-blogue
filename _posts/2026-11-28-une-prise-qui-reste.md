---
title: "Une prise qui reste"
description: "Du repère provisoire à la prise enregistrée, puis aux premiers tests d’IRIS sur GitHub."
---

La dernière fois, je pouvais faire glisser le plan sous ma souris. Cette fois, il fallait qu’un clic fasse quelque chose qui dure. Vex a essayé le formulaire dans Chrome avec une prise fictive, A103-007. Après avoir rechargé la page, il a retrouvé le repère à l’endroit choisi, avec sa fiche. [Naviguer dans le plan]({{ '/articles/un-petit-pas-pour-iris/#naviguer-dans-le-plan' | relative_url }})

Dans mon équipe, les administrateurs tiennent l’inventaire à jour et les opérateurs le consultent avant d’intervenir. Aujourd’hui, retrouver un raccordement peut demander de passer du plan draw.io au panneau dans Excel, puis au commutateur en SSH. Je veux consigner le raccordement une fois et laisser au prochain le moyen de le retrouver. [Le trajet de la prise sur le terrain]({{ '/articles/la-dualite-de-l-intervention-physique-et-electronique/' | relative_url }})

## Du clic à SQLite

Le clic pose d’abord un repère provisoire. Si j’annule, il disparaît. Si j’enregistre, IRIS conserve ses coordonnées par rapport à l’image, de 0 à 1 sur chaque axe. Le repère peut ainsi retrouver sa place, quelle que soit la taille de la fenêtre. La fiche conserve aussi le type de pose, l’état et le raccordement. J’ai gardé la possibilité de saisir une prise avec une position de panneau et aucun port de commutateur renseigné.

## Quand une position est déjà prise

Avec Vex, j’ai choisi les tests intégrés à Django. Ils créent leur propre base et rejouent des cas que je veux pouvoir expliquer. Deux prises actives qui revendiquent la même position sur le même panneau déclenchent un refus. Il en va de même pour un port de commutateur. Je peux réutiliser le même numéro sur un autre équipement. Ces règles sont vérifiées dans SQLite, jusque dans un essai qui écrit directement en base.

Les neuf tests passent localement et sur GitHub Actions, où ils se rejouent à chaque push.

## Les choix de ce premier jalon

Je garde **Python, Django et SQLite** pour l’essai sur mon portable. Django réunit les modèles, les formulaires et les tests. Flask m’aurait laissé assembler davantage de pièces et FastAPI convenait si je commençais par une API. [L’échange sur le choix du framework]({{ '/articles/de-la-premiere-issue-a-une-premiere-version-locale/' | relative_url }})

L’hébergement de la démo avec des données fictives reste à choisir. Pour l’installation interne, j’envisage Docker et le SQL Server du cégep. Il me reste à vérifier que les migrations et les règles d’affectation y fonctionnent. La prochaine étape dans IRIS est plus proche. Je veux retrouver la prise à l’autre bout du câble, dans la grille du panneau.
