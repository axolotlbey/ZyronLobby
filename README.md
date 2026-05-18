<div align="center">

# 🌟 ZyronLobby 🌟
### *The Ultimate Next-Gen Lobby Management Suite for Minecraft 1.21.11*

[![Minecraft Version](https://img.shields.io/badge/Minecraft-1.21.11-brightgreen?style=for-the-badge&logo=minecraft&logoColor=white)](https://papermc.io)
[![Java Version](https://img.shields.io/badge/Java-21-orange?style=for-the-badge&logo=openjdk&logoColor=white)](https://www.oracle.com/java/)
[![Platform](https://img.shields.io/badge/Platform-Paper%20%2F%20Purpur-blue?style=for-the-badge)](https://papermc.io)
[![Style](https://img.shields.io/badge/Format-MiniMessage%20%2F%20SmallCaps-purple?style=for-the-badge)](https://docs.advntr.dev/minimessage/format.html)

---

<p align="center">
  <a href="#-features">Core Features</a> •
  <a href="#-commands--permissions">Commands & Perms</a> •
  <a href="#-configuration">Config Blueprint</a> •
  <a href="#-installation">Quick Start</a>
</p>

</div>

---

## ⚡ Overview

**ZyronLobby** is an ultra-lightweight, high-performance, and completely modular lobby management solution crafted meticulously for **Minecraft 1.21.11**. Built on top of the modern **Paper API**, it breaks away from legacy standards by natively embracing **MiniMessage** text styling, flawless **Sᴍᴀʟʟ Cᴀᴘs** auto-formatting, advanced anti-grief cuboid shielding, and zero-lag flight mechanics.

---

## 🚀 Features

*   **🛡️ Secure Cuboid Grid Guard:** Instantly create robust structural zones using a multi-point selection wand. Complete block-break and block-place denial keeps your spawns pristine.
*   **🦘 Kinetic Double Jump:** Immersive velocity-based double jumping equipped with an aggressive millisecond cooldown grid to combat client-side movement spam.
*   **🤫 Dynamic Chat Iso-Lock:** Keeps the peace in your lobby world. The moment a zone goes active, global chat locks down automatically for non-staff instances.
*   **🎨 Next-Gen Typography:** Ditch ugly, legacy `&c` codes. Full native compatibility with HEX gradients, structural hover events, and pristine typography formatting.
*   **⚙️ Fluid Configuration Control:** Hot-reload and tweak everything from physical sound pitches and volume metrics to exact cooldown intervals straight from production files.

---

## 🛠️ Commands & Permissions

| Command | Action | Nodes | Default |
| :--- | :--- | :--- | :--- |
| `/lobby wand` | Spawns structural point manipulator axis | `zyronlobby.admin` | `OP` |
| `/lobby crate <name>` | Binds cuboid coordinates to an encrypted zone registry | `zyronlobby.admin` | `OP` |

### 🔑 Bypass Configurations

> [!TIP]
> All users flagged with active Server Operator (`OP`) statuses implicitly override permissions listed below.

> [!IMPORTANT]
> **`zyronlobby.build`**
> Grants complete structural bypass inside secured sectors, enabling physical asset modification without system overrides.

> [!IMPORTANT]
> **`zyronlobby.chat`**
> Grants conversational bypass, allowing specified administrative or VIP assets to communicate seamlessly during server-wide chat suppression states.

---

## 📦 Configuration (`config.yml`)

```yaml
# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#                     ZyronLobby Configuration
# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

messages:
  no-permission: "<red>ʏᴏᴜ ᴅᴏ ɴᴏᴛ ʜᴀᴠᴇ ᴘᴇʀᴍɪssɪᴏɴ ᴛᴏ ᴅᴏ ᴛʜɪs!</red>"
  wand-given: "<green>ʟᴏʙʙʏ | ᴡᴏᴏᴅᴇɴ ᴀxᴇ ɢɪᴠᴇɴ. ʟᴇғᴛ-ᴄʟɪᴄᴋ ғᴏʀ ᴘᴏs𝟷, ʀɪɢʜᴛ-ᴄʟɪᴄᴋ ғᴏʀ ᴘᴏs𝟸.</green>"
  pos-selected: "<green>ʟᴏʙʙʏ | ᴘᴏsɪᴛɪᴏɴ <gold>{pos}</gold> sᴇᴛ ᴛᴏ <yellow>{x}, {y}, {z}</yellow>.</yellow>"
  lobby-created: "<green>ʟᴏʙʙʏ | ᴄʀᴀᴛᴇ <gold>{name}</gold> ᴄʀᴇᴀᴛᴇᴅ sᴜᴄᴄᴇssғᴜʟʟʏ ᴀɴᴅ ᴘʀᴏᴛᴇᴄᴛᴇᴅ!</green>"
  select-points: "<red>ʟᴏʙʙʏ | ᴘʟᴇᴀsᴇ sᴇʟᴇᴄᴛ ʙᴏᴛʜ ᴘᴏsɪᴛɪᴏɴs ғɪʀsᴛ!</red>"
  double-jump-cooldown: "<red>ʟᴏʙʙʏ | ᴡᴀɪᴛ 𝟸 sᴇᴄᴏɴᴅs ᴛᴏ ᴘᴇʀғᴏʀᴍ ᴀ ᴅᴏᴜʙʟᴇ ᴊᴜᴍᴘ.</red>"
  chat-muted: "<red>ʟᴏʙʙʏ | ᴄʜᴀᴛ ɪs ᴄᴜʀʀᴇɴᴛʟʏ ᴍᴜᴛᴇᴅ ɪɴ ᴛʜɪs ᴡᴏʀʟᴅ!</red>"

double-jump:
  cooldown-seconds: 2
  sound: "ENTITY_BAT_TAKEOFF"
  volume: 1.0
  pitch: 1.2
