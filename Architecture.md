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
📦client (partie frontend)
 ┣ 📂app
 ┃ ┣ 📂screens
 ┃ ┃ ┣ 📜LoginScreen.tsx
 ┃ ┃ ┣ 📜profile.tsx
 ┃ ┃ ┗ 📜RegisterScreen.tsx
 ┃ ┣ 📜index.tsx
 ┃ ┗ 📜_layout.tsx
 ┣ 📂assets
 ┃ ┣ 📂fonts
 ┃ ┗ 📂images
 ┣ 📂hooks
 ┃ ┗ 📜useAuth.ts
 |
📦Dumps
 ┗ bdd_users_postgresql.sql
 |
📦server (partie backend)
 ┣ 📂controllers
 ┃ ┣ 📜security.js
 ┃ ┗ 📜users.js
 ┣ 📂middlewares
 ┃ ┗ 📜checkAuth.js
 ┣ 📂models
 ┃ ┣ 📜db.js
 ┃ ┗ 📜user.js
 ┣ 📂routes
 ┃ ┣ 📜security.js
 ┃ ┗ 📜users.js
 ┣ 📜.env
 ┣ 📜package-lock.json
 ┣ 📜package.json
 ┣ 📜request.http
 ┗ 📜server.js
```

## 1.2 Diagramme de classes UML

[Diagramme de classes] 
[Explication textuelle du diagramme de classes]


# 2. Schémas, diagrammes et infos

## 2.1 Diagrammes liés à la base de données

[Schémas EA / Relationnel de la DB]
[Texte expliquant les diagrammes et justifiant les choix de conception]

## 2.2 Résumé du fonctionnement général de l'application (idéalement avec un schéma)

## 2.3 Autres diagrammes de fonctionnement et d'architecture (ou autres informations utiles)

# 3. Frontend

## 3.1 Organisation du code

```
📦client (partie frontend)
 ┣ 📂app
 ┃ ┣ 📂screens
 ┃ ┃ ┣ 📜LoginScreen.tsx
 ┃ ┃ ┣ 📜profile.tsx
 ┃ ┃ ┗ 📜RegisterScreen.tsx
 ┃ ┣ 📜index.tsx
 ┃ ┗ 📜_layout.tsx
 ┣ 📂assets
 ┃ ┣ 📂fonts
 ┃ ┗ 📂images
 ┣ 📂hooks
 ┃ ┗ 📜useAuth.ts
```

## 3.2 Apparence

[Quelques screenshots pour montrer le résultat + discussion sur l'évolution depuis les premières maquettes]

### Prototype

| Accueil | Inscription | Connexion | Profil |
|---------|------------|-----------|--------|
<img src="https://github.com/mickTa/EPHEC-Projet-DEV-WEB/blob/main/img/index.jpg" height="450"> | <img src="https://github.com/mickTa/EPHEC-Projet-DEV-WEB/blob/main/img/register.jpg" height="450"> | <img src="https://github.com/mickTa/EPHEC-Projet-DEV-WEB/blob/main/img/login.jpg" height="450"> | <img src="https://github.com/mickTa/EPHEC-Projet-DEV-WEB/blob/main/img/profil.jpg" height="450">

