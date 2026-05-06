# TNT Cart — One-Key Instant Explosion Trick

[![Modrinth](https://img.shields.io/badge/Modrinth-TNT%20Cart-00AF5C?logo=modrinth)](https://modrinth.com/mod/tnt-cart)
[![Minecraft](https://img.shields.io/badge/Minecraft-1.21.11-62b47a)](https://minecraft.net)
[![Fabric](https://img.shields.io/badge/Loader-Fabric-9c59b6)](https://fabricmc.net)
[![License](https://img.shields.io/badge/License-ARR-red)](LICENSE)

**TNT Cart** is a **client‑side only** Fabric mod that automates the classic “instant explosion” trick: shoot a Flame‑enchanted arrow, then quickly place a rail and a TNT minecart so the arrow detonates the cart in mid‑air.

Perfect for traps, PvP surprises, or just showing off.

---

## ✨ Features

- One‑key macro – press **Y** (configurable) and watch the combo.
- Automatically:
  - Draws and releases a Flame‑enchanted bow.
  - Places any rail (normal, powered, detector, activator) right in front of you.
  - Places a TNT minecart on that rail.
- Optimised timing: rail and minecart are placed within **2 ticks** after shooting – the arrow never lands first.
- Works in **survival** (consumes arrows unless bow has Infinity) and **creative** (no consumption).
- Clear on‑screen feedback (missing items, success, etc.).
- **Client‑side only** – no need to install on servers.

---

## 📦 Requirements

- **Minecraft Java Edition** 1.21.11
- **Fabric Loader** 0.15.0 or later
- **Fabric API** (must be installed separately)

---

## 🚀 Installation

1. Download the `.jar` file from the [Releases](https://github.com/yourusername/tnt-cart/releases) page or Modrinth.
2. Place it into your `.minecraft/mods/` folder.
3. Make sure Fabric Loader and Fabric API are already installed.
4. Launch the game with the Fabric profile.

> **No installation on servers** – the mod does nothing when installed on a dedicated server.

---

## 🎮 Usage

### Preparation (hotbar)
Put the following items **anywhere** in your 9 hotbar slots:

| Item                         | Required | Notes                                 |
|------------------------------|----------|---------------------------------------|
| **TNT minecart**             | ✅       |                                       |
| **Any rail**                 | ✅       | normal / powered / detector / activator |
| **Bow with Flame enchantment**| ✅       | **must** have Flame – otherwise no explosion |

### Ammo (inventory)
- Normal bow → at least one arrow in your inventory (consumed).
- Infinity bow → no arrow needed.
- Creative mode → nothing consumed.

### Execution
1. Look at a solid block surface (grass, stone, wood, etc.) within **4 blocks**.
2. Press the hotkey (**Y** by default).
3. Watch the show: the arrow will ignite the minecart just after it’s placed.

> If the hotkey does nothing, check the key binding in `Options → Controls → TNT Cart`.

---

## ⌨️ Configuration

The default hotkey is **Y**. You can change it in the game’s control settings under the category **TNT Cart**.

---

## 🔧 Building from source

If you want to compile the mod yourself:

```bash
git clone https://github.com/frostpierce/tnt-cart.git
cd tnt-cart
./gradlew build
