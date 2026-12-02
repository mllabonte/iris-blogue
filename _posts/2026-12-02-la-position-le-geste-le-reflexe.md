---
title: "La position, le geste, le réflexe..."
description: "Dans IRIS, la fiche donne une place au bouton Déplacer. Le réflexe ramène la souris sur le plan."
---

Je pensais surtout à la place du bouton **Déplacer**. En dessinant le plan et la fiche côte à côte, j’ai compris que la place d’un bouton dit aussi sur quoi il agit. J’ajoute une prise depuis le plan, là où je cherche sa place. Je déplace une prise depuis sa fiche, là où je vois déjà laquelle j’ai choisie. 

Cet échange intégral avec Vex revient sur ces choix qui paraissent anodins à première vue, mais qui sont chargés d'importance pour la personne qui les exploite.

## La conversation :

> Je veux travailler sur l'Issue #6 - Déplacer une prise réseau. Comment vois-tu ceci? Pour information, le bouton "Ajouter une prise" est tout de même simple et il est toujours présent, mais il y aurait d'autres avenues, comme le clic droit par exemple, si Django peut capter l'action. Il y a aussi le boîte à outils qui regroupe les actions possibles. Il faut garder en tête que si nous ajoutons un nouveau droit ou un nouveau rôle, le visuel ne doit pas changer et tout redessiner. As-tu des idées? Je veux quelque chose de moderne et surtout intuitif.

Je garderais **« Ajouter une prise » visible** pour les personnes autorisées, et je mettrais **« Déplacer la prise » dans la fiche de la prise sélectionnée**. L’ajout concerne le plan entier. Le déplacement concerne la prise que tu as devant toi.

### Le parcours que je propose pour l’issue #6

1. **Cliquer sur le repère.** La fiche s’ouvre à droite. On voit le numéro et le local de la prise à laquelle on s’apprête à toucher.
2. **Choisir « Déplacer la prise ».** La fiche indique **« Choisis le nouvel emplacement de la prise 005 »**. Le plan reste au même zoom et tu peux encore le faire glisser.
3. **Cliquer au nouvel endroit.** L’ancien repère reste visible et un carré en pointillés montre l’emplacement proposé. Tu peux cliquer ailleurs pour ajuster le choix.
4. **Cliquer sur « Enregistrer le déplacement » ou « Annuler ».** À l’enregistrement, Django valide les coordonnées et met à jour la prise existante. Après rechargement, tu retrouves la même prise au nouvel endroit, avec sa fiche et son raccordement. [Issue #6](https://github.com/mllabonte/iris/issues/6)

Ce parcours reprend le geste que tu connais déjà avec **Ajouter une prise** : cliquer sur le plan, voir un repère provisoire, puis confirmer. La différence visible, c’est qu’en déplacement tu vois **d’où la prise part et où elle va**. [Placement actuel](https://github.com/mllabonte/iris/blob/d782631/static/iris/placement.js)

### Où mettre les actions ?

**Je commencerais avec un bouton texte dans la fiche.** Quand la prise aura plusieurs commandes, comme **Déplacer**, **Corriger le raccordement** et **Retirer**, elles pourront se regrouper sous un bouton **Actions ▾** au même endroit. Une boîte à outils au-dessus du plan conviendrait mieux aux commandes qui concernent l’ensemble du plan, comme le zoom et les filtres.

**Le clic droit serait un bon raccourci.** Le navigateur le capte en JavaScript, et Django reçoit la demande quand tu confirmes le déplacement. Un clic droit sur un carré pourrait ouvrir les mêmes actions que la fiche, pour **ce carré précis**. Le bouton visible donne aussi accès au déplacement au clavier ou sur un écran tactile. [Événement `contextmenu`](https://developer.mozilla.org/en-US/docs/Web/API/Element/contextmenu_event) · [Commandes accessibles au clavier](https://www.w3.org/WAI/ARIA/apg/patterns/menu-button/)

### Préparer les rôles sans redessiner la page

Le plan et la fiche gardent la même disposition. **Chaque commande dépend d’un droit précis**, par exemple *ajouter une prise*, *déplacer une prise* ou *modifier le brassage au commutateur*. Si un futur gestionnaire peut déplacer une prise, sa fiche affiche **Déplacer** au même endroit que celle de l’administrateur. Django vérifie ce droit au moment d’enregistrer. Le raccordement au commutateur garde sa permission distincte. [ADR proposé sur la présentation et les permissions](https://github.com/mllabonte/iris/blob/729fda6/docs/adr/001-presentation-commune-et-permissions.md)

Pour le premier essai, je prendrais **le bouton dans la fiche et le déplacement sur le plan affiché**. Il y a une distinction métier à valider avant de coder : est-ce que **Déplacer** sert d’abord à corriger le repère dans le même local, ou veux-tu aussi couvrir le déménagement vers un autre local dès cette issue ? Ce deuxième cas peut changer l’étiquette de la prise, puisque le local en fait partie.

> C'est une bonne idée pour la position actuelle en pointillées.
>
>
> Quand on ajoute une prise dans la base de données, le test des limites est valider. Il faut s'assurer que le test est exécuté à nouveau avec le déplacement.
>
>
> Pour l'emplacement, j'ai penser exactement la même chose, regarde même ce que j'avais écris! :
>
> "Pour l'emplacement, c'est vrai qu'un menu "Actions" serait adéquat. Présentement dans le coin supérieur droit, il y a les paramètres du zoom (-, + et Vue d'ensemble). Pour ma part, je suis habitué de voir les options de zoom au bas de l'écran. On pourrait déplacer ces trois boutons dans la bannière inférieure qui explique le zoom, à droite."
>
>
> Le problème que je viens tout juste de me rendre compte, c'est que l'action d'ajouter ou de déplacer une prise sont des actions qui seront exécutées très fréquement. Concernant la modification (ta dernière quesiton), un simple "crayon" pour entrer en mode édition est suffisant et toutes les informations d'une prise pourront être modifiées, inlcuant le local par exemple. Cependant, il n'y a pas de champ "localisation", donc pour le déplacement ce n'est pas intuitif.
>
>
> Également, concernant l'ajout d'une nouvelle prise, le fait que le bouton soit inclus dans la fiche d'une prise n'est pas logique, car l'action ne dépend pas d'avoir une sélection préalable, comme les autres actions, incluant la suppression.
>
>
> As-tu une idée pour :
>
> 1. Segmenter les actions requérant une sélection préalable et les actions sans sélection;
> 2. Fournir les actions de manière intuitive et permettant de les exécuter rapidement;
> 3. Ne pas limiter le nombre d'actions dans l'une ou l'autre catégorie, afin de se garder la possibilité d'en ajouter.

Je ferais **deux zones d’actions stables** : au-dessus du plan pour ce qui s’applique à l’inventaire, et dans l’en-tête de la fiche pour ce qui s’applique à la prise sélectionnée. Ton idée de mettre le **zoom en bas à droite**, dans la bannière d’aide, libère justement le haut du plan pour les commandes de travail.

```text
┌ Plan d’étage ─────────────────────────┬ Prise 005 · Local A102 ────────────┐
│ [ + Ajouter une prise ]  [ Plus ▾ ]   │ [ Déplacer ]  [ ✎ ]  [ Actions ▾ ] │
│                                      │                                   │
│              PLAN                    │ Fiche de la prise                 │
│                                      │                                   │
│ Molette pour zoomer   [−] [+] [Vue d’ensemble]                           │
└──────────────────────────────────────┴───────────────────────────────────┘
```

| Zone | Accès direct | Quand d’autres commandes s’ajoutent |
|---|---|---|
| **Plan** | **Ajouter une prise**, accessible dès que le plan est ouvert | **Plus ▾** peut regrouper les commandes moins fréquentes qui concernent le plan. |
| **Fiche** | **Déplacer** et le **crayon Modifier** dès qu’une prise est sélectionnée | **Actions ▾** accueille les commandes moins fréquentes, comme le retrait ou la suppression. |

Je garderais **Ajouter** et **Déplacer** à un clic, puisque tu les utiliseras souvent. Les menus prennent le relais quand il y a des commandes à regrouper. Un futur clic droit sur un repère pourrait ouvrir les mêmes actions que sa fiche. Pour les rôles, les zones restent au même endroit et **les droits déterminent les commandes affichées**. Django vérifie aussi le droit au moment d’enregistrer.

### Le déplacement et le crayon ont chacun leur utilité

**Déplacer** ouvre directement le mode de placement. L’ancienne position apparaît **en pointillés**, et le nouvel emplacement est indiqué par un repère plein. Tu peux déplacer le plan, zoomer et essayer un autre point avant de confirmer. **Annuler** rétablit l’affichage initial.

Le **crayon** ouvre la fiche en édition. J’y ajouterais une ligne **« Emplacement sur le plan »** avec un bouton **« Changer l’emplacement »**, qui déclenche le même mode que **Déplacer**. Le **local** reste un champ éditable. Tu peux ainsi corriger rapidement un repère avec **Déplacer**, ou changer **le local et le repère dans le même enregistrement** si la prise a réellement changé de pièce.

Pour **#6**, j’ajouterais un test ciblé au déplacement : envoyer une nouvelle coordonnée hors de l’image, vérifier que Django la refuse, puis relire la prise en base pour confirmer qu’elle est toujours à son emplacement initial. Un second test vérifierait qu’un déplacement valide met à jour **la prise existante** et qu’on la retrouve au nouvel endroit après rechargement. La CI exécutera ces tests avec la commande Django déjà en place.

Le premier essai que je ferais : **Ajouter au-dessus du plan, Déplacer dans la fiche, zoom en bas à droite**. Ça permet de juger les trois emplacements en utilisant réellement IRIS, avant de décider de ce qui mérite d’entrer dans les menus.

> Avec ton schéma c'est beaucoup plus clair.
>
> J'aime bien les boutons avec des petites icônes devant le texte pour la compréhension intiutive de l'action. Si c'est possible, chacune des actions devraient être précédée d'une icône (le crayon aurait donc "Modifier" à droite de son icône).
>
> Finalement, le bouton "Déplacer" peut être dans la boîte d'action, je crois que ce sera assez efficace de cette façon.
>
> Pour le clic droit, intègre le maintenant en reprenant les mêmes menus d'actions respectifs. Un clic droit sur une prise affiche toutes les actions associées à une sélection préalable et un clic droit dans le "vide" affiche les actions d'une prise (Ajouter pour le moment).
>
> Pour l'instant, laisse de côté le bouton "Changer l'emplacement" en mode édition. Je veux voir le résultat avant d'aller dans cette direction.
>
> Je suis d'accord pour les tests.
>
> Tu peux modifier le code comme nous venons de convenir. Je vais essayer le tout localement avant de la pousser sur GitHub sur notre nouvelle branche.

C’est prêt à essayer sur ta branche locale `jalon-2-architecture-donnees`, sans commit ni push.

- **Plan** : **Ajouter une prise** est au-dessus du plan, et les commandes de zoom sont en bas à droite.
- **Fiche** : **✎ Modifier** ouvre les champs de la prise. **Déplacer la prise** se trouve dans **Actions**.
- **Clic droit** : dans le vide, le menu propose **Ajouter une prise**. Sur un repère, il propose **Déplacer** et **Modifier** pour la prise visée.

En déplacement, **l’ancien repère est en pointillés** et le nouvel emplacement apparaît en carré plein. Tu peux cliquer ailleurs pour ajuster le point avant d’enregistrer. **Annuler** te ramène à la position initiale. Pour l’instant, le changement d’emplacement passe par **Actions → Déplacer la prise**.

Les **16 tests Django passent**, dont le refus d’une coordonnée hors du plan et la conservation de la position initiale en cas de refus. J’ai aussi vérifié les deux menus, l’annulation, le déplacement après rechargement et l’édition dans Chrome sur une base temporaire. **Aucune migration n’est nécessaire.**

---

*Cette transcription reprend l’échange dans son intégralité, à l’exception de sections volontairement omises pour préserver la continuité de la lecture.*
