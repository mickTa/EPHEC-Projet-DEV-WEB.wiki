# Résumé coaching 5.a
```diff
+ Qu'avez vous comme données dans Firebase ? Quel est le format ?
+ Comment enregistrez-vous les données ? A la main ? Avec l'application ? Avec le projet d'électronique ?
+ Comment récupérez-vous les données 
```
## 1. Les données dans Firebase
Les données stockées ont été stockés avec Cloud Firestore. Dans firebase nous enregistrons toutes les requêtes qui sont faites à l'API en enregistrant la méthode que ça soit en GET un POST ou autre. Nous enregistrons également la date de la requête , userAgent qui correspond à l'endroit où la requête (Vs code, Mozilla, Edge...) et nous enregistrons également le path que l'utilisateur a utilisé pour ses requpetes. Dans l'exemple ci-dessous l'utilisateur a essayé de se connecté donc sur le chemi ```/api/auth/login``` et sous la méthode POST car c'est un formulaire à remplir.

![image](https://github.com/user-attachments/assets/480e7655-2110-450c-867e-dc12613c50ec)

## 2. Enregistrement de données
Le code qui permet d'enregistrer ces données et dans un middleware [logConnection.js](https://github.com/mickTa/EPHEC-Projet-DEV-WEB/blob/main/server/middlewares/logConnection.js)

Le code ```logConnection.js``` enregistre donc les informations sur chaque requête HTTP. Dans un premier temps on importe la connexion à Firestore (définit dans le fichier [firebase.js](https://github.com/mickTa/EPHEC-Projet-DEV-WEB/blob/main/server/firebase.js))

Ensuite on crée une fonction Asynchrone qui prend en compte : 

- ```timestamp``` : date et heure actuelles.
- ```method``` : méthode HTTP (GET, POST, etc.).
- ```path``` : URL appelée.
- ```ip``` : adresse IP du client.
- ```userAgent``` : navigateur/appareil utilisé.

Ensuite les données sont enregistrés dans la collecion ```api-logs````de Firestore

le fichier ```firebase.js``` permet lui d'importer Firebase Admin et les identifiants pour un accés sécurisé à Firebase via le fichier ```./firebaseConfig.json``` qui a été ajouté dans le .gitignore

## 3. Récupération de données

Les logs étant des données sensibles la seule manière de pouvoir accéder au log et d'avoir un compte administrateur. Dans le screen ci dessous je me suis par exemple connecté avec un compte administrateur pour les biens du test: 

![image](https://github.com/user-attachments/assets/bfc9c54a-15f2-472c-9589-9d5f40c6535f)

Ensuite nous avons créé spécialement une route dans le controller admin.js afin de récupérer les logs : 

![image](https://github.com/user-attachments/assets/3e3f624a-1126-4e5c-876e-502f43b92497)


Voici donc un exemple de ce qui a été récupérer dans les derniers logs en utilisant cette roue : 

![image](https://github.com/user-attachments/assets/e96ced31-311b-4c12-836b-892d5a81cc1c)

le controller [admin.js](https://github.com/mickTa/EPHEC-Projet-DEV-WEB/blob/main/server/controllers/admin.js) utilise la fonction asynchone  ```getLogs``` qui recupère la collection ```api-logs```. Ensuite les logs récupérés sont triés pour être afficher du plus récent au plus ancien et enfin une limite a été fixé à 50 documents pour la récupération des logs. Les données sont envoyés sous la forme de fichier JSON avec un statut HTTP 200. Si une erreur de firestore survient elle est alors affiché dans la console pour le debuggage


Nous avons également créé un fichier [admin.js](https://github.com/mickTa/EPHEC-Projet-DEV-WEB/blob/main/server/routes/admin.js) dans ```/routes``` celui-ci utilse le middleware [checkAuth.js ](https://github.com/mickTa/EPHEC-Projet-DEV-WEB/blob/main/server/middlewares/checkAuth.js) pour vérifier que l'utilisateur authentifier possède bien le rôle admin avec : ```checkAuth({authorized:["ADMIN"]})```

## 4. Infos utiles pour comprendre le travail effectué et l'utilisation de Firebase au sein de votre projet

Ne faisant pas de projet en électronique à l'EPHEC et ayant déjà une base de donnée implémentée dans notre projet depuis un moment, le plus simple à utiliser sur Firebase pour éviter une grosse migration a donc été l'utilisation de Firebase comme d'un journal de Log. Pour lancer le projet il est nécéssaire d'avoir le fichier ```./firebaseConfig.json``` le serveur node JS. Les requêtes fonctionnent que vous soyez en local ou sur la prod ```api.l2-4.ephec-ti.be``` le chemin pour les tests en locaux est : ```http://localhost:3000/api/admin/logs```