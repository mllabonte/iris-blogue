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

Les neuf premiers tests passent localement et sur GitHub Actions, où ils se rejouent à chaque push.

## Ce que je laisse sur le plan

*Suite du 28 novembre 2026.*

J’ai séparé le local du numéro. Le local passe en majuscules et `38` devient `038`. À l’écran, le plan porte ce numéro court. Un clic ouvre la fiche, où je retrouve le local. Pour le brassage, je saisis le numéro du commutateur, son module et le port un champ à la fois. Le module commence à `1`. Si je tape `49` comme numéro de port, le formulaire me le signale tout de suite.

Deux prises rapprochées suffisaient à montrer que l’étiquette débordait trop à droite. Vex a mesuré l’espace occupé au zoom de travail. Avec le carré aux coins arrondis, la largeur est passée de 53 à 30 pixels. Je peux donc voir le numéro quand je travaille sur une zone précise. En vue d’ensemble, les carrés restent cliquables et le numéro apparaît sur la prise que je sélectionne.

## Lire le résultat des tests

En ouvrant GitHub Actions, j’ai compté onze lignes. Je cherchais les douze tests d’IRIS. Je voulais comprendre ce que GitHub avait réellement vérifié après mon push.

Les onze lignes étaient les étapes du job. Il y avait entre autres l’installation de Python, la vérification des migrations et **Exécuter les tests Django**. C’est dans cette dernière étape que tournent les douze tests d’IRIS. J’ai demandé à Vex d’afficher le détail. Avec `--verbosity 2`, le journal donne maintenant le nom et le résultat de chaque test. Je peux suivre une règle que j’ai définie, comme le refus d’un port déjà assigné, jusqu’au résultat du test qui la vérifie.

## Les choix de ce premier jalon

Je démarre avec **Python et Django**. La première fonction d’IRIS part d’un formulaire, écrit une prise en base puis l’affiche sur le plan. Django réunit les outils pour relier ces gestes et tester le parcours. Flask m’aurait laissé assembler davantage de pièces. FastAPI aurait eu du sens en commençant par une API. [L’échange sur le choix du framework]({{ '/articles/de-la-premiere-issue-a-une-premiere-version-locale/' | relative_url }})

### Où faire tourner IRIS ?

Pour l’instant, Django tourne sur mon portable et **SQLite** garde les prises de démonstration dans un fichier. GitHub Pages héberge le blogue. Pour la livraison finale, je prévois une démo en ligne avec des données fictives, accessible sans installation. Il reste à choisir où l’héberger et à vérifier comment les données de la démo seront conservées entre les déploiements.

Au cégep, je considère deux façons de faire tourner l’application en interne, directement sur un serveur Windows ou dans un conteneur Docker. Le cégep a déjà SQL Server. Avant de retenir cette base pour IRIS, je veux vérifier sur une instance d’essai que les migrations s’appliquent et que les règles de raccordement tiennent, notamment quand plusieurs prises restent sans port assigné.

Après le retour sur le jalon, j’ai voulu comprendre ce qui devait changer dans la configuration de Django avant de mettre la démo en ligne. [Lire la conversation sur la clé secrète de Django]({{ '/articles/la-cle-secrete-de-django/' | relative_url }}).

## Du besoin au test, sur une carte

En suivant une prise, je peux remonter du repère à l’issue qui l’a fait naître et descendre jusqu’aux tests qui vérifient son raccordement. J’ai réuni ce cheminement dans une carte. La ligne du haut renvoie aux billets. Celle du bas explique chacun des douze tests et le résultat attendu.

- [Lire la carte « Comprendre IRIS » en PDF]({{ '/assets/livrables/comprendre-iris.pdf' | relative_url }}) pour voir l’ensemble, puis suivre les étapes et leurs liens.
- [Télécharger la carte complète (.xmind)]({{ '/assets/livrables/comprendre-iris.xmind' | relative_url }}) pour explorer les branches dans Xmind.

Les liens de la carte vers le code et les issues s’ouvrent avec un accès au dépôt privé d’IRIS.

La prochaine étape se trouve à l’autre bout du câble. Je veux retrouver la prise dans la grille du panneau.
