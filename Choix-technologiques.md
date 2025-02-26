# Résumé coaching 2c 
```diff
+ Le langage ou le framework choisi pour le backend, puis pour le frontend est décrit. Il s'agit de technologies "intéressantes" dans le cadre du projet.
+ Les spécificités de la technologie choisie sont mises en avant : avantages / inconvénients et comparaison avec minimum deux technologies concurrentes.  
```

# 1. Backend

## 1.1 Technologies choisies avec justification

Nous avons choisi **Node.js avec Express.js** pour le développement du backend.

### 1.2 Justification du choix

Le choix de **Node.js avec Express.js** repose sur plusieurs critères :

- **Performance et scalabilité** : Node.js est basé sur un modèle asynchrone et événementiel, ce qui le rend particulièrement performant pour des applications nécessitant des interactions en temps réel, comme notre application de gestion d'événements et de paiements par QR Code.
- **Écosystème riche** : La communauté Node.js est très active, offrant un large éventail de bibliothèques et modules via npm, facilitant l'intégration de fonctionnalités comme l'authentification, les paiements ou la gestion des WebSockets.
- **Compatibilité avec le frontend** : Node.js utilise JavaScript, ce qui facilite le partage de logique entre le backend et le frontend (React Native dans notre cas).
- **Comparaison avec d’autres technologies** :
  - **Django (Python)** : Framework robuste et rapide à mettre en place, mais basé sur un modèle synchrone qui le rend moins performant pour les applications en temps réel.
  - **Spring Boot (Java)** : Très puissant pour les applications d'entreprise, mais plus lourd et complexe à mettre en place pour notre projet.
  - **Ruby on Rails** : Facile à utiliser pour le développement rapide, mais moins performant et avec un écosystème moins orienté sur les applications temps réel.

---

# 2. Backend : base de données

## 2.1 Technologies choisies avec justification

Nous avons opté pour **PostgreSQL** comme base de données principale.

### 2.2 Justification du choix

- **Fiabilité et cohérence** : PostgreSQL est un SGBD relationnel respectant les normes ACID, garantissant une bonne gestion des transactions financières (porte-monnaie virtuel, paiements, remboursements).
- **Performances élevées** : Optimisé pour la gestion de fortes charges de lecture et d’écriture.
- **Extensions et scalabilité** : Supporte les extensions comme PostGIS (utile si on veut ajouter des fonctionnalités basées sur la géolocalisation).
- **Comparaison avec d’autres solutions** :
  - **MySQL** : Bonne alternative, mais PostgreSQL offre de meilleures performances pour des requêtes complexes et un support avancé des transactions.
  - **MongoDB (NoSQL)** : Pertinent pour des applications non structurées, mais notre besoin exige une gestion relationnelle stricte.
  - **Firebase** : Facile à intégrer, mais ne permet pas une gestion avancée des relations entre les entités (événements, utilisateurs, paiements).

---

# 3. Frontend

## 3.1 Technologies choisies avec justification

Nous avons choisi **React Native** pour le développement de l’application mobile.

### 3.2 Justification du choix

- **Développement multiplateforme** : Permet de cibler iOS et Android avec un seul code base, réduisant ainsi les coûts et le temps de développement.
- **Performance et flexibilité** : Grâce au bridge natif, React Native offre de bonnes performances proches des applications natives.
- **Écosystème et communauté** : Large communauté, nombreuses bibliothèques disponibles (ex: React Navigation, Redux Toolkit, Firebase).
- **Comparaison avec d’autres frameworks** :
  - **Flutter (Dart)** : Très performant, mais la communauté est encore plus restreinte et l’écosystème des packages est moins mature.
  - **Swift/Kotlin (natifs)** : Meilleure performance mais nécessite deux développements distincts, augmentant le temps et le coût du projet.

---

# 4. Autres choix

- **Authentification** : Firebase Authentication pour sa simplicité d’intégration et sa sécurité.
- **Paiement** : Stripe pour sa facilité d’intégration avec les paiements QR Code et sa conformité avec les normes de sécurité (PCI DSS).
- **Hébergement** : AWS (EC2 + RDS) pour une bonne scalabilité et gestion des performances.
- **Notifications push** : Firebase Cloud Messaging (FCM) pour les notifications en temps réel aux utilisateurs.
- **Gestion des états** : Redux Toolkit pour une gestion efficace du state global de l'application.

---

📌 *Ce document explique les choix techniques en s'appuyant sur des comparaisons et des critères objectifs pour justifier chaque décision.* 🚀

