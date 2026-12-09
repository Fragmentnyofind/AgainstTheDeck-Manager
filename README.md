# AgainstTheDeck‑Manager

<div align="center">
 <a href="https://github.com/WidowChamber/GFDG/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-0d9488?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-configuration-system"><img src="https://img.shields.io/badge/PROFILES-ISOLATED-db2777?style=for-the-badge&logo=git&logoColor=white&labelColor=161b22" alt="PROFILES"></a> <a href="#-architecture--modules"><img src="https://img.shields.io/badge/RUNTIME-SPECS-b45309?style=for-the-badge&logo=code&logoColor=white&labelColor=161b22" alt="RUNTIME"></a>
 <br>
 <a href="#-frequently-asked-questions"><img src="https://img.shields.io/badge/FAQ-ANSWERS-0891b2?style=for-the-badge&logo=book&logoColor=white&labelColor=161b22" alt="FAQ"></a> <a href="#-overview"><img src="https://img.shields.io/badge/OVERVIEW-DOCS-7c3aed?style=for-the-badge&logo=readthedocs&logoColor=white&labelColor=161b22" alt="OVERVIEW"></a>
</div>

**AgainstTheDeck‑Manager** is a lightweight, cross‑platform tool designed to help players of *Against The Deck* keep track of their decks, manage card collections, and plan future builds.
The application offers an intuitive interface that integrates with the official game client, allowing users to import/export deck lists, analyze card rarity distribution, and generate visual reports that can be shared with teammates or the broader community.

The repository contains the complete source code, documentation, and a set of automated tests that ensure the stability and correctness of the core features. The project is written in **TypeScript** and uses **Electron** for the desktop front‑end, while the back‑end logic is implemented in **Node.js**. The build system is powered by **Webpack** and **ESLint** to maintain code quality.

---

## Overview

AgainstTheDeck‑Manager addresses three primary pain points for players:

1. **Deck organization** – Import decks from the official client or from text files and keep them neatly sorted by archetype, format, or custom tags.
2. **Card collection management** – Track how many copies of each card you own, view which cards are missing for a particular deck, and plan purchases or trades.
3. **Strategic analysis** – Visualize card usage statistics, rarity breakdowns, and deck synergy scores to aid in decision‑making during game preparation.

The application is open source and actively maintained. Contributions are welcomed through pull requests, issue reports, and feature requests. If you encounter bugs or have suggestions, feel free to open an issue in the GitHub repository.

---

## Key Features

- **Import/Export**
 • Drag‑and‑drop support for deck files (`*.txt`, `*.csv`)
 • Direct import from the official client via a local API
 • Export decks in JSON, CSV, or plain text formats

- **Collection Tracking**
 • Automatic card count updates when decks are modified
 • Custom tagging system for quick filtering (e.g., “Event”, “Promo”, “Starter”)
 • Visual alerts for missing cards in a selected deck

- **Deck Analysis**
 • Rarity heatmaps that show the distribution of common, uncommon, rare, and mythic cards
 • Deck archetype classification based on card keywords and mana curve
 • Synergy score calculated from card interactions and shared themes

- **User Interface**
 • Responsive design that adapts to window resizing
 • Dark and light theme toggling with system preference detection
 • Keyboard shortcuts for rapid navigation (Ctrl+N, Ctrl+S, etc.)

- **Cross‑Platform Compatibility**
 • Runs on Windows, macOS, and Linux with minimal dependencies
 • Auto‑updates via Electron’s auto‑update module

- **Extensibility**
 • Plugin API exposed through a simple JavaScript interface
 • Built‑in support for community‑created plugins (e.g., “Deck‑Builder”, “Card‑Search”)

---

## Configuration

The application stores its configuration in a JSON file located in the user’s data directory:

```
/Users/<username>/Library/Application Support/AgainstTheDeck-Manager/config.json // macOS
%APPDATA%\\AgainstTheDeck-Manager\\config.json // Windows
~/.config/AgainstTheDeck-Manager/config.json // Linux
```

### Available Settings

| Key | Type | Description |
|-------------------------|--------|-----------------------------------------------------------------------------|
| `theme` | string | `"light"` or `"dark"` – sets the UI theme. |
| `autoSync` | bool | `true` to automatically sync with the official client on startup. |
| `syncInterval` | int | Time in minutes between automatic syncs. |
| `pluginDirectory` | string | Path to the directory where plugins are stored. |
| `language` | string | ISO‑639‑1 code for UI language (`"en"`, `"es"`, `"de"`, …). |
| `backupLocation` | string | Folder where deck backups are saved. |

> **Tip** – The application will create the `config.json` file with default values the first time it runs. You can edit this file manually or use the Settings panel within the app.

---

## Usage

### 1. Launching the Application

After installation, start **AgainstTheDeck‑Manager** from your applications menu or by double‑clicking the executable. The first launch will prompt you to allow access to the official client’s data directory. Grant permission to enable automatic deck imports.

### 2. Importing Decks

1. **From the Client** – If `autoSync` is enabled, the app will automatically detect new decks in the client’s export folder and import them.
2. **Manual Import** –
 - Click **File → Import Deck**.
 - Browse to a `*.txt` or `*.csv` file.
 - The deck will appear in the Deck List panel.

### 3. Managing Collections

1. **View Collection** – Open the **Collection** tab.
2. **Add/Remove Cards** – Drag a card from a deck into the collection panel to add it, or right‑click a card and choose **Remove**.
3. **Tagging** – Select a card, click the **Tag** icon, and add one or more tags. Tags are searchable and filterable.

### 4. Analyzing Decks

1. **Select a Deck** – Click on a deck in the Deck List.
2. **Open Analysis** – Press **Ctrl+Shift+A** or click the **Analyze** button.
3. **Review Reports** –
 - **Rarity Distribution** – A bar chart shows the percentage of each rarity.
 - **Mana Curve** – A histogram displays the mana cost of the deck.
 - **Synergy Score** – A numeric value indicates how well cards interact.

### 5. Exporting Decks

1. **Choose Deck** – In the Deck List, right‑click a deck.
2. **Export** – Select **Export → JSON / CSV / Text**.
3. **Save** – Pick a destination folder and confirm.

### 6. Customizing the UI

- **Theme** – Go to **Settings → Appearance** and toggle between light and dark themes.
- **Keyboard Shortcuts** – Navigate to **Settings → Shortcuts** to customize key bindings.

---

## Troubleshooting

| Symptom | Likely Cause | Resolution |
|---------|--------------|------------|
| Decks not importing | Permission denied to client data folder | Ensure the application has read access to the client’s export directory. |
| Collection counts wrong | Duplicate cards imported | Use the **Deduplicate** function in the Collection tab. |
| UI flickers on resize | Outdated Electron version | Update the application or run `npm install` to refresh dependencies. |
| Analysis charts empty | No cards in deck | Verify that the deck contains at least one card and that it’s in a supported format. |
| Plugins fail to load | Incompatible plugin API | Check the plugin’s README for required API version. |

If the issue persists, check the logs located at:

```
/Users/<username>/Library/Logs/AgainstTheDeck-Manager // macOS
%APPDATA%\\AgainstTheDeck-Manager\\logs\\app.log // Windows
~/.local/share/AgainstTheDeck-Manager/logs/app.log // Linux
```

Copy the relevant log snippet and create an issue on GitHub.

---

## FAQ

**Q1: Does this tool violate the game’s terms of service?**
A1: No. The application only reads data that is already present in the official client’s export files and does not modify game files or interfere with gameplay.

**Q2: Can I use this on a mobile device?**
A2: The current build is desktop‑only. However, the web version is under development and will support mobile browsers.

**Q3: How do I contribute?**
A3: Fork the repository, create a feature branch, run `npm run build`, and submit a pull request. All contributions must pass the automated tests (`npm test`).

**Q4: Is my data stored locally or sent to a server?**
A4: All data resides on your machine. The application does not transmit personal data unless you explicitly use the export feature to share decks.

**Q5: I found a bug. What’s the best way to report it?**
A5: Open an issue on GitHub with a clear description, steps to reproduce, and any relevant log files. If possible, include a screenshot of the problem.

**Q6: Can I integrate this with other tools?**
A6: Yes. The plugin API allows you to write JavaScript modules that can read and manipulate deck data. Refer to the `docs/plugin-api.md` file for detailed guidance.

**Q7: How often is the codebase updated?**
A7: The project receives regular updates on a bi‑weekly basis. Check the Releases section for the latest version and changelog.

---

### Final Thoughts

AgainstTheDeck‑Manager is built with a focus on performance, usability, and community involvement. Whether you are a casual player looking to keep your decks tidy or a competitive player analyzing every card interaction, this tool provides a robust foundation for all your deck‑management needs.

Happy deck building!