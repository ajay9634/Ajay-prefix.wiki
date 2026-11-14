## ⚙️ Installation zip

1.  📦 **Extract:** Unpack `Ajay_Prefix_Pro_v1.9_x64_offline.7z` using ZArchiver or a similar tool.
2.  ⚙️ **Execute:** Run `Install new Setup with Conf (for wine).cmd` for fast installation by Autoit Script OR Run `Install old Setup (for wine).bat` for better compatibility by batch script.
3.  🔄 **Mode Selection:** Choose `Only Start Menu`, `Only Prefix`, or **Both (Recommended)**. (See *Choice Mode Help* below).
4.  🗂️ **Configure Paths:** Select an **Offline Cache Folder** and a **Save Data Folder**.
5. ⚙️ **Advanced Redirection:** Under this section, enable all options as recommended.
6.  💾 **Finalize:** Click **Save and Exit** and wait for the automated script to finish.
7.  🔄 **Restart:** Restart the Wine server/container to apply changes.
8.  ✔️ **Verify:** Check the installation status via the Start Menu Viewer.

---

## ⚙️ Installation exe

1.  📦 **Run:** Run `Ajay_Prefix_Pro_v1.9_offline_Installer.exe`.
2.  ⚙️ **Choose install option:** Select install option `Install Ajay Prefix Pro`.
3.  🔄 **Mode Selection:** Choose `Only Start Menu`, `Only Prefix`, or **Both (Recommended)**. (See *Choice Mode Help* below).
4.  🗂️ **Configure Paths:** Select an **Offline Cache Folder** and a **Save Data Folder**.
5. ⚙️ **Advanced Redirection:** Under this section, enable all options as recommended.
6.  💾 **Finalize:** Click **Save and Exit** and wait for the automated script to finish.
7.  🔄 **Restart:** Restart the Wine server/container to apply changes.
8.  ✔️ **Verify:** Check the installation status via the Start Menu Viewer.

> [!IMPORTANT]
> **Change user folder name:** If you were using an older than Ajay Prefix v1.7 , after installing the latest Ajay Prefix v1.8 or 1.9 , you must rename the "xuser" folder to "Ajay". This is located in: `Ajay_prefix\save_data\users\`

---

### 🛠️ Installation Help (Choice Mode)

* **1. Only Start Menu:**
    Choose this if you only want Start Menu dependencies. You **cannot** redirect game save paths, and all prefix-related tools will be unavailable.
* **2. Only Prefix:**
    Choose this for full access to all prefix tools and save redirection. You **cannot** install dependencies in this mode.
* **3. Both (Recommended):**
    The full experience. Provides access to the complete Start Menu, all dependencies, and all prefix tools.

---

### ⚙️ Apply Profile Hybridizer - Necessary Step

Some games save their data to hardcoded paths. You must apply Hybridizer to redirect these hardcoded paths. This app redirects %UserProfile% and %Public% to `save_data\users2\`.  [Read More](https://github.com/ajay9634/Ajay-prefix/wiki/(4)-About-%22Ajay-Profile-Hybridizer%22)

---

### 🪟 How to Access Ajay Start Menu Pro

Normally, you can find the `Ajay_Start_Menu_Pro_Viewer` shortcut directly inside the Wine Start Menu. 

If you cannot access it (for example, when using GameHub), you can manually launch it using the following steps:
1. Open **Task Manager** (`taskmgr`).
2. Select **New Task**.
3. Type `AjayStartMenuPro.exe` and press Enter.

---

### 💡 Pinning to the Wine Start Menu
If you want to add all `Ajay Start Menu Pro` shortcuts permanently to the Wine Start Menu, open Ajay Start Menu Pro and run the **"Copy to ProgramData"** option (as shown in the screenshot below).


---

### 📽️ Screenshots
<img src="https://github.com/user-attachments/assets/1e2c119d-70f4-4808-ac59-1ce7c04832cc" style="max-width: 100%; height: auto;" alt="Installer Screenshot" />

<p align="center">
  <img src="https://github.com/user-attachments/assets/9ef3a213-867b-49e3-a830-463cefb6d2a6" style="max-width: 80%; height: auto;" alt="Screenshot_2026-05-18-06-24-37-000_com winlator" />
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/cbd7be63-81b6-424d-a605-9e53b3c4d3cc" style="max-width: 80%; height: auto;" alt="Screenshot_2026-05-18-06-23-59-406_com winlator" />
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/7e632487-6acb-4d84-b66f-67037392713e" style="max-width: 80%; height: auto;" alt="Screenshot_2026-05-18-06-21-09-728_com winlator" />
</p>

---
