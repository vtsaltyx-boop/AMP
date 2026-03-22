# Az7car's Multi-Purpose Plugin

> **All-in-one Minecraft server plugin — AntiCheat + Essential Mechanics**  
> Author: **Az7car** | Website: **[az7car.net](https://az7car.net)**  
> Version: 1.0.0 | Target: Paper 1.20+

---

## Overview

Az7car's Multi-Purpose Plugin combines a full-featured anticheat with the essential quality-of-life mechanics every survival server needs — all in a single, lightweight plugin.

---

## 🏠 Homes

| Command | Description |
|---|---|
| `/sethome [name]` | Save a home at your current location |
| `/home [name]` | Teleport to a saved home |
| `/delhome [name]` | Delete a home |
| `/homes` | List all your homes with coordinates |

Permissions: `azac.homes.N` (e.g. `azac.homes.5`) for tiered limits. `azac.homes.unlimited` for VIPs.

---

## 🤝 Teleport Requests (TPA)

| Command | Description |
|---|---|
| `/tpa <player>` | Request to teleport TO another player |
| `/tpahere <player>` | Request another player to teleport TO you |
| `/tpaccept` | Accept an incoming request |
| `/tpdeny` | Deny an incoming request |
| `/tpcancel` | Cancel your outgoing request |

---

## 🌍 Random Teleport (RTP)

| Command | Description |
|---|---|
| `/rtp` | Teleport to a random safe location |
| `/wild` | Alias |

Smart safety checks: avoids oceans, lava, floating positions, world border edges.

---

## ⚰️ Death Graves

When a player dies, a protected chest grave is created at the death location.

- Only the owner can open the grave (admins bypass with `azac.graves.admin`)
- Player is messaged exact coordinates on respawn
- Despawns after 15 minutes (configurable) — drops remaining items
- Despawns immediately when fully emptied

---

## 🪓 Tree Capitator

Break the bottom log of a tree with an axe to fell the entire tree in one hit.

- Flood-fill algorithm, configurable max logs (default 150)
- Respects tool durability + Unbreaking enchantment
- Optional sneak-to-activate mode

---

## 🍃 Fast Leaf Decay

Leaves disappear in seconds after a tree is cut — no floating leaf clouds.

- Spherical radius search, batched removal to prevent lag
- Drops preserved (saplings, apples still drop normally)

---

## 🛡️ AntiCheat

**Combat:** KillAura, Reach, AutoClicker, Velocity, AimAssist, Hitboxes  
**Movement:** Speed, Fly, NoFall, Jesus, Step, NoSlow, Timer, Scaffold, Phase, Blink  
**World:** FastBreak, FastPlace, Nuker, Anti-Xray (Engine Mode 1 & 2)  
**Player:** BadPackets, AutoTotem, InventoryMove, ChatSpam, Crasher, NoInteract

### AntiCheat Commands

| Command | Description |
|---|---|
| `/azac reload` | Reload configuration |
| `/azac alerts` | Toggle your personal violation alerts |
| `/azac info <player>` | View violation breakdown |
| `/azac reset <player>` | Clear violations |
| `/azac bypass <player>` | Toggle bypass |
| `/azac checks` | List all checks |
| `/azac ban/kick <player>` | Manual punishment |

Aliases: `/anticheat`, `/ac`

---

## Installation

1. Drop `Az7car-AC.jar` into `plugins/`
2. Restart server (Paper 1.20+ required)
3. Edit `plugins/Az7car-AC/config.yml`
4. `/azac reload` to apply changes live

---

## Building

```bash
mvn clean package
```

Requires Java 17+, Maven 3.8+

---

*Az7car's Multi-Purpose Plugin — by Az7car | [az7car.net](https://az7car.net)*
