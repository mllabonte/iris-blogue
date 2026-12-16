> Projet IRIS, dépôt mllabonte/iris. #53 et #12 sont dans le jalon 0.4. Crée une issue distincte et ajoute-la à Projects pour permettre la suppression dans Administration → Campus, Pavillons, Salles de télécommunication, Râteliers, Piles de commutateurs, Familles de commutateurs, Modèles de commutateur et Modèles de panneaux de raccordement. Autorise la suppression seulement en l’absence de références. Affiche la raison du blocage et applique la règle côté serveur.
>
> Continue de me signaler les décisions qui méritent un ADR et les échanges qui pourraient servir de transcription pour le jalon 3.
>
> Crée une issue pour un bug : Deux piles de commutateurs dans la même salle de télécommunication peuvent porter exactement le même nom. Ce devrait être une validation.
>
> Valide que les issues portent les bons statuts ou attributs, incluant le périmètre.

Je vais vérifier le jalon 0.4 et les champs du projet GitHub, puis créer les deux issues et contrôler leur classement avec #53 et #12.

Le connecteur GitHub confirme que #53 est terminée et que #12 est ouverte, toutes deux dans le même jalon. Je vais utiliser la compétence de pilotage du navigateur pour vérifier les champs propres à GitHub Projects, que le connecteur ne propose pas.

J’ai créé #67 et #68. Le projet classe déjà la gestion des piles et des modèles dans « Configurer les lieux et les râteliers ». Je vais reprendre ce périmètre pour les deux issues et les placer en `Todo` pour le jalon 0.4.

J’ai créé [#68 — Suppression des entrées d’administration sans référence](https://github.com/mllabonte/iris/issues/68) et [#67 — Noms de piles en double dans une même salle](https://github.com/mllabonte/iris/issues/67). Les deux sont dans le [projet IRIS](https://github.com/users/mllabonte/projects/1) et le jalon **IRIS v0.4**.

- **#68** couvre les huit sections demandées. La suppression exige l’absence de références, le serveur applique la règle au moment de supprimer et l’interface indique les dépendances qui bloquent l’opération.
- **#67** demande au serveur de refuser un nom identique dans la même salle à la création, au renommage et au déplacement d’une pile. Le formulaire indique le conflit sur le champ du nom.

| Issue | Statut vérifié | Étiquette | Périmètre |
|---|---|---|---|
| [#12](https://github.com/mllabonte/iris/issues/12) | `Todo` | `story` | Choisir un plan par pavillon |
| [#53](https://github.com/mllabonte/iris/issues/53) | `Done` | `story` | Choisir un plan par pavillon |
| [#67](https://github.com/mllabonte/iris/issues/67) | `Todo` | `bug` | Configurer les lieux et les râteliers |
| [#68](https://github.com/mllabonte/iris/issues/68) | `Todo` | `story` | Configurer les lieux et les râteliers |

J’ai choisi pour les nouvelles issues le périmètre déjà utilisé pour la gestion des lieux, des piles et des modèles. Le classement de #12 et #53 était cohérent avec leur état.

**ADR et transcription du jalon 3.** La politique de suppression sans cascade mérite un ADR si elle devient une règle générale d’IRIS. Cet échange est un bon extrait de transcription pour documenter la raison du blocage affichée à l’écran, la vérification côté serveur et la portée de l’unicité du nom à une salle.

> Je veux travailler sur le bogue #67. Sais-tu quoi faire selon la nouvelle procédure? (nouvelle branche, etc.)

Je vais vérifier la procédure dans le dépôt, puis préparer la branche de #67 à partir de la base prévue.

Oui. La branche locale `issue-67_noms-de-piles-uniques-par-salle` est active. Je l’ai créée depuis `main`, après avoir vérifié que `main` et `origin/main` pointaient sur le même commit (`105d857`). J’ai passé [#67](https://github.com/mllabonte/iris/issues/67) à **In Progress** dans GitHub Projects. Le PDF de remise est toujours présent comme fichier non suivi. La branche est encore locale et la correction reste à faire.

On commence par reproduire le doublon. Ensuite, on repère où l’enregistrement laisse passer le nom identique, on corrige la validation côté serveur et on ajoute un test de régression. Le test doit couvrir le refus dans une même salle et l’acceptation dans deux salles différentes. Après vérification, on fait un commit ciblé, on pousse la branche et on ouvre une PR vers `main` avec `Fixes #67`.

**Jalon 3.** L’échange qui reliera la reproduction, la cause et la vérification du correctif est un bon candidat pour une transcription. Je signalerai un ADR si l’enquête mène à une décision qui s’applique au-delà de ce bogue, par exemple une politique commune de gestion des doublons historiques.

> Procède pour l'issue 67. Pas d'ADR, c'est trop minime.
> Mentionne seulement si c'est un candidat ADR majeur, une conversation qui mérite vraiment d'être conservé.

Je vais reproduire le doublon, corriger la validation et vérifier les cas voisins.

Le test a reproduit le doublon à la création et au renommage. Il passe avec la validation en place. La base locale contient aussi un groupe de doublons existants, que j’ai repéré en lecture seule. Je lance maintenant la suite complète.

Le correctif de [#67](https://github.com/mllabonte/iris/issues/67) est dans la [PR #69](https://github.com/mllabonte/iris/pull/69), ouverte vers `main`. Django refuse le doublon à la création, au renommage ou au déplacement d’une pile et affiche l’erreur sur le champ du nom. Deux piles dans des salles différentes peuvent toujours porter le même nom.

Les **56 tests Django** passent. Sur GitHub, le contrôle du push a réussi et celui de la PR était encore en attente à la dernière vérification.

La vérification en lecture seule a trouvé **un groupe de doublons dans la base locale**. Les entrées ont été conservées pour correction manuelle.

> C'est bon ça fonctionne. Commit, push, PR, ferme, etc..

Les deux commits sont déjà poussés et la PR #69 est ouverte. Je vais vérifier la CI, fusionner la PR et confirmer la fermeture de #67 dans GitHub et Projects.

La [PR #69](https://github.com/mllabonte/iris/pull/69) a été fusionnée dans `main` après la réussite des deux contrôles CI. Le correctif et le PDF de remise du jalon 2 sont intégrés dans des commits distincts.

L’[issue #67](https://github.com/mllabonte/iris/issues/67) est fermée et son statut dans Projects est **Done**. La branche locale `main` est synchronisée avec `origin/main` et le dossier de travail est propre.

> Tu as oublié de fermer la branche issue-67.
>
> Fais toute la chaine pour l'issue 68 jusqu'au test, puis on pourra fermer le tout après.

Je vais supprimer les branches fusionnées de #67, puis préparer #68, implémenter la suppression protégée et m’arrêter après les tests.

Deux relations échappaient à la protection voulue. Supprimer une salle pouvait détacher ses piles, et supprimer un modèle de commutateur pouvait effacer ses groupes de ports. Elles bloquent désormais la suppression. Je vérifie les huit catégories, y compris les requêtes directes et les droits.

J’ai supprimé la branche de #67 localement et sur GitHub.

[#68](https://github.com/mllabonte/iris/issues/68) est **In Progress** sur `issue-68_suppression-administration`. Les huit catégories demandées ont maintenant une action **Supprimer** avec confirmation. Le serveur bloque la suppression si la fiche est référencée et l’écran indique les types de références en cause. Cela couvre aussi les piles rattachées à une salle et les groupes de ports d’un modèle de commutateur.

Les **59 tests Django** passent. Ils couvrent les huit catégories, le refus des requêtes directes non autorisées et la conservation des références. La migration a été appliquée localement. Le correctif est prêt pour ton essai dans Administration. Les changements sont encore locaux, avant le commit, le push et la PR.

> Parfait ça fonctionne. Tu peux fusionner et tout fermer.
>
> Ouvre une nouvelle issue et travailler sur celle-ci. Dans la section Piles de commutateurs, segmente les piles par pavillon, trier en ordre alphabétique à l'intérieur. Utilise l'ordre déjà établi pour les niveaux supérieurs si requis.
>
> ![Liste des piles de commutateurs dans Administration](../assets/iris-v0-4/piles-administration.png)

Je vais publier #68, vérifier la CI, puis fusionner et fermer l’issue et sa branche. Ensuite, je créerai l’issue de regroupement des piles et la traiterai sur une nouvelle branche.

#68 est fusionnée et fermée, et sa branche a été supprimée localement et sur GitHub. J’ai ouvert #70. Elle reprend l’ordre configuré des campus et des pavillons, avec un groupe en fin de liste pour les piles sans salle.

La [PR #71](https://github.com/mllabonte/iris/pull/71) a été fusionnée après la réussite de la CI. L’[issue #68](https://github.com/mllabonte/iris/issues/68) est fermée, marquée **Done** dans Projects, et sa branche a été supprimée localement et sur GitHub.

J’ai créé l’[issue #70](https://github.com/mllabonte/iris/issues/70) dans le jalon **IRIS v0.4**. Dans **Piles de commutateurs**, les groupes sont maintenant séparés par pavillon et suivent l’ordre configuré des campus et des pavillons. Les piles sont triées alphabétiquement dans chaque groupe. Les piles sans salle apparaissent à la fin, dans leur propre groupe.

Les **60 tests Django** passent. #70 est **In Progress**, sur la branche locale `issue-70_regrouper-piles-par-pavillon`, prête pour ton essai avant publication.

> C'est bon ça fonctionne. Fusionne et ferme.
>
> Programme l'issue #12

Je vais publier et fusionner #70, puis fermer l’issue et supprimer sa branche. Ensuite, j’implémenterai le sélecteur de plans de #12 sur une branche dédiée.

#70 est fusionnée et fermée. Pour #12, je réutilise le titre du plan comme libellé d’étage, ce qui permet d’afficher « 4e et 5e étages » sans migration. Je vérifie aussi que les liens et les actions sur les prises restent associés au plan ouvert.

La [PR #72](https://github.com/mllabonte/iris/pull/72) a été fusionnée après la réussite de la CI. L’[issue #70](https://github.com/mllabonte/iris/issues/70) est fermée et marquée **Done** dans Projects. Sa branche a été supprimée localement et sur GitHub.

L’[issue #12](https://github.com/mllabonte/iris/issues/12) est implémentée sur `issue-12_selection-plans-par-lieu` et prête pour ton essai. Le sélecteur **Campus → Pavillon → Étage** filtre les choix et réinitialise ceux qui deviennent incompatibles. Le titre existant sert de libellé d’étage et peut couvrir plusieurs étages. Chaque plan s’ouvre par un lien direct, affiche ses propres prises et conserve le plan sélectionné lors des opérations sur ces prises.

Les **62 tests Django** passent. J’ai aussi vérifié dans Chrome les choix en cascade, leur réinitialisation et l’ouverture d’un plan sans pavillon. #12 reste **In Progress**, avec les changements locaux avant publication.

> J'aimerais plutôt avoir un menu du genre pour sauvegarder de l'espace vertical.
> Hiérarchie du plan centré (entre Plan de repérage et le bouton Consultation) : Saint-Jérôme - Principal - Niveau 1. Avec un encadré pour savoir qu'il s'agit d'un menu. Lorsqu'on positionne la souris sur le texte, on voit la hiérarchie qui s'ouvre : Campus, Pavillon, Étage.
>
> ![Exemple de menu qui se déploie au survol](../assets/iris-v0-4/exemple-menu-survol.png)
>
> ![Ancien sélecteur de plan avec les trois champs au-dessus du plan](../assets/iris-v0-4/selecteurs-au-dessus-du-plan.png)

Je vais déplacer le sélecteur dans l’en-tête, entre « Plan de repérage » et « Consultation », avec un menu qui s’ouvre au survol et reste accessible au clavier et au toucher.

Le sélecteur est maintenant centré dans l’en-tête, entre **Plan de repérage** et **Consultation**. Son encadré affiche le chemin du plan courant, par exemple **Saint-Jérôme – Principal – Niveau 1**.

Au survol, le menu s’ouvre en trois colonnes **Campus**, **Pavillon** et **Étage**, sans repousser le plan vers le bas. Un clic sur un étage ouvre directement le plan correspondant. Le menu s’ouvre aussi au clic, au toucher ou au clavier, et Échap le referme.

Les **62 tests Django** passent. J’ai vérifié le menu dans Chrome à deux largeurs. Les changements de #12 restent sur la branche locale, prêts pour ton essai.

> Excellent. Ferme le tout. Et on peut pousser IRIS en version 0.4. Résume moi ce qui a été fait.
