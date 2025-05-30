# Résumé coaching 9
```diff
ANALYSE DE SECURITE
+ Le groupe a effectué et documenté sur le wiki une analyse de sécurité correcte, en identifiant les biens à protéger et en estimant les menaces et les risques associés.
+ Le groupe a identifié des contre-mesures adéquates pour l'ensemble des menaces identifiées.  
+ Le groupe connait et documente les limites de son travail de sécurisation (risques résiduels, …)
+ Le groupe a réfléchi au suivi des aspects sécurité du projet tout au long du cycle de vie du projet
+ Un diagramme de flux de données est attendu
	
SECURISATION	
+ Le groupe a mis en place les éléments de sécurité demandés dans le cadre du cours. Le groupe justifie et implémente correctement les mesures de sécurité au niveau du serveur (Utilisation https, version à jour / patchée, réflexion sur le hardening du serveur -par ex : pas d’autre port ouvert-, gestion des connexions et sessions, disponibilité, …), au niveau logiciel ( Librairies / Framework utilisés à jour, XSS, SQLi,gestion/stockage des mots de passe, ... ) et de la DB ( Inaccessible de l’extérieur, permissions / rôles définis adéquatement, backup, …)
	
VALIDATION DE LA SECURITE
+ Les étudiants ont utilisé des outils extérieurs pour valider la sécurisation de leur site, et présentent les résultats sur le wiki
+ Les étudiants ont compris, interprété et pris en compte les retours donnés par les outils extérieurs et corrigé les failles de sécurité éventuellement identifiées
	
ASPECTS LEGAUX	
+ Le wiki présente les contraintes légales auquel est soumis le site web (notamment RGPD)
+ Le wiki présente ce qui a été mis en place, ou aurait dû être mis en place, pour respecter le prescrit légal (traitement des données, backup, …)

```
# 1. Analyse de la sécurité

## 1.1 Biens à protéger

# Sécurité de l’application : éléments essentiels à protéger

Dans une application avec une API hébergée sur un VPS et une app mobile `.apk` réalisée avec React Native, il est crucial de sécuriser plusieurs éléments en tenant compte des principes de **confidentialité**, **intégrité** et **disponibilité**.

---

## 1. Le code (app React Native & API)

- **Confidentialité**  
  - Ne jamais inclure de secrets (clés API, tokens sensibles) dans le code client.  
  - Protéger les endpoints API avec une authentification solide.

- **Intégrité**  
  - Assurer la validation des données côté serveur.

- **Disponibilité**  
  - Gérer les erreurs et protéger l’API contre les abus (limitation de requêtes, prévention DoS).

---

## 2. La base de données

- **Confidentialité**  
  - Protéger l’accès par des mécanismes d’authentification stricts.  
  - Chiffrer les données sensibles (mots de passe, tokens).  
  - Envisager le chiffrement des données au repos.

- **Intégrité**  
  - Valider toutes les entrées pour éviter les injections.  
  - Restreindre les droits d’accès à la base.  
  - Utiliser des transactions pour les opérations critiques.

- **Disponibilité**  
  - Mettre en place des sauvegardes régulières.  
  - Prévoir une surveillance et une réplication éventuelle.

---

## 3. Le serveur (VPS)

- **Confidentialité**  
  - Configurer un pare-feu et limiter l’accès SSH.  
  - Fermer les ports inutiles.  
  - Utiliser SSL/TLS pour chiffrer les échanges.

- **Intégrité**  
  - Maintenir à jour le système et les dépendances.  
  - Protéger et auditer les logs.  
  - Utiliser un gestionnaire de processus fiable (ex : PM2).

- **Disponibilité**  
  - Mettre en place une protection contre les attaques DDoS.  
  - Surveiller le serveur et configurer les redémarrages automatiques.  
  - Utiliser des outils comme Fail2Ban pour la sécurité.

---

## Communication sécurisée entre app et API

- Utiliser **HTTPS** pour toutes les communications.  
- Authentifier les requêtes avec des tokens (JWT par exemple).  
- Valider strictement toutes les données côté serveur.

---



## 1.2 Risques

[Pour chaque élément, indiquez : 
  - quelles menaces risquent de l'impacter, 
  - avec quelle probabilité 
  - et quel impact de l'attaque qui résulterait de cette menace.  

Classez ces menaces en fonction du risque.]


# Analyse des menaces et risques pour la sécurité de l’application

| Élément        | Menace                              | Probabilité   | Impact                        | Niveau de risque (Probabilité × Impact) |
|----------------|-----------------------------------|---------------|------------------------------|-----------------------------------------|
| **Code (app React Native & API)** | Exposition de secrets dans le code client | Moyenne       | Perte de confidentialité, compromission d’API | Élevé                                  |
|                | Modification malveillante de l’APK | Faible        | Perte d’intégrité, actions non autorisées       | Moyen                                  |
|                | Attaques par injection (ex: SQL)  | Moyenne       | Perte d’intégrité, corruption de données        | Élevé                                  |
|                | Déni de service (DoS)              | Faible à Moyenne | Indisponibilité du service                        | Moyen à Élevé                          |
| **Base de données** | Accès non autorisé aux données       | Moyenne       | Perte de confidentialité, vol de données         | Élevé                                  |
|                | Injection SQL                     | Moyenne       | Corruption ou perte de données                      | Élevé                                  |
|                | Perte de données (panne/suppression) | Faible        | Indisponibilité, perte de données                  | Moyen                                  |
| **Serveur (VPS)** | Accès SSH non autorisé             | Faible        | Compromission totale du serveur                     | Très Élevé                            |
|                | Attaque DDoS                      | Moyenne       | Indisponibilité du service                           | Élevé                                  |
|                | Failles liées à des dépendances non mises à jour | Moyenne       | Exploitation, compromission de l’intégrité          | Élevé                                  |
|                | Manque de chiffrement (HTTP non sécurisé) | Faible à Moyenne | Interception de données (MITM)                      | Moyen à Élevé                         |


## 1.3 Contre-mesures

# Contre-mesures associées aux menaces identifiées

| Menace                                | Contre-mesure(s) mise(s) en place / proposée(s)                               | Implémentation / Description                              |
|--------------------------------------|------------------------------------------------------------------------------|-----------------------------------------------------------|
| Exposition de secrets dans le code client | Aucun token stocké dans le client, tout est géré côté API                     | Les clés et tokens sensibles ne sont jamais exposés dans l’APK, gestion via API sécurisée. |
| Modification malveillante de l’APK    | **Proposé** : signer l’APK, vérifier l’intégrité, obfuscation du code         | Pas encore implémenté. À envisager pour éviter modifications malveillantes. |
| Attaques par injection (ex: SQL)     | Base de données locale sur VPS, validation des entrées côté serveur           | Validation partielle, mais attention à renforcer la validation et les requêtes préparées. |
| Accès non autorisé aux données        | Base de données locale, suppression des routes admin de création de code      | Pas de création de code admin via API, accès restreint à la BDD. |
| Injection SQL                        | (Non précisé) - à améliorer                                                   |  |
| Perte de données (panne/suppression) | Sauvegardes manuelles réalisées                                              | Proposé : mettre en place des sauvegardes régulières automatisées. |
| Accès SSH non autorisé                | Connexion SSH uniquement par clé, mot de passe désactivé, port SSH modifié    | Sécurisation effective de l’accès SSH sur le VPS. |
| Attaque DDoS                        | Rate limiting sur Nginx                                                     | Protection active contre les attaques DDoS courantes. |
| Failles liées à des dépendances non mises à jour | Usage de technologies dépréciées, risque accru                             | Pas encore corrigé, nécessite mise à jour des dépendances et audit régulier. |
| Manque de chiffrement (HTTP non sécurisé) | Certificat Let's Encrypt utilisé sur le sous-domaine de l’API                | Toutes les communications API sont chiffrées via HTTPS. |


## 1.4 Suivi de la sécurisation

## Surveillance quotidienne de l'application

### Logs et monitoring

- Un middleware loggue chaque connexion à l’API dans **Firebase Cloud Firestore** (`api-logs`), avec timestamp, méthode, URL, IP et user-agent.
- Un admin peut accéder à ces logs pour analyser les connexions et détecter des comportements suspects.
- Aucune alerte automatique n’est encore configurée.

### Protection avec Fail2ban

- Fail2ban surveille le **port 3000** (Node.js) via un filtre personnalisé qui détecte plusieurs requêtes rejetées (403, 404, 405).
- Les IPs dépassant 5 erreurs en 5 minutes sont bannies pendant 30 minutes.
- Le fichier de logs `/var/log/nodejs/access.log` doit être alimenté par l’app ou un proxy (ex: Nginx) pour que Fail2ban fonctionne.

### Responsables et mesures

- La surveillance est manuelle via Firebase et les logs serveur.
- Fail2ban bloque automatiquement les adresses IP malveillantes.
- Pas encore de système d’alertes automatiques, à prévoir pour améliorer la réactivité.

Voici la conf Fail2Ban du jail.local : 
```bash
[nodejs-api]
enabled  = true
port     = 3000
filter   = nodejs-api
logpath  = /var/log/nodejs/access.log
maxretry = 5
findtime = 5m
bantime  = 30m

```

avec un filtre enregistré sur ```nodejs-api.conf``` : 
```bash
[Definition]
failregex = ^<HOST> -.*"(GET|POST|PUT|DELETE).*HTTP/.*" 40[3-5]
ignoreregex =

```

## 1.5 Diagramme de flux de données

### Circulation des données entre les différents composants

```
[Client Mobile (APK)] <--HTTPS--> [API Express.js sur VPS] <---> [PostgreSQL]
                                      |
                                      v
                             [Firebase Cloud Firestore]
                                      |
                                      v
                             [Socket.IO en temps réel]

```

* Les requêtes API passent uniquement par HTTPS.
* Les logs des connexions sont envoyés vers Firebase.
* Les notifications en temps réel (paiements) sont gérées via Socket.IO.

# 2. Sécurisation

[Tout ce qui a été mis en place pour sécuriser l'application, le serveur, la DB, ... ]

L'application intègre plusieurs mécanismes de sécurisation : 

* Authentification JWT sécurisée côté serveur.
* Middleware de vérification des rôles (USER, ORGANIZER, ADMIN).
* Validation d’input côté serveur pour éviter les injections.
* API (hébergé dans le VPS) protégée par Fail2ban, firewall, et limitations de requêtes.
* Clés et secrets stockés uniquement dans les fichiers .env (jamais dans le code client).
* Certificats SSL avec Let's Encrypt pour les échanges chiffrés.
* Sauvegardes manuelles PostgreSQL disponibles.
* Sockets sécurisés (emission des events uniquement aux utilisateurs connectés identifiés).

# 3. Validation de la sécurité

[Avez-vous utilisé des outils de vérification de la sécurité de votre application?  Ou avez-vous demandé ou effectué un "pentest" de votre application, par ex. avec un autre groupe? ] 

- Utilisation de tests unitaires avec Jest pour tester la robustesse des endpoints sensibles (auth, users, paymentRequests, events, etc.).

- Des scripts de test API (fileTester.js) permettent d’automatiser des scénarios de sécurité (ex. modification de mot de passe, accès interdit).

- Néanmoins aucun pentest de notre application n'a été effectué

# 4. Cadre légal

## 4.1 Contraintes légales

[Présentation des contraintes légales s'appliquant à votre application]

Le projet traite des données personnelles (nom, email, etc.), ce qui implique :

- RGPD 
- Loi belge sur la vie privée
- Consentement explicite pour la collecte et l’utilisation des données

## 4.2 Mise en oeuvre de ces contraintes

[Explication de ce qui a été mis en place pour respecter le cadre légal dans le cadre de ce projet]

- Mot de passe stocké de manière hachée (bcrypt)
- Rôle minimal attribué par défaut (USER)
- Upload d’image protégé et filtré
- Suppression des routes sensibles en production


# 5. Bilan et Limites

[D'après vous, est-ce que la sécurisation mise en place est suffisante? Pourquoi? Quelles sont les limites ? Et les améliorations à envisager ?]

### Points positifs :

- Séparation stricte frontend / backend
- Authentification robuste avec JWT
- Gestion des rôles conforme au principe de moindre privilège
- Logs centralisés via Firestore
- Protection active avec Fail2ban

### Limites :

- Pas de tests de charge ou d’attaque DoS formels
- Pas de vérification de la signature de l’APK pour détecter les modifications
- Gestion des dépendances encore perfectible (certaines sont obsolètes)

### Améliorations envisagées :

- Signature automatique de l’APK et obfuscation du code
- Mise en place de CI/CD 
- Ajout d’un système de journalisation avancé avec alertes 
- Implémentation d’une politique de suppression/export des données utilisateur (RGPD)












