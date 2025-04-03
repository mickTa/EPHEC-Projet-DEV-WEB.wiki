# Résumé coaching 5.a
```diff
+ Les choix de conception de l'API sont expliqués sur le Wiki : Ressources exposées, choix de nommage, technologie utilisée… Les noms et conventions utilisés sont cohérents.
+ La documentation de l'API est accessible depuis le Wiki.  Elle est claire et bien organisée. 
"Pour chaque ressource, une section détaille au moins : 
* la description de la ressource
* les endpoints associés et les méthodes pour y accéder
* les éventuels paramètres disponibles
* un exemple de requête
* un exemple de réponse"
+ L'API respecte globalement les principes REST
+ Le groupe peut présenter un exemple fonctionnel de endpoint de l'API (par ex. avec curl).  Tous les étudiants peuvent en expliquer le fonctionnement.  
+ Le groupe utilise un outil adéquat dédié pour tester son API lors du développement

```
# Documentation de l'API pour EPHEC-Projet-DEV-WEB

## 1. Choix de conception de l'API

### Architecture et principes REST
L'API a été conçue selon les principes RESTful, garantissant une séparation claire des responsabilités et une gestion efficace des ressources. 

- **Technologie utilisée** : Node.js avec Express.js
- **Base de données** : Sequelize (ORM) avec MySQL
- **Authentification** : JWT (JSON Web Token)
- **Gestion des erreurs** : Middleware de validation et de gestion des erreurs
- **Structure des fichiers** :
  - `controllers/` : Contient la logique métier
  - `models/` : Définit les modèles Sequelize
  - `routes/` : Déclare les routes REST
  - `middleware/` : Contient les middlewares (authentification, génération QR code, etc.)

---

## 2. Documentation de l'API

### 2.1 Ressource `users`

**Description** : Gère l'authentification et la gestion des utilisateurs.

#### **Endpoints** :

- **Inscription d'un utilisateur**
  - **POST** `/users`
  - **Body (JSON)** :
    ```json
    {
      "fullName": "John Doe",
      "email": "john@example.com",
      "password": "Secure12*"
    }
    ```
  - **Réponse** :
    ```json
    {
      "id": 1,
      "fullName": "John Doe",
      "email": "john@example.com"
    }
    ```

- **Connexion d'un utilisateur**
  - **POST** `/auth/login`
  - **Body (JSON)** :
    ```json
    {
      "email": "john@example.com",
      "password": "Secure12*"
    }
    ```
  - **Réponse** :
    ```json
    {
      "token": "eyJhbGciOiJIUzI1NiIsInR5c..."
    }
    ```

- **Récupération des infos de l'utilisateur connecté**
  - **GET** `/users/me`
  - **Headers** : `Authorization: Bearer <token>`
  - **Réponse** :
    ```json
    {
      "id": 1,
      "fullName": "John Doe",
      "email": "john@example.com",
      "role": "USER"
    }
    ```

- **Changement de mot de passe**
  - **POST** `/users/changePassword`
  - **Headers** : `Authorization: Bearer <token>`
  - **Body (JSON)** :
    ```json
    {
      "oldPassword": "Secure12*",
      "newPassword": "NewSecure99!"
    }
    ```
  - **Réponse** :
    ```json
    {
      "message": "Mot de passe mis à jour avec succès"
    }
    ```

### 2.2 Ressource `events`

**Description** : Gère les événements.

- **Création d'un événement**
  - **POST** `/events`
  - **Headers** : `Authorization: Bearer <token>`
  - **Body (JSON)** :
    ```json
    {
      "name": "QuFest Welcome 2",
      "organizer": "Qufest Team",
      "startDate": "2025-06-15T14:30:00",
      "endDate": "2025-06-15T14:40:00",
      "adress": "EPHEC Louvain-La-Neuve",
      "description": "This event accepts everyone"
    }
    ```
  - **Réponse** :
    ```json
    {
      "id": 1,
      "name": "QuFest Welcome 2",
      "organizer": "Qufest Team"
    }
    ```

- **Récupération des événements**
  - **GET** `/events`
  - **Réponse** :
    ```json
    [
      {
        "id": 1,
        "name": "QuFest Welcome 2",
        "organizer": "Qufest Team"
      }
    ]
    ```

---

## 3. Outils utilisés pour développer et tester l'API

Nous utilisons plusieurs outils pour le développement et le test de l’API :

- **Postman** : Pour tester les requêtes HTTP
- **Insomnia** : Alternative légère à Postman
- **http-client (VS Code)** : Utilisation de fichiers `.http` pour tester directement depuis l'éditeur
- **Curl** : Test rapide des endpoints en ligne de commande

### Exemple d'utilisation de Curl

```sh
curl -X POST http://localhost:3000/auth/login \
     -H "Content-Type: application/json" \
     -d '{"email": "john@example.com", "password": "Secure12*"}'
```

Réponse attendue :
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

---

## 4. Conclusion

L'API suit une architecture RESTful bien définie, utilise des conventions claires pour les routes et ressources, et est documentée de manière accessible. Le développement est facilité par des outils de test appropriés, et tous les membres du groupe peuvent expliquer son fonctionnement.

