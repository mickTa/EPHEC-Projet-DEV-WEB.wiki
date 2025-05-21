# Résumé coaching 3 
```diff
+ Le groupe montre en démo que backend et frontend choisis sont installés et fonctionnent (au moins les bases).
+ Idéalement le groupe peut également faire le lien pour accéder à la base de données choisie.

+ Le groupe explique dans le wiki quelle est l'architecture et comment le projet est mis en place.
+ Le groupe doit maintenir à jour cette partie au fur et à mesure de l'avancement du projet et des choix effectués, en prévenant le coach.
+ Le schéma DB, ainsi que les autres schémas utiles, seront placés ici (datés!) Et mis à jour au fur et à mesure des changements.
```

# 1. Backend

## 1.1 Organisation du code

```
server/
 ┣ controllers/     # Logique métier (ex: users.js, events.js)
 ┣ docs/            # Documentation Swagger
 ┣ middlewares/     # Middleware de sécurité, upload, QR code...
 ┣ models/          # Définition des modèles Sequelize
 ┣ routes/          # Routes REST regroupées par ressource
 ┗ server.js        # Point d’entrée : configuration, routes, Express.js via HTTP

```

## 1.2 Diagramme de classes UML

![diagramme-uml](https://github.com/user-attachments/assets/5c446ec2-a94d-4274-b784-ae6ad8824bd5)

Ici la classe User représente un utilisateur de la plateforme dont les rôle peuvent être "ORGANIZER", "USER", "STAFF" (pas encore implémenté).

La classe Events représente un événement créé par un organisateur, donc un utilisateur avec le rôle "ORGANIZER".

La classe Wallet représente un porte-monnaie numérique associé à un utilisateur, un organisateur et à un événement.

La classe Event_Registration représente une inscription d’un utilisateur à un événement, avec le portefeuille utilisé.

Relations entre les classes (associations) :

| Relation | Signification |
| ------- | ------------- |
| User 1 ⟶ 0..* Events | Un utilisateur peut créer plusieurs événements |
| User 0..* ⟷ 0..* Event_Registration | Un utilisateur peut s’inscrire à plusieurs événements, et chaque événement peut avoir plusieurs participants |
| Wallet 1 ⟷ 0..* Event_Registration | Un portefeuille peut être utilisé pour plusieurs inscriptions |
| User 1 ⟶ 0..* Wallet	| Un utilisateur peut avoir plusieurs portefeuilles |
| Events 1 ⟶ 0..* Wallet | Un portefeuille peut être rattaché à un événement spécifique |


# 2. Schémas, diagrammes et infos

## 2.1 Diagrammes liés à la base de données

### Modèle Relationnel

![diagramme-relationnel](https://github.com/user-attachments/assets/24655a9d-6ea4-45f8-ba96-e84339694198)

#### Les Entités :

#### users

Contient les informations personnelles, d’authentification et le rôle (USER, ORGANIZER, ADMIN)

#### events

Un événement est créé par un organizerId qui pointe vers users.id

#### wallets

Relié à un utilisateur (userId), un organisateur (organizerId), et éventuellement un événement (eventId)

#### event_registrations

Table de liaison entre users, events et wallets

Permet d'identifier qui s'est inscrit, à quoi, avec quel portefeuille

Raisons des choix

- Séparation logique des responsabilités

- Pas de redondance de données

- Clés étrangères bien définies

- La table wallets permet une gestion souple des soldes par organisateur ou événement

### Modèle Entité-Association

![diagramme-EA](https://github.com/user-attachments/assets/d8b145a1-abc0-4853-b0e8-1cd418be24c0)

#### Users

Contient les informations des utilisateurs (participants, organisateurs, admins) :

#### Events

Représente un événement organisé par un utilisateur (ORGANIZER) 

Un utilisateur peut organiser plusieurs événements :

`Users(1,1) ⟶ (0,N) Events`

#### Wallets

Chaque utilisateur peut posséder un ou plusieurs portefeuilles numériques. Ces wallets peuvent être liés :

- soit à un organisateur (modèle global),

- soit à un événement (modèle ciblé).

Relation :
Users(0,N) ⟶ Possède ⟶ (1,1) Wallets

#### Event_registrations

C’est la table pivot (ou associative) entre Users, Events et Wallets. Elle enregistre l'inscription d’un utilisateur à un événement et précise avec quel wallet cette inscription a été effectuée.

Relation :

Users(0,N) ⟶ S’inscrit ⟶ (1,1) Event_registrations

Events(0,N) ⟶ S’inscrit ⟶ (1,1) Event_registrations

Wallets(1,1) ⟶ Associer ⟶ (0,N) Event_registrations

Processus d’inscription à un événement

Voici un scénario pour représenter la situation :

- Un utilisateur est connecté (Users)

- Il choisit un événement (Events)

- Il utilise un de ses wallets existants (liés à l'organisateur ou à l'événement)

- Une entrée est ajoutée dans Event_registrations :

{
  "userId": 4,
  "eventId": 9,
  "walletId": 2
}

Cela enregistre l’inscription, en lien direct avec :

l’utilisateur inscrit

l’événement concerné

le moyen de paiement utilisé (wallet)


### Conclusion

Ce modèle de base de données permet de :

- Gérer des utilisateurs et rôles

- Organiser et inscrire des participants à des événements

- Associer chaque inscription à un portefeuille numérique pour traçabilité ou paiement

- Étendre facilement à d’autres fonctionnalités comme transactions ou QR codes

## 2.2 Résumé du fonctionnement général de l'application (idéalement avec un schéma)

![architecture-projet](https://github.com/user-attachments/assets/6f73172e-1c98-4238-8798-a79dbbadb2b5)

#### Frontend (client mobile)

L’interface utilisateur est développée avec React Native via Expo. Elle permet :

- La navigation entre écrans (expo-router)

- L’inscription, la connexion, la consultation d’événements

- Le scan de QR codes pour déclencher des actions (paiement, vérification)

- L’appel aux APIs REST du backend

- Il communique exclusivement avec le backend via HTTP/HTTPS (avec cors).

#### Backend (API REST)

Le backend est développé avec Node.js et Express, et sert de coeur logique de l’application. Il gère :

- L’authentification JWT

- Les rôles (USER, ORGANIZER, ADMIN)

- La gestion des événements

- Les inscriptions et portefeuilles numériques

- La validation des QR codes scannés

- Il joue le rôle de point d’orchestration entre frontend, base de données, et autres services.

#### Base de données (PostgreSQL)

La base de données relationnelle stocke toutes les entités :

- Utilisateurs (users)

- Événements (events)

- Portefeuilles (wallets)

- Inscriptions (event_registrations)

- Elle est interrogée uniquement par le backend via Sequelize (ORM).

#### Services externes / spécialisés

Certains modules sont traités comme services séparés, car ils encapsulent une logique spécialisée :

Générateur de QR Codes (middlewares/qrCodeGenerator.js)

- Chiffre des données sensibles (wallet, timestamp, etc.)

- Génère un QR encodé (base64) à partir d’un objet

- Vérifie les expirations et signatures (HMAC)

- Isolé du backend métier pour une meilleure modularité

- Cloudinary (upload d’images)

- Gère l’hébergement des images (photo de profil, image d’événement)

- Appelé par le backend via une API Cloudinary

- Retourne une URL publique à stocker dans la DB

- Externe par nature, Cloudinary est utilisé comme CDN spécialisé.

#### Flux de données résumé

L’utilisateur effectue une action sur l’app mobile (ex: inscription à un événement).

Le frontend appelle une route API sur le backend.

Le backend :

- vérifie les droits (JWT)

- effectue les actions en DB

- génère si besoin un QR Code

- envoie la réponse au frontend

L’architecture respecte une logique RESTful, compatible avec de futurs microservices

## 2.3 Autres diagrammes de fonctionnement et d'architecture (ou autres informations utiles)

# 3. Frontend

## 3.1 Organisation du code

```
client/
 ┣ app/
 ┃ ┣ components/      # Boutons, barres, conteneurs
 ┃ ┣ img/             # Icônes et images locales
 ┃ ┣ screens/         # Pages de l’application (Login, Home, etc.)
 ┃ ┣ _layout.tsx      # Définition de la navigation via Expo Router
 ┃ ┗ index.tsx        # Écran de démarrage
 ┣ assets/            # Fonts et images globales
 ┗ hooks/             # Hooks personnalisés (ex: useAuth)            
```

## 3.2 Apparence


### Prototype

| Accueil | Inscription | Connexion | Profil |
|---------|------------|-----------|--------|
<img src="https://github.com/mickTa/EPHEC-Projet-DEV-WEB/blob/main/img/index.jpg" height="450"> | <img src="https://github.com/mickTa/EPHEC-Projet-DEV-WEB/blob/main/img/register.jpg" height="450"> | <img src="https://github.com/mickTa/EPHEC-Projet-DEV-WEB/blob/main/img/login.jpg" height="450"> | <img src="https://github.com/mickTa/EPHEC-Projet-DEV-WEB/blob/main/img/profil.jpg" height="450">

