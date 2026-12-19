---
title: "Du cercle, au carré, au rectangle"
description: "Comment les repères du plan ont évolué et ce que leurs formes et couleurs indiquent dans IRIS."
---

Au début, une prise apparaissait sur le plan comme un point avec une étiquette à côté. J’ai remplacé ce point par un carré aux coins arrondis, avec le numéro à l’intérieur. En travaillant ensuite sur le plan par tuiles, je me suis aperçu qu’un rectangle plus plat prenait moins de place le long des murs. C’est cette forme que j’ai reprise dans IRIS. [Le plan par tuiles]({{ '/articles/un-etage-par-morceaux/' | relative_url }})

![Évolution du repère, du point avec étiquette au carré, puis au rectangle]({{ '/assets/reperes-du-plan/formes.png' | relative_url }})

Le problème était concret. Plusieurs prises peuvent se trouver le long d’un même mur. En ramenant le numéro à l’intérieur du repère, je réduis la distance entre l’étiquette et la prise à laquelle elle appartient. La forme plus basse laisse aussi davantage de place aux éléments dessinés autour du repère.

## Garder la prise au même endroit

Le repère change de taille selon le zoom. En vue d’ensemble, il peut se faire discret. En zoomant ou en sélectionnant une prise, je retrouve son numéro. La forme, le libellé et la zone cliquable s’organisent autour d’un même point sur le plan.

![Un petit repère en vue d’ensemble et le numéro visible au zoom, au même point d’ancrage]({{ '/assets/reperes-du-plan/ancrage.png' | relative_url }})

Les coordonnées enregistrées sont relatives au cadre du plan. Par exemple, **x = 0,40 et y = 0,65** placent le point à 40 % de la largeur depuis la gauche et à 65 % de la hauteur depuis le haut. Le gabarit transmet ces valeurs au CSS. Quand le zoom change, le navigateur agrandit ou réduit le cadre affiché et recalcule la position à l’écran. Le CSS centre la forme sur ce point. La prise sélectionnée garde son numéro visible, même si je suis en vue d’ensemble.

| Geste | Effet visible | Donnée enregistrée |
| --- | --- | --- |
| Zoomer ou sélectionner la prise | L’affichage change autour du même point. | Les coordonnées sont conservées. |
| Déplacer la prise et enregistrer | Le repère change d’ancrage. | Les coordonnées de la prise changent. |
| Modifier le type de pose | La forme et la couleur s’adaptent. | Le type de pose change. |


Ce découpage m’a aidé à savoir quoi vérifier. Django contrôle que les coordonnées du point d’ancrage restent dans le plan. La taille du repère demande aussi un essai dans le navigateur, en particulier près d’un bord où une forme centrée peut dépasser de l’image.

## Reconnaître le type de pose

Dans draw.io, je distinguais déjà visuellement les prises en surface, au plafond et les cas particuliers. J’ai repris cette façon de lire le plan dans l’issue #15. Une prise en **surface** a un repère bleu aux coins légèrement arrondis. Une prise au **plafond** a un repère ocre plus arrondi. Le type **Autre** est violet avec un contour en tirets. La légende près des filtres donne le sens de ces codes. [Issue #15](https://github.com/mllabonte/iris/issues/15) · [IRIS v0.7.0](https://github.com/mllabonte/iris/releases/tag/v0.7.0)

![Exemples des formes et couleurs par type de pose et du point d’exclamation pour une prise à vérifier]({{ '/assets/reperes-du-plan/legende.png' | relative_url }})

Le type de pose reste visible sur une prise **à vérifier**, signalée par un petit **!** pour attirer l’attention sur l’anomalie de câblage. Les prises retirées sont grises lorsqu’elles sont affichées.

## Les choix qu’on a déjà faits

En partant d’un repère, je sais où chercher selon le changement. Le gabarit fournit le numéro et le libellé accessible. Le JavaScript transmet l’état du zoom et de la sélection. Le CSS règle la forme, la taille et la couleur. C’est une façon concrète de voir la **responsabilité unique** de SOLID et la **cohésion**. Les règles visuelles sont regroupées là où je vais les modifier. Le **couplage** se voit dans ce que les fichiers doivent partager. Le CSS dépend par exemple de l’état du zoom fourni par le JavaScript. Pour passer du carré au rectangle, j’ai pu changer les règles visuelles en gardant cet échange et les coordonnées enregistrées.

| Si je veux… | Je commence par… | Ce que je vérifie |
| --- | --- | --- |
| Réduire la hauteur du repère | Les règles CSS du repère. | Lisibilité le long du mur et zone cliquable. |
| Changer le moment où apparaît le numéro | L’état de zoom ou de sélection et les règles CSS qui le lisent. | Vue générale, zoom et prise sélectionnée. |
| Corriger un numéro ou une position | La fiche, le formulaire et le modèle de prise. | La même information après rechargement de la fiche et du plan. |

En suivant le bouton **Enregistrer**, je passe plutôt par la vue, le formulaire et le modèle. La fiche et le repère s’appuient sur la même prise. Le principe **DRY** s’applique à l’information elle-même. Si je corrige le numéro dans la fiche, le repère reprend cette valeur sans qu’il faille maintenir une deuxième étiquette.

L’import des descriptions de ports me ramène à **YAGNI**. Le copier-coller est le premier besoin concret. Si on ajoute plus tard la lecture directe des commutateurs, les deux sources pourront transmettre les mêmes informations aux règles de rapprochement. C’est là que l’**inversion de dépendance** de SOLID pourrait aider. La règle de rapprochement recevrait les descriptions de ports et le code de lecture se chargerait de leur provenance. L’ADR fixe déjà ce qu’IRIS peut enregistrer automatiquement et ce qui exige une décision humaine. [ADR 006](https://github.com/mllabonte/iris/blob/main/docs/adr/006-importer-les-raccordements.md)
