# Backup Application Design Document

## **1. Overview**

### **Purpose**

A **cross-platform (macOS, Linux, Windows) backup application** that:

- Lives on a USB/external drive.
- Allows users to **create, manage, and restore backups** of folders with minimal setup.
- Supports **incremental backups**, **metadata tracking**, and **user-friendly prompts** for deletions/conflicts.
- Provides a **dashboard interface** to view, edit, and run backups.

### **Key Features**


| Feature                 | Description                                                       |
| ----------------------- | ----------------------------------------------------------------- |
| **Portable**            | Runs from USB/external drive, no permanent installation required. |
| **Cross-Platform**      | Detects OS (macOS/Linux/Windows) and uses appropriate scripts.    |
| **Backup Profiles**     | Each backup has metadata (source folder, OS, timestamp, etc.).    |
| **Incremental Backups** | Only updates changed files to save space.                         |
| **Version History**     | Keeps a limited history of file versions (configurable).          |
| **Deletion Prompts**    | Shows a diff list of files to be deleted and lets users choose.   |
| **Dashboard UI**        | Visual interface to manage backups (create, edit, run, delete).   |


---

## **2. Technical Stack**

### **Frontend (UI)**

- **Framework**: [Tauri](https://tauri.app/) (lightweight, cross-platform, Rust-based) or [Electron](https://www.electronjs.org/) (JavaScript/HTML/CSS).
  - **Why Tauri?** Smaller footprint, better performance, and easier to bundle as a portable app.
- **UI Library**: [Svelte](https://svelte.dev/) or [React](https://react.dev/) for the dashboard.
- **Styling**: [Tailwind CSS](https://tailwindcss.com/) for rapid UI development.

### **Backend (Logic)**

- **Language**: Rust (for Tauri) or Node.js (for Electron).
- **File Operations**:
  - **macOS/Linux**: `rsync` (for efficient incremental backups).
  - **Windows**: `robocopy` or PowerShell scripts.
- **Metadata Storage**: SQLite database (stored on the USB drive) to track:
  - Backup profiles (name, source path, destination path, OS, timestamps).
  - File versions (hashes, timestamps, paths).

### **Cross-Platform Scripts**

- Detect OS at runtime and use the appropriate commands:
  - **macOS/Linux**: `rsync`, `sha256sum`, `stat`.
  - **Windows**: `robocopy`, PowerShell `Get-FileHash`.

---

## **3. Application Structure**

```
backup-app/
├── src/
│   ├── main.rs (Tauri) / main.js (Electron)  # Core logic
│   ├── ui/                                  # Dashboard frontend
│   │   ├── App.svelte / App.jsx             # Main UI component
│   │   ├── BackupList.svelte                # List of backups
│   │   ├── BackupForm.svelte                # Form to create/edit backups
│   │   ├── DiffViewer.svelte                # Shows file differences
│   │   └── styles.css                       # Tailwind CSS
│   ├── scripts/                             # OS-specific scripts
│   │   ├── macos.sh                         # macOS backup/restore
│   │   ├── linux.sh                         # Linux backup/restore
│   │   └── windows.ps1                      # Windows backup/restore
│   └── db/                                  # SQLite database
│       └── backups.db                       # Stores backup metadata
├── package.json / Cargo.toml                # Dependencies
└── README.md
```

---

## **4. Core Functionality**

### **4.1. Backup Profiles**

- Each backup profile is stored in the SQLite database with:
  ```json
  {
    "id": "unique_id",
    "name": "My Documents Backup",
    "source_path": "/Users/me/Documents",
    "destination_path": "/Volumes/USB/Backups/My Documents Backup",
    "os": "macOS",
    "created_at": "2026-04-30T12:00:00Z",
    "last_updated": "2026-04-30T12:00:00Z",
    "version_history_limit": 5,  // Max versions to keep
    "metadata": {
      "os_version": "Sonoma 14.4",
      "app_version": "1.0.0"
    }
  }
  ```

### **4.2. Dashboard UI**

#### **Main Window**

- **Left Panel**: List of existing backups (name, last updated, size).
- **Right Panel**:
  - **For selected backup**: Details (source, destination, OS, last run).
  - **Actions**:
    - **Left-click**: Run backup (incremental).
    - **Right-click**: Context menu (Edit, Delete, Restore, View History).
- **Top Bar**:
  - **"+" Button**: Create new backup.
  - **Refresh Button**: Scan for new/updated backups.

#### **Mockup**

```
+-----------------------------------------------------+
| [+] [Refresh]                                        |
+-----------------------------------------------------+
| BACKUPS                                             |
+-----------------------------------------------------+
| 📁 My Documents Backup       Last: 2026-04-30      |
| 📁 Projects Backup           Last: 2026-04-29      |
|                                                     |
+-----------------------------------------------------+
| DETAILS                                             |
+-----------------------------------------------------+
| Source: /Users/me/Documents                         |
| Destination: /Volumes/USB/Backups/My Documents     |
| OS: macOS                                           |
| [Run Backup] [Edit] [Delete] [View History]         |
+-----------------------------------------------------+
```

### **4.3. Creating a New Backup**

1. User clicks **"+"** button.
2. Form appears with fields:
  - **Backup Name** (required).
  - **Source Folder** (browse button to select).
  - **Destination Folder** (default: `/Backups/<name>` on the USB drive).
  - **OS** (auto-detected, but editable).
  - **Version History Limit** (default: 5).
3. User submits. App:
  - Creates a folder in the destination.
  - Runs initial backup (full copy).
  - Saves profile to SQLite.

### **4.4. Running a Backup (Incremental)**

1. User left-clicks a backup profile.
2. App:
  - Detects OS and loads the appropriate script (`macos.sh`, `linux.sh`, or `windows.ps1`).
  - Runs `rsync`/`robocopy` with:
    - `--dry-run` first to detect changes (including deletions).
    - If deletions are detected, show **DiffViewer** (see below).
  - If no deletions or user confirms, runs the actual backup.
  - Updates `last_updated` in SQLite.

### **4.5. Diff Viewer (Deletion Prompt)**

When files are deleted in the source:

1. App shows a modal with a **3-column table**:

  | File Path    | Action         | Status |
  | ------------ | -------------- | ------ |
  | `/file1.txt` | ✅ Keep         | &nbsp; |
  | `/file2.txt` | ❌ Delete       | &nbsp; |
  | `/file3.txt` | 🗃️ Move to... | &nbsp; |

2. **Actions**:
  - **Keep**: Exclude from deletion (file stays in backup).
  - **Delete**: Remove from backup.
  - **Move**: Prompt for new location (e.g., an "Archive" folder).
3. User confirms, and app executes the chosen actions.

### **4.6. Editing a Backup**

1. User right-clicks a backup > **Edit**.
2. Form appears with pre-filled fields (same as creation).
3. User can:
  - Change **source/destination paths**.
  - Update **OS** (if moving to another machine).
  - Adjust **version history limit**.

### **4.7. Version History**

- For each backup, the app maintains a `versions/` folder with:
  ```
  versions/
  ├── 2026-04-30_1200/  # Full snapshot (only if major changes)
  ├── 2026-04-29_1000/
  └── ...
  ```
- **Limit**: Only keep the last `N` versions (configurable per backup).
- **Efficiency**: Use hard links (macOS/Linux) or `robocopy /MIR` (Windows) to avoid duplicating unchanged files.

---

## **5. Scripts**

### **5.1. macOS/Linux (`macos.sh` / `linux.sh`)**

```bash
#!/bin/bash
# Args: $1 = source, $2 = destination, $3 = dry-run (true/false)

if [ "$3" = "true" ]; then
  rsync -avn --delete --out-format="%t %f" "$1/" "$2/" | tee /tmp/backup_diff.txt
else
  rsync -av --delete "$1/" "$2/"
fi
```

- `--dry-run` (`-n`) for previewing changes.
- `--delete` to remove files deleted in source.
- `--out-format` to log changes for the DiffViewer.

### **5.2. Windows (`windows.ps1`)**

```powershell
param(
  [string]$source,
  [string]$destination,
  [bool]$dryRun
)

if ($dryRun) {
  robocopy "$source" "$destination" /E /L /NP /NS /NC /NJH /NJS | Tee-Object -Variable diff
} else {
  robocopy "$source" "$destination" /E /MIR /NP /R:1 /W:1
}
```

- `/L`: Dry run.
- `/MIR`: Mirror (deletes files in destination not in source).
- `/E`: Copy subdirectories, including empty ones.

---

## **6. Database Schema (SQLite)**

```sql
CREATE TABLE backups (
  id TEXT PRIMARY KEY,
  name TEXT NOT NULL,
  source_path TEXT NOT NULL,
  destination_path TEXT NOT NULL,
  os TEXT NOT NULL,
  created_at TEXT NOT NULL,
  last_updated TEXT,
  version_history_limit INTEGER DEFAULT 5,
  metadata TEXT  -- JSON string (e.g., {"os_version": "Sonoma 14.4"})
);

CREATE TABLE backup_versions (
  id TEXT PRIMARY KEY,
  backup_id TEXT NOT NULL,
  timestamp TEXT NOT NULL,
  path TEXT NOT NULL,  -- Path to the version folder
  FOREIGN KEY (backup_id) REFERENCES backups(id)
);
```

---

## **7. Workflow Examples**

### **Example 1: First-Time Setup**

1. User plugs in USB drive and opens `BackupApp`.
2. Clicks **"+"** > fills in:
  - Name: `Work Projects`
  - Source: `/Users/me/Projects`
  - Destination: `/Volumes/USB/Backups/Work Projects`
3. App creates the backup and runs initial sync.

### **Example 2: Incremental Backup with Deletions**

1. User deletes `old_file.txt` from `/Users/me/Projects`.
2. User runs the backup.
3. App detects `old_file.txt` is missing in source and shows:
  ```
   The following files will be deleted from the backup:
   [ ] old_file.txt (Delete)
   [ ] Keep in backup
   [ ] Move to Archive/
  ```
4. User selects **"Keep in backup"** > backup runs without deleting `old_file.txt`.

### **Example 3: Cross-OS Usage**

1. User creates a backup on macOS.
2. Plugs USB into a Windows PC.
3. App detects OS = Windows and uses `windows.ps1` for future backups.

---

## **8. Error Handling**


| Scenario                    | Action                                               |
| --------------------------- | ---------------------------------------------------- |
| USB drive not writable      | Show error: "Drive is read-only. Check permissions." |
| Source folder doesn’t exist | Prompt: "Source folder not found. Update path?"      |
| `rsync`/`robocopy` fails    | Show error log and suggest retrying.                 |
| SQLite corruption           | Attempt to repair or create a new database.          |


---

## **9. Dependencies**


| Component    | Purpose             | Cross-Platform?                 |
| ------------ | ------------------- | ------------------------------- |
| Tauri        | App runtime         | ✅ Yes                           |
| SQLite       | Metadata storage    | ✅ Yes                           |
| `rsync`      | macOS/Linux backups | ❌ No (Windows needs `robocopy`) |
| `robocopy`   | Windows backups     | ❌ No (Built into Windows)       |
| Tailwind CSS | UI styling          | ✅ Yes                           |


---

## **10. Build and Distribution**

- **Tauri**:
  ```bash
  cargo tauri build
  ```
  Output: Single binary + resources (portable).
- **Electron**:
  ```bash
  npm run make
  ```
  Output: Platform-specific app (macOS `.app`, Windows `.exe`, Linux `.deb`/`.AppImage`).

---

## **11. Future Enhancements**

- **Encryption**: Option to encrypt backups (e.g., using `gpg` or `age`).
- **Cloud Sync**: Sync backups to Google Drive/Dropbox.
- **Scheduled Backups**: Run backups automatically when the USB is plugged in (requires LaunchAgent/Task Scheduler).
- **Compression**: Option to compress old versions.

---

## **12. Open Questions for Development**

1. Should the app support **excluding certain files/folders** (e.g., `node_modules`)?
2. Should there be a **global version history limit** (e.g., max 10GB for all backups)?
3. Should the DiffViewer support **bulk actions** (e.g., "Keep all", "Delete all")?
4. Should the app **auto-detect the USB drive path** or require manual selection?