# SyncMaster-app
A high-fidelity backup management interface that visualizes and controls your PowerShell-driven backup workflows. Features dry-run simulations, real-time logging, and script generation.  Secure **Your files remain entirely on your machine.** Windows OS.


### SyncMaster, Professional Local Backup & Synchronization Engine

SyncMaster is a light, local-first backup utility designed for rapid data synchronization between your local directories and external storage devices. Built for speed and safety, it features a sophisticated "Simulation Mode" to preview changes before they occur on your hardware.

---

## 🚀 How to Use SyncMaster

### 1. Define Your Sync Pairs
Click **"New Pair"** in the Sync Plan panel. For each pair:
*   **Source:** Click the folder icon to select the directory you want to back up.
*   **Target:** Define the folder name as it should appear on your backup drive.

### 2. Link Your Hardware
If you have multiple folders going to the same external drive, click the **HDD icon** on any pair to select your external drive root. SyncMaster will automatically map all other pairs to this drive to save you time.

### 3. Run a Simulation (Recommended)
By default, the app starts in **DRY RUN** mode. 
*   Click **"Run Simulation Scan"**.
*   The engine will analyze your metadata, calculate the total data volume, and log exactly what *would* happen without writing a single byte to your drive.

### 4. Execute Production Sync
Once you are satisfied with the simulation:
*   Switch the toggle to **SYNC**.
*   Click **"Execute Production Sync"**.
*   Monitor the real-time progress bar and ETA.
*   Upon completion, review the granular path statistics in the final summary.

---

## 🛡️ Security & Privacy Architecture

SyncMaster Turbo was engineered with a "Zero-Trust" approach to your data. Unlike many modern backup tools, this application is **strictly local**.

### 🔒 No Cloud Interaction
Your data never leaves your computer. The application does not have a backend server; file transfers occur directly between your system's source and target handles via the encrypted browser sandbox.

### 🔑 Explicit Permission Model
The application operates under the **File System Access API** security protocol:
*   **User-Initiated Access:** The app cannot "see" your files until you physically select a folder through the system dialog.
*   **Write Protection:** The operating system and browser will explicitly ask for your permission before allowing the app to write or modify any file on your external drive.
*   **System Isolation:** The app is restricted from accessing protected system directories (like `C:\Windows`), preventing accidental OS damage.

### 📄 Transparent Logging
Every action—whether a copy, a skip, or an error—is logged with a timestamp and full file path. You can save these logs as persistent text files for audit purposes, ensuring you have a complete record of your data movements.

---

## 💻 System Requirements
*   **OS:** Windows 10/11 (Bundled Executable)
*   **Runtime:** Chromium-based environment (provided by the bundle)
*   **Permissions:** Local File System read/write access.

---
*Developed for high-fidelity data integrity. Always ensure your external drive is formatted correctly and has sufficient space before beginning a Production Sync.*
