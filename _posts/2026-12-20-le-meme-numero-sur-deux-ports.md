---
title: "Le même numéro sur deux ports"
description: "Comment j’ai corrigé le traitement des ambiguïtés de brassage dans IRIS, de l’import à la résolution."
---

En important les descriptions de ports d’une pile de commutateurs, j’ai retrouvé **D113-001** sur deux ports. IRIS repérait déjà la répétition. C’est en essayant de résoudre les écarts que j’ai vu le problème. Je pouvais affecter la même prise aux deux ports l’un après l’autre et faire disparaître les deux écarts. J’ai repris le parcours depuis l’import pour comprendre ce qu’IRIS devait enregistrer à chaque étape.

## Lexique

<table class="lexique-brassage">
  <thead><tr><th scope="col">Terme à utiliser</th><th scope="col">Représentation</th></tr></thead>
  <tbody>
    <tr><th scope="row">Prise ou prise réseau</th><td>Connecteur réseau côté local. Dans IRIS, la prise est représentée sur le plan et possède une clé primaire (ID).</td></tr>
    <tr><th scope="row">Étiquette de prise</th><td>Nom utilisé pour repérer la prise, par exemple <strong>D113-001</strong>. Deux prises distinctes peuvent porter la même étiquette.</td></tr>
    <tr><th scope="row">Brassage</th><td>Connexion réalisée par un cordon de raccordement entre un connecteur du panneau de raccordement et un port de commutateur. Dans IRIS, le brassage d’une prise indique sa pile et son port.</td></tr>
    <tr><th scope="row">Port</th><td>Connecteur physique sur un commutateur. Dans la pile de cet exemple, <strong>1/1/10</strong> désigne le port 10 du module 1 du commutateur 1.</td></tr>
    <tr><th scope="row">Pile</th><td>Ensemble d’un ou de plusieurs commutateurs gérés ensemble. IRIS identifie un port par la pile et son adresse dans cette pile.</td></tr>
    <tr><th scope="row">Panneau de raccordement</th><td>Équipement passif monté dans un râtelier. Le câble permanent d’une prise se termine à une position numérotée du panneau. À l’avant, un cordon relie cette position au port du commutateur.</td></tr>
    <tr><th scope="row">Relevé de port</th><td>Dernière description importée pour un port donné.</td></tr>
    <tr><th scope="row">Écart de brassage ou écart</th><td>Observation qui demande une décision lorsqu’une description importée ne permet pas de confirmer le brassage.</td></tr>
    <tr><th scope="row">Prise introuvable</th><td>Entrée du suivi pour un port libre dans IRIS dont la description désigne une prise qu’on ne peut associer à ce port.</td></tr>
  </tbody>
</table>

## 1. Une étiquette de prise présente sur plusieurs ports

**Scénario de reproduction.** Le premier défaut s’est manifesté lorsque j’ai importé les descriptions de ports d’une pile de commutateurs. Les ports **1/1/1** et **1/1/10** portaient tous les deux l’étiquette **D113-001**. IRIS détectait déjà les doublons de ce genre et créait à ce moment un écart par port.

![Schéma de l’import de D113-001 sur 1/1/1 et 1/1/10 et de la création de deux écarts]({{ '/assets/doublons-brassage/p1-deux-ecarts.svg' | relative_url }})

Dans **Suivi du brassage**, j’ai résolu le premier écart en affectant la prise **D113-001** au port **1/1/1**, comme le suggérait IRIS. La prise était bien associée à **1/1/1**, et l’écart sur **1/1/10** proposait encore d’associer la même prise à ce second port. J’ai donc pu résoudre le deuxième écart. Le brassage courant indiquait désormais **1/1/10** et les deux écarts affichaient **Résolu**, alors que l’association qui avait justifié la résolution du premier n’existait plus.

**Constat.** En base, la prise a un seul port courant. Chaque écart conserve son propre état. Résoudre le premier écart avait deux effets, soit enregistrer **1/1/1** sur la prise et marquer l’écart sur ce port comme **Résolu**. Résoudre le deuxième réécrivait le port sur cette même prise. L’état du premier écart restait en place. J’avais donc deux décisions qui se contredisaient, même si chacune avait été acceptée séparément.

![Schéma des deux résolutions successives et de leurs effets sur le port courant et les états des écarts]({{ '/assets/doublons-brassage/p1-resolution-successive.svg' | relative_url }})

| Action dans l’ancien traitement | Port courant de D113-001 | Écart sur 1/1/1 | Écart sur 1/1/10 |
| --- | --- | --- | --- |
| Enregistrer l’import ambigu | Aucun | À traiter | À traiter |
| Affecter D113-001 à 1/1/1 | 1/1/1 | Résolu | À traiter |
| Affecter ensuite D113-001 à 1/1/10 | 1/1/10 | Résolu | Résolu |

**Solution logique.** Je veux décider une seule fois à quel port correspond la prise. IRIS réunit donc les ports de la même pile qui portent la même étiquette. Je choisis le port à associer à la prise, et IRIS conserve en base le relevé de chacun des ports.

**Programmation.**

    Regrouper les ports d’une même pile qui annoncent la même étiquette.
    Présenter les ports du groupe et les prises qui portent cette étiquette.
    Vérifier que la prise choisie ne figure qu’une fois dans les associations à enregistrer.
    Enregistrer le port choisi sur la prise et résoudre l’écart correspondant.

<details class="code-brassage" markdown="1">
<summary>Voir le code Python qui valide et enregistre les associations</summary>

Extraits de `appliquer_affectations` dans `inventaire/importation_ports.py`.

```python
if len(set(choix.values())) != len(choix):
    raise ValidationError('Une même fiche ne peut pas être affectée à deux ports.')
```

```python
for port, pk in sorted(choix.items(), key=destination_occupee):
    observation = par_port[port]
    fiche = fiches_candidates(observation).filter(pk=pk).first()
    if fiche is None:
        raise ValidationError(f'La fiche choisie pour {port} n’est plus disponible.')
    accepter_import(observation, auteur, fiche)
    observation.save(update_fields=['prise', 'etat', 'resolu_le', 'brassage_resolution'])
```

</details>

**Résolution.** Dans l’aperçu d’import, IRIS signale les deux lignes. Je peux voir d’un coup d’œil que **1/1/1** et **1/1/10** annoncent **D113-001**.

![P1-01. Aperçu de l’import avec la même étiquette D113-001 sur deux ports]({{ '/assets/doublons-brassage/P1-01.png' | relative_url }})

Plus bas, je retrouve la prise **D113-001**, identifiée par son ID, et une seule liste de ports. Je peux y choisir **1/1/1** ou **1/1/10**, ou laisser le groupe à traiter dans le suivi.

![P1-02. Sélecteur qui permet de choisir un port pour la prise D113-001]({{ '/assets/doublons-brassage/P1-02.png' | relative_url }})

Si je sélectionne **Laisser à traiter** et que je confirme l’import, l’ambiguïté est enregistrée comme un écart. Je retrouve le même panneau d’association et le même choix de ports dans **Suivi du brassage**.

## 2. La résolution d’une ambiguïté doit traiter les autres écarts

**Scénario de reproduction.** Une fois les deux ports réunis dans un seul écart visible, j’ai choisi **1/1/1** pour **D113-001**. IRIS a enregistré ce brassage et marqué l’écart comme **Résolu**. Comme les écarts résolus sont masqués par défaut, la ligne a disparu. Je n’avais plus de rappel pour vérifier **1/1/10**, alors que le commutateur annonçait toujours la même étiquette sur ce port.

**Constat.** L’ID est unique dans IRIS. Sur le terrain, deux prises distinctes peuvent porter la même étiquette. En choisissant **1/1/1**, j’ai associé le relevé de ce port à l’ID d’une prise précise. Le relevé de **1/1/10** pouvait correspondre à une autre prise valide encore absente d’IRIS, ou à une erreur dans la description du commutateur. La résolution du premier port avait rendu cette question invisible dans le suivi.

**Solution logique.** Je veux retrouver chaque port qui demande encore une vérification. Pour un port libre dans IRIS sans prise disponible, l’onglet **Prises introuvables** me donne le port, l’étiquette et le motif. Si une autre prise est disponible ou si un autre brassage occupe le port, l’écart reste à examiner. Le relevé de chaque port est conservé.

![Schéma du traitement de 1/1/10 après la confirmation de D113-001 sur 1/1/1]({{ '/assets/doublons-brassage/p2-ports-restants.svg' | relative_url }})

**Programmation.**

    Après avoir confirmé un port, parcourir les autres écarts ouverts de la pile pour cette étiquette.
    Garder l’écart si le port est occupé ou si une autre prise peut lui correspondre.
    Si le dernier relevé porte toujours cette étiquette, que le port est libre
    et qu’il ne reste aucune prise disponible, reclasser l’observation sans ID de prise.

<details class="code-brassage" markdown="1">
<summary>Voir le code Python qui traite les ports restants</summary>

```python
def traiter_ports_restants(observation):
    for autre in ecarts_doublons_ouverts(observation):
        if autre.port == observation.port or fiches_disponibles(autre).exists():
            continue
        if not doublon_peut_devenir_introuvable(autre, observation.prise):
            continue
        classer_port_sans_fiche(autre)
        autre.save(update_fields=['type', 'etat', 'prise', 'raison', 'cle'])
```

</details>

**Résolution.** Dans **Écarts**, je peux consulter la décision enregistrée. Le détail de **1/1/1** montre que le relevé et le brassage retenu concordent. Il affiche aussi la date de résolution.

![P2-01. Brassage de D113-001 confirmé sur 1/1/1 et daté dans le suivi]({{ '/assets/doublons-brassage/P2-01.png' | relative_url }})

Dans **Prises introuvables**, je retrouve **1/1/10** et son étiquette **D113-001**. Le motif indique que la prise connue est déjà attribuée à un autre port. Le compteur affiche un port à identifier. Ces captures proviennent d’essais distincts du même scénario, ce qui explique que l’ID visible en résolution diffère de celui dans l’aperçu de la section précédente.

![P2-02. Le port 1/1/10 reste à identifier dans l’onglet Prises introuvables]({{ '/assets/doublons-brassage/P2-02.png' | relative_url }})

### Le même numéro sur deux ports, sans aucune prise dans IRIS

J’ai importé **D113-011** sur **1/1/10** et **1/1/11**. Aucune prise de ce nom n’existait dans le pavillon. IRIS affichait quand même un groupe dans **Écarts**, parce qu’il vérifiait d’abord si l’étiquette apparaissait plusieurs fois. En ouvrant le groupe, je n’avais aucune prise à sélectionner.

Pour un port libre, IRIS vérifie maintenant si une prise existe avant de chercher laquelle associer. Dans cet essai, les deux ports restent à identifier et chacun a sa propre ligne dans **Prises introuvables**. Les deux relevés restent distincts. Si j’ajoute ensuite une seule prise **D113-011** sans renseigner son brassage, IRIS me demande de choisir entre les deux ports.

| Relevé | Prise déjà enregistrée | Résultat après l’import |
| --- | --- | --- |
| 1/1/10 → D113-011 | Aucune | Prise introuvable |
| 1/1/11 → D113-011 | Aucune | Prise introuvable |

Dans le suivi, chaque ligne garde son adresse de port et son propre état.

![Prises introuvables · deux lignes pour D113-011 sur 1/1/10 et 1/1/11]({{ '/assets/doublons-brassage/CAP-02-DEUX-PORTS-INTROUVABLES.png' | relative_url }})

## La vignette doit être nette et cadrée sur la bonne prise

En vérifiant l’aperçu du plan, j’ai pris comme référence la prise **002, ID 174**. Dans la consultation des plans, son repère est au bord du local **B-131**.

![Plan de référence · prise 002 au bord du local B-131]({{ '/assets/doublons-brassage/CAP-06-PLAN-ID174.png' | relative_url }})

La vignette était trop floue pour lire facilement les noms des locaux. En reprenant la génération de l’image, j’ai aussi constaté que le cadre et le repère pouvaient se retrouver dans un autre secteur, près de **A-127**.

![Avant la correction · vignette floue avec le repère ID 174 décalé par rapport au plan de référence]({{ '/assets/doublons-brassage/CAP-06-VIGNETTE-ID174.png' | relative_url }})

**Netteté.** La vignette partait d’un aperçu du plan entier. Un petit recadrage dans cette image contenait trop peu de détails. IRIS assemble maintenant les tuiles du niveau de zoom le plus détaillé qui couvrent le cadre autour de la prise. Il réduit ensuite l’extrait à la taille de la vignette. Les traits des murs et les noms de locaux restent lisibles.

**Positionnement.** Les coordonnées de la prise sont enregistrées dans le cadre du plan. Pour retrouver la même position dans l’image des tuiles, IRIS multiplie chaque coordonnée par l’échelle du fond, ajoute le décalage, puis convertit le résultat en pixels. Il utilise cette même position pour centrer le recadrage et pour dessiner le repère à l’intérieur de la vignette. Le schéma montre le passage du cadre du plan au fond tuilé.

![Schéma de la projection des coordonnées de la prise vers les pixels du fond]({{ '/assets/doublons-brassage/geometrie.png' | relative_url }})

## 3. Plusieurs prises peuvent porter la même étiquette

J’ai ensuite retourné le problème. Que faire si **deux prises** portent la même étiquette dans le pavillon et que le commutateur l’annonce sur **un seul port** ? Si je choisis selon l’étiquette seule, je peux confirmer le mauvais brassage. Avec **deux prises pour deux ports**, j’ai deux associations à établir. Le nombre de prises et de ports ne me dit toujours pas laquelle correspond à chacun.

![Schéma de deux prises de même étiquette, avec un repère sur le plan et une position de panneau pour chacune]({{ '/assets/doublons-brassage/p3-reperer-les-prises.svg' | relative_url }})

**Première piste.** J’ai d’abord affiché l’ID dans le sélecteur. IRIS pouvait ainsi enregistrer l’association avec la bonne prise. Sur place, pourtant, je lis **D113-001** sur les deux prises. Leur ID n’est écrit nulle part sur le mur.

**Résolution.** J’ai ajouté un aperçu du plan pour retrouver le repère de la prise et le rapprocher de ce que je vois dans le local. Il me manquait encore l’autre côté du parcours. Le câble permanent se termine sur un panneau de raccordement, puis le cordon rejoint le commutateur. Dans l’import comme dans le suivi, je peux maintenant lire le nom du panneau et sa position, puis passer de l’onglet **Plan** à l’onglet **Panneau**. La position de la prise est mise en évidence sur la façade. J’ai ainsi un repère côté local et un autre côté râtelier pour vérifier le même brassage.

| Prises candidates | Ports qui annoncent l’étiquette | Décision |
| ---: | ---: | --- |
| 0 | 1 ou plusieurs | Identifier les prises manquantes. |
| 1 | 1 | Rapprocher les deux si le port est libre ou si le brassage concorde déjà. Une contradiction crée un écart. |
| 1 | 2 ou plus | Choisir le port de la prise. Réexaminer les autres ports. |
| 2 ou plus | 1 | Choisir la prise qui correspond au port. |
| 2 ou plus | 2 ou plus | Associer les ports et les prises par paires. Chaque prise choisie ne peut servir qu’une fois. |

Avec deux prises D113-001, le sélecteur montre les ID **177** et **181** ainsi que leurs positions de panneau. Sur le plan, je peux comparer les deux repères du local.

![Sélecteur des deux prises D113-001 et repères sur le plan]({{ '/assets/doublons-brassage/CAP-03-DEUX-PRISES-PLAN.png' | relative_url }})

Je garde l’ID **177** sélectionné et je passe à **Panneau**. La façade met en évidence la position **1** du panneau D113.

![Vue du panneau D113 avec la position 1 mise en évidence pour la prise ID 177]({{ '/assets/doublons-brassage/CAP-03-DEUX-PRISES-PANNEAU.png' | relative_url }})

### Ajouter une deuxième prise pendant le traitement

J’avais déjà un écart pour **D113-001** sur **1/1/3**, **1/1/30** et **1/1/33**. Une seule prise portait cette étiquette dans IRIS. Quand j’ai créé la deuxième prise sur une autre position de panneau, j’ai retrouvé les deux prises dans l’aperçu, mais chacun des trois ports s’affichait deux fois.

![Avant la correction · six sélecteurs pour trois ports après la création de la deuxième prise]({{ '/assets/doublons-brassage/CAP-03-DEUX-PRISES-TROIS-PORTS-avant.png' | relative_url }})

La clé de l’observation dépendait de l’ID de la prise proposée. Quand je suis passé d’une prise candidate à deux, l’ID unique a disparu de la proposition et IRIS a créé une nouvelle observation pour chaque port. Le commutateur, les ports et l’étiquette étaient les mêmes. J’ai stabilisé l’identité de l’écart et le suivi retient l’observation la plus récente pour chaque port parmi les doublons déjà enregistrés.

| Après l’ajout de la deuxième prise | Résultat |
| --- | --- |
| Ports à examiner | **1/1/3**, **1/1/30** et **1/1/33**, une fois chacun |
| Prises proposées | Les deux prises D113-001, à distinguer par leur emplacement et leur position sur le panneau |
| Après deux associations confirmées | Le troisième port libre reste à identifier |

Les vues **Plan** et **Panneau** ci-dessus montrent le résultat corrigé. Les deux prises sont disponibles derrière chacun des trois sélecteurs.

## 4. L’unicité protège le brassage final, la logique résout les correspondances

Le test à **une prise et deux ports** m’a montré où s’arrête la contrainte en base. Une prise a un seul brassage courant, et SQLite empêche deux prises actives de partager le même port d’une pile. Ces deux règles protègent le résultat **un à un**. Avant ce résultat, une étiquette répétée donne des correspondances possibles **un à plusieurs**, **plusieurs à un** ou **plusieurs à plusieurs**. Le code Django vérifie les associations retenues et décide ce qu’il advient des observations restantes.

| Modèle Django | Ce qu’il enregistre |
| --- | --- |
| `LecturePortBrassage` | La dernière description importée pour un couple pile et port unique. |
| `Prise` | L’ID de la prise, son emplacement, son raccordement au panneau, son brassage courant et sa date de confirmation. |
| `ObservationBrassage` | L’état du suivi par port, le motif, l’ID éventuel de la prise et les données de résolution. |
| `InterventionPrise` | Une trace du changement de brassage avec l’auteur, la date et les valeurs avant et après. |

J’ai vérifié les écritures avec un test qui utilise les ports **2/1/3** et **2/1/20**.

| Action | Relevés et observations | Brassage courant |
| --- | --- | --- |
| Prévisualiser l’import | Aucune écriture. | Inchangé. |
| Confirmer l’import ambigu | Deux relevés enregistrés et deux observations à traiter. | Inchangé. |
| Retenir 2/1/3 | Les deux relevés restent. L’observation sur 2/1/3 est résolue, celle sur 2/1/20 devient introuvable sans ID de prise. | 2/1/3. |
| Prévisualiser le même export | **Conforme · 1** et **Prise introuvable · 1**. Aucune écriture. | 2/1/3. |

Un autre test soumet le même ID pour deux ports dans une seule confirmation. IRIS refuse la demande et la transaction ne laisse aucun relevé ni observation. Avec deux ID distincts affectés à deux ports, le même export devient ensuite **Conforme · 2**. [Tests Django de l’import](https://github.com/mllabonte/iris/blob/main/inventaire/tests_importation_ports.py)

## 5. Quand je crée la prise manquante, IRIS peut retrouver son port

Après une vérification sur place, je peux ajouter la prise qui manquait au plan. À la création, IRIS réexamine les relevés déjà importés. Si le port est libre et que la nouvelle prise est la seule correspondance disponible, IRIS lui affecte ce port et résout l’observation. La prise déjà confirmée conserve son brassage. En cas de doute ou de port occupé, l’observation reste au suivi.

```text
Prise manquante créée sans port
    ↓
IRIS retrouve un seul relevé admissible
    ↓
Brassage enregistré et observation résolue
```

J’ai repris les deux relevés de **D113-011** de la section 2. J’ajoute d’abord la prise **ID 182** sans spécifier de port. Comme le commutateur annonce encore cette étiquette sur **1/1/10** et **1/1/11**, IRIS me laisse choisir. Je retiens **1/1/11**.

![Première prise D113-011 · le sélecteur offre 1/1/10 et 1/1/11]({{ '/assets/doublons-brassage/CAP-05-PRISE-RETROUVEE-1prise2ports.png' | relative_url }})

Après cette décision, je retrouve **1/1/10** dans **Prises introuvables**. Il ne reste qu’un port à identifier.

![Le port 1/1/10 est la seule prise introuvable qui reste pour D113-011]({{ '/assets/doublons-brassage/CAP-05-PRISE-RETROUVEE-1priseintrouvable.png' | relative_url }})

Je crée ensuite la deuxième prise sur le plan, là encore sans indiquer le port. Je vérifie d’abord la prise du haut. Elle se termine sur le panneau **D113**, à la position **11**, et son brassage est toujours confirmé sur **1/1/11**.

![Prise D113-011 du haut · panneau D113 position 11 et brassage conservé sur 1/1/11]({{ '/assets/doublons-brassage/CAP-05-PRISE-RETROUVEE-prise1.png' | relative_url }})

Je sélectionne la prise du bas. Elle se termine sur le panneau **PP-3**, à la position **10**. IRIS l’a associée à **1/1/10**, le dernier port disponible.

![Deuxième prise D113-011 · panneau PP-3 position 10 et port 1/1/10 retrouvé par IRIS]({{ '/assets/doublons-brassage/CAP-05-PRISE-RETROUVEE-prise2.png' | relative_url }})

### Quand la dernière prise est supprimée

En retirant les prises D113-001 de mon essai, j’ai retrouvé le cas inverse. Le suivi continuait d’afficher un écart d’association alors qu’il n’y avait plus de prise à choisir. Les relevés de **1/1/3**, **1/1/30** et **1/1/33** annonçaient toujours D113-001. IRIS réexamine maintenant ces relevés au retrait ou à la suppression. Quand le port est libre et qu’aucune prise active ne correspond, il passe dans **Prises introuvables**. Si des prises restent disponibles, je peux toujours reprendre l’écart.

## 6. Le même geste pendant l’import et dans le suivi

Je peux prendre une décision dès l’aperçu ou la remettre à plus tard. Dans les deux écrans, je veux retrouver le même sélecteur, les mêmes repères et la même vignette. IRIS réutilise donc le panneau d’association. Dans l’import, il se trouve sous le tableau des ports. Dans le suivi, il s’ouvre sous la ligne du groupe.

Dans l’aperçu, **D131-037** apparaît sur **1/1/37** et **2/1/37**, dans deux commutateurs de la pile. Sous le tableau, le sélecteur me propose ces deux ports pour la prise **ID 184**, raccordée à la position **37** du panneau D113. Je laisse le choix à traiter.

![Import de D131-037 · deux ports proposés avec la vignette de la prise ID 184]({{ '/assets/doublons-brassage/CAP-07-IMPORT-AMBIGUITE.png' | relative_url }})

Dans le suivi, je rouvre l’écart. Le détail affiche le relevé et le brassage enregistré au-dessus du même sélecteur. Je retrouve les deux ports, la même prise et la même vignette.

![Suivi de D131-037 · le détail de l’écart reprend le sélecteur et la vignette de l’import]({{ '/assets/doublons-brassage/CAP-07-SUIVI-AMBIGUITE.png' | relative_url }})

[Issue #19](https://github.com/mllabonte/iris/issues/19) · [PR #86](https://github.com/mllabonte/iris/pull/86) ? [PR #88](https://github.com/mllabonte/iris/pull/88)
