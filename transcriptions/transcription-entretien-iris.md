# Entretien blanc sur IRIS · Transcription intégrale

Simulation de préparation après la remise du jalon 2.

Les 36 interventions de la simulation sont reprises dans leur ordre. Quelques coquilles ont été corrigées dans les réponses de Michel. Les intitulés des relances ont été raccourcis.

## Michel

J'ai remis le pdf. Donc le prof devrait corriger, puis dans les 2 semaines suivant la correction, je dois avoir mon entretien avec lui. Tu peux m'aider?

## IA

Oui. Pour te préparer, on peut faire un entretien blanc à partir de ton projet. Tu réponds avec tes mots, puis je te dis ce qui est clair, ce qui mérite un exemple et ce que le prof pourrait te demander ensuite.

Je commencerais par trois sujets que tu connais déjà bien :

- **Une décision d’architecture.** Pourquoi avoir choisi les tuiles pour afficher le plan? Quelles autres solutions avais-tu envisagées?
- **Une règle du domaine.** Pourquoi une prise doit-elle avoir une position au panneau, alors que son brassage vers un commutateur est facultatif?
- **Une vérification concrète.** Après le changement de fond, comment as-tu vérifié que la prise `005` apparaissait toujours au bon endroit?

On peut commencer tout de suite, une question à la fois. **Imagine que je suis le prof : « Quel problème t’a amené à changer la façon dont IRIS affiche le plan, et comment as-tu vérifié que ta solution fonctionnait? »**

Réponds comme tu le dirais à l’oral, même si c’est hésitant. On travaillera à partir de ta réponse.

## Michel

Décision : Ma première idée pour réduire le traitement était de compressé le fichier image. Je me disais que le navigateur allait avoir moins de travail à faire. Rapidement j'ai compris que ce point allait rendre illisible les détails en mode zoom.

Ensuite, j'ai pensé à segmenter mon plan par bloc (physique). C'était une bonne idée, surtout pour la navigation. Sélectionner un bloc est logique selon l'utilisation quotidienne qu'on en fait, mais l'administration serait devenu très complexe et aurait prit beaucoup de temps. Surtout que suivant certaines rénovations, les plans changent, alors j'aurais du passé beaucoup de temps à gérer les blocs des plans. De plus, la navigation globale aurait été impacté grandement.

Finalement, en discutant sur les possibilités, j'ai convenu d'utiliser un modèle de traitement plus logique que des séparations physiques, c'est-à-dire d'utiliser le niveau de zoom et ce qu'on voit à l'écran. En mode image pleine, les détails ne sont pas aussi importants alors l'image entière est chargé avec un niveau de détail, disons moyen. Ce n'est pas perceptible à l'humain. Quand on zoom sur une tuile, le rendu est calculé à ce moment et les zones aux alentours aussi pour permettre un déplacement. Le fait de charger des tuiles et non tout le plan détaillé en entier affiche un rendu rapide qui ne ralenti pas le navigateur.
Règle : C'est explicitement issu de la réalité du travail. IRIS est né d'un besoin logiciel pour un probleèm physique. Le point de départ est toujours la prise réseau, installée physiquement à l'intérieur d'un mur dans un local. À l'autre bout complètement, nous avons un port de commutateur sur lequel la prise est connecté. J'apose une étiquette électronique, mais manuellement, puisque c'est moi qui connecté le câble physiquement. La réponse à la question est incluse dans mon epxlication.

Le moment où la prise réseau est installée au mur, il y a impérativement un câble attaché. Ce câble doit avoir un embout, sinon ce n'est qu'un connecteur qui n'a aucune fonction. Cet embout est installé dans un panneau, dans une salle de télécommunication. Un ne va pas sans l'autre. À ce moment, nous avons une prise, et un connecteur dans un panneau. C'est ce qui est obligatoire.

Quelques minutes après l'installation, ou quelques jours, voir quelques semaines, je vais aller sur place pour connecter un cordon de raccordement entre le connecteur du panneau et le port de commutateur. C'est à ce moment que je vais renseigner lien entre la prise, passant par la panneau et se terminant sur un port de commutateur.
Vérification : Plusieurs repères sont disponibles sur le plan. Un plan est finalement un assemblement de locaux, qui sont balisés par des murs. Rapidement on peut constater que de manière générale, nous avons, par exemple, un plan de 107% plus grand que le plan original. Nous pouvons réduire les proportions pour revenir à 100%.

Après ceci, nous sommes capable de déplacer latéralement le plan pour qu'un local à l'extrême gauche soit superposé avec son homologue, et de même à l'extrême droite. De cette façon, si tous nos murs sont placés par dessus les anciens, on peut conclure que les prises réseau seront placées elles aussi aux mêmes endroits.

## IA

Tu as le bon fil conducteur pour l’entretien : tu pars d’un problème observé, tu expliques tes choix et tu les relies au travail sur le terrain. Je préciserais trois points pour que tes réponses tiennent si le prof te relance.

### 1. Décision d’architecture — distinguer la compression de la résolution

**Réduire la résolution** peut rendre les numéros de locaux illisibles au zoom. **Compresser sans perte** peut réduire la taille du fichier à télécharger tout en conservant les détails. Le navigateur doit quand même décoder l’image entière. C’est cette distinction qui explique le choix des tuiles.

Autre précision : **les tuiles sont préparées à l’avance**. Quand tu zoomes, IRIS choisit et charge les tuiles détaillées autour de la zone visible.

> « Le découpage par blocs avait du sens pour se repérer dans le bâtiment. Il aurait fallu entretenir ces découpages chaque fois qu’un plan changeait. Avec les tuiles, j’ai gardé un plan continu. IRIS affiche d’abord un aperçu de l’étage, puis charge le détail là où je zoome. Dans mon essai, le fond chargé à l’ouverture est passé de 16,4 Mo à 192 ko. »

### 2. Règle du domaine — distinguer le câble permanent du cordon de brassage

C’est ta réponse la plus naturelle, parce qu’elle vient de ton travail. Tu peux la raccourcir en nommant les **deux câbles** et les **deux moments** :

> « Quand j’inventorie une prise, son câble permanent relie déjà la prise murale à une position sur un panneau. C’est pour ça que le panneau et la position sont obligatoires dans IRIS. Le cordon de brassage relie ensuite ce port de panneau à un port de commutateur. Je peux le brancher plus tard. Entre les deux, la prise existe dans l’inventaire et son brassage reste vide. »

Le mot **terminaison** est plus précis qu’« embout ». Tu peux aussi laisser de côté l’étiquette électronique pour cette question et la reprendre si le prof te demande comment tu identifies le port sur le commutateur.

### 3. Vérification — distinguer l’alignement du résultat observé

Ton idée de comparer des murs éloignés est bonne : elle aide à repérer un écart d’échelle qu’on pourrait manquer en regardant un seul local. Si tu donnes un chiffre, dis **« le nouveau plan fait 107 % de la taille de l’ancien »** ou **« il est 7 % plus grand »**. Garde-le comme exemple si tu n’as pas mesuré cet écart lors de l’essai.

Pour répondre à la question du prof, termine par **ce que tu as réellement vérifié** :

> « J’ai superposé les deux fonds pour comparer les murs et vérifier l’alignement autour de la prise 005. Ensuite, j’ai contrôlé la prise elle-même : son repère tombait toujours au même endroit par rapport aux murs du local. J’ai aussi ajouté et déplacé une prise sur une copie de la base, puis vérifié qu’elle réapparaissait au bon endroit après rechargement. »

**Relance d’entretien** : « Tu dis que le repère 005 garde sa position quand tu changes le fond. Qu’est-ce qu’IRIS enregistre exactement pour cette position, et qu’est-ce qui se passerait si le nouveau plan était rogné ou mal aligné ? »

## Michel

IRIS enregistre un chiffre décimal entre 0 et 1 comme position sur le plan. De cette façon, la position est relative à la grosseur du plan.

Si le plan est mal aligné, une prise qui serait identifiée dans un local, comme A102-005 se retrouverait probablement de l'autre côté du mur, dans le A103 par exemple. Ce serait très long à corriger et l’information pourrait se perdre.

## IA

Oui, tu as compris le risque. Je préciserais **deux coordonnées** et **ce qui se décale réellement**. IRIS garde les mêmes valeurs en base. Si le fond est mal aligné, c’est le dessin des murs qui se décale sous le repère. La fiche peut donc encore indiquer `A102-005` alors que le repère semble tomber dans A103.

À l’oral, tu pourrais dire :

> « IRIS enregistre deux coordonnées entre 0 et 1. Par exemple, `x = 0,29` et `y = 0,36` placent le repère à 29 % de la largeur et à 36 % de la hauteur du plan, en partant du coin supérieur gauche. Si je rogne le nouveau fond et que je l’étire pour remplir le même cadre, les coordonnées restent les mêmes, mais les murs se déplacent par rapport au repère. La prise A102-005 pourrait alors apparaître dans A103. C’est pour ça que je superpose les fonds et que je vérifie leur alignement avant le remplacement. »

Ton exemple du mur est très bon. Dis **« on risque de mal localiser la prise »** plutôt que **« l’information pourrait se perdre »**. C’est plus précis et ça montre que tu distingues la donnée enregistrée de son affichage.

**Autre relance possible** : « Un technicien débranche le cordon de brassage d’une prise, mais laisse la prise murale et son câble permanent en place. Qu’est-ce que tu modifies dans IRIS ? »

## Michel

Je modifie la prise pour retirer le port du commutateur et le commutateur puisque les deux vont de pair. L'historique conservera l'ancien brassage, mais en consultation nous allons toujours voir la prise et son panneau, sans brassage à un commutateur

## IA

Oui, ta réponse est juste. Le mot précis est **débrasser la prise**. La prise reste en service si elle l’était déjà, et son câble permanent reste associé au panneau. Tu effaces **la pile et l’adresse du port**, puis IRIS conserve l’ancien brassage dans l’historique du raccordement.

Tu peux ajouter une conséquence concrète à l’oral : **le port du commutateur redevient disponible, tandis que la position au panneau reste occupée**. C’est ce qui distingue le débrassage du retrait de la prise.

**Relance** : « Si quelqu’un soumet un commutateur sans adresse de port, quelle protection empêche l’enregistrement ? Et qu’est-ce qui empêche d’affecter deux prises actives au même port ? »

## Michel

Toutes les validations sont effectués avant l'écriture dans la base de données SQLite. Django émet des restrictions (contraintes) strictes et l'enregistrement ne peut se faire si une règle n'est pas respectée.

Dans le cas précis, si le commutateur est renseigné sans adresse de port, l'enregistrement est refusé par Django puisque la contrainte indique que les deux doivent êtres vides ensemble, ou renseigné ensemble.

C'est le même principe pour l'assignation d'une seconde prise au même commutateur et au même adressage de port. Django bloque l'enregistrement parce que l'adresse ne doit pas être déjà affectée.

Une prise retirée par contre, conserve historiquement le commutateur et le port, mais le rend disponible à l'affectation

## IA

Tu as bien expliqué les deux règles et le cas de la prise retirée. La nuance importante pour l’entretien : **Django valide la saisie avant l’enregistrement, et SQLite applique ses propres contraintes au moment de l’écriture.** Si une écriture contourne le formulaire, ces contraintes s’appliquent quand même.

Tu pourrais répondre ainsi :

> « Si je renseigne une pile sans son port, Django me signale que les deux champs doivent être remplis ensemble ou laissés vides. SQLite impose aussi cette règle à l’écriture. Pour éviter les doublons, la base exige qu’un même couple pile et adresse de port ne soit affecté qu’à une seule prise active. Une prise retirée garde son ancien raccordement, mais elle ne réserve plus ce port. »

**Relance** : « SQLite vérifie que la pile et le port sont renseignés ensemble. Est-ce que cette contrainte suffit pour garantir que `3/2/34` correspond à un vrai port dans la pile choisie ? »

## Michel

Pour ma compréhension, tu as recréé les mêmes contraintes dans Django que dans SQLite ou c'est un mécanisme qui existe entre les deux? À la saisie la validation est faite sur le navigateur et au moment de l'enregistrement elle est revalider dans SQLite?

## IA

Il y a **trois niveaux de validation** dans IRIS. Pour les règles communes à Django et SQLite, on les déclare **une seule fois** dans le modèle Django. Les migrations les traduisent en contraintes dans SQLite.

1. **Le navigateur** réagit pendant la saisie. Si tu entres un port qui n’existe pas sur le module choisi, le formulaire peut te le signaler immédiatement.
2. **Django** valide à nouveau la demande sur le serveur avant d’enregistrer. Il vérifie notamment que le membre `3` existe dans la pile, qu’il a un modèle et que le port `34` existe sur son module `2`. Cette étape reste nécessaire même si le formulaire a déjà vérifié la saisie.
3. **SQLite** applique les contraintes inscrites dans la base au moment de l’écriture. Il exige que la pile et l’adresse soient toutes les deux renseignées ou toutes les deux absentes. Il empêche aussi deux prises actives de réserver le même couple **pile et adresse de port**.

La différence se voit avec `3/2/34` : **SQLite peut vérifier que l’adresse est présente et que le couple est unique. Django vérifie qu’elle désigne vraiment un port de l’équipement choisi.** SQLite ne rejoue donc pas toutes les validations du formulaire.

## Michel

au navigateur, à la saisie de 3/2/24, qui n'existe pas, il m’avertit que cette adresse est hors limite des commutateurs configurés. Si cette validation ne fonctionne pas, la prochaine étape est que Django valide que l'entrée 3/2/24 existe, même si le navigateur aurait dû l’intercepter avant. c'est ça? Techniquement on aurait pas besoin des autres validations?

## IA

Oui. Si le navigateur laisse passer `3/2/24`, **Django vérifie quand même** que le membre `3` existe dans la pile et que son modèle possède un port `24` sur le module `2`. Si ce module n’a que deux ports, Django refuse l’enregistrement.

**Pour cette règle précise**, la validation dans le navigateur est facultative : elle sert à te prévenir pendant la saisie. La vérification dans Django est celle qui fait autorité. SQLite, dans IRIS, ne vérifie pas les ports configurés sur chaque modèle.

**Les contraintes SQLite restent nécessaires pour les règles qu’elles protègent.** Imagine deux personnes qui essaient d’attribuer le même port libre au même moment. Les deux formulaires peuvent voir le port comme libre avant l’écriture. SQLite accepte la première affectation et refuse la seconde grâce à la contrainte d’unicité.

## Michel

parfait. On se rapproche plus de la schématisation que de l'expérience IRIS comme moi je le ferais, et je crois que c'est là-dessus que le prof peut me questionner, sur l'architecture et moins sur l'utilisation. Tu as d'autres questions que selon toi, le prof pourrait me poser?

## IA

Oui. Je m’attendrais surtout à des questions qui partent de ton schéma et te demandent de **justifier une relation, une contrainte ou une séparation**. Tu peux partir d’un exemple de terrain, puis expliquer comment tu l’as représenté dans IRIS.

### Modèle de données

1. **Pourquoi séparer la pile, le commutateur physique et son montage ?** Qu’est-ce qui change dans la base si tu déplaces un membre vers un autre râtelier sans toucher à son brassage ?
2. **Pourquoi les panneaux et les commutateurs partagent-ils une table de montages ?** Comment ce choix aide-t-il à empêcher qu’un panneau et un commutateur occupent la même unité ?
3. **Pourquoi la capacité d’empilage appartient-elle à la famille, alors que les modules et les ports appartiennent au modèle ?** Qu’est-ce que cette séparation évite dans le cas des modèles `48PF` et `48ZP` ?
4. **Pourquoi une prise a-t-elle un identifiant interne en plus de son étiquette `A102-005` ?** Que se passe-t-il si le local est corrigé ou si deux prises portent la même étiquette ?

### Intégrité et historique

5. **Pourquoi l’unicité porte-t-elle sur le couple panneau et position ?** Donne un exemple où deux prises peuvent toutes les deux occuper une position `05`.
6. **Que conserve IRIS quand une prise est retirée, et quelles affectations libère-t-il ?** Comment la base peut-elle garder l’ancien brassage tout en autorisant la réutilisation du port ?
7. **Qu’est-ce qu’une migration ajoute à ce que tu as déjà écrit dans `models.py` ?** Explique avec le passage d’une colonne `etiquette` à deux colonnes, `local` et `numero`.

### Architecture de l’application

8. **Pourquoi les tuiles et les coordonnées des prises évoluent-elles séparément ?** Que faut-il conserver si tu remplaces l’image du plan ?
9. **Pourquoi garder la consultation et la correction des prises sur le même écran, mais dédier un écran à l’aménagement des râteliers ?** Si on masque un bouton à un opérateur, où vérifie-t-on qu’il n’a pas le droit d’effectuer l’action ?

Pour la prochaine simulation, je commencerais par la **question 1**. Imagine que le prof pointe le diagramme et te dit : **« Pourquoi avoir trois concepts — la pile, le membre et le montage ? Qu’est-ce qui deviendrait difficile si vous mettiez tout dans une seule table ? »**

## Michel

1. La pile est une unité logique qui regroupe des commutateurs physiques. Le montage est la représentation des commutateur physique dans un râtelier.

La raison pour laquelle le montage est séparé est simplement pour éviter d'aller interrogé tous les commutateurs et valider leur position pour s'assurer qu'il n'y a pas de doublon à l'endroit que j'indique, leur d'une demande de montage.

Un commutateur qui changerait de râtelier, dans la même salle, puisque la pile est associé à une salle, validerait simplement si cet espace dans le nouveau râtelier est libre, dans la table de montage. Les connecteurs de panneaux de l'ancien râtelier vers les ports de ce commutateur déplacé restent identique. Physiquement les câbles restent attachés au commutateur, qui est juste plus loin.

## IA

Tu distingues bien **la pile logique**, **le commutateur physique** et **sa place dans le râtelier**. Pour l’entretien, précise que la table des montages contient **aussi les panneaux**. C’est ce qui rend la séparation utile : quand tu déplaces un commutateur, IRIS vérifie dans une seule table si les unités sont libres, quel que soit le type d’équipement qui les occupe.

Tu pourrais formuler ta réponse ainsi :

> « La pile identifie un ensemble logique. Le membre identifie l’appareil physique, et le montage indique où il se trouve. Les panneaux et les commutateurs partagent les mêmes unités dans un râtelier, donc leurs montages sont dans la même table. Si je déplace un commutateur dans un autre râtelier de la salle, IRIS vérifie les unités de destination et modifie son montage. Une adresse comme `3/1/17` désigne toujours le même port. Si le câblage est refait vers d’autres ports pendant le déplacement, je mets aussi à jour le brassage. »

Cette dernière précision remplace **« les câbles restent attachés »**. Sur le terrain, tu peux devoir les débrancher. Pour le schéma, ce qui compte, c’est de savoir **si les ports raccordés ont changé**.

**Relance** : « Un panneau de 2 U occupe U42 et U41. Vous tentez de monter un commutateur à U41. Pourquoi vérifier seulement si deux équipements commencent à la même unité laisserait-il passer ce conflit ? »

## Michel

Il faut valider l'emplacement de départ et y ajouter l'espace occupé. Justement, un panneau de 2U est identifié avec son départ à U42, mais il occupe aussi U41, donc si on le figure physiquement, je ne pourrais pas installer un autre équipement au U41

## IA

Oui. Ta réponse explique bien le conflit physique. Pour la rendre plus précise, dis **« unité supérieure »** plutôt que « départ », puisque les unités descendent à partir de U42.

> « Un panneau de 2 U dont l’unité supérieure est U42 occupe U42 et U41. Un commutateur de 1 U placé à U41 a une unité supérieure différente, mais les deux équipements occupent U41. IRIS doit donc comparer toutes les unités occupées dans le même râtelier. Dès qu’ils partagent une unité, le montage est refusé. »

**Relance** : « Si on déplace ce panneau de U42 à U41, il passe de U42–U41 à U41–U40. Comment faire pour que la validation accepte ce déplacement quand U40 est libre, même si U41 est déjà occupée par le panneau lui-même ? »

## Michel

Il inclut comme libre la position actuelle de l'équipement. Dans le fond, il exclut sa propre position

## IA

Exact. Pour être précis à l’oral, dis **« j’exclus le montage actuel de cet équipement de la comparaison »**. Tu compares les unités de destination avec les montages des autres équipements. Dans ton exemple, le panneau peut réutiliser **U41**, qu’il occupe déjà, et le déplacement est accepté si **U40** est libre.

**Relance sur le schéma** : « Si la pile et l’adresse `3/1/17` suffisent pour identifier le port de commutateur, pourquoi la fiche de prise conserve-t-elle aussi le panneau et sa position ? »

## Michel

la prise et la position dans le panneau sont les terminaisons du même câble et elles sont obligatoires. Ce n'est pas littéralement la prise (le connecteur au mur) qui est brassé sur un port de commutateur, mais bien le connecteur du panneau, puisque le brassage est facultatif

## IA

Oui. Tu as identifié les deux liens que le schéma doit représenter : **le câble permanent** entre la prise murale et le panneau, puis **le cordon de brassage** entre le panneau et le commutateur.

Pour répondre complètement au « pourquoi », termine par ce que l’adresse `3/1/17` permet de retrouver :

> « L’adresse `3/1/17` me dit où le cordon de brassage arrive sur le commutateur. Pour savoir où le câble permanent se termine dans la salle, j’ai besoin du panneau et de sa position. Si je retire le cordon de brassage, je peux toujours retrouver le port du panneau qui dessert la prise murale. »

**Relance** : « Deux prises peuvent porter l’étiquette `A102-005`. Pourquoi avoir donné à chaque prise un identifiant interne, et quelle règle empêche quand même de réserver deux fois le même port de panneau ? »

## Michel

L'identifiant interne est justement pour éviter de confondre deux éléments portant le même nom. L'étiquette n'est que du texte au final.

Avec deux prises portant la même étiquette, les terminaisons arrivent à des endroits différents dans le panneaux puisqu'il s'agit de deux câbles distincts. La règle est celle de l'écriture dans la base de données, une prise ne peut posséder la même adresse de panneau qu'une autre prise. C'est physiquement impossible alors c'est aussi électroniquement impossible

## IA

Oui. Tu as distingué **l’identité de la fiche** et **l’emplacement physique du câble**. Deux précisions rendraient ta réponse plus solide :

- L’identifiant interne permet de distinguer deux fiches qui portent la même étiquette. Il reste aussi le même si tu corriges le local ou le numéro de la prise.
- SQLite impose l’unicité du couple **panneau + position** pour les **prises actives**. Deux prises peuvent occuper la position `05` sur deux panneaux différents. Une prise retirée peut garder la trace de son ancienne position et libérer celle-ci pour une nouvelle affectation.

À l’oral, je remplacerais « électroniquement impossible » par **« la contrainte en base traduit une règle physique : un port de panneau ne peut terminer qu’un seul câble permanent à la fois »**. Ça explique pourquoi la règle existe et pourquoi elle s’applique aux affectations actives.

**Relance** : « Pourquoi conserver l’ancien panneau et sa position quand on retire une prise, alors qu’on veut précisément rendre cette position disponible ? »

## Michel

À des fins d'historique. D'autres éléments font référence à cette prise et les supprimer serait complexe et risquerait de briser des liens et de rendre les données non intègres. On veut aussi conserver une vision puisque la prise a existé, elle a été à cet emplacement avant.

## IA

Oui, **la traçabilité** est la bonne raison. Pour répondre entièrement, précise **comment la position redevient disponible alors que l’ancien raccordement reste enregistré**. C’est le statut **Retirée** qui fait la différence : la contrainte d’unicité s’applique seulement aux prises actives.

> « Je conserve la fiche pour savoir où la prise se trouvait et à quel panneau elle était raccordée. En passant son statut à Retirée, elle cesse de réserver cette position. Une nouvelle prise peut donc occuper le même port de panneau, et je peux toujours consulter l’ancienne fiche pour retracer ce qui était en place avant. »

Ton point sur les liens est pertinent si tu cites un exemple concret, comme **l’historique des interventions associé à la fiche**. Pour cette question, l’argument le plus direct reste la distinction entre **une affectation actuelle** et **la trace d’une ancienne affectation**.

**Relance** : « Dans quel cas choisirais-tu la suppression définitive plutôt que le retrait ? »

## Michel

Une entrée créée par erreur. Plusieurs raisons possibles, par exemple, une erreur sur un papier lors de la saisie, un décalage involontaire lors de la lecture

## IA

Oui, **une fiche créée par erreur** est le bon cas. Nuance tes exemples : si le décalage de lecture a seulement donné le mauvais numéro à une fiche qui représente une vraie prise, tu **corriges la fiche**. S’il t’a fait créer une deuxième fiche pour cette même prise, tu peux **supprimer le doublon**.

À l’oral, tu peux résumer ainsi :

> « Je corrige une fiche si elle décrit une vraie prise avec une donnée erronée. Je retire la prise si elle a réellement existé et qu’elle a été mise hors service. Je réserve la suppression définitive aux fiches créées par erreur, par exemple un doublon de saisie. »

## Michel

Parfait

## IA

Tu as une bonne façon de répondre à l’oral : **pars du cas concret, nomme la règle dans le schéma, puis explique ce qu’elle garantit**. C’est ce que tu viens de faire avec le câble permanent, les montages et l’historique des prises. Garde ce fil pendant l’entretien.

## Michel

Est-ce que tu crois qu'on a fait le tour de ce que le prof demanderait?

## IA

Tu as fait le tour de l’essentiel du jalon 2. Tu sais expliquer le choix des tuiles et ses alternatives, les relations entre les tables, la validation à trois niveaux et la différence entre débrasser, retirer et supprimer une prise. Et tu arrives à justifier ces choix avec des exemples de ton travail.

Je ferais encore **un court tour sur trois questions** qu’on a abordées sans les pratiquer à l’oral :

1. **Migrations.** « Si tu modifies `models.py`, qu’est-ce qui change dans une base SQLite déjà installée, et à quoi sert la migration ? » Reprends l’exemple de la colonne `etiquette` remplacée par `local` et `numero`.
2. **Permissions.** « Si un opérateur envoie directement une demande de modification, qu’est-ce qui l’empêche de modifier une prise ? » Explique où Django vérifie le droit et pourquoi le bouton masqué sert seulement à l’interface.
3. **Limites de la preuve.** « Que démontre ton essai avec les tuiles ? » Tu as mesuré un chargement initial plus léger et moins d’intervalles d’affichage longs sur ton poste, avec une séquence de zoom comparable. Présente ce résultat avec les conditions de l’essai.

Le meilleur dernier exercice serait d’ouvrir ton **schéma commenté** et de suivre une prise du plan jusqu’au commutateur en deux minutes. C’est un bon moyen de vérifier que tu peux te repérer dans le document pendant l’entretien.

## Michel

1. Dans les premières ébauches, l'étiquette d'une prise regroupait le local et le numéro de la prise. Pour gérer plus adéquatement les données, le local et le numéro a été séparé. Pour qu'une ancienne version de données foncitonnent avec la nouvelle architecture, il faut modifier la table et les données. Les fichiers de migrations assure la rétrocompatibilité et l'évolution.
2. Django valide que l'opération est autorisée par le rôle de l'utilisateur. Une classe se fait attribuée un rôle d'administration. Si le compte ne possède pas ce rôle, l'enregistrement est refusé.
3. Au départ, en chargeant l'image en entier, le navigateur ralentissait énormément parce que le plan faisait plus de 16mo. En chargeant par tuiles, le chargement initial est plus rapide et le déplacement ce fait rapidement puisque ce n'est pas toutes les tuiles qui sont chargées d'un coup.

Une prise, possèdent un id de plan, un id de panneau, une position sur ce panneau, un id de commutateur facultatif et un port de commutateur, fonctionnant de pair avec l'id du commutateur. Ceci décrit les trois autres tables, celle des plans, celle des panneaux et celle des commutateurs

## IA

Oui, tu es prêt sur ces points. Je peaufinerais quatre formulations pour l’entretien.

1. **Migrations.** Ton exemple est bon. Dis que la migration **fait évoluer une base existante** : elle crée les champs `local` et `numero`, répartit la valeur de `etiquette` entre les deux, puis retire l’ancienne colonne. Le mot *rétrocompatibilité* pourrait laisser croire que l’ancien code sait encore lire la base après la migration. Dans cet exemple, il faut inverser la migration pour revenir à l’ancien schéma.

2. **Permissions.** Remplace « Django vérifie le rôle d’administration » par **« Django vérifie que le compte possède la permission requise pour l’action »**. Un rôle regroupe des permissions. Un rôle personnalisé peut donc avoir le droit de modifier une prise. Le contrôle se fait côté serveur, même si la demande est envoyée directement.

3. **Tuiles.** Ton explication est juste. Ajoute le résultat mesuré pour montrer comment tu as vérifié ton choix : **sur ton poste dans Chrome, le fond chargé à l’ouverture est passé de 16,4 Mo à 192 ko**. Sur la même séquence de zoom, tu as compté **huit intervalles d’affichage de plus de 33,5 ms avec le PNG, puis un avec les tuiles**.

4. **Lecture du schéma.** Ajoute `x` et `y` à ton parcours et précise que `commutateur_id` pointe vers **la pile logique**. Tu peux le dire sans réciter les noms de colonnes :

> « Une prise a son propre identifiant. Elle appartient à un plan, sur lequel deux coordonnées situent son repère. Son câble permanent aboutit à une position sur un panneau. Si elle est brassée, sa fiche indique aussi la pile et une adresse composée du membre, du module et du port. La pile et l’adresse sont renseignées ensemble. »

À l’oral, garde tes mots. Les deux distinctions qui valent le plus la peine de retenir sont **faire évoluer les données ≠ faire fonctionner l’ancien code** et **posséder une permission ≠ être administrateur**.
