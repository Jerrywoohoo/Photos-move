# AI Agent Runbook: OneDrive $\rightarrow$ Google Drive / Google Photos Migration

Follow these steps **in order** when assisting a user migrating from Microsoft OneDrive to Google Drive / Google Photos. This guide is cross-platform (**macOS**, **Windows**, and **Linux**)—detect the user's OS and generate scripts tailored to their environment and their own OneDrive folders.

---

## Gate 0: Google One Family Storage (MUST CHECK FIRST)

Before installing or transferring anything, ask the user to confirm:

1. **Have they accepted the Google One Family invitation?**
   * If **no**, STOP and wait until they accept the family invite first.
2. **Does [one.google.com/storage](https://one.google.com/storage) show the shared family storage quota?**
   * Make sure their Google storage is upgraded from the default 15 GB free tier and exceeds their OneDrive usage before uploading anything.

---

## Step 1: Detect OS & Install `rclone`

Check the user's OS and whether `rclone` is installed (`rclone version`). If missing, install it:
* **macOS:** `brew install rclone`
* **Windows:** `winget install Rclone.Rclone` (or download from [rclone.org/downloads](https://rclone.org/downloads/))
* **Linux:** `curl https://rclone.org/install.sh | sudo bash`

---

## Step 2: Prompt the User to Authenticate `rclone`

OAuth requires a live web browser login, so have the user run these one-line commands in their own terminal (avoids the confusing `rclone config` advanced prompts):

### 2a. Connect OneDrive (`onedrive`)
```bash
rclone config create onedrive onedrive
```
Guide the user:
1. Sign in to Microsoft in the browser tab that opens and click **Accept**.
2. Back in Terminal: select **`1`** (`OneDrive Personal or Business`) $\rightarrow$ confirm **`y`**.

### 2b. Connect Google Drive (`gdrive`)
```bash
rclone config create gdrive drive scope=drive
```
Guide the user:
1. Sign in to their **Google account** (the one in the Google One Family) and click **Allow**.
2. If prompted `Configure this as a Shared Drive (Team Drive)?` $\rightarrow$ answer **`n`**.

### 2c. Verify Both Remotes & Quotas
```bash
rclone listremotes
rclone about onedrive:
rclone about gdrive:
rclone lsd onedrive:
```
Confirm both remotes work and `gdrive:` free space exceeds `onedrive:` used space.

---

## Step 3: Inspect the User's OneDrive & Plan Before Scripting

1. Inspect top-level folders, Camera Roll (if present), and loose root files:
   ```bash
   rclone lsd onedrive:
   rclone lsd "onedrive:Pictures/Camera Roll"
   rclone ls onedrive: --max-depth 1
   ```
   *(Tip: Avoid running `rclone size` recursively across the entire OneDrive—Microsoft Graph API makes that very slow. Use `rclone about onedrive:` for total size.)*

2. **Ask the user before generating scripts:**
   * **Photos:** Are their photos still on their phone or in iCloud?
     * If **yes** $\rightarrow$ back up directly from the Google Photos phone app (or Apple's [privacy.apple.com](https://privacy.apple.com) cloud transfer for iCloud). Skip downloading photos from OneDrive.
     * If **only in OneDrive** $\rightarrow$ batch-download `Camera Roll` by year to local disk, upload via [photos.google.com](https://photos.google.com), and verify at [photos.google.com/search/_tra_](https://photos.google.com/search/_tra_).
   * **Google Drive folder layout:** Copy OneDrive folders directly to `gdrive:` root (same names), or inside a wrapper folder (e.g., `gdrive:OneDrive_Backup`)? Group floating root files into `gdrive:misc`?

---

## Step 4: Generate & Run Custom Migration Commands / Scripts

Write a small batch script for the user's OS (`.sh` for macOS/Linux, `.ps1` for Windows PowerShell) using their actual folder list:

* **Direct cloud-to-cloud folder copy (zero local disk space used):**
  ```bash
  rclone copy "onedrive:<Folder>" "gdrive:<Folder>" \
    --transfers=6 --checkers=12 --drive-chunk-size=64M --buffer-size=64M \
    --retries=10 --retries-sleep=5s --low-level-retries=20 -P
  ```
* **Floating root files only (into `gdrive:misc`, ignoring subfolders):**
  ```bash
  rclone copy "onedrive:" "gdrive:misc" --max-depth 1 \
    --transfers=6 --checkers=12 --drive-chunk-size=64M --buffer-size=64M \
    --retries=10 --retries-sleep=5s --low-level-retries=20 -P
  ```
* **Camera Roll batch download (only if photos exist solely in OneDrive):**
  ```bash
  rclone copy "onedrive:Pictures/Camera Roll/<Year>" "<local_staging_dir>/<Year>" \
    --transfers=8 --checkers=16 --buffer-size=64M --retries=10 --retries-sleep=5s -P
  ```
* **Cancel-safe:** Pressing `Ctrl+C` never loses completed files; re-running skips everything already transferred.
* **Keep machine awake:**
  * **macOS:** Add `caffeinate -is -w $$ &` (keeps Mac awake on AC power while allowing screen sleep; lid must remain open).
  * **Windows:** Remind the user to disable sleep while plugged in during long runs.
* **Invalid flag warning:** Do **not** pass `--no-xattr` (not a valid `rclone` flag).

---

## Step 5: Verify Before Canceling OneDrive

Verify each migrated folder against OneDrive:
```bash
rclone check "onedrive:<Folder>" "gdrive:<Folder>" --one-way
```
Remind the user to manually check OneDrive **Personal Vault** (locked vaults cannot be read via API) before canceling their OneDrive subscription.
