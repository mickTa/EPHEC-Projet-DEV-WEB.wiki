# Résumé coaching 4 
```diff
+ Le groupe peut expliquer et justifier son choix de workflow git.
+ Le groupe peut montrer que tout est en place et que tous les membres du groupes utilisent déjà git pour le projet.

```
## 1. Explication et justification du git workflow utilisé


# Workflow Git pour EPHEC-Projet-DEV-WEB

## Choix du Workflow Git
Nous avons choisi une organisation Git structurée afin de faciliter la collaboration et l’évolution du projet. Notre workflow repose sur les principes suivants :

1. **Séparation des responsabilités** :
   - Un dossier `client/` dédié à la partie front-end du projet.
   - Un dossier `server/` qui contient l’API back-end.

2. **Utilisation de branches pour les fonctionnalités** :
   - Chaque nouvelle fonctionnalité est développée sur une branche dédiée.
   - Une fois la fonctionnalité terminée et testée, elle est fusionnée dans la branche principale (`main`).

## Organisation des branches
Nous suivons un workflow basé sur des branches spécifiques pour le développement des fonctionnalités. Par exemple :

- `main` : Contient la version stable et validée du projet.
- `dev` : Branche de développement où les nouvelles fonctionnalités sont testées avant d’être fusionnées dans `main`.
- `feature/changePassword` : Une branche spécifique pour l’ajout d’une fonctionnalité de changement de mot de passe.

### Exemple de workflow avec la branche `feature/changePassword`

1. Création d’une nouvelle branche pour la fonctionnalité :
   ```sh
   git checkout -b feature/changePassword
   ```

2. Développement et commit des changements :
   ```sh
   git add .
   git commit -m "Ajout de la fonctionnalité de changement de mot de passe"
   ```

3. Mise à jour avec la branche `dev` pour éviter les conflits :
   ```sh
   git checkout dev
   git pull origin dev
   git checkout feature/changePassword
   git merge dev
   ```

4. Une fois terminé, fusion dans `dev` via une Pull Request :
   ```sh
   git checkout dev
   git merge feature/changePassword
   git push origin dev
   ```

5. Après validation, fusion dans `main` :
   ```sh
   git checkout main
   git merge dev
   git push origin main
   ```

## Mise en place et utilisation de Git
Tous les membres du groupe utilisent Git pour versionner leur code et collaborer efficacement. Chaque membre a cloné le projet depuis le dépôt GitHub :

```sh
git clone https://github.com/mickTa/EPHEC-Projet-DEV-WEB.git
```

Ensuite, chaque membre crée et utilise des branches spécifiques pour le développement des fonctionnalités.

Nous utilisons également les **Pull Requests** sur GitHub pour valider les modifications et assurer un contrôle de qualité avant fusion.

## Conclusion
Ce workflow permet d’assurer un développement structuré, évite les conflits de fusion et facilite la collaboration entre les membres du groupe.

