# Résumé coaching 6.a
```diff
+ Le groupe a pu mettre en ligne l'application développée dans son état actuel.
+ Le groupe peut expliquer ce qu'il a dû faire pour héberger et déployer, et justifier les choix. 

+ Le groupe présente sur le wiki le choix qui a été posé pour héberger l'application web : fournisseur, configuration matérielle, prix, garantie, plateforme logicielle, …
+ Le groupe présente sur le wiki la configuration du serveur utilisée et la justifie. 
+ Les étudiants présentent sur le wiki la manière dont le code est déployé en production : moment, étapes, outils et protocoles utilisés, …  
+ Le groupe explique dans le wiki l'automatisation (CI/CD) qui aurait été mis en place.
```

## 1. Choix du serveur d'hébergement

[Présentation et justification du serveur choisi : configuration matérielle, prix, garanties fournies par le fournisseur, ...]



### 1.1 Présentation du serveur choisi
Dans le cadre de notre projet, nous avons opté pour le VPS du cours d’administration et de réseaux. Ce serveur est hébergé chez OVH, avec les caractéristiques suivantes :

- Processeur : 1 cœur

- Mémoire RAM : 2 Go

- Stockage : 20Go

- Système d’exploitation : Debian 12.11

Port par défaut: 22 (SSH) changé pour plus de sécurité, autres ports configurés sur UFW

### 1.2 Justification du choix

Le choix de ce serveur repose principalement sur des contraintes budgétaires. Étant donné que l’application n’est pas destinée à un déploiement en production, mais uniquement à des fins pédagogiques, ce VPS constitue une solution suffisante.

Cela nous permet de :

- Déployer et tester notre API REST dans un environnement réel,

Travailler avec un coût nul, en réutilisant les ressources fournies par le cursus.

Cependant, ce serveur ne représente pas une situation idéale car en effet les VPS utilisés ne sont pas assez puissant. Pour de simple test comme nous faisons actuellement c'est suffisant mais pas pour une utilisation aurprès d'utilisateur régulier












## 2. Choix du serveur d'hébergement

[Présentation et justification du serveur choisi : configuration matérielle, prix, garanties fournies par le fournisseur, ...]

## 3. Technique de déploiement

[Schéma + explication de la méthodologie de déploiement du code sur le serveur.  Quand le code est-il déployé/mis à jour?  Quelles sont les étapes?  Les outils utilisés?  Avez-vous mis de l'automatisation en place? ]

## Déploiement de notre API REST

Pour le déploiement de notre API REST, nous avons choisi de nous connecter à notre VPS via une clé SSH. Cela nous permet, sur les VPS, de cloner, puller le dépôt, etc.

### Étapes effectuées

- Ajout d’un fichier de configuration `.env`
- Ajout du fichier `firebaseConfig.json`
- Installation de toutes les dépendances liées au projet avec la commande `npm install`

---

Une fois cela fait, nous disposions d’une API accessible uniquement en local et en HTTP. Afin de pouvoir effectuer des tests, nous avons décidé d’ouvrir le port du serveur Node pour tester les requêtes API.

Notre objectif suivant était de passer en HTTPS avec un certificat TLS. Pour cela, nous avons ajouté un enregistrement DNS dans la zone de notre serveur DNS afin d’utiliser l’API avec le nom de domaine `api.l2-4.ephec-ti.be` :
```bash
api     IN A     54.36.181.46      ; 
```
Dans le cadre du cours d’administration système et réseau, nous utilisons déjà un conteneur NGINX pour des services web. Nous avons donc modifié le fichier de configuration pour ajouter un reverse proxy qui redirige vers le serveur Node.

![reverse proxy http](https://github.com/user-attachments/assets/a3e203ca-fbc3-4c99-9996-dcd77be6d71d)

NGINX écoute ici sur le port 80 les requêtes envoyées sur `api.l2-4.ephec-ti.be`. Ces requêtes sont ensuite redirigées vers `54.36.181.46:3000`, correspondant au VPS où tourne le serveur Node. Nous configurons également les headers pour bien gérer les connexions WebSocket.

![reverse proxy https](https://github.com/user-attachments/assets/4d6e05c7-0204-491b-aca3-6891f02a21b1)

Ce bloc de configuration NGINX fonctionne de la même manière, mais ajoute des certificats TLS générés préalablement via Let's Encrypt. Nous définissons également les protocoles TLS autorisés, ici les plus récents.


Pour générer un certificat, la commande utilisée est :

```bash
sudo certbot certonly --standalone -d api.l2-4.ephec-ti.be
```

À noter que notre reverse proxy possède une réplique en triple exemplaire (replica à 3), car il est également utilisé sur nos autres VPS pour d’autres configurations.

![nginx](https://github.com/user-attachments/assets/3e457c09-57f8-489d-add3-cb6a0fc923c6)


## 4. Automatisation (CI/CD)


