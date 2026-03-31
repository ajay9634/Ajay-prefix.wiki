# 🎮 Ajay Prefix Pro: Frequently Asked Questions (WIP)

### Is Ajay Prefix open source?

**Yes.** Ajay Prefix is an open-source project, but it is governed by a **custom license**. 

**Key License Details:**
* **Personal Use:** You are free to view, modify, and use the scripts for your own personal, non-commercial setup.
* **Redistribution:** Redistribution or commercial use of these scripts is not permitted without explicit written permission from the author.
* **Proprietary Components:** Please note that while many scripts are visible, the author reserves the right to keep certain advanced tools or internal components private at their sole discretion.

**How to Contribute:**
Community feedback is what makes Ajay Prefix better! You can contribute in the following ways:
* **Suggestions:** Share your ideas for new features in the GitHub **Discussions** or **Issues** section.
* **Bug Reports:** If you find a bug, open an **Issue** with details about your device and emulator.
* **Pull Requests (PR):** If you are a developer and have a fix or improvement, feel free to submit a Pull Request for review.
* **Feedback:** Simply sharing your experience or compatibility reports for different games helps the entire community.

> **Note:** For the full legal terms, please refer to the `LICENSE` file on the [Main GitHub Page](https://github.com/ajay9634/Ajay-prefix).

---

### I am a modmaker or developer. Can I include Ajay Prefix in my Winlator mod or custom emulator?

**Short Answer:**
You are allowed to do so under the project's custom license, but it is **not recommended** for the stability of your users.

**The Main Risks:**
* **Breaking Changes:** Ajay Prefix is frequently updated. New versions often change how scripts or registry keys work, which can break compatibility with older versions that might be "baked into" your emulator.
* **Support Conflicts:** If you include an older version in your mod, your users might try to update it using the official "Pro" scripts, leading to scripts crashes or broken save data path.
* **Maintenance Burden:** It is very difficult to manually convert the latest Ajay Prefix scripts to remain compatible with custom, older start menus often found in emulator mods.

**Best Practice for Devs:**
Instead of pre-installing the prefix, we recommend providing a **link** to the official GitHub repository in your emulator's documentation. This ensures:
1. Users always get the **latest version** with the most current fixes.
2. Users can access the official **Uninstaller** and **Backup tools** if something goes wrong.
3. You don't have to worry about your mod becoming "outdated" when a new Prefix version drops.

> **💡 Note:** If you still wish to include it, please ensure you credit the project and link to the main GitHub page so users know where to find support.

---

### Why is Ajay Prefix recommended?
Ajay Prefix Pro is an advanced optimization tool designed to protect your gaming progress. Its primary feature is **Game Save Redirection**, which moves your save files to a secure location. This ensures that even if you delete your container or reinstall the emulator, your progress remains safe.

Additionally, it provides:
* **Custom Start Menus:** For better navigation and quick access.
* **Essential Fixes:** Includes pre-configured patches to ensure games launch without errors.
* **Optimization Scripts:** Tailored scripts that improve stability across different environments.

---

### Which folder paths are redirected by Ajay Prefix?

To keep your data safe and accessible, Ajay Prefix automatically redirects the most common system folders where games store their progress.

**Automatically Redirected Folders:**
The following paths are linked to your secure storage location (usually on your internal/external SD card):
* `C:\Users\(User name)\AppData`
* `C:\Users\(User name)\Documents`
* `C:\Users\(User name)\Saved Games`

**Folders NOT Redirected:**
* `C:\Users\Public`

**What if my game saves to the Public folder?**
Some games (especially older titles) store their data in `C:\Users\Public\Documents`. Since this path is **not** automatically redirected, you must use the **Backup & Restore Tool** from the Start Menu to manually archive these saves. 

> **💡 Pro Tip:** If you notice a game isn't saving correctly, check if it has created a folder in `C:\Users\Public`. If it has, make sure to run the Backup tool before deleting your container!

---

### Which platforms are supported?
Ajay Prefix Pro supports a wide range of Windows environments and Wine-based emulators. Below is the current compatibility status:

| Platform | Compatibility Status | Notes |
| :--- | :--- | :--- |
| **Windows 11** | ✅ Full Support | Works properly. Moving the **AppData** folder is necessary for full functionality. |
| **Windows 10** | ⚠️ Partial Support | May work, but you **must** manually copy the AppData folder to the new location to avoid breaking functions. |
| **Windows 8.1 & Older** | ❌ Not Supported | These versions are not supported. |
| **Android (Wine Emulators)** | ✅ Full Support | Tested and verified on **Winlator (Official/Bionic)**, **GameHub**, and other major emulators. |
| **Linux (Wine)** | 🛠️ Experimental | Likely to work if 32-bit/64-bit environments are set up. Feedback is welcome! |

> **Note:** Ajay Prefix **v10.19** is specifically optimized for Wine-related Emulators on Android.

---

### Will it break my container in PC Emulators?
**No.** Ajay Prefix is designed to be non-destructive. However, keep the following in mind:
* **Dependencies:** While the prefix is safe, installing unnecessary third-party dependencies can sometimes cause issues. Only install what your game requires.
* **Stability:** The prefix focuses on redirection and UI fixes, meaning your core system files remain intact.

---

### After installing Ajay Prefix, why are my previous game saves not being detected?

**Reason:**
This occurs because Ajay Prefix changes the default save path to a new, secure location to prevent data loss. Since your existing saves are still located in the old directory, the game cannot "see" them yet.

**Solution:**
To restore your progress, you simply need to move or copy your old save data into the new directory structure created by the prefix.

* **Step 1:** Locate your original save files (usually in the old `AppData` or `Documents` folder).
* **Step 2:** Navigate to the new Ajay Prefix save location.
* **Step 3:** Paste your files into the corresponding game folder.

> **Tip:** Always verify the specific folder structure of your game (e.g., `Saved Games` vs `Profiles`) before moving files to ensure a perfect match.

---

### I am using Ajay Prefix, but some of my games are still saving to the C: drive. What should I do?

**The Situation:**
While Ajay Prefix redirects many common save locations, some specific games are hardcoded to save only to the `C:` drive (usually deep within the `User/AppData` or `Documents` folders) and cannot be easily redirected.

**The Solution:**
You should use the **Backup & Restore Tool** included in the Ajay Prefix Start Menu.

* **After Playing:** Once you finish your gaming session, run the **Backup** tool. It will automatically scan the `C:` drive for known save paths and move that data to a secure archive in your external/protected storage.
* **Switching Containers:** If you move to a new container or reinstall your emulator, simply run the **Restore** tool. It will inject your saved data back into the correct location on the new `C:` drive.

> **⚠️ Important:** Make it a habit to run the Backup tool before deleting any container to ensure that "hard-to-reach" saves are safely stored in your Ajay Prefix archive.

---

### Some of my games stopped working after installing Ajay Prefix. How do I fix this?

**1. Use a Fresh Container (Highly Recommended)**
For the best stability, you should always install Ajay Prefix into a **clean, fresh container**. Installing it over an existing setup where games and dependencies are already present can sometimes cause configuration conflicts.

**2. Check Your Save Data Paths**
If a game launches but fails to load your progress, it hasn't "broken"—it simply can't find your saves. Because Ajay Prefix changes the save directory, you must **manually move or copy** your old save data from the original location to the new Ajay Prefix path.

**3. Compatibility Isolation**
While Ajay Prefix is designed to be non-destructive, the world of Windows emulation is complex. If a specific game refuses to run:
* **Create a Dedicated Container:** Set up a separate container specifically for that game.
* **Skip the Prefix:** Do not install Ajay Prefix in that specific container. Some legacy or highly sensitive games prefer a completely "vanilla" environment.

> **Summary:** Ajay Prefix rarely breaks game files, but it does change how the system looks for data. If a conflict occurs, the safest move is to keep that specific game in its own isolated, standard container.

---

### How can I sync my Ajay Prefix saves across multiple devices?

Since Ajay Prefix Pro redirects your saves to a visible folder on your storage (usually in the `Downloads` or `Z:\home\` directory), syncing is much easier than with standard emulators. You have two main ways to do this:

#### Option 1: Automatic Cloud Sync (Recommended)
You can use a third-party synchronization app to keep your save folders in sync automatically via the cloud (Google Drive, OneDrive, or Dropbox).

* **Step 1:** Install an app like **Autosync (FolderSync)** or **Syncthing** on all devices.
* **Step 2:** Point the app to your Ajay Prefix save folder (e.g., `D:/Ajay_prefix/save_data`).
* **Step 3:** Set up a "Two-Way Sync" to a cloud folder.
* **Result:** Whenever you finish playing on one device, Sync it manually or automatically.

#### Option 2: Manual Transfer (No Internet Required)
If you prefer not to use the cloud, you can move saves manually:

* **Zip & Send:** Use a file manager to compress your `Ajay_prefix/save_data` folder into a `.zip` file.
* **Transfer:** Send the file to your other device via USB, Bluetooth, or apps like **LocalSend**.
* **Extract:** On the target device, extract the files into the **exact same directory path** where Ajay Prefix expects them.

---

### Why does Ajay Prefix v10.19 have fewer start menu options than Ajay Prefix Pro?

**The Short Answer:**
Ajay Prefix Pro is the flagship version, featuring a modernized GUI and an expanded feature set. Keeping the older v10.19 menu updated with the same features is technically difficult and time-consuming.

**The Technical Details:**
* **Modernized Architecture:** The **Pro** version utilizes an updated script structure and enhanced GUI options that aren't present on old start menu.
* **Development Focus:** To provide the best experience, development energy is focused on the Pro version. Back-porting (converting) these latest scripts to work with the old start menu style requires significant manual labor that would delay new features.
* **Optimized for Android:** While v10.19 is specifically tuned for Wine-related emulators on Android, it is designed for stability rather than feature density. 

> **Recommendation:** If you want the most complete set of tools and the latest UI improvements, upgrading to the **Pro** version is highly recommended.

---

### I am a beginner. How do I know which dependencies I need to install?

**The Simple Approach:**
You don't need to install everything! For most games to run correctly, you only need the installing the necessary files directly from the **Start Menu** and ensuring **Wine Mono** is set up.

**Common Requirements:**
Most Windows games require these three basic components:
* **VC Redist (Visual C++):** Required for almost every modern game to launch.
* **Direct3D / DirectX:** Essential for rendering game graphics and improving performance.
* **Wine Mono:** Necessary for games that rely on the .NET framework.

**When to install more:**
* **PhysX:** Only install this if your game specifically mentions "NVIDIA PhysX" or fails to load physics-related files.
* **XNA Framework:** Usually needed for older indie games or titles built with the XNA engine.

> **💡 Pro Tip:** If a game doesn't start, check its "System Requirements" page on Steam or PCGamingWiki. It will usually list exactly which version of VC Redist or DirectX is required. **Less is more—only install what you actually need to keep your container fast and stable.**

---

### I don't want to redirect my game saves, but I still want the Start Menu to install dependencies. How do I do this?

**The Solution:**
If you prefer to keep your save files in their default locations but want the convenience of the dependency installer, you should use **Ajay Prefix v10.10 (Install Start Menu Only)**.

**How it works:**
* **No Redirection:** This version does not touch your `AppData` or `Documents` paths. Your saves will remain inside the standard `C:` drive of your container.
* **Essential Tools:** It includes a "lite" version of the Start Menu, focused specifically on installing the most important dependencies (like VC Redist and Direct3D).
* **High Compatibility:** Because it doesn't move system folders, it is the safest option for users who are worried about path conflicts.

> **Note:** Because this is a "Lite" script, it features fewer options than the **Pro** or **v10.19** versions. It is designed to be a simple, one-click solution for setting up a basic gaming environment.

---

### How do I uninstall Ajay Prefix or Ajay Prefix Pro?

The uninstallation process depends on which version you are currently using. Please read carefully to avoid losing access to your data.

#### For Ajay Prefix Pro
Ajay Prefix Pro is designed with safety in mind and includes an uninstallation path:
1. **Download the Uninstaller:** Download the `Uninstall_Ajay_Pro.bat` file from the official Release page.
2. **Run the Script:** Run the file within your container. It will attempt to revert the registry changes and restore default paths.
3. If standard uninstallation fails, you can use `Ajay.Prefix.Force.Uninstaller.exe` as a secondary option to force the removal.

#### For Ajay Prefix v10.19 (and older)
**Warning:** Version 10.19 does not have an automated uninstaller because it does not create a registry backup during installation. 
* To "uninstall" this version, you will likely need to create a new, fresh container.
* Alternatively, you would have to manually edit the Windows Registry to point the Shell Folders back to the default `C:` drive locations.
* If standard uninstallation fails, you can use `Ajay.Prefix.Force.Uninstaller.exe` as a secondary option to force the removal.

#### Important Safety Recommendations
* **Manual Backups:** Before installing *any* version of Ajay Prefix, it is highly recommended to manually export your registry or back up your container.
* **Rollback:** If the Pro uninstaller fails for any reason, having a manual backup allows you to "Rollback" your system to its state before the prefix was applied.

> **⚠️ Caution:** Uninstalling the prefix will stop the system from looking at your external save location. Ensure you have moved your saves back to the `C:` drive before uninstalling, or they will appear to be "missing."

---
