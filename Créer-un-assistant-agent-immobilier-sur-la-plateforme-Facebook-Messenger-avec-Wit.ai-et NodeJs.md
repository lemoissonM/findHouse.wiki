D'après le site [MordorIntelligence](https://www.mordorintelligence.com/industry-reports/chatbot-market), la valeur du marché des chatbots et assistant virtuels devrait atteindre les 102.29 milliard de dollars américain en 2025. Ils sont de plus en plus adoptés par plusieurs entreprises pour améliorer le service client et pour bien d'autres objectifs. 
Dans ce tutoriel, on va créer étape par étape un chatbot qui permettra aux utilisateurs de chercher des maisons en location ou en vente sur la plateforme Messenger de Facebook. il pourra alors choisir de voir leur détails  ou une carte contenant leur localisation.

## Les technologies utilisées

* **Node.js** : Node.js est un environnement d'exécution JavaScript gratuit, open-source et multi-plateforme qui permet aux développeurs d'écrire des outils de ligne de commande et des scripts côté serveur en dehors d'un navigateur selon le site nodejs.dev.
* **La Plateforme Facebook Messenger** : Avec plus de 2,45 milliards d'utilisateurs, Facebook est parmi les plus grands réseaux sociaux au monde. 
* **Wit.ai** : C'est un plateforme open source qui offre  des fonctionnalités avancées de traitement du langage naturel (Natural Language Processing, NLP).

## Prérequis

* **Un éditeur de code** (VS Code, Atom, ou n'importe quel autre)
* Une connaissance en **Javascript** spécialement la plateforme NodeJs avec le Framework ExpresJs. Si vous n'avez aucune notion en NodeJs, vous pouvez parcourir ce cours.
* **Un ordinateur** 
* Le gestionnaire de paquet [npm](https://www.npmjs.com/) doit être installé.

**Ce tutoriel est subdivisé en 5 étapes :**

* Création d'une application Facebook
* Créer notre application server avec Nodejs/Expess et configurer les webhook sur notre application Facebook.
* L'introduction à wit.ai et le traitement des langages naturels
* Extraire les données du message de l'utilisateur et formuler uen reponse.
* Test  

## Etape 1. Créer une application Facebook

Pour créer une application sur Facebook il faut avoir un compte développeur. SI vous n'en avez pas encore, veuillez le créer à ce [lien](https://developers.facebook.com/).
Dans votre compte développeur, choisissez le menu **MyApps** , ensuite cliquer sur le bouton **create app**.
![](https://cdn-images-1.medium.com/max/1000/1*HlDpjfPXT4Oe-g8KocRtjA.png)

Choisissez ensuite l'option **Manage Business Intégration**. 

![](https://cdn-images-1.medium.com/max/1000/1*qXR_T-F-_HOvTj-MCKKBug.png)

Sur la nouvelle page qui va s'afficher, complétez les informations relatives à l'application.
Ayant déjà créer notre application, Dirigeons-nous sur la page contenant les produits pouvant être ajouté à notre application, trouver **Messenger** et cliquez sur le bouton **Set Up**.

![](https://cdn-images-1.medium.com/max/1000/1*qyZOl3MAtq33va6-QYZKvw.png)

Nous allons maintenant ajouter une page à notre application. Si vous n'avez pas encore une page, veuillez d'abord [la créer](https://www.facebook.com/help/104002523024878?helpref=about_content). 

Ensuite, sur le tableau de bord de l'application, veuillez accéder aux paramètres Messenger. Sur la rubrique Access Token , veuillez cliquer sur le bouton **Add or Remove page**, choisissez ensuite la page que vous allez ajouter.

![](https://cdn-images-1.medium.com/max/1000/1*Z04WjNsHBrPOQzFzRs2V2g.png)

## Etape 2 : Créer l'application serveur et configurer le webhook


Nous Allons utiliser Node/Express pour notre backend. Veuillez donc initialiser un projet et installer les librairies ci après :
* express
* body-parser
* esm
* nodemon
* axios
* dotenv

Créons ensuite le fichier_ index.js_ qui nous servira de point d'entré dans l'application. Placez-le dans un nouveau dossier que vous appelé _server_. le chemin de ce fichier doit être _server/index.js_.

Pour connecter notre backend à l'application Facebook, nous devons ajouter sur Facebook l'url de notre application. A fin de tester notre application en local nous allons utiliser [ngrok](https://ngrok.com/) pour créer un tunnel afin d'exposer notre application à l'extérieur.
Créons un dossier _[Messenger](https://github.com/lemoissonM/findHouse/tree/main/server/Messenger)_ ajoutons-y un fichier appelé [webhookController](https://github.com/lemoissonM/findHouse/blob/main/server/Messenger/webhookController.js). 
Pour la vérification de notre url, créons une fonction et appelons-le _webHookVerification_, Elle nous permettra de vérifier la connexion de l'application Facebook à notre backend.

Créons ensuite une autre fonction et appelons la, _webhookcontroller_, elle permettra de recevoir et extraire les données importante chaque fois qu'un message est envoyé sur notre page.

Importons ces deux fonctions dans notre fichier [index.js](https://github.com/lemoissonM/findHouse/tree/main/server/index.js) et ajoutons deux routes à notre application. 
Créons ensuite un fichier et appelons-le [handler.js](https://github.com/lemoissonM/findHouse/blob/main/server/Messenger/handler.js), il contiendra les fonctions ou l'on traitera les requêtes de l'utilisateur. Créons-y trois fonctions vide à savoir :
* _handleMessage_
* _handlePostback_
* _callSendApi_
Pour plus d'information concenant la configuration des webhook, consulez ce [lien](https://developers.facebook.com/docs/messenger-platform/getting-started/webhook-setup/)

## Etape 3. Le traitement des langages naturel avec wit.ai


Pour mieux répondre aux requêtes de l'utilisateur, nous avons besoin de traiter et comprendre ses messages . C'est ainsi que deux concepts sont communément utilisés dans la plupart de plateformes de traitement de langages naturels (Natural Language Processing platforms) dont [wit.ai](wit.ai) fait partie, à savoir :
les intents : ils symbolise l'intention de l'utilisateur permettant ainsi de catégoriser la requête de l'utilisateur. Par exemple savoir s'il cherche une maison à louer , si son message n'est qu'une salutation ou bien s'il veux planifier une visite guidée.
les entités (entities) : ce sont des variables contenant différents détails d'une requête. Ca peux être une caractéristique de la maison que l'utilisateur recherche, sa location, etc. A part les entités fournis par wit.ai, on peut aussi créer d'autres.

Pour mieux comprendre ce qu'est wit.ai, vous pouvez lire sa [documentation](https://wit.ai/docs). Sachant ce qu'est wit.ai, veuillez-y créer une application en suivant ces étapes :
* Rendez-vous sur [wit.ai](wit.ai)
* Connectez-vous avec votre compte Facebook
* Ensuite sur créer votre application

Télécharger le fichier contenant [les données de notre application à ce lien](https://github.com/lemoissonM/findHouse/blob/main/houseFinder-2020-10-26-01-16-15.zip), ce fichier contient les entités ainsi que les intents que nous allons utiliser.

![](https://cdn-images-1.medium.com/max/1000/1*Btln6ituibnUVdnDd0vtpA.png)

Sur la formulaire de création de l'application, cliquez sur browse et choisissez le fichier téléchargé.
Ensuite cliquer sur le bouton create.

Nous allons à ce point ajouter deux intents (houseSearch et greeting):
cliquez sur l'option understanding et entrainer l'application. Entrer par exemple la phase je cherche une maison.

![](https://cdn-images-1.medium.com/max/1000/1*MLGLZqg3i0ybdxWb7Rjw3Q.png)

Cliquez sur choose or add intent, écrivez ,dans le champ intent, houseSearch. C'est le nom de notre intent capturant les messages liés à la recherche de maisons et ensuite cliquez sur create intent.

![](https://cdn-images-1.medium.com/max/1000/1*HXHwAh0m8Bdxhwr7ElJWrg.png)

Répéter ces actions avec différentes autres phrase en ajoutant encore plus de caractéristiques. par ex : la ville ou l'on cherche la maison. 
_**Faites aussi la même chose pour l'intent greeting, qui regroupe les messages de salutations.**_
Vous pouvez entrainer l'application autant de fois que vous voulez pour le rendre plus efficiente.

Rendez vous ensuite dans les paramètres de votre application et copier le token de votre application.

![](https://cdn-images-1.medium.com/max/1000/1*3DSahP_gW0M9WHcRbNpaXA.png)

Rendez-vous sur la page de votre application Facebook, dans la rubrique Built-In NLP et activer le pour la page Facebook que vous avez créer
Ensuite changez l'option Default langage model , en sélectionnant custom model :
Ensuite ; cliquer sur le bouton link to exisiting wit app et dans le champs qui va s'afficher insérer le token de l'application wit.ai

## Étapes 4. Extraire les données et répondre à l'utilisateur


Allons maintenant dans les codes, ouvrons le fichier handler.js et modifions la fonction callSendApi de cette manière :
Créons ensuite un dossier appelé bot et ajoutons-y trois fichiers :
* **[index.js](https://github.com/lemoissonM/findHouse/blob/main/server/Bot/index.js)** : contient une fonction qui devra catégoriser le message de l'utilisateur et appeler la fonction adéquate :

* **[search.js](https://github.com/lemoissonM/findHouse/blob/main/server/Bot/searchjs)** : contient les fonctionnalités nous permettant d'extraire les données en se basant sur les critères données par l'utilisateur

* **[data.js](https://github.com/lemoissonM/findHouse/blob/main/server/Bot/data.js)** : contient les données test ainsi que les fonctions nous permettant de formatter les données pour les réponses à envoyé a notre utilisateur, ce fichier contient trois fonctions :

1.  **getFormattedData** : cette fonction reçoit une liste des maisons et retourne un objet pouvant être envoyé comme réponse à partir de l'api Facebook. le format utilisé pour l'organisation des données est le template de type generique
2.  **getDetails**: cette fonction retourne les détails d'une maison sélectionnée par l'utilisateur. Elle retourne les images ainsi que le caractéristiques et demande à l'utilisateur s'in veux visiter la maison. Afin de rendre la tache facile à l'utilisateur nous lui suggérons directement les réponses sous forme de quickReply.
3.  **getMapImage**: cette fonction est appelé lorsque l'utilisateur veux visiter la maison, et nous permet d'envoyer à l'utilisateur la carte de l'emplacement de la maison en utilisant le google map static api


## Etape 5. Mettons tout ensemble et testons 

Nous voici arriver à la fin de notre tutoriel, nous pouvons démarrer notre serveur, démarrer une instance ngrok et enregistrer notre webhook dans les paramètres de l'application.

Après avoir telechager notre [repository](https://github.com/lemoissonM/findHouse), suivez attentivement le readme pour la configuration du projet. 

### Liens utiles 

* https://developers.facebook.com/docs/messenger-platform/getting-started/
* https://wit.ai/docs/quickstart
* https://fr.coursera.org/courses?query=node%20js
* https://github.com/fbsamples/messenger-bot-samples