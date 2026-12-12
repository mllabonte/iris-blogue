---
title: "Ce que le plan m’a appris"
date: 2026-12-12 09:12:51 -0500
description: "Bilan du jalon 2. Du plan par tuiles au brassage, les essais ont précisé le modèle de données et les chemins de navigation."
---

Au premier jalon, je pouvais placer une prise et la retrouver en rouvrant IRIS. Au deuxième, j’ai essayé le même geste sur un vrai plan d’étage. Tout fonctionnait encore, mais tourner la molette suffisait à faire accrocher la page. C’est de là qu’est parti mon premier choix d’architecture pour les plans.

## Décision architecturale

J’ai choisi de préparer les images à l’avance à partir du PDF. IRIS affiche d’abord un aperçu de l’étage entier, puis charge les tuiles détaillées autour de la zone que je regarde. Le navigateur gère le cadrage et le chargement. Les coordonnées des prises restent enregistrées dans le cadre de l’étage, qui sert aussi à aligner le nouveau fond.

J’ai envisagé de réduire la résolution. La page aurait eu moins de pixels à traiter, au prix de la lisibilité des numéros de locaux quand je zoome. Compresser l’image sans perte aurait pu réduire le téléchargement, mais le navigateur aurait encore dû décoder l’image entière. J’ai aussi pensé à découper l’étage par blocs. Cette solution aurait demandé de définir et d’entretenir les limites de chaque bloc dans l’administration, notamment à l’ajout ou au remplacement d’un plan. Les tuiles sont générées automatiquement par le script de préparation. J’ai ainsi pu garder un étage continu, avec la possibilité d’ajouter plus tard des raccourcis vers les blocs si le besoin se confirme.

### Une navigation commune entre le plan et les râteliers

L’ajout des râteliers m’a donné deux points de départ pour suivre une prise. Je peux partir du local sur le plan ou de son port sur le panneau. J’ai regroupé ces accès dans une bannière commune et prévu un raccourci de la consultation vers l’éditeur du râtelier déjà ouvert. Le raccourci est réservé aux comptes qui ont la permission d’aménager les râteliers. [La même porte, partout](https://mllabonte.github.io/iris-blogue/articles/la-meme-porte-partout/) raconte les essais qui ont mené à ce choix.

Sur le plan, je peux corriger une prise au moment où je la repère. Dans la salle, suivre un câble et déplacer un équipement sont deux tâches distinctes. J’ai gardé l’aménagement dans un écran dédié, accessible depuis le râtelier consulté. [ADR 001](https://github.com/mllabonte/iris/blob/main/docs/adr/001-presentation-commune-et-permissions.md)

## Obstacle rencontré et résolution

Le ralentissement se produisait alors que j’avais seulement quelques repères à l’écran. J’ai comparé le plan fictif et le vrai plan, puis essayé les tuiles dans une page locale avant de les intégrer. Sur le même poste dans Chrome, le fond est passé de 16,4 Mo à 192 ko à l’ouverture. Pendant la même séquence de zoom, j’ai relevé huit intervalles d’affichage de plus de 33,5 ms avec le PNG, puis un avec les tuiles.

La fluidité n’était qu’une partie de l’essai. Il fallait encore retrouver les prises au bon endroit. La superposition des deux fonds m’a permis de vérifier l’alignement autour de la prise `005`. J’ai aussi pu ajouter et déplacer une prise sur une copie de la base, puis la retrouver après rechargement. Les captures, les mesures et le parcours de vérification se trouvent dans [Un étage par morceaux]({{ '/articles/un-etage-par-morceaux/' | relative_url }}).


### Des râteliers qui se lisent comme sur le terrain

**Obstacle.** Le prototype dessinait les râteliers comme je les vois dans une salle de télécommunication, mais mes changements restaient dans le navigateur. Pour les enregistrer, j’ai d’abord privilégié une liste des montages et des formulaires. C’était une façon directe de vérifier quel équipement occupait quelle unité et de bloquer les chevauchements. Ce choix d’interface a fait disparaître la façade. Avec la liste, je pouvais lire qu’un panneau commençait à U43. Sur le dessin, je voyais d’un coup d’œil qu’il occupait U43 et U42, qu’il restait un espace sous lui et que les ports impairs étaient sur la rangée du haut.

**Solution.** J’ai repris la façade du prototype et je la dessine maintenant à partir des montages enregistrés dans SQLite. IRIS utilise la position et la hauteur des équipements pour les placer, puis la disposition du panneau pour dessiner ses ports. Dans l’éditeur, je peux choisir une unité sur la façade et le serveur vérifie qu’il y a assez de place avant d’enregistrer.

J’avais d’abord organisé l’écran autour de ce que je devais enregistrer. Sur le terrain, je commence par regarder ce qui est au-dessus, en dessous et à portée de câble. La base garde les positions exactes. La façade me permet de les lire comme dans la salle. [Une place pour chaque câble]({{ '/articles/une-place-pour-chaque-cable/' | relative_url }}) montre le résultat.

### Une adresse valide en apparence

Le formulaire a accepté `3/2/34` pour une pile vide. L’adresse avait la bonne forme, mais elle ne désignait aucun port réel. IRIS propose maintenant les membres et les ports à partir de l’inventaire. Django vérifie à son tour que le membre existe, qu’il a un modèle et que le module et le port sont configurés.

## Ce que le schéma révèle du domaine

**Sur le plan et au panneau.** Je reprends la prise fictive `A102-005`. Son plan et ses coordonnées me disent où la trouver dans le local A102. Dans la salle de télécommunication, son câble fixe se termine à la position 5 du panneau **A1er étage - A**. Il faut renseigner ces deux emplacements pour pouvoir retrouver les deux extrémités. Le `005` identifie la prise dans son local. Le `5` identifie un port du panneau. Ils coïncident dans cet exemple et peuvent être différents. Dans les deux vues, je consulte la même fiche de prise.

**Du panneau au commutateur.** Je peux inventorier une prise avant son brassage et laisser ce raccordement vide. Dans les données de démonstration, `A102-005` est brassée vers la pile **SW-01**, à l’adresse `1/1/12`. Les trois chiffres désignent le membre de la pile, le module de ce membre et le port du module. Les modèles décrivent les ports disponibles et la famille fixe la limite commune du nombre de membres.

**Du commutateur à sa place dans la salle.** La pile regroupe les appareils du point de vue du réseau. Le montage donne la position physique de chaque appareil, avec son râtelier et son unité. Je peux donc répartir une pile sur deux râteliers voisins. Je peux aussi documenter une adresse de brassage avant d’avoir renseigné le montage du commutateur. IRIS peut déjà afficher l’adresse dans la fiche. Le tracé du câble apparaît quand ses deux extrémités sont représentées. [Schéma de données commenté d’IRIS](https://github.com/mllabonte/iris/blob/main/docs/schema-donnees.md)
