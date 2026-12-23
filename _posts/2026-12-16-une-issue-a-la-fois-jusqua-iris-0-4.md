---
title: "Une issue à la fois jusqu’à IRIS 0.4"
description: "Trois passages de la conversation où j’ai essayé une nouvelle façon de gérer les branches, les essais et la publication d’IRIS."
---

Pour la 0.4, je voulais pouvoir vérifier une issue à la fois et savoir ce qui était prêt à entrer dans la version. Cette conversation montre comment j’ai posé cette façon de travailler, ce que j’ai dû reprendre après une fusion et la place qu’a gardée mon essai dans l’interface.

## La conversation

### Repartir de main

> Je veux travailler sur le bogue #67. Sais-tu quoi faire selon la nouvelle procédure? (nouvelle branche, etc.)

Oui. La branche locale `issue-67_noms-de-piles-uniques-par-salle` est active. Je l’ai créée depuis `main`, après avoir vérifié que `main` et `origin/main` pointaient sur le même commit (`105d857`). J’ai passé [#67](https://github.com/mllabonte/iris/issues/67) à **In Progress** dans GitHub Projects. Le PDF de remise est toujours présent comme fichier non suivi. La branche est encore locale et la correction reste à faire.

[…]

### Aller jusqu’au nettoyage de la branche

> Tu as oublié de fermer la branche issue-67.
>
> Fais toute la chaine pour l'issue 68 jusqu'au test, puis on pourra fermer le tout après.

Je vais supprimer les branches fusionnées de #67, puis préparer #68, implémenter la suppression protégée et m’arrêter après les tests.

[…]

### Essayer l’interface avant de fusionner

> J'aimerais plutôt avoir un menu du genre pour sauvegarder de l'espace vertical.
> Hiérarchie du plan centré (entre Plan de repérage et le bouton Consultation) : Saint-Jérôme - Principal - Niveau 1. Avec un encadré pour savoir qu'il s'agit d'un menu. Lorsqu'on positionne la souris sur le texte, on voit la hiérarchie qui s'ouvre : Campus, Pavillon, Étage.
>
> ![Exemple de menu qui se déploie au survol]({{ '/assets/iris-v0-4/exemple-menu-survol.png' | relative_url }})
>
> ![Ancien sélecteur de plan avec les trois champs au-dessus du plan]({{ '/assets/iris-v0-4/selecteurs-au-dessus-du-plan.png' | relative_url }})

Je vais déplacer le sélecteur dans l’en-tête, entre « Plan de repérage » et « Consultation », avec un menu qui s’ouvre au survol et reste accessible au clavier et au toucher.

[…]

Dans le premier essai de #12, le sélecteur fonctionnait, mais utilisait une rangée au-dessus du plan. J’ai pu demander une retouche dans la même issue et essayer le menu compact avant de donner le feu vert. L’autre détail que je retiens est la branche de #67, restée ouverte après la fusion. À partir de #68, sa suppression a fait partie de l’étape de fermeture.

Dans mon bilan du jalon 3, je reviens sur ce qui m’a amené à adopter une branche et une PR par issue, puis à regrouper les changements validés dans une seule version. [Faire avancer IRIS par étapes]({{ '/articles/faire-avancer-iris-par-etapes/' | relative_url }})

*Les passages omis dans le billet sont signalés par « […] ». Le fichier s’arrête à la demande de publier la 0.4.* [Transcription source en Markdown](https://github.com/mllabonte/iris-blogue/blob/main/transcriptions/transcription-iris-v0-4.md)
