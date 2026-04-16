# GermanminerAssistant

[![Build JAR](https://github.com/DEIN_GITHUB_NAME/GermanminerAssistant/actions/workflows/build.yml/badge.svg)](https://github.com/DEIN_GITHUB_NAME/GermanminerAssistant/actions/workflows/build.yml)
[![LabyMod](https://img.shields.io/badge/LabyMod-4.2+-orange)](https://labymod.net)
[![Minecraft](https://img.shields.io/badge/Minecraft-1.20.1-green)](https://minecraft.net)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

Ein **LabyMod 4 Addon** für den **Germanminer-Server** mit Command-Shortcuts, Hotkeys und Blitzer-Warner.

---

## ✨ Features

### ⌨️ Chat-Shortcuts
Schreibe im Chat:

| Shortcut            | Führt aus            |
|---------------------|----------------------|
| `.motor`            | `/vehicles motor`    |
| `.sirene`           | `/vehicles sirene`   |
| `.firstaid` / `.fa` | `/acceptfirstaid`    |
| `.bp` / `.backpack` | `/backpack`          |
| `.menu`             | `/menu`              |
| `.gma help`         | Alle Befehle anzeigen |

### 🎮 Hotkeys
Tasten in den **LabyMod-Einstellungen** unter `Addons → Germanminer Assistant → Keybinds` festlegen:

| Aktion               | Standard   |
|----------------------|------------|
| Motor an/aus         | _unbelegt_ |
| Sirene an/aus        | _unbelegt_ |
| First-Aid annehmen   | _unbelegt_ |
| Rucksack öffnen      | _unbelegt_ |
| Hauptmenü öffnen     | _unbelegt_ |

### 🚨 Blitzer-Warner
Automatische Warnung im Chat + HUD wenn du einem gespeicherten Blitzer näher kommst als die eingestellte Distanz.

```
.blitzer add <n>               – Blitzer an aktueller Position speichern
.blitzer add <n> <x> <y> <z>  – Blitzer mit Koordinaten speichern
.blitzer remove <n>            – Blitzer entfernen
.blitzer list                  – Alle Blitzer anzeigen
```

Blitzer werden gespeichert in: `labymod/addons/germanminer-assistant/blitzer.json`

---

## 🚀 Installation (fertige .jar)

1. Lade die neueste `.jar` von der [Releases-Seite](../../releases/latest) herunter
2. Lege sie in deinen LabyMod-Addons-Ordner:
   `%appdata%/.minecraft/LabyMod/addons/`
3. Starte Minecraft mit LabyMod 4

---

## 🛠️ Build (selbst kompilieren)

### Voraussetzungen
- Java 17+
- Git

### Schritte

```bash
git clone https://github.com/DEIN_GITHUB_NAME/GermanminerAssistant.git
cd GermanminerAssistant
./gradlew build
```

Die fertige `.jar` liegt in `build/libs/`.

### Dev-Environment starten

```bash
./gradlew runClient
```

---

## ⚙️ Einstellungen

Öffne: **LabyMod → Addons → Germanminer Assistant**

| Einstellung             | Beschreibung                   |
|-------------------------|--------------------------------|
| Addon Aktiviert         | Alles an/aus                   |
| Commands Aktiviert      | Chat-Shortcuts an/aus          |
| Keybinds Aktiviert      | Hotkeys an/aus                 |
| Blitzer-Warner          | Warnsystem an/aus              |
| Warnton                 | Sound bei Blitzer-Warnung      |
| Warnabstand             | Distanz in Blöcken für Warnung |
| HUD Aktiviert           | Blitzer-HUD an/aus             |
| Chat-Benachrichtigungen | Chat-Warnung an/aus            |

---

## 📁 Projektstruktur

```
src/main/java/net/germanminer/assistant/
├── GermanminerAssistant.java     ← Haupt-Addon-Klasse
├── config/
│   └── GermanminerConfig.java   ← Einstellungen
├── blitzer/
│   ├── BlitzerEntry.java        ← Datenklasse
│   └── BlitzerManager.java      ← Verwaltung & Speicherung
├── listener/
│   └── BlitzerListener.java     ← Tick-Listener für Warnungen
├── module/
│   ├── CommandModule.java       ← Chat-Command Shortcuts
│   └── KeybindModule.java       ← Hotkey-Verarbeitung
├── hud/
│   └── BlitzerHud.java          ← HUD-Element
└── activity/
    └── SettingsActivity.java    ← Einstellungs-Screen
```

---

## 📜 Lizenz

MIT – Frei verwendbar und anpassbar.
