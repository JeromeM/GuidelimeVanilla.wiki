# GuideLime Vanilla

A World of Warcraft Classic (1.12) addon providing an enhanced guide system with automatic quest tracking, autonomous navigation, and smart UI management. Optimized for **[Turtle WoW](https://turtle-wow.org/)** with custom quest and NPC database support.

## Requirements

- **[Nampower](https://github.com/pepopo978/nampower)** - Required for spell learning detection and other advanced features

## Installation

1. Download and extract to `World of Warcraft/Interface/AddOns/`
2. Rename folder to `GuidelimeVanilla` (remove `-master` if needed)
3. Install a **Guide Pack** (see below)
4. Restart WoW (or `/reload` if updating existing files)

## Guide Packs

GuidelimeVanilla is a guide engine — guides are provided as separate addons:

| Guide Pack | Description |
|------------|-------------|
| **[GuidelimeVanilla_Sage](https://github.com/JeromeM/GuidelimeVanilla_Sage)** | Sage 1-60 Alliance leveling guides |

Install a guide pack addon, then select it in **Settings > Guides** and click **Load**.

## Quick Start

1. Select a guide pack in **Settings > Guides** and click **Load**
2. Follow the steps — checkboxes update automatically as you play
3. The navigation arrow guides you to each objective

### Slash Commands

| Command | Description |
|---------|-------------|
| `/glv show` | Show the guide window |
| `/glv hide` | Hide the guide window |
| `/glv settings` | Open settings panel |
| `/glv editor` | Open the in-game guide editor |

## Screenshots

### Guide Full Screen
![Full Screen](https://raw.githubusercontent.com/JeromeM/GuidelimeVanilla/master/Assets/images/screen1.png)

### Guide Window
![Guide](https://raw.githubusercontent.com/JeromeM/GuidelimeVanilla/master/Assets/images/screen2.png) ![Guide2](https://raw.githubusercontent.com/JeromeM/GuidelimeVanilla/master/Assets/images/screen2b.png)

### Navigation Arrow
![Arrow](https://raw.githubusercontent.com/JeromeM/GuidelimeVanilla/master/Assets/images/screen3.png) ![Hearthstone](https://raw.githubusercontent.com/JeromeM/GuidelimeVanilla/master/Assets/images/screen3b.png) ![Next Guide](https://raw.githubusercontent.com/JeromeM/GuidelimeVanilla/master/Assets/images/screen3c.png)

### Guide Editor
![Editor](https://raw.githubusercontent.com/JeromeM/GuidelimeVanilla/master/Assets/images/editor.png)

## Wiki Pages

- **[Features](Features)** - Full feature list
- **[Creating a Guide](Creating-a-Guide)** - Tutorial for writing guide packs
- **[Tag Reference](Tag-Reference)** - Complete reference of all guide tags
- **[Creating a Talent Template](Creating-a-Talent-Template)** - Talent suggestion system
- **[Guide Pack API](Guide-Pack-API)** - Developer API reference

## Acknowledgments

- **Sage** - 1-60 Alliance leveling guides
- **Shagu** - Quest/NPC/Item databases (ShaguDB)
- **Astrolabe** - Coordinate management library
- **Original Guidelime** - Inspiration

## Support

Issues or feature requests? [Open a ticket on GitHub](https://github.com/JeromeM/GuidelimeVanilla/issues)
