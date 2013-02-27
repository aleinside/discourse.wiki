# Guide d'installation pour l'administrateur

## Comment...

1. [Se connecter en tant qu'administrateur ?](#one)
2. [Modifier des paramètres une fois connecté ?](#two)
3. [Mettre en place l'identification via Twitter ?](#three)
4. [Mettre en place l'identification via Facebook ?](#four)
5. [Créer de nouvelles catégories ?](#five)
6. Mettre en place l'upload de fichiers ?
7. Personnaliser mon forum avec de nouveaux styles CSS, logos, etc.

<a id="one">
## Se connecter en tant qu'administrateur

Un compte administrateur est créé lors de l'installation par défaut de Discourse :

Nom d'utilisateur : **eviltrout**  
Mot de passe : **password**

Vous pouvez vous connecter via le bouton bleu "Se connecter", en haut à droite de Discourse.

<a id="two">
## Modifier des paramètres une fois connecté

La console d'administration de Discourse est disponible en ajoutant **/admin** à l'url de base de votre forum. Si vous avez suivis le guide d'installation par défaut, l'url complète est :

**http://localhost:4000/admin**

D'ici, vous pouvez accéder aux sections administratives suivantes :

* Paramètres du site
* Utilisateurs
* Journal des emails
* Modération
* Personnalisation

<a id="three">
## Mettre en place l'identification via Twitter

1. Dans la [console d'administration](#two), cliquez sur **Paramètres du site**.
2. Faire défiler vers le bas jusqu'aux champs nommés :

  **twitter_consumer_key**  
  **twitter_consumer_secret**

3. Renseignez-y la **clé** et le **secret** qui vous ont été donné via dev.twitter.com. Si vous n'êtes pas sûr de connaître votre clé ou secret, ou ne les avez jamais encore obtenu, rendez-vous sur la FAQ de Twitter Dev pour en savoir plus sur [comment obtenir ces clés](https://dev.twitter.com/docs/faq#7447).

<a id="four">
## Mettre en place l'identification via Facebook

1. Dans la [console d'administration](#two), cliquez sur **Paramètres du site**.
2. Faire défiler vers le bas jusqu'aux champs nommés :

  **facebook_app_id**  
  **facebook_app_secret**

3. Renseignez-y l' **id** et le **secret** qui vous ont été donné via developers.facebook.com. Si vous n'êtes pas sûr de connaître votre id ou secret, ou ne les avez jamais encore obtenu, rendez-vous sur la page [Facebook Developers :: Access Tokens and Types](https://developers.facebook.com/docs/concepts/login/access-tokens-and-types/) pour plus d'informations.

<a id="five">
## Créer de nouvelles catégories/tags

Les catégories sont des labels colorés utilisés pour définir les topics ayant un même centre d'intérêt dans Discourse. Ils peuvent également faire office de tags et sont entièrement personnalisable :

1. Connectez-vous à Discourse en utilisant le compte qui dispose d'un [accès administrateur](#one).
2. Cliquez sur le bouton "Catégories" dans la barre de navigation en haut du site.
3. Cliquez sur le bouton "Créer une catégorie".
4. Renseignez le nom de la catégorie que vous souhaitez créer et choisissez une [couleur hexadécimale](http://www.colorschemer.com/online.html) dans la pop up associée.