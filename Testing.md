<div align="center">
  <img src="https://github.com/ajay9634/Ajay-prefix/blob/main/.github/logo.png" width="150" alt="logo" />

  # ⚡ Ajay Prefix Pro
  
  [![Version](https://img.shields.io/badge/Version-1.6_Offline-36BCF7?style=for-the-badge)](https://github.com/ajay9634/Ajay-prefix)
  [![Platform](https://img.shields.io/badge/Platform-Android_|_Linux-F76D36?style=for-the-badge)](https://github.com/ajay9634/Ajay-prefix)
  [![License](https://img.shields.io/badge/License-Open_Source-vibrantgreen?style=for-the-badge)](https://github.com/ajay9634/Ajay-prefix)

  <img src="https://readme-typing-svg.herokuapp.com?size=35&duration=4000&pause=2000&color=36BCF7&center=true&vCenter=true&width=1000&height=100&lines=Welcome+to+Ajay+Prefix+Pro;Universal+Wine+Tools+and+Fixes;Game+Tweaks+%7C+Save+Redirection+%7C+Start+Menu" alt="Typing SVG" />
</div>

---

### 📖 Introduction
**Ajay Prefix Pro** is a comprehensive utility suite designed for Wine-based environments. It is fully compatible with mobile PC emulators such as Mobox WOW64, Winlator, Dark OS, MiceWine, Hangover, and GameHub (GameFusion). It also provides robust support for native Linux Wine environments (Bottles, Lutris, etc.).

> [!TIP]
> **Wiki and FAQ:** Consult our [Wiki and FAQ](https://github.com/ajay9634/Ajay-prefix/wiki) for detailed configuration guides, troubleshooting, and advanced tips.

---

## 📋 Requirements

| Feature | Requirement |
| :--- | :--- |
| 🖥️ **Architecture** | 64-bit architecture (includes 32-bit compatibility). |
| 🌐 **Internet** | Active connection required for Start Menu components and updates. |
| 💻 **Platform** | Any Wine-based PC emulator (Android/ARM). |
| 🐧 **Linux** | Native Wine 10+ recommended. |

---

<div align="center">
  <img src="https://readme-typing-svg.herokuapp.com?size=50&pause=2000&color=F76D36&center=true&vCenter=true&width=800&height=120&lines=✨+What+is+Ajay+Prefix+Pro+✨" alt="Section Header" />
</div>

### ✅ Ajay Prefix Pro v1.6

* **Core Functionality:** Game save redirection (`\Ajay_prefix\save_data`) + Start Menu customization + Universal game fixes.
* **Redirected Folders:** `AppData`, `Documents`, and `Saved Games`.

---

## ⚙️ Installation Guide

1.  📦 **Extract:** Unpack `Ajay_Prefix_Pro_v1.6_x64_offline.7z` using ZArchiver or a similar tool.
2.  ⚙️ **Execute:** Run `Install Setup (for wine).bat`.
3.  🔄 **Mode Selection:** Choose `Start Menu Only`, `Prefix Only`, or **Both (Recommended)**.
4.  🗂️ **Configure Paths:** Select an **Offline Cache Folder** and a **Save Data Folder**.
5.  💾 **Finalize:** Click **Save and Exit** and wait for the automated script to finish.
6.  🔄 **Restart:** Restart the Wine server/container to apply changes.
7.  ✔️ **Verify:** Check the installation status via the Start Menu Viewer.

> [!IMPORTANT]
> **Change user folder name:** If you were using an older Ajay Prefix, after installing the latest Ajay Prefix v1.6, you must rename the "xuser" folder to "Ajay". This is located in: `Ajay_prefix\save_data\users\`

### 🛠️ Installation Help (Choice Mode)

* **1. Start Menu Only:** Choose this if you only want Start Menu dependencies. You **cannot** redirect game save paths.
* **2. Prefix Only:** Choose this for full access to all prefix tools and save redirection. You **cannot** install dependencies.
* **3. Both (Recommended):** The full experience. Complete Start Menu, all dependencies, and all prefix tools.

---

> [!WARNING]
> **Manual Registry Backup:** It is highly recommended to export your registry keys before installation. 
> **Save Migration:** After setup, manually move existing saves from `C:\Users\...` to `selected_drive:\Ajay_prefix\save_data\users\...`.

---

### 📤 How to Transfer Game Save Data

First, check the Documents location by selecting **"Check Ajay Prefix Pro Status."** Transfer files as follows:
* **Documents/AppData/Saved Games:** Move to `save_data\users\Ajay\`
* **Public Documents:** Move to `save_data\users\Public\`

> [!NOTE]
> If saves aren't detected, apply the **Hybridizer app setup** to redirect hardcoded paths. [Read More](https://github.com/ajay9634/Ajay-prefix/wiki/(4)-About-%22Ajay-Profile-Hybridizer%22). Alternatively, use the **Backup Restore app** or enable **AjayAutoSync Service**.

---

## 🗑️ Complete Removal Method

1.  **Standard Uninstallation:** Run `Uninstaller.bat` to begin the removal process.

### 🔄 Restoring or Uninstalling Registry Only
* Navigate to: `C:\AJAY_PREFIX_PRO\backup\`
* **Import** all registry keys located in this folder to revert settings.

---

## ✨ Key Features

* 💾 **Auto-Backup:** Default registry backup at `C:\AJAY_PREFIX_PRO\Backup\`.
* 🚀 **Performance Tweaks:** WineD3D, DXVK, VKD3D, and registry optimizations.
* 📦 **Essential Runtimes:** VC Redist (All-in-One), XNA, PhysX, and Disk Tools.
* 🔊 **Audio & Media:** XAudio2_9 Redist, FAudio, and Media Foundation codecs.
* 🔄 **Ajay Profile Hybridizer:** Dynamically redirects `%UserProfile%` and `%Public%`.
* 🛠️ **Integrated Tools:** SymLink tools, Path2Exe, Ajay Hotkeys Pro, and GPU testing.

---

## ⚙️ Environment Variables

<details>
<summary><b>🎮 Click to view VKD3D & MESA Variables</b></summary>

```bash
VK_INSTANCE_LAYERS=VK_LAYER_MESA_overlay
MESA_VK_WSI_DEBUG=(sw
MESA_GLTHREAD=true
vblank_mode=0
ZINK_DESCRIPTOR_POOL=1
ZINK_USE_LOW_MEMORY_POOL=1
