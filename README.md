<div align="center">

<img src="image/forbidden_knowledge.png" alt="The Shadow Librarian Logo" width="96" />

# THE SHADOW LIBRARIAN

**Jeu incrémental narratif sombre à l'esthétique PS1 — copiez, convertissez et réécrivez la réalité.**

[![Jouer en ligne](https://img.shields.io/badge/JOUER_EN_LIGNE-Vercel-AA0000?style=for-the-badge&logo=vercel&logoColor=white)](https://the-shadow-librarian.vercel.app)
[![Version](https://img.shields.io/badge/Version-0.3_L'Architecte-8f806b?style=for-the-badge)](#feuille-de-route)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](#stack-technique--architecture)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](#stack-technique--architecture)
[![JavaScript](https://img.shields.io/badge/JavaScript_ES6+-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](#stack-technique--architecture)
[![Licence MIT](https://img.shields.io/badge/Licence-MIT-4a6e4f?style=for-the-badge)](./LICENSE)

[🎮 Jouer maintenant](https://the-shadow-librarian.vercel.app) ·
[📸 Aperçu](#aperçu-du-jeu) ·
[✨ Fonctionnalités](#fonctionnalités-principales) ·
[🏗️ Architecture](#stack-technique--architecture) ·
[🚀 Installation](#lancer-le-projet-en-local) ·
[📖 Wiki complet](./WIKI.md)

</div>

---

## 📜 À propos

**The Shadow Librarian** (*Le Bibliothécaire de l'Ombre*) est un jeu web **incrémental / idle narratif** développé intégralement en **HTML5, CSS3 et JavaScript Vanilla** (sans aucune dépendance externe).

Inspiré par des classiques du genre comme *Universal Paperclips* et *A Dark Room*, le jeu adopte une direction artistique **Dark Gothic inspirée de l'ère PlayStation 1** : effets de scanlines CRT, boutons en faux relief 3D, typographie bitmap (`VT323`) et illustrations pixelisées qui évoluent au fil de votre descente dans l'occulte.

> *Vous commencez comme un simple copiste reclus dans une cave humide, chargé de transcrire des textes oubliés. Très vite, vous réalisez que les mots couchés sur le papier altèrent le monde qui vous entoure. La bibliothèque s'étend, devient infinie… jusqu'à ce que vous manipuliez les lois mêmes de la réalité.*

---

## 📸 Aperçu du jeu

L'interface, l'atmosphère et les mécaniques se transforment progressivement à mesure que vous débloquez les trois actes du jeu :

<table>
  <tr>
    <td align="center" width="50%">
      <img src="docs/screenshots/phase1-cave.png" alt="Phase 1 - La Cave" />
      <br />
      <strong>Phase 1 — La Cave</strong>
      <br />
      <sub>Premiers clics, journal narratif et déblocage de l'Atelier.</sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/screenshots/phase2-scriptorium.png" alt="Phase 2 - Le Scriptorium" />
      <br />
      <strong>Phase 2 — Le Scriptorium</strong>
      <br />
      <sub>Ouverture de la bibliothèque, automatisation et Arbre de Recherche.</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="docs/screenshots/phase3-architecte.png" alt="Phase 3 - L'Architecte" />
      <br />
      <strong>Phase 3 — L'Architecte</strong>
      <br />
      <sub>Savoir Interdit, Grand Incendie, actions occultes et corruption visuelle.</sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/screenshots/achievements.png" alt="Système de Succès" />
      <br />
      <strong>Système de Succès</strong>
      <br />
      <sub>24 hauts faits à débloquer, dont succès secrets et défis speedrun.</sub>
    </td>
  </tr>
</table>

---

## ✨ Fonctionnalités principales

- **📖 Progression narrative en 3 actes** — Traversez *La Cave*, *Le Scriptorium* et *L'Architecte*, accompagnés d'une séquence d'introduction cinématique, de 13 entrées de journal et d'une fin scénarisée (*Déchirer le Voile*).
- **⚙️ Économie & Automatisation** — Gérez le flux entre production d'**Encre** et reliure de **Pages** (avec gestion de pénurie en temps réel) via **8 améliorations d'Atelier**, **12 technologies de Recherche** et **5 pouvoirs d'Architecte**.
- **🎲 Événements aléatoires & Choix** — Affrontez des événements d'ambiance et des popups interactifs (*Le Rat de Bibliothèque*, *Le Marchand Ambulant*, *Le Murmure du Vide*…) aux récompenses et risques réels.
- **🔥 Prestige (*Le Grand Incendie*) & Corruption** — Brûlez votre bibliothèque pour gagner du **Savoir Interdit** (bonus permanents de production et de clics), au prix d'une instabilité croissante : tremblements, distorsions chromatiques et *blackouts*.
- **🏺 Méta-progression : Artefacts & Succès** — Découvrez des artefacts permanents conservés après reset (*Lentille de Vérité*, *Plume de Cendres*) et complétez **24 succès** persistants.
- **💾 Sauvegarde complète** — Sauvegarde automatique locale (`localStorage`) + gestionnaire d'**Export / Import en Base64** pour transférer ou archiver votre partie.

---

## 🔄 Boucle de jeu

```mermaid
flowchart LR
    A["🖋️ Tremper la plume\n(Encre)"] --> B["📄 Relier une page\n(Pages)"]
    B --> C["🛠️ Atelier & Recherche\n(Automatisation)"]
    C --> A
    C --> D["🔥 Le Grand Incendie\n(Prestige)"]
    D --> E["👁️ Savoir Interdit\n(Bonus & Corruption)"]
    E --> F["🌀 Phase 3 : L'Architecte\n(Déchirer le Voile)"]
    E -.->|Nouveau cycle + Artefacts| A
```

---

## 🏗️ Stack technique & Architecture

Le projet a été conçu sans framework ni outil de build afin de rester léger, rapide à charger et facilement lisible :

| Couche | Choix technique | Détails |
| :--- | :--- | :--- |
| **Structure** | HTML5 sémantique | Mise en page dashboard 3 colonnes + modales dédiées (`index.html`) |
| **Style & Ambiance** | CSS3 modulaire | Palette Dark Gothic PS1, scanlines CRT animées, effets glitch et relief 3D |
| **Moteur de jeu** | JavaScript Vanilla (ES6+) | Boucle de simulation à 10 Hz (`setInterval`), gestion d'état centralisée |
| **Persistance** | Web Storage API | Auto-save `localStorage` + sérialisation JSON/Base64 |
| **Déploiement** | Vercel | Hébergement statique continu sur [the-shadow-librarian.vercel.app](https://the-shadow-librarian.vercel.app) |

### Structure du dépôt

```text
The-Shadow-Librarian/
├── index.html                  # Point d'entrée et structure de l'interface
├── css/
│   ├── style.css               # Thème principal PS1, layout 3 colonnes et scanlines
│   ├── tabs.css                # Onglets Atelier / Recherche / Architecte
│   ├── modal.css               # Modales d'événements, succès et sauvegarde
│   ├── narrative.css           # Journal narratif et feedback visuel
│   └── archive_fix.css         # Styles du panneau des Archives (artefacts)
├── js/
│   ├── main.js                 # État global, boucle de jeu (10 Hz), boutique, prestige & fin
│   ├── events.js               # Jalons d'histoire, événements aléatoires et popups
│   ├── achievements.js         # Définition, vérification et rendu des 24 succès
│   ├── narrative.js            # Gestion du flux narratif
│   └── intro.js                # Cinématique d'ouverture
├── image/                      # Décors pixel art (Cave, Scriptorium, Occulte) et icônes
├── docs/
│   └── screenshots/            # Captures d'écran du jeu pour la présentation
├── Game Design Document.md     # Vision, synopsis et architecture de game design
├── Game Assets Design.md       # Direction artistique, palette hexadécimale et UI PS1
├── SOUND_ASSETS.md             # Cahier des charges audio (ambiances & SFX)
└── WIKI.md                     # Référence complète des coûts, recherches, événements et succès
```

---

## 📚 Documentation du projet

Pour explorer les détails de conception ou consulter les statistiques exactes du jeu :

- 📘 **[Wiki complet](./WIKI.md)** — Liste détaillée des améliorations, arbre de recherche, artefacts, événements, prestige et succès.
- 🎨 **[Game Design Document](./Game%20Design%20Document.md)** — Vision créative, core loop et structure narrative des 3 phases.
- 🖌️ **[Game Assets Design](./Game%20Assets%20Design.md)** — Palette de couleurs PS1, typographie et spécifications UI.
- 🔊 **[Sound Assets](./SOUND_ASSETS.md)** — Spécifications des ambiances sonores et SFX prévus.

---

## 🚀 Lancer le projet en local

Aucune installation de dépendance (`npm install`) n'est requise.

### 1. Cloner le dépôt

```bash
git clone https://github.com/El1si0n/The-Shadow-Librarian.git
cd The-Shadow-Librarian
```

### 2. Lancer le jeu

**Option A — Serveur local Python (recommandé)**

```bash
python3 -m http.server 8080
```

Puis ouvrez [http://localhost:8080](http://localhost:8080) dans votre navigateur.

**Option B — Serveur local Node.js**

```bash
npx serve .
```

**Option C — Ouverture directe**

Vous pouvez également ouvrir directement `index.html` dans votre navigateur ou utiliser l'extension **Live Server** de VS Code.

---

## 🗺️ Feuille de route

- [x] Boucle de jeu complète en 3 phases (*La Cave*, *Le Scriptorium*, *L'Architecte*)
- [x] Arbre de recherche, système de prestige (*Le Grand Incendie*) et corruption visuelle
- [x] Événements narratifs à choix multiples, artefacts permanents et 24 succès
- [x] Sauvegarde automatique et export / import Base64
- [ ] Intégration du moteur audio : ambiances évolutives et effets sonores ([SOUND_ASSETS.md](./SOUND_ASSETS.md))
- [ ] Suivi des clics manuels pour débloquer le succès *Doigts Agiles*
- [ ] Optimisation de l'affichage responsive sur mobile et amélioration des contrastes d'accessibilité

---

## 🤝 Contribuer

Les contributions, idées d'événements narratifs, corrections de bugs et améliorations d'équilibrage sont les bienvenues !

Consultez le guide **[CONTRIBUTING.md](./CONTRIBUTING.md)** pour connaître la marche à suivre (fork, branche, pull request), ou ouvrez directement une [Issue](https://github.com/El1si0n/The-Shadow-Librarian/issues) pour signaler un problème ou proposer une fonctionnalité.

---

## 📄 Licence & Auteur

Distribué sous licence **MIT**. Voir le fichier [LICENSE](./LICENSE) pour plus d'informations.

Développé par **[@El1si0n](https://github.com/El1si0n)** — si le projet vous a plu, n'hésitez pas à laisser une ⭐ sur le dépôt !
