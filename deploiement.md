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

## 4. Automatisation (CI/CD)


