---
title: "Une prise qui reste"
description: "Le premier enregistrement d’IRIS, les choix qui le rendent possible et les tests qui le vérifient."
---

Sur le plan, il suffit d’un clic pour poser un repère. Derrière ce point, il y a un câble, une position dans un panneau et parfois un port de commutateur. Pour ce premier jalon, je voulais qu’après un rechargement de la page, IRIS retrouve le point et le chemin du câble.

## Qui doit retrouver la prise?

Les administrateurs réseau tiennent l’inventaire à jour. Les opérateurs le consultent pour localiser une prise ou préparer une intervention. Aujourd’hui, l’information se partage entre un plan draw.io, une représentation du panneau dans Excel et la description d’un port consultée en SSH. Chaque outil tient un bout du câble. Quand une mise à jour manque, il faut refaire le trajet à la main. Avec IRIS, je veux consigner le raccordement une fois et pouvoir le retrouver depuis le plan.

## Faire tourner IRIS sur mon portable

J’ai choisi **Python et Django**. Django me donne déjà les modèles, les formulaires et les outils de test dont j’ai besoin. J’ai considéré Flask pour sa légèreté et FastAPI pour une approche centrée sur une API. Pour cet essai, je voulais commencer par une page où je peux saisir une prise et la retrouver. [De la première issue à une première version locale]({{ '/articles/de-la-premiere-issue-a-une-premiere-version-locale/' | relative_url }})

**SQLite** suffit pour cette première version locale sous Windows. Pour la suite, j’envisage une démo hébergée avec des données fictives et une installation interne, possiblement dans Docker avec le SQL Server du cégep. Le choix de l’hébergeur de la démo reste ouvert. Je veux aussi vérifier que les migrations et les contraintes d’affectation fonctionnent sur SQL Server avant d’étendre le modèle.

## Vérifier que le raccordement tient

Avec Vex, j’ai choisi les tests intégrés à Django. Ils créent une base de test séparée. Vex a vérifié dans Chrome qu’une prise sans port de commutateur revient au même endroit après rechargement. Les tests vérifient aussi qu’on peut réutiliser un numéro sur un autre équipement et qu’une deuxième affectation à la même position ou au même port est refusée.

Les neuf tests passent localement et sur GitHub Actions. Le prochain morceau sera la vue du panneau. Je pourrai alors partir de la prise sur le plan et la retrouver à l’autre bout du câble.
