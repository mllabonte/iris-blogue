---
title: "La clé qui reste dans la serrure"
description: "Après le premier jalon, j’ai suivi le trajet d’un lien de réinitialisation pour comprendre où la clé secrète de Django doit rester."
---

Dans son retour sur le premier jalon, mon professeur a relevé un détail à régler avant la démo en ligne. La clé secrète de Django devait sortir du code. Je comprenais où la ranger, mais je voulais savoir quand elle servait. J’ai pris l’exemple d’un opérateur qui doit réinitialiser son mot de passe et j’ai suivi ce qui fait l’aller-retour entre IRIS et le navigateur.

## La conversation

> Parle-moi de la clé secrète de Django. J’ai du mal à bien saisir ce que c’est. Tu m’as fait mettre `SECRET_KEY = "django-insecure-iris-local-development-only"` dans `settings.py`. Je comprends que je ne peux pas garder cette valeur en production, mais comment ça marche? Tu peux me faire un schéma si ça aide.

La `SECRET_KEY` est **une valeur secrète que Django utilise pour produire et vérifier des signatures**. Une signature permet à Django de vérifier que certaines données viennent bien de ton application et qu’elles sont restées intactes. Pense à un sceau que seul ton serveur doit pouvoir apposer.

[…]

> Disons que j’héberge IRIS sur Internet. Est-ce qu’un hébergeur permet normalement d’y mettre une clé secrète? Si mon code peut la lire, pourquoi un acteur frauduleux ne pourrait-il pas la lire aussi?

Oui. Les hébergeurs qui exécutent des applications Django permettent généralement de définir des **variables d’environnement** depuis leur tableau de bord. La section peut s’appeler **Environment Variables** ou **Secrets**, selon le service. Tu y définis `DJANGO_SECRET_KEY`, puis l’hébergeur fournit sa valeur au processus Django quand il démarre.

[…]

Dans `settings.py`, une ligne comme `SECRET_KEY = os.environ["DJANGO_SECRET_KEY"]` indique **où lire la clé**. Même si quelqu’un voit cette ligne sur GitHub, il apprend seulement le nom de la variable. Sa valeur se trouve dans l’environnement du processus, auquel un visiteur ordinaire n’a pas accès.

[…]

> OK, donc l’hébergeur expose mon site et le serveur Django roule aussi chez lui. C’est ce bout-là qui reste nébuleux. Est-ce que le trajet est bien « mon navigateur demande iris.ca → hébergeur d’IRIS → serveur Django »? Où est-ce que la clé intervient?

Oui, ton trajet est bon. Le mot **serveur** désigne ici deux choses. L’**hébergeur** fournit l’environnement où IRIS tourne. Dans cet environnement, un **serveur d’application**, comme Gunicorn, reçoit les requêtes et demande au code Django de les traiter. Ces rôles peuvent être assurés sur la même machine.

```text
Ton navigateur demande https://iris.ca/plan/
                 │
                 ▼
Entrée web de l’hébergeur
                 │ transmet la requête
                 ▼
Serveur d’application (p. ex. Gunicorn)
                 │ appelle ton code
                 ▼
Django traite la demande et produit la page
                 │
                 └── La réponse revient au navigateur
```

**La clé agit dans Django.** Au démarrage, Django lit `DJANGO_SECRET_KEY` dans l’environnement fourni par l’hébergeur. Ensuite, il l’utilise quand il doit **signer ou vérifier** quelque chose, comme un jeton de réinitialisation de mot de passe. Une demande ordinaire du plan peut suivre tout le trajet ci-dessus sans que Django ait besoin d’utiliser la clé pour cette demande.

[…]

> Comment Django sait-il que c’est la bonne clé? Si son code la récupère dans l’environnement, est-ce qu’il la compare à quelque chose?

Au démarrage, Django **fait confiance à la clé que l’hébergeur lui fournit**. Si ton `settings.py` lit `DJANGO_SECRET_KEY`, Django prend la valeur de cette variable. Il n’a aucune copie de référence avec laquelle la comparer.

**La comparaison arrive plus tard, quand Django vérifie une signature.** Imagine qu’IRIS envoie un lien de réinitialisation de mot de passe.

1. **À l’envoi**, Django utilise la clé A pour calculer la signature du lien.
2. **Au clic**, Django recalcule la signature avec la clé qu’il utilise à ce moment-là.
3. **Il compare les deux signatures.** Si la clé est toujours A et que les autres conditions sont remplies, le lien fonctionne. Si tu as remplacé A par B entre-temps, la signature recalculée sera différente et le lien sera refusé.

Autrement dit, **Django compare les signatures, jamais la clé à une « bonne clé » cachée quelque part**. C’est pour ça qu’une nouvelle clé aléatoire convient au premier déploiement, et que tu veux conserver la même aux redémarrages suivants.

> OK, est-ce que la clé sert à Django à s’assurer que c’est bien le serveur d’application de l’hébergeur qui lui parle? Django lit-il la variable d’environnement au démarrage ou seulement quand il en a besoin? Et quand le lien revient, est-ce qu’il se sert de la clé pour comparer la signature reçue à celle qu’il avait envoyée?

Tu as compris le trajet de la clé. Je corrigerais le premier point. **Django utilise la clé pour vérifier le jeton du lien.** Le serveur d’application, lui, appelle directement le code Django pour lui transmettre la requête.

1. **Au démarrage**, l’hébergeur fournit `DJANGO_SECRET_KEY` dans l’environnement du processus qui exécute ton application. Quand Django charge `settings.py`, ton code lit la variable et Django garde sa valeur en mémoire.
2. **À l’envoi du lien**, Django utilise cette clé pour fabriquer un jeton à partir de l’état du compte et de l’heure de création. Le lien contient le jeton.
3. **Au clic**, le navigateur renvoie le jeton à Django. Django reprend l’heure inscrite dans le jeton, utilise l’état actuel du compte et sa clé en mémoire, puis **recalcule la signature attendue**. Il la compare à celle du jeton reçu et vérifie aussi que le délai est respecté.

Ton intuition sur la comparaison est donc bonne, avec une précision importante. **Django n’a pas besoin de conserver une copie du jeton envoyé.** Il a les éléments nécessaires pour recalculer ce qu’il s’attend à recevoir.

> C’est un exemple ou Django utilise réellement l’état du compte et l’heure de création? Qu’est-ce que tu entends par « état du compte »? Comment Django combine-t-il ces deux éléments avec la clé?
>
> Quand l’utilisateur clique sur le lien, Django reçoit-il l’heure de création du jeton ou l’heure actuelle? Quel rôle joue la clé à ce moment-là?

Oui, c’est réellement ce que fait **Django 5.2** pour ses liens intégrés de réinitialisation de mot de passe. Dans ce contexte, « l’état du compte » désigne quatre valeurs précises. [Code de Django 5.2](https://docs.djangoproject.com/en/5.2/_modules/django/contrib/auth/tokens/)

- L’identifiant de l’utilisateur en base de données.
- Le **hash du mot de passe** enregistré.
- La date de sa dernière connexion, si elle existe.
- Son adresse courriel.

Django combine ces valeurs avec **l’heure de création du jeton**. Il utilise ensuite sa `SECRET_KEY` pour calculer une signature avec **HMAC-SHA-256**. HMAC est un calcul qui prend un message et une clé secrète. Avec le même message et la même clé, il donne la même signature.

```text
État du compte + heure de création → message à signer
Message + SECRET_KEY              → signature
Heure de création + signature     → jeton inclus dans le lien
```

Django reçoit **l’heure de création**, parce qu’elle est inscrite dans le jeton. **L’heure actuelle**, elle, vient de l’horloge du serveur. Django utilise ces deux heures pour deux vérifications différentes.

| Vérification | Ce que Django fait |
|---|---|
| **Signature** | Il reprend l’heure de création reçue, relit l’état actuel du compte et recalcule la signature avec sa `SECRET_KEY`. Il compare le résultat à la signature reçue. |
| **Expiration** | Il calcule le temps écoulé entre l’heure de création et l’heure actuelle. |

[…]

> C’est pour ça que l’heure de création se retrouve à la fois dans le message à signer et dans le jeton?

Oui. **La même heure de création joue deux rôles.**

- **Dans le message que Django signe**, elle lie la signature à cette heure précise. Si l’heure change, la signature attendue change aussi.
- **Dans le jeton envoyé**, elle permet à Django de retrouver cette heure au clic, de recalculer la signature et de vérifier si le lien a expiré.

Le message à signer est reconstruit par Django. Dans le lien, le jeton contient **l’heure de création encodée et la signature**. L’heure peut donc être lue. C’est la signature qui permet de vérifier qu’elle est intacte.

> Donne-moi un exemple concret de la création d’un jeton et de son retour à Django. J’aimerais voir à quoi ça ressemble.

Voici un exemple avec un compte fictif d’IRIS. **Le lien a la forme utilisée par Django. Les valeurs sont inventées** pour que tu puisses suivre le trajet du jeton.

Un opérateur demande de réinitialiser son mot de passe. Son compte a l’identifiant `42`. Django prend les données du compte et l’heure de création, puis calcule une signature avec sa `SECRET_KEY`.

L’opérateur reçoit un lien qui ressemble à ceci.

```text
https://iris.example/reset/NDI/cxas00-4f6a1d9e2b7c3a805d1e6f9b2c4a7083/
```

| Morceau du lien | Ce qu’il représente |
|---|---|
| `NDI` | L’identifiant `42` encodé, qui permet à Django de retrouver le compte. |
| `cxas00` | L’heure de création encodée sous une forme compacte. |
| `4f6a…7083` | La signature calculée à partir de cette heure, des données du compte et de la clé secrète. |

**Le jeton**, c’est le bloc `cxas00-4f6a…7083`. L’identifiant du compte est un morceau séparé du lien.

Le navigateur demande **cette même adresse** au serveur. Django reçoit donc les mêmes morceaux que ceux qu’il avait placés dans le lien.

```text
NDI       → Django retrouve le compte 42 en base.
cxas00    → Django retrouve l’heure de création.
4f6a…7083 → Django lit la signature reçue.
```

Django reprend ensuite **les données actuelles du compte 42**, **l’heure de création reçue** et **sa clé secrète en mémoire**. Si rien de pertinent n’a changé, il recalcule la même signature `4f6a…7083`. Il vérifie aussi, avec l’horloge du serveur, que le lien est encore valide. Si les deux vérifications réussissent, l’opérateur peut accéder au formulaire pour choisir un nouveau mot de passe.

**Ce qui fait l’aller-retour, c’est le jeton.** La clé reste chez Django, qui s’en sert une première fois pour créer la signature et une deuxième fois pour la vérifier.

> Parfait, c’est beaucoup plus clair! Est-ce que je peux définir cette clé une seule fois à la mise en production, ou est-ce que je devrais idéalement la renouveler périodiquement?

Pour IRIS, tu peux **générer une clé aléatoire à la mise en production et garder la même** entre les redémarrages et les mises à jour. Django n’impose aucun renouvellement périodique. Ton établissement peut toutefois avoir sa propre politique de rotation.

Lors d’un renouvellement planifié, tu peux mettre temporairement l’ancienne clé dans `SECRET_KEY_FALLBACKS`. Django signe avec la nouvelle clé et peut encore vérifier les signatures créées avec l’ancienne pendant la transition.

Si tu soupçonnes que la clé a été divulguée, **remplace-la immédiatement et retire-la aussi des clés de secours**. Les liens de réinitialisation signés avec cette clé cesseront de fonctionner. [Documentation de Django](https://docs.djangoproject.com/en/5.2/ref/settings/#secret-key-fallbacks)

*Cet échange reprend la transcription publiée dans le dépôt. Les passages omis sont indiqués par « […] ».* [Transcription source](https://github.com/mllabonte/iris-blogue/blob/main/transcriptions/transciption-cle-secrete-django.md)
