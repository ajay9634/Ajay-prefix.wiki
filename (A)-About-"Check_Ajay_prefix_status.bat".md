## Check_Ajay_prefix_status.bat

This script verifies if the **Ajay Prefix** registry path is correctly set and points to the expected location.

### What It Does

- Loads the current drive letter using `Ajay_drive.bat`.
- Checks the `Personal` folder path in the registry:
  - `HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Explorer\Shell Folders`
- Compares it with the expected path:
  ```
  <Drive>:\Ajay_prefix\save_data\users\xuser\Documents
  ```
- Displays a popup message:
  - **Success**: If the paths match.
  - **Warning**: If they don’t match.
  - **Error**: If the paths don't exist on disk.

### Additional Info Displayed

- Shows current user and system environment paths:
  - `%APPDATA%`, `%USERPROFILE%`, `%PROGRAMFILES%`, etc.
- Lists registry entries from:
  - `HKCU\User Shell Folders`
  - `HKLM\User Shell Folders`

### Use Cases

- Diagnose Ajay Prefix installation issues.
- Confirm that game save paths are redirected correctly.
- Validate the environment setup for Wine or emulators.

> **Note:** If the expected path is missing or incorrect, re-install the Ajay Prefix to restore functionality.