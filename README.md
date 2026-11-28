# OneDrive to Google Drive & Google Photos Migration Guide

A cross-platform (macOS, Windows, Linux) `rclone` migration guide designed for you—or your AI coding agent—to move a Microsoft OneDrive library to **Google Photos** and **Google Drive**.

> **Using an AI Agent?** Point your agent to [`AGENT_GUIDE.md`](./AGENT_GUIDE.md) first. It contains the exact prerequisite checks (including joining the Google One Family plan first), `rclone` login shortcuts, and instructions for your agent to inspect your own OneDrive and generate custom scripts for your OS.

---

## Migration Strategy (Two Tracks)

| Content Type | Method | Why |
| :--- | :--- | :--- |
| **Camera Roll (Photos & Videos)** | If still on phone/iCloud: use the Google Photos mobile app or [privacy.apple.com](https://privacy.apple.com).<br>If **only** in OneDrive: batch-download by year via `rclone` to local storage, then upload via [photos.google.com](https://photos.google.com). | `rclone`'s Google Photos backend has API limitations. Uploading raw files via Google Photos web preserves EXIF capture dates, pairs iPhone Live Photos (`.HEIC` + `.MOV`), and deduplicates automatically. |
| **All Other Files & Folders** | **Direct cloud-to-cloud streaming** via `rclone` (`onedrive:` $\rightarrow$ `gdrive:`) | Uses zero local disk space, bypasses the slow Google Drive desktop app, avoids macOS ExFAT `._*` junk files, preserves folder hierarchy, and auto-resumes if interrupted (`Ctrl+C`). |

---

## Repository Contents

| File | Purpose |
| :--- | :--- |
| [`AGENT_GUIDE.md`](./AGENT_GUIDE.md) | Step-by-step runbook for an AI agent (prerequisites, `rclone` setup, OS detection, script generation, and verification). |
| [`skills.md`](./skills.md) | General behavioral guidelines for AI coding agents. |
| [`.gitignore`](./.gitignore) | Prevents personal scripts, `rclone.conf` credentials, OS junk files, and downloaded staging folders from ever being committed. |

---

## Hard-Won Gotchas

1. **Confirm Google One Family storage first:** Do not start uploading until you have accepted the Google One Family invite and confirmed the shared storage quota at [one.google.com/storage](https://one.google.com/storage).
2. **Skip the `rclone config` interactive trap:** Use one-line `rclone config create` commands (in [`AGENT_GUIDE.md`](./AGENT_GUIDE.md)) so you never accidentally enter "Edit advanced config".
3. **Avoid Google Drive for Desktop for bulk uploads:** It is slow on thousands of files, and on macOS + ExFAT external drives it also syncs hidden `._*` AppleDouble metadata files. Direct `rclone` streaming avoids both problems.
4. **Avoid OneDrive web `.zip` downloads:** Multi-GB browser zips fail mid-download, require double disk space to extract, and can alter timestamps.
5. **Prevent sleep during long transfers:**
   * **macOS:** Wrap transfers with `caffeinate -is` (keeps the Mac awake on AC power while allowing the screen to turn off; keep the lid open).
   * **Windows:** Set sleep to "Never" while plugged in (Settings $\rightarrow$ System $\rightarrow$ Power & battery).
6. **Verify Google Photos via "Recently Added":** Old photos sort by capture date in the main feed, so always check [photos.google.com/search/_tra_](https://photos.google.com/search/_tra_) to confirm uploads arrived.
7. **Google Drive rate-limiting & quotas:**
   * Upload cap is **750 GB per 24 hours** per Google account.
   * `rclone`'s shared Google Drive `client_id` is rate-limited; if transfers crawl, create a free personal Google Cloud OAuth `client_id` ([rclone docs](https://rclone.org/drive/#making-your-own-client-id)).
8. **OneDrive Personal Vault:** Locked vaults are invisible to the API—unlock and move any files inside manually via OneDrive web before canceling OneDrive.
