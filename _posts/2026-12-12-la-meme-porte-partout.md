---
title: "La même porte, partout"
date: 2026-12-12 08:46:14 -0500
description: "Des comptes aux râteliers, j’ai appris à faire de la navigation une partie du travail plutôt qu’un détour."
---

Quand j’ai voulu repartir avec un inventaire vide, je pouvais déjà ajouter des données par l’administration de Django. Le premier problème s’est vu avant même de créer un campus. La page changeait complètement de vocabulaire et de disposition. En arrivant là depuis IRIS, j’avais l’impression de changer d’outil pour poursuivre la même tâche.

## Donner une place à chaque décision

J’ai repris les encadrés repliables de la gestion des comptes pour regrouper les pavillons et les salles par campus. Le menu latéral suit la hiérarchie des lieux.

Je fixe l’ordre des campus et des pavillons pour retrouver les salles par nom dans chacun. Pour les commutateurs, je cherche d’abord la pile, puis le numéro du membre.

## Revenir par le même chemin

À mesure que l’application gagnait des écrans, la bannière changeait selon la page. Le plan avait un bouton **Panneaux**. Les panneaux avaient **Retour au plan**. L’éditeur avait encore son propre retour. Chaque ajout réglait un trajet particulier. Pris ensemble, ils obligeaient à réapprendre où regarder.

J’ai retenu trois menus dans la bannière. **Consultation** donne accès aux plans et aux panneaux. **Administration** mène à la configuration et à l’éditeur de râteliers quand le compte possède les droits. **Compte** reste au même endroit pour les actions personnelles. Le raccourci **Aménager ce râtelier** appartient à la vue du râtelier, puisqu’il désigne l’équipement que j’ai déjà sous les yeux. Dans l’éditeur, je peux revenir à sa consultation ou à la liste des râteliers.

L’autre choix concerne les droits. Une permission donne accès à la consultation des panneaux et une autre autorise l’aménagement. Les opérateurs peuvent lire le raccordement. Même en ouvrant directement l’adresse de l’éditeur, un opérateur ne peut pas modifier le râtelier. La constance de l’interface aide à retrouver le chemin. Les vérifications de Django déterminent qui peut le prendre.

Ce que j’ai voulu garder de ces allers-retours est simple. Quand je change de page, j’aimerais savoir où je suis arrivé à partir de ce que je reconnais déjà. C’est la même idée que dans [La position, le geste, le réflexe…]({{ '/articles/la-position-le-geste-le-reflexe/' | relative_url }}), appliquée à l’échelle de l’application.
