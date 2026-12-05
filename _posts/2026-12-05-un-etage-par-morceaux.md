---
title: "Un étage par morceaux"
description: "Le plan réel ralentissait IRIS. Pour garder la netteté et retrouver mes prises au même endroit, j’ai dû revoir ce que le navigateur reçoit."
---

Sur le plan fictif, je pouvais passer de la vue d’ensemble à une prise sans y penser. En ouvrant le vrai plan d’étage, le zoom et le glissement ont commencé à accrocher. J’avais seulement quelques repères à l’écran. Dans certains laboratoires, il faudra en lire et en sélectionner plus de quarante. Avant de changer leur forme ou de délimiter des blocs, je voulais savoir ce qui coûtait déjà si cher avec si peu de prises. J’ai ouvert l’issue #45 pour suivre le problème.

## Le fichier pesait 16,4 Mo. Il contenait surtout 174 millions de pixels.

Le plan fictif fait **2 400 × 1 500 pixels**. Le vrai plan en fait **16 384 × 10 619**, soit près de 48 fois plus. Mon écran n’affiche qu’une partie de ces pixels à la fois. Pourtant, IRIS demandait l’image entière dès l’ouverture, puis agrandissait le même fond quand je tournais la molette.

J’ai envisagé de réduire les dimensions de l’image. La vue d’ensemble y gagnerait, mais au zoom de travail je pourrais perdre les petits numéros de locaux. Une compression sans perte aurait gardé ces détails et pu réduire le poids à télécharger. Le navigateur aurait encore eu autant de pixels à décoder et à afficher. J’ai aussi envisagé un fond par bloc. L’idée reste utile comme raccourci. Pour commencer, je voulais pouvoir traverser l’étage librement sans avoir à nommer et à découper chaque secteur.

## Garder la vue d’ensemble et charger le détail en chemin

J’avais le PDF d’origine. Sa page 2 contient les traits et les textes sous forme vectorielle. En comparant le même secteur au même zoom, j’ai vu que le rendu direct du PDF gardait les lettres et les murs plus nets que le PNG agrandi. Il devenait possible de fabriquer plusieurs niveaux de détail à partir d’une seule source.

J’ai essayé le principe dans une petite page locale avant de l’intégrer à IRIS. Au départ, je vois l’étage entier dans un aperçu léger. Quand je zoome, IRIS demande de petites images détaillées, les **tuiles**, pour la zone visible et ses voisines. L’image déjà à l’écran reste là pendant le chargement. En glissant, je découvre les tuiles suivantes. En revenant sur mes pas, je peux retrouver celles qui sont encore en mémoire. À l’essai, je ne voyais pas passer ces chargements. C’était le comportement que je cherchais.

![Du PDF vectoriel à l’aperçu complet et aux tuiles demandées au zoom]({{ '/assets/plan-par-tuiles/du-pdf-aux-tuiles.png' | relative_url }})

Le script traite le PDF à l’avance. Il produit un aperçu et des tuiles **WebP sans perte**. La page d’accueil sert ensuite ces images. La molette peut donc changer le cadrage sans demander de convertir à nouveau le PDF.

![Deux captures du plan réel dans IRIS à des niveaux de zoom différents, autour de la prise 005]({{ '/assets/plan-par-tuiles/iris-vue-et-detail.png' | relative_url }})

*Deux niveaux de zoom autour de la prise 005 sur le plan réel. Le cadrage montre les locaux utiles à l’exemple.*

## Changer le fond et retrouver la prise 005

Le PDF et le PNG représentaient le même étage. En les superposant à fort zoom, j’ai vu un léger décalage des murs et une petite différence d’échelle. En remplaçant le fond tel quel, j’aurais pu faire glisser visuellement une prise vers le mauvais côté d’un mur.

Le prototype proposait un alignement que je pouvais examiner avec un curseur de transparence. J’ai comparé le tracé autour du local où j’avais placé `005`. Avec l’alignement proposé, le repère restait au bon endroit. Dans IRIS, le fond PDF est positionné dans **le cadre du plan qui existait déjà**. Quand je rouvre une prise, son repère est dessiné à partir de ses coordonnées enregistrées. Quand je clique pour en ajouter ou en déplacer une, IRIS mesure le nouveau point dans ce même cadre.

![L’ancien et le nouveau fond sont superposés, puis alignés autour d’un repère qui reste fixe]({{ '/assets/plan-par-tuiles/alignement-des-reperes.png' | relative_url }})

Cette distinction compte pour le modèle de données. Les coordonnées `x` et `y` décrivent une position relative à l’étage. Le fichier d’image illustre cet étage. **Plusieurs images peuvent servir à l’afficher tout en partageant la même position enregistrée pour chaque prise.**

## Vérifier ce que le changement règle

| Mesure sur le même poste dans Chrome | Ancien PNG | Rendu par tuiles |
| --- | ---: | ---: |
| Poids du fond chargé à l’ouverture | 16,4 Mo | 192 ko |
| Intervalles d’affichage de plus de 33,5 ms pendant 72 changements de zoom | 8 | 1 |

À l’ouverture, le navigateur a reçu environ **86 fois moins d’octets pour le fond**. Ce rapport mesure le volume chargé au départ. Le deuxième essai portait sur la fluidité de cette séquence de zoom, sur ce poste et avec ce plan.

Pour vérifier que le gain tenait aussi dans l’application, j’ai fait rejouer le parcours sur une copie de ma base. Une prise a été ajoutée, déplacée, puis retrouvée au point choisi après rechargement. Les **21 tests Django** et les deux contrôles GitHub Actions sont passés. J’ai fermé la #45 après cette vérification. [Bilan de l’issue #45](https://github.com/mllabonte/iris/issues/45#issuecomment-7440772297) · [Commit du correctif](https://github.com/mllabonte/iris/commit/2b20ee1)

Pour l’instant, le fond est préparé localement. La prochaine étape sera d’intégrer cette préparation à l’administration d’IRIS. Je veux pouvoir déposer un PDF, choisir une page, puis vérifier la superposition si je remplace un plan. Le problème de départ tenait dans un geste très ordinaire, celui de tourner la molette. C’est aussi celui que je reprendrai pour vérifier le prochain plan.
