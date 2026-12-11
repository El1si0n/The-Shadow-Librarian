# Contribuer à The Shadow Librarian

Merci de votre intérêt pour **The Shadow Librarian** ! Toute aide est la bienvenue, qu'il s'agisse de signaler un bug, d'améliorer l'équilibrage, de proposer de nouveaux événements narratifs ou d'ajouter des effets sonores.

## 🐛 Signaler un bug ou proposer une idée

Avant d'ouvrir une nouvelle issue, vérifiez rapidement qu'elle n'existe pas déjà dans l'onglet [Issues](https://github.com/El1si0n/The-Shadow-Librarian/issues).

- Pour un dysfonctionnement : utilisez le modèle **Rapport de bug** et précisez votre navigateur ainsi que les étapes pour reproduire le problème.
- Pour une suggestion (nouvel événement, recherche, succès, amélioration UI) : utilisez le modèle **Suggestion de fonctionnalité**.

## 🛠️ Proposer une modification (Pull Request)

1. **Forkez** le dépôt et clonez votre fork en local :
   ```bash
   git clone https://github.com/<votre-pseudo>/The-Shadow-Librarian.git
   cd The-Shadow-Librarian
   ```
2. **Créez une branche dédiée** à votre changement :
   ```bash
   git checkout -b feat/ma-fonctionnalite
   # ou fix/correction-bug
   ```
3. **Testez vos changements localement** dans votre navigateur :
   ```bash
   python3 -m http.server 8080
   ```
   Vérifiez qu'il n'y a aucune erreur dans la console développeur et que la sauvegarde/chargement (`localStorage`) fonctionne toujours correctement.
4. **Rédigez des commits clairs** en suivant si possible les [Conventional Commits](https://www.conventionalcommits.org/fr/) (`feat:`, `fix:`, `docs:`, `style:`, `refactor:`).
5. **Poussez votre branche** et ouvrez une **Pull Request** vers `main` en décrivant clairement ce que vous avez modifié.

## 🎨 Bonnes pratiques du projet

- **Zéro dépendance externe** : le projet reste en HTML5 / CSS3 / JavaScript Vanilla (ES6+).
- **Cohérence artistique** : respectez la direction **Dark Gothic / PS1** décrite dans [Game Assets Design.md](./Game%20Assets%20Design.md).
- **Documentation à jour** : si vous ajoutez ou modifiez une amélioration, une recherche, un événement ou un succès, pensez à mettre à jour [WIKI.md](./WIKI.md).
