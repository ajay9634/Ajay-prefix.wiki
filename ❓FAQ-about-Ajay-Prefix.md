# 🎮 Ajay Prefix Pro: Frequently Asked Questions

### Why is Ajay Prefix recommended?
Ajay Prefix Pro is an advanced optimization tool designed to protect your gaming progress. Its primary feature is **Game Save Redirection**, which moves your save files to a secure location. This ensures that even if you delete your container or reinstall the emulator, your progress remains safe.

Additionally, it provides:
* **Custom Start Menus:** For better navigation and quick access.
* **Essential Fixes:** Includes pre-configured patches to ensure games launch without errors.
* **Optimization Scripts:** Tailored scripts that improve stability across different environments.

---

### Which platforms are supported?
Ajay Prefix Pro supports a wide range of Windows environments and Wine-based emulators. Below is the current compatibility status:

| Platform | Compatibility Status | Notes |
| :--- | :--- | :--- |
| **Windows 11** | ✅ Full Support | Works properly. Moving the **AppData** folder is necessary for full functionality. |
| **Windows 10** | ⚠️ Partial Support | May work, but you **must** manually copy the AppData folder to the new location to avoid breaking functions. |
| **Windows 8.1 & Older** | ❌ Not Supported | These versions are no longer supported. |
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