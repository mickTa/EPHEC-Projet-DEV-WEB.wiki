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
- **Compatibilité avec le frontend** : Node.js utilise JavaScript, ce qui facilite le partage de logique entre le backend et le frontend (React Native dans notre cas).

---

# 2. Backend : base de données

## 2.1 Technologies choisies avec justification

Nous avons opté pour **PostgreSQL** comme base de données principale.

### 2.2 Justification du choix

- **Fiabilité et cohérence** : PostgreSQL est un SGBD relationnel respectant les normes ACID, garantissant une bonne gestion des transactions financières (porte-monnaie virtuel, paiements, remboursements).
- **Performances élevées** : Optimisé pour la gestion de fortes charges de lecture et d’écriture.

---

# 3. Frontend

## 3.1 Technologies choisies avec justification

Nous avons choisi **React Native** pour le développement de l’application mobile.

### 3.2 Justification du choix

- **Développement multiplateforme** : Permet de cibler iOS et Android avec un seul code base, réduisant ainsi les coûts et le temps de développement.

---

