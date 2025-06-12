# Résumé coaching 5.b
```diff
+ Chaque étudiant a bien décrit entièrement et soigneusement sa User story personnelle, comme attendu. 
+ Chaque étudiant indique ici quelle est sa US personnelle et indique le lien pour pouvoir accéder à sa description.
```

Pour rappel, les **US individuelles**, à valider avec un coach, sont :
* spécifiques à votre projet (pas générique comme une page de login ou de changement de mot de passe par exemple)
* "intéressantes", c'est-à-dire qui fait intervenir des compétences pertinentes, avec backend et frontend
* pas trop courtes. (Même si en tant qu'US ce ne doit pas être trop gros.)
* décrites et implémentées par un seul étudiant, pour permettre de valider ses compétences
* relativement prioritaires, pour qu'elle soit réalisées tôt dans le projet
* pour lesquelles l'analyse et le testing seront particulièrement soignés
* pour lesquelles vous réaliserez une vidéo individuelle simple de présentation complète (max 10 min)
(voir : https://github.com/EphecLLN/Dev-Web-2024/wiki/US-personelles-videos)

Pour rappel, une **US analysée** comporte :
- un **nom correct** (Le titre est sous forme "en tant que …, je souhaite… afin de…")
- un **code unique**, il faut pouvoir les **TRIER PAR ORDRE DE PRIORITE** toutes les US du projet, chacune avec un code ou numéro ou nom unique permettant d'ordonner.
- la **valeur** pour le client
- une **description textuelle** claire et complète, accompagnée de maquettes, définissant précisément la US, notamment son début et sa fin.
- les US sont **bien découpées**. Une US devrait porter sur un (et un seul) ajout fonctionnel utile au client. Idéalement une US devrait pouvoir être implémentée en une journée.
- la **référence** aux autres US liées, à faire avant ou après, est indiquée pour bien comprendre le contexte
- les **critères d'acceptation** clairs et complets, sous forme de scénario (voire de checklist), permettant de définir précisément si une US est bien implémentée, complètement (attention aux cas d'erreurs également)

Fournir également (probablement dans le gestionnaire de tâches) avant d'implémenter : 
- une découpe en **tâches techniques** avec les infos nécessaires à l'implémentation, notamment les dépendances techniques de la US : prérequis, endpoints API, tables de la DB, librairies utilisées, ...
- la **complexité/durée** estimée, pour aider à planifier le développement et pour comparer par la suite avec l'effort réellement apporté

# 1. US Perso TALIDEC Mickaël
- [Vidéo de présentation ](https://youtu.be/L7qDcFQpzP4)
>En tant qu'utilisateur, je souhaite pouvoir m'inscrire à un événement afin d'obtenir un porte-monnaie virtuel lié à cet événement.

## 1.1 Valeur pour le client :

Offrir une expérience fluide d’inscription à un événement, avec création automatique d’un wallet personnel permettant d’accéder aux services liés à l'événement . Cela permettra par la suite de relié cette US à d'autres US comme avoir une page qui liste tous les événements sur lesquels on est enregistré.

## 1.2 Description

L'utilisateur depuis la page Home Screen peut cliquer sur un Event, cela lui permet d'avoir accès à tous les détail de l'événement sur lequel il a cliqué Date, Heure, Adresse, Video youtube de présention et surtout un bouton d'inscription.

En appuyant sur ce bouton : 
- une inscription est enregistrée côté serveur (API Node JS)
- un porte-monnaie virtuel est créé s’il n’existe pas encore pour cet utilisateur par rapport à l'événement auquel il s'est inscrit
- la page indique le succès de l’opération et met à jour le bouton (qui devient "Se désinscrire")

Voici une maquette qui a été faite et qui a été la base de l'idée pour faire cet US 

![Events (1)](https://github.com/user-attachments/assets/ecba9a5c-9ca4-44e2-9ac7-4028ea3256d2)



##  1.3 Références aux US liées

Cette US est lié à plusieurs US comme : 
- Création d'une HomePage [#41](https://github.com/mickTa/EPHEC-Projet-DEV-WEB/issues/41)
- Création d’un événement [#6](https://github.com/mickTa/EPHEC-Projet-DEV-WEB/issues/6)
- Implémenter la gestion des sessions (cookies / tokens) [#26](https://github.com/mickTa/EPHEC-Projet-DEV-WEB/issues/26)
- Génération du QR code de paiement [#16](https://github.com/mickTa/EPHEC-Projet-DEV-WEB/issues/16)

## 1.4 Critères d'acceptations : 

```
Étant donné que je suis connecté et que je souhaite consulter un événement auquel je ne suis pas encore inscrit
je dois pouvoir cliquer sur n'importe quel évènement de la page d'accueil pour obtenir les informations liés
quand je clique sur "S'inscrire"
alors je suis inscrit à l’événement
et un wallet est créé
et le bouton devient "Se désinscrire"

Étant donné que je suis connecté et inscris
je ne sois pas pouvoir m'inscrire une deuxième fois
et un seul et unique wallet est lié à un événement
```

## 1.5 Découpage de l'US en sous tâche

Ce projet touche à la fois au front end comme au back end il a donc fallu le découper en sous tâche et en tâche technique voici la découpe qui a été faite : 

- création du model backend et de la route inscription à un event [#6](https://github.com/mickTa/EPHEC-Projet-DEV-WEB/issues/67)
- Creation table events_registrations [#64](https://github.com/mickTa/EPHEC-Projet-DEV-WEB/issues/64)
- Créer un portefeuille à l'utilisateur dès l'inscription à un événement [#74](https://github.com/mickTa/EPHEC-Projet-DEV-WEB/issues/74)
- Faire le front End pour l'inscription [#68](https://github.com/mickTa/EPHEC-Projet-DEV-WEB/issues/68)
- Modification de la base de donnée pour pouvoir ajouter un URL [#63](https://github.com/mickTa/EPHEC-Projet-DEV-WEB/issues/63)


# 2. US Perso STOYANOV Bogomir 
>En tant qu’utilisateur, je souhaite pouvoir gérer mon porte-monnaie virtuel, générer un QR code sécurisé temporaire pour effectuer des paiements, et recharger mon porte-monnaie directement depuis l’application.

## 2.1 Valeur pour le client :
Offrir à l’utilisateur un contrôle total sur son porte-monnaie virtuel, en lui permettant de recharger son solde et de générer un QR code sécurisé, à usage limité dans le temps, pour effectuer des paiements en toute sécurité. Cela améliore l’autonomie de l’utilisateur, la fluidité des transactions, et renforce la sécurité des paiements durant l’événement.

## 2.2 Description :
Depuis son espace personnel ou une section dédiée à son portefeuille, l’utilisateur peut accéder à différentes fonctionnalités de gestion de son porte-monnaie :

Rechargement : l’utilisateur peut ajouter de l’argent à son portefeuille via un moyen de paiement disponible dans l’application.

Génération d’un QR Code sécurisé : un QR code personnel, chiffré avec AES et signé avec HVAC, est généré. Il contient les informations nécessaires au paiement (ID utilisateur, ID événement, timestamp…) et expire automatiquement après 1 heure pour garantir la sécurité.

Utilisation du QR Code : ce QR code peut être scanné par un organisateur pour initier une transaction. Le serveur décrypte et vérifie l’intégrité des données.

##  2.3 Références aux US liées

- Création d’un événement [#6](https://github.com/mickTa/EPHEC-Projet-DEV-WEB/issues/6)
- Créer un portefeuille à l'utilisateur dès l'inscription à un événement [#74](https://github.com/mickTa/EPHEC-Projet-DEV-WEB/issues/74)
- Génération du QR code de paiement [#16](https://github.com/mickTa/EPHEC-Projet-DEV-WEB/issues/16)
- S'inscrire à un événement [#65](https://github.com/mickTa/EPHEC-Projet-DEV-WEB/issues/65)
- Scan du portefeuille utilisateur [#55](https://github.com/mickTa/EPHEC-Projet-DEV-WEB/issues/55)

## 2.4 Critères d'acceptations : 

```
Étant donné que je suis connecté et que je suis inscrit à un événement
quand j'accède à la page de gestion de mon portefeuille
alors je dois pouvoir voir mon solde actuel
et un bouton pour recharger mon portefeuille

Étant donné que je suis connecté et que je souhaite effectuer un paiement
quand je clique sur le bouton "Générer un QR Code"
alors un QR Code sécurisé est généré
et il contient mes informations cryptées
et il expire automatiquement après 1 heure

Étant donné que je suis connecté et que j’ai déjà généré un QR Code pour un événement
quand un organisateur scanne ce QR Code
alors le serveur doit pouvoir le décrypter
et vérifier l’intégrité des données.

Étant donné que je suis connecté et que j’ai un wallet lié à un événement
je ne dois pas pouvoir générer plusieurs wallets pour le même événement
et je dois pouvoir recharger uniquement ce wallet unique
```

## 2.5 Découpage de l'US en sous tâche

Backend: 

- Refonte et perfectionnement du système de paiement [#54](https://github.com/mickTa/EPHEC-Projet-DEV-WEB/issues/54)
- Créer une fonction de décryptage qui renvoie les informations du portefeuille [#60](https://github.com/mickTa/EPHEC-Projet-DEV-WEB/issues/60)
- Cryptage sécurisé du QRcode avec AES et HVAC pour l'intégrité des données [#59](https://github.com/mickTa/EPHEC-Projet-DEV-WEB/issues/59)
- Création de tables paiment [#38](https://github.com/mickTa/EPHEC-Projet-DEV-WEB/issues/38)

Frontend:

- Génération du QR code de paiement [#16](https://github.com/mickTa/EPHEC-Projet-DEV-WEB/issues/16)
- Rechargement du porte-monnaie [#15](https://github.com/mickTa/EPHEC-Projet-DEV-WEB/issues/15)

# 3. US Perso Sydney TEXIER 
>En tant qu’organisateur d’un événement, je souhaite pouvoir scanner un portefeuille utilisateur et lui envoyer une demande de paiement, afin de valider un achat sur place de manière rapide et sécurisée.

## 3.1 Valeur pour le client :
Offrir un système de paiement fluide, rapide et interactif pendant un événement physique. Cela permet à l’organisateur de scanner un QR Code, de saisir une commande, et d’envoyer une demande de paiement que l’utilisateur peut accepter ou refuser en direct. Ce processus améliore l’expérience utilisateur, réduit les erreurs de caisse et s’intègre de manière sécurisée avec le portefeuille lié à l’événement.

## 3.2 Description :
Une fois qu’un utilisateur est inscrit à un événement, il dispose d’un QR code unique associé à son portefeuille virtuel. Depuis l’app côté "organisateur", l’organisateur peut :

* Scanner ce QR code avec son propre appareil

* Récupérer les informations liées au portefeuille utilisateur (userId, eventId, walletId, etc.)

* Saisir le montant et la description de la commande (ex : "2 bières")

* Déclencher une requête de paiement qui est envoyée à l’utilisateur via WebSocket

* L’utilisateur reçoit une notification avec la possibilité d’accepter ou refuser la demande. Ou il peut directement aller dans une section dédié ou il peut retrouver toutes ses demandes de paiements en attentes, et ainsi les accepter ou refuser.

##  3.3 Références aux US liées

- Génération d’un QR Code de wallet [#16](https://github.com/mickTa/EPHEC-Projet-DEV-WEB/issues/16)
- Créer un portefeuille à l'utilisateur dès l'inscription à un événement [#74](https://github.com/mickTa/EPHEC-Projet-DEV-WEB/issues/74)
- S'inscrire à un événement [#65](https://github.com/mickTa/EPHEC-Projet-DEV-WEB/issues/65)


## 3.4 Critères d'acceptations : 

```
Étant donné que je suis un organisateur connecté à l’événement,
Quand je scanne le QR Code d’un participant,
Alors les informations du portefeuille doivent s’afficher sur mon écran.

Quand je saisis un montant et une description, et que je confirme la demande,
Alors une requête de paiement est enregistrée côté serveur et envoyée via socket.

Quand l’utilisateur reçoit la requête,
Il voit un écran ou une alerte lui proposant d’accepter ou refuser la demande.

Quand il accepte,
Alors le montant est débité de son portefeuille et la transaction est validée.

Quand il refuse,
La demande est annulée et aucun débit n’est effectué.
```

## 3.5 Découpage de l'US en sous tâche

Backend: 

- Envoi de la requête de paiement [#57](https://github.com/mickTa/EPHEC-Projet-DEV-WEB/issues/57)
- Création de la table payment_requests [#80](https://github.com/mickTa/EPHEC-Projet-DEV-WEB/issues/80)

Frontend:

- Scan du portefeuille utilisateur [#55](https://github.com/mickTa/EPHEC-Projet-DEV-WEB/issues/55)
- Saisie des détails de l'achat [#56](https://github.com/mickTa/EPHEC-Projet-DEV-WEB/issues/56)
- Réception de la demande sur le téléphone de l'utilisateur [#58](https://github.com/mickTa/EPHEC-Projet-DEV-WEB/issues/58)

# 4. US Perso Charlie AUBOURG
>En tant qu'administrateur, je veux pouvoir approuver les demandes des utilisateurs souhaitant devenir organisateurs,

## 4.1 Valeur pour le client :
Permettre à un organisateur d'événement ayant le rôle d'utilisateur de demander à un administrateur d'obtenir le rôle d'organisateur afin de pouvoir créer et publier des événements sur l'application.

## 4.2 Description :
Depuis son compte sur la page profil, un utilisateur ayant le rôle "user" peut demander à devenir organisateur via un bouton, qui une fois pressé envoie une requête aux administrateurs (ayant le rôle "admin"). Celui-ci possède une page spéciale sur son compte où se trouvent toutes les demandes de changement de rôle effectuées par les users (caractérisées par l'id du user, la date d'envoi de la demande et le statut de la demande), et deux boutons permettant d'accepter ou de refuser la demande. Une fois le bouton "accepted" pressé, le statut de l'utilisateur ayant fait la demande change et ses privilèges sont mis à jour.

##  4.3 Références aux US liées

- Création de compte utilisateur [#1](https://github.com/mickTa/EPHEC-Projet-DEV-WEB/issues/1)

## 4.4 Critères d'acceptations : 

```
Étant donné que je suis un utilisateur,
Quand je clique sur le bouton pour envoyer une demande pour devenir organisateur,
Alors cette requête doit être envoyé aux administrateurs.

Étant donné que je suis un administrateur,

Quand un utilisateur fait une demande,
Je dois la voir affichée dans mon profil.

Quand j'accepte une demande de changement de rôle,
Alors l'utilisateur ayant effectué la demande doit devenir organisateur.

Quand je refuse une demande de changement de rôle,
Alors le statut de l'utilisateur ne doit pas changer.

```

## 4.5 Découpage de l'US en sous tâche

Backend: 

- Envoi de la requête de changement de rôle en cliquant sur le bouton [#82](https://github.com/mickTa/EPHEC-Projet-DEV-WEB/issues/82)
- Création de la table RoleRequests [#86](https://github.com/mickTa/EPHEC-Projet-DEV-WEB/issues/86)
- Récupération des demandes de changement de rôle pour les afficher côté admin [#83](https://github.com/mickTa/EPHEC-Projet-DEV-WEB/issues/83)
- Refonte de la gestion des rôles [#84](https://github.com/mickTa/EPHEC-Projet-DEV-WEB/issues/84)
- Ajouter des tests [#85](https://github.com/mickTa/EPHEC-Projet-DEV-WEB/issues/85)

Frontend:

- Création du bouton de demande dans la page profil des users [#82](https://github.com/mickTa/EPHEC-Projet-DEV-WEB/issues/82)
- Création de la page de gestion des demandes côté administrateurs [#83](https://github.com/mickTa/EPHEC-Projet-DEV-WEB/issues/83)

# 5. US Perso Jérémie MUCHEMBLED
>En tant qu’organisateur, je souhaite pouvoir modifier les informations d’un événement que j’ai déjà créé.

## 5.1 Valeur pour le client :
Permettre à un organisateur d'événement de pouvoir modifier les évenemets qu'il organise.

## 5.2 Description :
Depuis son compte sur la page profil, un utilisateur ayant le rôle "organizer" voit les évenements qu'il a au préalable créés. Il peut alors accéder à une page sur laquelle il pourra modifierles informations de l'évenement. Ces modifications deront ensuite enregistrées.

##  5.3 Références aux US liées

- Création d'évenements [#6](https://github.com/mickTa/EPHEC-Projet-DEV-WEB/issues/6)

## 5.4 Critères d'acceptations : 

```
- L’organisateur doit pouvoir modifier les informations (nom, description, lieu, date).
- Un événement mis à jour doit être sauvegardé dans la base de données.
- Un message de confirmation doit apparaître après modification.

```

## 5.5 Découpage de l'US en sous tâche

- Ajouter une interface de gestion pour l'organisateur.
- Implémenter la logique de modification d’événement.