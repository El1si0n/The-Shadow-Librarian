# Contribuer

## Signaler un bug ou proposer une idée

Vérifiez d'abord que le sujet n'existe pas déjà dans les [Issues](https://github.com/El1si0n/The-Shadow-Librarian/issues), puis utilisez le modèle adapté (bug ou suggestion).

## Proposer une Pull Request

1. Forkez le dépôt et créez une branche :
   ```bash
   git checkout -b fix/ma-correction
   ```
2. Testez en local (`python3 -m http.server 8080`) sans erreur dans la console et en vérifiant la sauvegarde `localStorage`.
3. Mettez à jour [WIKI.md](./WIKI.md) si vous modifiez des améliorations, recherches, événements ou succès.
4. Ouvrez une Pull Request vers `main` avec une description claire des changements.

## Règles simples

- Rester en HTML5 / CSS3 / JavaScript vanilla (pas de dépendances externes).
- Garder la cohérence visuelle définie dans [Game Assets Design.md](./Game%20Assets%20Design.md).
