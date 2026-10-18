![AmethystTools](https://cdn.modrinth.com/data/cached_images/170092caa460eae2df6758bbff844b08c41978ef.png)

<div align="center">

[![GitHub](https://img.shields.io/static/v1?label=&message=GitHub&messageColor=black&color=e911f7&style=for-the-badge&logo=github&logoColor=black)](https://github.com/RodinCeyhan/AmethystTools/)
[![Modrinth](https://img.shields.io/static/v1?label=&message=Modrinth&messageColor=black&color=e911f7&style=for-the-badge&logo=modrinth&logoColor=black)](https://modrinth.com/plugin/amethystools)
[![SpigotMC](https://img.shields.io/static/v1?label=&message=SpigotMC&messageColor=black&color=e911f7&style=for-the-badge&logo=spigotmc&logoColor=black)](https://www.spigotmc.org/resources/133794/)
[![Wiki](https://img.shields.io/static/v1?label=&message=Wiki&messageColor=black&color=e911f7&style=for-the-badge&logo=gitbook&logoColor=black)](https://github.com/RodinCeyhan/AmethystTools/wiki)

</div>

---

# ✨ AmethystTools

AmethystTools is a customizable **Paper / Folia** plugin that adds amethyst-themed **3x3 mining tools** — pickaxes, shovels and axes in seven tiers — together with an interactive GUI, a tree-felling axe and a fully configurable look.

Inspired by the Amethyst Tools found on DonutSMP. AmethystTools is an independent project and is not affiliated with DonutSMP.

---

## ✨ Features

- ⛏️ **3x3 Area Mining** — Pickaxes and shovels break a 3x3 area that follows where you look: a wall in front of you, or a floor/ceiling layer when you look steeply up or down.
- 🪓 **Tree-Felling Axe** — Fell a whole connected tree in one swing, up to 64 logs.
- 🧱 **Seven Tiers** — Wooden, stone, iron, copper, golden, diamond and netherite.
- 🖼️ **Interactive GUI** — Browse every tier and obtain tools from a convenient menu.
- 🛡️ **Protected Blocks** — A configurable blacklist protects ores, containers, bedrock and other selected blocks from area breaking.
- 🏷️ **Reliable Item Detection** — Plugin-specific PersistentDataContainer tags prevent look-alike items from gaining tool abilities just by sharing the same model ID.
- 🎨 **Customizable Appearance** — Configure item names, menu titles and messages using MiniMessage, `&` color codes and `&#RRGGBB` hex colors.
- 🔄 **Two Mining Modes** — Choose `NEW` for smart tool behavior or `OLD` for classic 3x3 mining with every tool.
- 🔊 **Configurable Sound Effects** — Enable or disable mining sounds and randomize their pitch.
- ✨ **Configurable Particle Effects** — Enable or disable particle effects through the config.
- 🪄 **Enchanting Control** — Configure whether enchantments are allowed on AmethystTools.
- 🔔 **Update Notifications** — Operators are notified when a new version is available on Modrinth.
- 🧩 **Paper and Folia Support** — Designed for both server platforms.

---

## ⛏️ Commands

| Command | Description | Permission |
|---|---|---|
| `/amethysttools` | Opens the tool menu (players only) | `amethysttools.give` |
| `/amethysttools give <tier> <tool> [players]` | Gives a tool to yourself or selected players | `amethysttools.give` |
| `/amethysttools reload` | Reloads `config.yml` and refreshes tool names in online players' inventories | `amethysttools.admin` |

**Tiers:** `wooden`, `stone`, `iron`, `copper` (1.21.9+ only), `golden`, `diamond`, `netherite`

**Tools:** `pickaxe`, `shovel`, `axe`

```text
/amethysttools give netherite axe
/amethysttools give golden shovel Steve
/amethysttools give diamond pickaxe @a
```

All arguments support tab completion. Incorrect or incomplete commands display Minecraft's own error messages.

---

## 🔑 Permissions

| Permission | Default | Description |
|---|---|---|
| `amethysttools.give` | op | Opens the menu and allows giving tools |
| `amethysttools.admin` | op | Allows reloading the plugin |

---

## 🖼️ Screenshots

### Main Menu

![Main menu](https://github.com/user-attachments/assets/37782bac-066f-45ce-8f95-4b8d997e738a)

### Tier Menu

![Tier menu](https://github.com/user-attachments/assets/e9c9c65f-7045-4d74-81c8-5a7bcc478732)

### Tools

![Tools](https://github.com/user-attachments/assets/f678874e-f834-4bfe-bc9f-9fab72010075)

---

## 📦 Compatibility

- **Minecraft:** 1.21 and newer, including 26.x versions.
- **Java:** 21.
- **Platforms:** Paper, Purpur, Folia and compatible forks.
- Copper tools are only available in Minecraft `1.21.9` and newer.
- Starting with version `1.4`, the plugin is distributed as a single JAR file.

Tools created by older versions of AmethystTools continue to work after updating. The configuration is updated automatically while preserving your existing values.

---

## ❤️ Support

Found a bug or have a suggestion? Open an [issue on GitHub](https://github.com/RodinCeyhan/AmethystTools/issues).

## 📄 License

AmethystTools is licensed under the [GNU General Public License v3.0](https://github.com/RodinCeyhan/AmethystTools/blob/main/LICENSE).