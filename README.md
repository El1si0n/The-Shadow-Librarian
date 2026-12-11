<div align="center">

<img src="image/forbidden_knowledge.png" alt="The Shadow Librarian" width="72" />

# The Shadow Librarian

Jeu web incrémental et narratif au style PS1, développé en HTML5, CSS3 et JavaScript vanilla.

[![Jouer en ligne](https://img.shields.io/badge/Jouer_en_ligne-Vercel-AA0000?style=flat-square&logo=vercel&logoColor=white)](https://the-shadow-librarian.vercel.app)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)](#technique)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)](#technique)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)](#technique)
[![Licence MIT](https://img.shields.io/badge/Licence-MIT-4a6e4f?style=flat-square)](./LICENSE)

[Jouer en ligne](https://the-shadow-librarian.vercel.app) | [Captures](#captures) | [Fonctionnalités](#fonctionnalités) | [Installation](#installation) | [Wiki](./WIKI.md)

</div>

---

## Présentation

**The Shadow Librarian** est un jeu incrémental / idle narratif jouable directement dans le navigateur, sans dépendance externe.

Vous débutez comme copiste dans une cave et développez progressivement votre bibliothèque en gérant l'encre, les pages et le savoir interdit à travers trois phases de jeu.

## Captures

<table>
  <tr>
    <td align="center" width="50%">
      <img src="docs/screenshots/phase1-cave.png" alt="Phase 1 - La Cave" />
      <br />
      <strong>Phase 1 - La Cave</strong>
    </td>
    <td align="center" width="50%">
      <img src="docs/screenshots/phase2-scriptorium.png" alt="Phase 2 - Le Scriptorium" />
      <br />
      <strong>Phase 2 - Le Scriptorium</strong>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="docs/screenshots/phase3-architecte.png" alt="Phase 3 - L'Architecte" />
      <br />
      <strong>Phase 3 - L'Architecte</strong>
    </td>
    <td align="center" width="50%">
      <img src="docs/screenshots/achievements.png" alt="Succès" />
      <br />
      <strong>Succès</strong>
    </td>
  </tr>
</table>

## Fonctionnalités

- **3 phases de jeu** : *La Cave*, *Le Scriptorium* et *L'Architecte*, avec évolution de l'interface, des décors et une fin jouable.
- **Automatisation et recherche** : 8 améliorations d'Atelier, 12 technologies dans l'arbre de Recherche et 5 actions d'Architecte.
- **Événements aléatoires** : journal narratif et popups à choix multiples.
- **Système de prestige** : *Le Grand Incendie* réinitialise la progression contre du Savoir Interdit (bonus permanents et effets visuels progressifs).
- **Méta-progression** : artefacts conservés après reset et 24 succès (standards, secrets et speedrun).
- **Sauvegarde** : auto-save via `localStorage` et export / import en Base64.

## Technique

- **Stack** : HTML5, CSS3, JavaScript (ES6+), zéro framework et zéro outil de build.
- **Moteur** : boucle de jeu à 10 Hz (`setInterval`) dans `js/main.js`.
- **Déploiement** : [the-shadow-librarian.vercel.app](https://the-shadow-librarian.vercel.app)

```text
The-Shadow-Librarian/
├── index.html
├── css/                  # Styles PS1, onglets, modales, journal
├── js/
│   ├── main.js           # État, boucle 10 Hz, boutique, prestige, fin
│   ├── events.js         # Jalons narratifs et événements aléatoires
│   ├── achievements.js   # Gestion des 24 succès
│   ├── narrative.js      # Flux narratif
│   └── intro.js          # Séquence d'ouverture
├── image/                # Décors et icônes pixel art
└── docs/screenshots/     # Captures d'écran
```

Documentation disponible dans le dépôt :
- [WIKI.md](./WIKI.md) - Détail des coûts, recherches, événements, artefacts et succès
- [Game Design Document.md](./Game%20Design%20Document.md) - Conception et structure des phases
- [Game Assets Design.md](./Game%20Assets%20Design.md) - Palette, typographie et UI
- [SOUND_ASSETS.md](./SOUND_ASSETS.md) - Liste des sons prévus

## Installation

```bash
git clone https://github.com/El1si0n/The-Shadow-Librarian.git
cd The-Shadow-Librarian
python3 -m http.server 8080
```

Ouvrez ensuite `http://localhost:8080` dans votre navigateur (ou lancez directement `index.html`).

## À venir

- [ ] Intégration des sons et ambiances ([SOUND_ASSETS.md](./SOUND_ASSETS.md))
- [ ] Suivi des clics manuels pour le succès *Doigts Agiles*
- [ ] Adaptation responsive mobile

## Contribuer & Licence

Les retours, signalements de bugs et Pull Requests sont les bienvenus (voir [CONTRIBUTING.md](./CONTRIBUTING.md)).

Distribué sous licence [MIT](./LICENSE) - [El1si0n](https://github.com/El1si0n).
