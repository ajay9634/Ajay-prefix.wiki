You can back up and restore your custom game save locations if Ajay Prefix Pro does not cover them by default. 

### How to Set Up:
1. Add your custom folder path.
2. Enable the service.
3. Restart the container to apply the changes.

The backup system will automatically sync files on container boot or when you launch a game shortcut, using timestamps to ensure your latest progress is always preserved.

---

### ⚠️ Important Notes & Warnings:
* **Select the Save Folder Only:** Do not select the main root directory of a game. Doing so will back up the entire game, which can be massive in size (GBs). Only select the specific folder where save files are stored.
* **Avoid Selecting Multiple Large Folders:** Backing up too many files or large directories is not recommended. It will significantly increase the container's boot time.
