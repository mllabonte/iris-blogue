---
title: "Une place pour chaque câble"
description: "Comment la vue des râteliers a relié les gestes d’un technicien aux règles de l’inventaire."
---

Dans la salle, un commutateur a une place dans le râtelier. Sur une fiche de prise, je note plutôt le nom d’une pile et une adresse comme `3/1/17`. J’ai réalisé que le même mot, « commutateur », désignait deux choses. La pile regroupe les appareils. Le troisième membre est un appareil physique et peut être monté dans un autre râtelier que les deux premiers. Le cas est consigné dans [l’issue #48](https://github.com/mllabonte/iris/issues/48).

## Ce que le dessin devait respecter

J’ai d’abord essayé une page locale avec des râteliers, des façades et des ports. Les panneaux alternés montraient les impairs en haut et les pairs en bas. Le rendu m’a plu parce qu’il reprenait la lecture de l’équipement réel. Quand la gestion a été intégrée à IRIS, j’ai retrouvé des formulaires fonctionnels, mais les unités étaient devenues une liste. J’avais gagné l’enregistrement dans SQLite et perdu une partie de ce qui m’aidait à voir la salle.

Le choix a été de conserver la façade et de la dessiner à partir des montages enregistrés. Un panneau de 48 ports occupe deux unités et son aperçu les montre toutes les deux pendant le déplacement. Pour un panneau de 24 ports, une unité suffit. Je peux glisser un équipement ou choisir sa position dans une liste, puis confirmer. Si une unité requise est déjà occupée, le serveur refuse le montage. Pour les descriptions longues, j’ai essayé de réduire le texte et de le mettre sous l’étiquette. Le compromis retenu est un nom court sur la façade, avec le texte complet dans une bulle et dans la fiche.

Au début, j’ouvrais le même formulaire pour déplacer un panneau et pour modifier sa fiche. Même avec un panneau sélectionné, le formulaire me proposait aussi de choisir un commutateur. J’ai séparé les actions selon ce que je veux faire sur le terrain. Pour déplacer le panneau dans le même râtelier, je choisis sa nouvelle unité. Pour le transférer, je choisis le râtelier de destination et l’unité où le monter. Pour corriger son nom ou sa description, j’ouvre la fiche du panneau.

## Suivre un trajet avec la même prise

Quand je sélectionne un port occupé, je vois la prise associée, puis son brassage, s’il est renseigné. Un câble relie les deux ports quand ils sont dans le même râtelier. Si le câble mène à un autre râtelier de la salle, le tracé descend jusqu’à sa carte. Le clic sur cette carte ouvre le port correspondant.

![Vue de consultation d’IRIS. Un câble jaune relie la position 5 du panneau PP-1 au port 17 du troisième commutateur.]({{ '/assets/rateliers/trajet-prise-commutateur.png' | relative_url }})

*Exemple fictif dans IRIS. La prise A102-005 arrive à la position 5 du panneau PP-1. Le câble de brassage rejoint le port 17 du troisième commutateur de la pile Stack-A201. La fiche à droite permet de retrouver la prise sur le plan.*

Ce détour a révélé une distinction importante. Une adresse de port peut être enregistrée alors que le commutateur correspondant n’est pas encore monté dans IRIS. Dans ce cas, je peux lire l’adresse. La vue seule ne suffit pas pour savoir où dessiner le câble. C’est aussi ce qui rend utile la séparation entre la pile, son membre physique et son montage.

Avec cette distinction, j’ai pu conserver une consultation sobre et un éditeur qui lui ressemble. Les deux lisent les mêmes données. L’un aide à suivre le câble, l’autre sert à documenter les changements après l’intervention.

Un détail m’a ramené à la qualité de la finition. Dans la légende, les accents de « Trajet sélectionné » avaient été remplacés par des points d’interrogation. Le texte a été corrigé dans le gabarit UTF-8 et vérifié dans la consultation. [Issue #47](https://github.com/mllabonte/iris/issues/47)
