# Résumé coaching 8
```diff
PAR GROUPE
+ Le groupe présente bien, sur le wiki, la stratégie de testing mise en place : Quels tests (unitaire, intégration, API, end2end, …) et pourquoi?  
+ Tous les étudiants comprennent les différences entre les types de tests utilisés

+ Les étudiants ont mis en place au moins des tests unitaires
+ Les étudiants indiquent s'ils ont mis d'autres types de tests en place : tests d'intégration, d'API, End2End et montre des exempes
+ Sur le wiki, le groupe présente le choix de l'outil pour chaque type de tests
+ Le groupe indique ce qu'ils ont utilisé comme DB pour leurs tests (autre que production?)

```

```diff
INDIVIDUEL
+ Chaque étudiant a mis des tests unitaires en oeuvre pour son US personnelle (ou une autre au besoin, en concertation avec le coach).   
+ Chaque étudiant a écrit sur le wiki un bilan des tests qu'il a réalisés, sur base d'un rapport de testing et de son interprétation, avec le code coverage.
+ Chaque étudiant a réfléchi aux valeurs d'input à utiliser pour les tests, et présente cette analyse dans la page "Tests" du wiki, notamment en fournissant un tableau valeurs d'input/résultat attendu
+ Les tests sont intéressants, couvrent bien l'US et passent.  L'étudiant est capable de les expliquer. 
```

# 1. Présentation globale des tests

[Méthodologie globale, liste des types de test (unitaire, intégration, ...), et pour chacun, quelle technologie de test a été utilisée + justification]

# 2. Tests effectués

## 2.1 Tests unitaires : Outils et Bilan

[A indiquer : 
- l'outil de test
- le nombre de test, 
- le code coverage
- la méthodologie pour le choix des valeurs d'input, 
- les tableaux input/output utilisés pour construire les tests 
- si possible la couverture des tests concernés.  
- Le lien vers le code des tests en question
- si cela est relevant, l'étudiant qui a mis en place le système permettant d'effectuer les tests.
]


Concernant les test unitaires effectués, nous avons utilisés JEST, nous l'avons choisi pour sa prise en main facile et pour le fait qu'il est possible de faire des tests dans une DB temporaire en effet nous avons modifiés notre fichier [db.js](https://github.com/mickTa/EPHEC-Projet-DEV-WEB/blob/main/server/models/db.js) de cette manière tous les tests effectués avec JEST sont fais dans une base de donnée SQLite donc totalement temporaire et ça n'affecte pas notre DB. Ainsi la base existe **uniquement** durant la durée durée du processus node

Nous avons alors ajouté un script dans le package.json 

```json
"scripts" : {
    "test": "cross-env NODE_ENV=test jest"
}
```

De cette manière le simple fait de taper ```npm test suffit à lancer tous nos test JEST```

Nous avons alors créé un fichier ```users.test.js``` afin de le controller ```users.js``` [ici](https://github.com/mickTa/EPHEC-Projet-DEV-WEB/blob/main/server/controllers/users.test.js)

Ces test nous permettent de tester les fonctions : 

- changePassword                                                                                                                                                                                              
      √ doit changer le mot de passe si tout est correct                                                                                                                                               
      √ doit refuser si ancien mot de passe incorrect                                                                                                                                                   
- post                                                                                                                                                                                                        
      √ doit créer un nouvel utilisateur valide                                                                                                                                                         
      √ doit refuser si rôle = ADMIN                                                                                                                                                                 
- getMe                                                                                                                                                                                                       
      √ retourne les infos utilisateur si authentifié                                                                                                                                                 
      √ retourne une erreur si non authentifié


Pour nos choix d'input nous avons décidé de prendre des input réalises avec des cas concrets par exemple comme mot de passe ```Old123!```, comme email ```test@example.com``` et pour les rôles des rôles attendus par le système comme ADMIN ou USER

Nous avons couvert des scénarios positifs et des scénarios négatifs comme par exemple la modification de mot de passe ou bien des input qui provoquent des erreurs contrôlés comme l'ancien mot de passe incorrecte lors du changement de mot de passe, le rôle interdit ADMIN ou bien encore si un utilisateur n'est pas identifié avec : ```req.user = null``` 

Voici une capture d'écran des tests qui sont effectués avec succès après la commande ```npm test```:

![image](https://github.com/user-attachments/assets/e3e7006e-191b-471a-9302-0468cb867a9f)

## 2.2 Tests d'intégration et Tests d'API : Outils et Bilan 

Pour les test d'intégrations nous avons fait un fichier de test en node appellé [fileTester.js](https://github.com/mickTa/EPHEC-Projet-DEV-WEB/blob/main/fileTester/fileTester.js) 
Ici nous venons testés plusieurs fonctionnalités qui sont liés à la Gestion des utilisateurs mais aussi à la gestion des événements le but est de vérifier le bon fonctionnement des models du middleware d'authentification.

Voici la liste des tests qui sont effectués par ce fichier : 

### ✅ Liste des tests API exécutés

- **1. Inscription utilisateur**
  - Méthode : POST
  - Endpoint : `/api/users`
  - Payload : `fullName`, `email`, `password`

- **2. Inscription organizer**
  - Méthode : POST
  - Endpoint : `/api/users`
  - Payload : `fullName`, `email`, `password`, `role: ORGANIZER`

- **3. Connexion organizer**
  - Méthode : POST
  - Endpoint : `/api/auth/login`
  - Payload : `email`, `password`

- **4. Connexion user2**
  - Méthode : POST
  - Endpoint : `/api/auth/login`
  - Payload : `email`, `password`

- **5. Connexion utilisateur (user2 répété ?)**
  - Méthode : POST
  - Endpoint : `/api/auth/login`
  - Payload : `email`, `password`

- **6. Récupération des infos de l'utilisateur connecté**
  - Méthode : GET
  - Endpoint : `/api/users/me`
  - Header : `Authorization: Bearer <token>`

- **7. Changement de mot de passe**
  - Méthode : POST
  - Endpoint : `/api/users/changePassword`
  - Payload : `oldPassword`, `newPassword`
  - Header : `Authorization: Bearer <token>`

- **8. Création d'événement**
  - Méthode : POST
  - Endpoint : `/api/events`
  - Payload : `name`, `organizer`, `organizerId`, `startDate`, `endDate`, `adress`, `description`
  - Header : `Authorization: Bearer <token>`

- **9. Récupération de la liste des événements**
  - Méthode : GET
  - Endpoint : `/api/events`
  - Header : `Authorization: Bearer <token>`

## Méthodologie de choix des inputs

- **Emails dynamiques** : générés avec `randomBytes` pour éviter les doublons.
- **Mots de passe forts** : avec majuscules, chiffres et caractères spéciaux (ex: `Abscdef12&*`).
- **Valeurs réalistes** : noms, adresses, descriptions cohérentes.
- **Réutilisation de données** : les `tokens` et `emails` sont stockés les réutiliser sur d'autres test où c'est nécéssaire.

Nous avons fait le choix de prendre des valeurs qui pour la plupart sont fixes pour pouvoir de cette manière vérifier que les test fonctionnent toujours lorsque l'on fait des nouveaux commits


Pour lancer ces test il faut dans un premier temps en local lancer le server node js avec la commande ````node ./server.js``` et ensuite aller dans le dossier file tester et taper ```node ./fileTester.js```

Cela va lancer les tests et si tout se passe bien cela devrait renvoyer dans la console Success avec le nom du test ainsi que le contenu de la requête HTTP. Voici un exemple de ce que ça doit retourner pour la création d'un utilisateur : 

![image](https://github.com/user-attachments/assets/d10882d3-83f2-4017-9668-ba8dcfa053b7)

Un autre fichier a été utilisé également pour faire des tests un par un c'est le fichier ```request.http``` contenu dans le dossier ```server```. Une variable a été rajouté à ce fichier pour pouvoir tester les requêtes sur ```http://localhost:3000/api```ou bien sur ```https://api.l2-4.ephec-ti.be/api```

## 2.3 Tests end-to-end : Bilan 

### Outil utilisé

Pour les tests end-to-end, nous avons utilisé Jest combiné avec Supertest.
Supertest nous permet de simuler des appels HTTP sur notre API sans avoir à réellement lancer le serveur sur un port.

Ce choix est motivé par :

la compatibilité directe avec Express,

la possibilité d’exécuter des scénarios utilisateurs complets (ex: inscription → login → accès protégé),

l’intégration facile avec notre environnement de test SQLite déjà mis en place via NODE_ENV=test.

### Liste des scénarios E2E testés

Le fichier de test [userFlow.e2e.test.js](https://github.com/mickTa/EPHEC-Projet-DEV-WEB/blob/main/server/tests/e2e/userFlow.e2e.test.js) contient un scénario complet simulant l'expérience d'un utilisateur classique :

| Étape | Action                                  | Endpoint          | Méthode |
|-------|------------------------------------------|-------------------|---------|
| 1     | Inscription d’un nouvel utilisateur     | `/api/users`      | POST    |
| 2     | Connexion de l'utilisateur              | `/api/auth/login` | POST    |
| 3     | Récupération des infos utilisateur connecté | `/api/users/me` | GET     |

### Mise en œuvre technique

Script dédié dans server/package.json : 

```
"scripts": {
  "test:e2e": "jest tests/e2e"
}
```

Chargement de l’app Express sans écoute HTTP via un fichier dédié app.js, ce qui permet d’exécuter les tests sans conflit de port :

`const app = require("../../server/app");`

Initialisation de la base de données temporaire avant les tests :

```
beforeAll(async () => {
  const db = require("../../server/models/db");
  await db.sync({ force: true });
});
```

### Bilan

* Nombre de scénarios testés : 1 scénario utilisateur complet
* Couverture : API Auth + Users
* Base utilisée : SQLite in-memory
* Lien vers le fichier de test : userFlow.e2e.test.js

# 3. Rapport de test et interprétation



# 4. Tests individuels (a priori pour US personnelles)

## 4.1 TALIDEC Mickaël

_[Bilan personnel de la réalisation des tests, ce que l'étudiant a testé.]_

_[Lien vers le code de test produit par l'étudiant]_

_[Nombre de tests réalisés, avec des Tableaux de valeurs input/output utilisés pour comprendre la philosophie des tests]_


Pour mes test il y a deux controllers qui sont testés le premier ```events.js``` le deuxième ```registrations.js``` les tests ont été effectués avec JEST comme présenté lors du point 2.1. Pour ces test si j'ai donc fait uniquement des test unitaires.

Voici les routes qui ont étés tests pur ```events.js```:

- getEventById
- getMySubscribedEvents
- getAllEvents
- uploadEventImage

Concernant le fichier ```registrations.js``` uniquement la fonction ```registerToEvent``` a été testé.

## Liste de tous les tests réalisés

###  `getEventById`  
-  Retourne un événement si trouvé (`200`)  
-  Retourne une erreur `404` si l'événement est introuvable  
-  Gère une erreur serveur (`500`)  

###  `getMySubscribedEvents`  
-  Retourne les événements auxquels l’utilisateur est inscrit (`200`)  
-  Gère une erreur serveur (`500`)  

###  `getAllEvents`  
-  Retourne une liste d’événements avec `limit` et `offset`  
-  Utilise les valeurs par défaut si `limit` et `offset` sont absents  
-  Gère une erreur serveur (`500`)  

###  `uploadEventImage`  
-  Retourne une erreur `400` si aucun fichier n’est envoyé  
-  Upload une image et retourne l’URL (`200`)  
-  Gère une erreur lors de l’upload (`500`)  

###  `registerToEvent`  
-  Enregistre un utilisateur à un événement (`201`)  
-  Gère une erreur serveur (`500`)

Au total 11 tests sont donc effectués pour cette US

il y a deux fichiers sur lesquels sont effectués ces test : ```registrations.test.js``` et ```events.test.js```

Lien pour events.test.js : [ici](https://github.com/mickTa/EPHEC-Projet-DEV-WEB/blob/main/server/controllers/events.test.js)
Pour registrations.test.js : [ici](https://github.com/mickTa/EPHEC-Projet-DEV-WEB/blob/main/server/controllers/registrations.test.js)


Pour lancer les test : ```npm test```


## Tableau des valeurs d'input et résultats attendus

| Fonction              | Cas de test                                             | Input                                                                 | Résultat attendu                                                                 |
|-----------------------|----------------------------------------------------------|------------------------------------------------------------------------|----------------------------------------------------------------------------------|
| `getEventById`        | Événement trouvé                                         | `req.params.id = "123"`                                               | `200`, événement JSON                                                            |
|                       | Événement non trouvé                                     | `req.params.id = "999"`                                               | `404`, `{ message: "Événement non trouvé" }`                                    |
|                       | Erreur serveur                                           | `req.params.id = "123"` (mock erreur DB)                              | `500`, `{ error: "DB error" }`                                                  |
| `getMySubscribedEvents` | Utilisateur inscrit à des événements                   | `req.user.id = 42`                                                    | `200`, tableau des événements                                                    |
|                       | Erreur serveur                                           | `req.user.id = 42` (mock rejet DB)                                    | `500`, `{ error: "DB error" }`                                                  |
| `getAllEvents`        | Avec limit et offset                                     | `req.query.limit = "2"`, `req.query.offset = "1"`                     | `200`, liste d’événements                                                        |
|                       | Sans limit ni offset                                     | `{}`                                                                  | `200`, liste d’événements (limit 10, offset 0)                                  |
|                       | Erreur serveur                                           | `{}` (mock rejet DB)                                                  | `500`, `{ error: "DB error" }`                                                  |
| `uploadEventImage`    | Aucun fichier envoyé                                     | `req.file = null`                                                     | `400`, `{ error: "Aucun fichier n'a été envoyé." }`                             |
|                       | Upload réussi                                            | `req.file.buffer = <Buffer>`                                          | `200`, `{ message: "Image téléchargée avec succès", url: "<cloudinary_url>" }`  |
|                       | Upload échoué                                            | `req.file.buffer = <Buffer>` (mock échec Cloudinary)                  | `500`, `{ error: "Erreur lors de l'upload de l'image" }`                        |
| `registerToEvent`     | Inscription réussie                                      | `req.user.id = 1`, `req.body.id = 100`, `req.body.organizerId = 50`   | `201`, message de succès + registration + wallet                                |
|                       | Erreur serveur                                           | `req.user.id = 1`, `req.body.id = 100`, `req.body.organizerId = 50`   | `500`, `{ message: "Erreur serveur.", error: "DB error" }`                      |



## 4.2 Sydney TEXIER

J’ai rédigé des tests unitaires sur le contrôleur paymentRequestController.js, responsable de la création, l’acceptation et le rejet de demandes de paiements. L’objectif était de garantir le bon fonctionnement des différentes branches de logique (succès, erreurs serveur, erreurs de validation, absence de socket…).

Ces tests utilisent Jest avec des mocks manuels pour les dépendances critiques (models, socket, etc.).

Lien vers le fichier de test --> [paymentRequestController.test.js](https://github.com/mickTa/EPHEC-Projet-DEV-WEB/blob/main/server/tests/paymentRequestController.test.js)

Le nombre total de tests réalisés dans ce fichier est : `10`

Liste des fonctions testés : 

* create
* accept
* reject

Liste de tout les tests réalisés : 

`create`

* Crée une demande et l'émet via Socket.IO (201)
* Crée une demande mais sans socket (201, pas d'émission)
* Ne fait rien si `to().emit` est `undefined`
* Gère une erreur Sequelize (500)

`accept`

* Accepte une demande valide et débite le wallet (`200`)
* Retourne `404` si la demande n’existe pas
* Retourne `400` si la demande a déjà été acceptée

`reject`

* Rejette une demande valide (`200`)
* Retourne `500` si erreur Sequelize
* Peut être étendu à `400` si la demande est déjà traitée (test complémentaire possible)

### Commande pour exécuter les tests

Exécuter cette commande à la racine ou dans le dossier server du projet --> `npm test -- server/tests/paymentRequestController.test.js`

Capture d'écran des résultats des tests : 

![image](https://github.com/user-attachments/assets/02dd3e00-a05f-48f1-bb29-6b313ed3d4d5)

### Tableau des valeurs d'inputs et résultats attendus

| Fonction   | Cas de test                        | Input                                                                     | Résultat attendu                                                  |
|------------|-------------------------------------|----------------------------------------------------------------------------|-------------------------------------------------------------------|
| `create`   | Émission via socket OK              | userId avec socket ID mappé, `emit()` fonctionne                          | `201`, `emit("newPaymentRequest", data)`                         |
|            | Pas de socket enregistré            | userId non présent dans `userSockets`                                     | `201`, aucun `emit`                                              |
|            | `to()` retourne `undefined`         | socketId mappé mais `io.to(socketId)` retourne undefined                  | `201`, aucun `emit`                                              |
|            | Erreur Sequelize simulée            | `PaymentRequest.create` rejetée par une erreur                            | `500`, `{ error: "Erreur lors de la création de la demande" }`  |
| `accept`   | Acceptation réussie                 | Demande `pending`, `Wallet.debit()` OK                                    | `200`, status devient `"accepted"`                               |
|            | Demande non trouvée                 | `findByPk` retourne `null`                                                | `404`, `{ error: "Demande introuvable" }`                        |
|            | Demande déjà acceptée              | status ≠ `pending`                                                        | `400`, `{ error: "Cette demande a déjà été traitée." }`         |
| `reject`   | Rejet de la demande OK              | Demande trouvée, status `pending`                                         | `200`, status devient `"rejected"`                               |
|            | Erreur Sequelize                    | `findByPk` rejetée                                                        | `500`, `{ error: "Erreur lors du refus" }`                       |



## 4.3 Bogomir STOYANOV

J’ai mis en place des tests unitaires sur deux modules principaux de notre projet : le module wallets.js (gestion des portefeuilles) et le module qrCodeGenerator.js (génération et déchiffrement sécurisé de QR codes). L’objectif était de valider le comportement métier côté serveur, garantir la fiabilité de la logique financière et assurer la sécurité de l’échange de données via QR code.

### Tests sur le module QR Code [qrCode.test.js](https://github.com/mickTa/EPHEC-Projet-DEV-WEB/blob/main/server/tests/qrCode.test.js)

Ces tests couvrent la logique de génération et de déchiffrement d’un QR code chiffré contenant les données d’un portefeuille. Le QR est encodé avec AES-256 et signé par HMAC SHA256 pour garantir l’intégrité et la confidentialité.
Les tests incluent aussi des cas limites et de sécurité.

Nombre total de tests réalisés dans ce fichier : 5

Liste des fonctions testées :
* generateWalletQRCode()
* decryptWalletQRCode()

Liste de tous les tests réalisés :

* Génère un QR valide et le déchiffre correctement
* Détecte un QR expiré et retourne une erreur explicite
* Détecte une falsification de signature
* Gère le cas où la clé de chiffrement est absente
* Gère un format incorrect du payload QR (pas 3 segments)

### Tests sur le module Wallet [wallet.test.js](https://github.com/mickTa/EPHEC-Projet-DEV-WEB/blob/main/server/tests/wallets.test.js)

Les tests réalisés sur ce module permettent de valider la logique de débit, de création de portefeuille et d’ajout de fonds. Ils simulent les différents scénarios possibles de gestion de solde utilisateur.

Nombre total de tests réalisés dans ce fichier : 7

Liste des fonctions testées :
* Wallet.debit(walletId, amount)
* NewWallet()
* AddMoney()
* ChargeWallet()

Liste de tous les tests réalisés :
* Débite correctement si les fonds sont suffisants
* Retourne une erreur si le portefeuille est introuvable
* Refuse la transaction en cas de fonds insuffisants
* Crée un portefeuille avec succès
* Ajoute de l’argent sur un portefeuille existant
* Gère le cas d’un portefeuille inexistant lors d’un ajout de fonds
* Effectue une opération de paiement en déduisant le montant si possible

Tous les tests ont été validés avec succès, couvrant les cas principaux et les erreurs potentielles. Ce dispositif nous permet de garantir un comportement stable et sécurisé de l’application, notamment dans des scénarios critiques comme le paiement via QR code ou la gestion de crédits utilisateur.

## 4.4 Charlie AUBOURG

J’ai rédigé des tests unitaires sur les contrôleurs users.js, responsable des utilisateurs et RoleRequests.js, qui gère les demandes de changement de rôle. L’objectif était de garantir le bon fonctionnement des différentes branches de logique.

Ces tests utilisent Jest avec des mocks manuels pour les dépendances critiques.

Lien vers les fichiers de test --> [users.test.js](https://github.com/mickTa/EPHEC-Projet-DEV-WEB/blob/main/server/tests/users.test.js); 
[roleRequests.test.js](https://github.com/mickTa/EPHEC-Projet-DEV-WEB/blob/main/server/tests/roleRequests.test.js)

Nombre total de tests réalisés dans roleRequests.test.js : `8`  

Nombre total de tests réalisés dans users.test.js : `6`

Liste de tout les tests réalisés sur roleRequests : 

`getAll`

* Retourne une erreur si non authentifié (404)
* Doit retourner toutes les requêtes si trouvées (200)

`getByUser`

* Retourne une erreur si non authentifié (404)
* Doit retourner une requête si trouvée (200)

`acceptRequest`

* Retourne une erreur si non authentifié (404)
* Doit accepter la requête (200)

`rejectRequest`

* Retourne une erreur si non authentifié (404)
* Doit refuser la requête (200)

  
Liste de tout les tests réalisés sur users : 

`getUserById`

* Doit retourner un user si trouvé
* Doit retourner 404 si user non trouvé
* Doit gérer une erreur serveur (500)

`requestRole`

* Doit retourner une 401 si user non authentifié
* Doit retourner une 200 dans le cas nominal
* Doit gérer une erreur serveur (500)

### Commande pour exécuter les tests

Exécuter cette commande à la racine ou dans le dossier server du projet --> `npm test -- server/tests/roleRequests.test.js`  
`npm test -- server/tests/users.test.js`  

## 4.5 Jérémie MUCHEMBLED

Les routes `getMyOrganizedEvents` et `UpdateEvent` de `event.js` sont téstées.  
Les test sont disponibles [ici](https://github.com/jeremie-78/events_tests/blob/main/events.test.js)

## Liste de tous les tests réalisés  

### `getMyOrganizedEvents`
-- Recherche dans la base de données, retourne un code 200 en cas de succès
-- Retourne un code 500 sinon

### `UpdateEvent`
-- Recherche l'évenement dans la ase de données, le modifie -> code 200.
-- Code 500 en cas d'erreur

## Tableau des valeurs d'input et résultats attendus

| Fonction              | Cas de test                                             | Input                                                                 | Résultat attendu                                                                 |
|-----------------------|----------------------------------------------------------|------------------------------------------------------------------------|----------------------------------------------------------------------------------|
|`getMyOrganizedEvents`|Requète BDD OK|`req.user.id=1`|Code 200, évenements en JSON|
||Erreur BDD|`req.user.id=2`,`Error("DB error")`|Code 500|
|`UpdateEvent`|Recherche OK et mise à jour|`req.body`: `{ id: 1, name: "newTitle" }`|Code 200|
||Erreur|`req.body` : `{id:1,name:"Test"}`|Code 500|