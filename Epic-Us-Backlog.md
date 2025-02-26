# Résumé coaching 2b 
```diff
+ Les utilisateurs de l'application sont identifiés et présentés dans le Wiki dans le backlog, éventuellement en utilisant des personas. 
+ Les EPIC(regroupement logique de fonctionnalités) sont définies et décrites pour le projet, un EPIC par étudiant. 
+ Les User stories des EPIC sont listées (pas encore le détail). 
+ Les EPICS s'accompagnent de maquettes pour comprendre l'application visée.
+ Le groupe a défini où il rédigera son Backlog, soit la liste des user stories. Si c'est dans un outil en dehors du wiki, il donne le lien.
```

# 1. Liste des utilisateurs

- **Administrateur** : Gère l'ensemble de l'application, configure les événements, supervise les paiements et accède aux statistiques globales.
- **Organisateur** : Crée et administre les événements, consulte les transactions, gère les stands de vente et peut modifier les détails des événements.
- **Commerçant/Vendeur** : Scanne les QR Codes des clients pour les paiements, consulte les transactions de son stand et gère son stock de produits.
- **Participant** : Achète son billet, recharge son portefeuille numérique, paie les consommations et achats via QR Code et consulte ses dépenses en temps réel.

# EPICs et User Stories

## Gestion des comptes
Permet aux utilisateurs de créer un compte, se connecter et gérer leur profil.

| Fonctionnalité | Découpage | Date ajout | Code US | Importance | En tant que | Il faut | Afin de | Description |
|--------------|----------|------------|---------|------------|-------------|---------|---------|-------------|
| Création de compte utilisateur | | 11-févr | US01 | Haute | Utilisateur | Créer un compte avec email/mot de passe | Accéder aux fonctionnalités de l'application | Implémenter l’interface d’inscription |
| Connexion / Déconnexion | Il faut d'abord pouvoir créer son compte | 11-févr | US02 | Haute | Utilisateur | Pouvoir me connecter avec mon compte | Accéder à mon compte | Développer l’interface de connexion et la gestion des sessions |
| Modification mot de passe | Il faut d'abord pouvoir se connecter à son compte | 11-févr | US03 | Moyenne | Utilisateur | Pouvoir modifier mes informations personnelles | Mettre à jour mes informations | Ajouter une page pour modification de mot de passe |

---

## Gestion des événements
Permet aux organisateurs de créer et gérer des événements, et aux utilisateurs de s’y inscrire.

| Fonctionnalité | Découpage | Date ajout | Code US | Importance | En tant que | Il faut | Afin de | Description |
|--------------|----------|------------|---------|------------|-------------|---------|---------|-------------|
| Création d’un événement | | 11-févr | US04 | Haute | Organisateur | Pouvoir créer un événement | Permettre aux utilisateurs de s’inscrire | Mettre en place un formulaire de création d'événement |
| Gestion des événements (modification) | Il faut d'abord procéder à l'inscription de l'événement | 11-févr | US05 | Moyenne | Organisateur | Pouvoir modifier un événement | Mettre à jour les informations d’un événement | Ajouter une interface de gestion pour l'organisateur |
| Inscription des utilisateurs à un événement | Il faut d'abord que l'événement soit créé | 11-févr | US06 | Haute | Utilisateur | Pouvoir m’inscrire à un événement | Utiliser mon porte-monnaie à cet événement | Lier le porte-monnaie à cet événement |

---

## Gestion du porte-monnaie
Permet aux utilisateurs de gérer leurs fonds et payer via QR Code.

| Fonctionnalité | Découpage | Date ajout | Code US | Importance | En tant que | Il faut | Afin de | Description |
|--------------|----------|------------|---------|------------|-------------|---------|---------|-------------|
| Rechargement du porte-monnaie | | 11-févr | US07 | Haute | Utilisateur | Ajouter de l’argent à mon porte-monnaie virtuel | Payer mes consommations à l’événement | Intégrer un moyen de paiement sécurisé (PayPal ou autre) |
| Génération du QR Code de paiement | Il faut d'abord recharger son porte-monnaie | 11-févr | US08 | Haute | Utilisateur | Avoir un QR Code unique | Payer mes consommations sur un événement | Générer un QR Code pour chaque utilisateur |
| Débit du solde via scan QR Code | Il faut d'abord que le QR Code soit généré | 11-févr | US09 | Haute | Organisateur | Pouvoir scanner un QR Code | Débiter le porte-monnaie du montant consommé | Développer un système de scan pour le staff d'un événement |
| Remboursement du solde restant | Il faut d'abord que le porte-monnaie soit débité après l’événement | 11-févr | US10 | Moyenne | Utilisateur | Pouvoir récupérer mon argent restant | Ne pas perdre mon solde après un événement | Mettre en place une demande de remboursement |

---

## Création d'interface pour le staff
Permet aux commerçants de gérer leurs ventes et paiements via QR Code.

| Fonctionnalité | Découpage | Date ajout | Code US | Importance | En tant que | Il faut | Afin de | Description |
|--------------|----------|------------|---------|------------|-------------|---------|---------|-------------|
| Scanner des QR Codes pour les ventes | | 20-févr | | Haute | Organisateur/Staff | Scanner les QR Codes des utilisateurs | Faciliter les paiements | Staff avec une interface dédiée pour scanner les QR Codes |
| Historique de paiement | | 20-févr | | Moyenne | Organisateur | Accéder à l'historique de tous les paiements dans l'espace ventes | Avoir le solde total d'une boutique | Permettre aux vendeurs de vérifier leur recette totale sur l’application |
| Statistiques sur les ventes | | 20-févr | | Basse | Organisateur | Avoir un onglet statistiques | Voir les produits les plus vendus | Intégrer un graphique statistique des ventes |
| Interface pour gestion de tickets support | | 20-févr | | Basse | Organisateur/Staff | Avoir une page assistance | Répondre aux tickets des utilisateurs | Pouvoir répondre aux questions en lien avec l'événement |

---

## Création d'une interface Support et Assistance
Permet aux utilisateurs et organisateurs d'obtenir de l'aide en cas de problème technique ou de paiement.

| Fonctionnalité | Découpage | Date ajout | Code US | Importance | En tant que | Il faut | Afin de | Description |
|--------------|----------|------------|---------|------------|-------------|---------|---------|-------------|
| Contacter le support en cas de problème de paiement ou connexion | Implémentation d’un formulaire de contact et chat en direct | 20-févr | | Moyenne | Utilisateur | Contacter un support | Résoudre des problèmes de paiements ou de connexion | Permettre aux utilisateurs de contacter le support via un formulaire ou un chat en direct en cas de problème |
| Notifications urgentes aux participants en cas de problème technique ou de sécurité | Création d’un système de push notifications d’urgence | 20-févr | | Basse | Organisateur | Envoyer des notifications urgentes aux participants | Résoudre des problèmes techniques ou de sécurité | Offrir aux organisateurs la possibilité d'envoyer des notifications urgentes aux participants |

---

Ce document détaille les différentes fonctionnalités et user stories pour le projet de gestion d'événements avec paiement via QR Code. 🚀
