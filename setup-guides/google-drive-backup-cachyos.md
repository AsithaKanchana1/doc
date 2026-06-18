# Automated Google Drive Incremental Backup Setup Guide
## CachyOS / Wofi / Fish Shell Configuration

This documentation provides a comprehensive reference guide to configuring Rclone for automated, incremental data backups to Google Drive. This specific setup is engineered for CachyOS utilizing the Fish Shell, Wofi, and Systemd User Timers for reliable background automation.

---

## Technical Specifications & Architecture Overview

| Component | Specification |
|-----------|---------------|
| **OS Platform** | CachyOS (Arch Linux-based, Wayland environment) |
| **App Launcher** | Wofi (using Application Runner `drun` mode) |
| **Shell Environment** | Fish Shell (`~/.config/fish/config.fish`) |
| **Core Engine** | Rclone (Command Line & Rclone Browser GUI backend) |
| **Local Source Directory** | `/mnt/Files/Backup` |
| **Remote Destination Path** | `ousl-bkp2026:BackUp/ousl-bkp2026` |
| **Automation Engine** | Systemd User Timers (`systemctl --user`) |
| **Backup Logic** | Incremental Copy Only (`rclone copy`) |
| **Safety Provision** | Files deleted locally are never removed from Google Drive |
| **Data Integrity** | Strictly one-way upload; cloud content is never automatically pulled to local directory |

---

## Step 1: Initial Rclone Remote Configuration

Rclone profiles are stored in a centralized configuration file. While Rclone Browser provides a GUI interface, initial cloud authorization is handled via the terminal workspace.

### Launch Terminal Configuration Wizard

```bash
rclone config
```

### Follow Interactive Configuration Steps

| Prompt | Input | Notes |
|--------|-------|-------|
| **No remotes found, make a new one?** | `n` | Create new remote |
| **name>** | `ousl-bkp2026` | Exact name required |
| **Storage>** | `24` or `drive` | Select Google Drive |
| **client_id>** | (leave blank) | Press Enter |
| **client_secret>** | (leave blank) | Press Enter |
| **scope>** | `1` | Full access excluding app data |
| **service_account_file>** | (leave blank) | Press Enter |
| **Edit advanced config?** | `n` | No advanced options |
| **Use web browser to automatically authenticate?** | `y` | Opens browser for OAuth |
| **Configure as Shared Drive (Team Drive)?** | `n` | Personal account |
| **Keep this "ousl-bkp2026" remote?** | `y` | Confirm configuration |
| **Quit Config** | `q` | Exit wizard |

### Authentication Flow

> **Action:** A tab will open automatically in your web browser. Log in to your target Google account, grant explicit permissions to Rclone, and return to the terminal when the screen displays "Success!".

Your profile is now generated and active at `~/.config/rclone/rclone.conf`.

---

## Step 2: Configure Desktop GUI Integration for Wofi

To ensure that the graphical user interface Rclone Browser works natively with the Wofi application menu launcher without crashing on configuration prompts, supply a custom desktop configuration.

### Generate User-Level Application Launcher Entry

```bash
nano ~/.local/share/applications/rclone-browser.desktop
```

### Paste Configuration Block

```ini
[Desktop Entry]
Name=Rclone Browser
Comment=Graphical frontend for rclone cloud sync
Exec=env TERMINAL=alacritty rclone-browser
Icon=rclone-browser
Terminal=false
Type=Application
Categories=Network;FileTransfer;Qt;
Keywords=cloud;google;drive;sync;rclone;
```

**Note:** Ensure the environment launcher terminal string matches your system configuration (e.g., `alacritty`, `kitty`, or `xterm`).

### Save and Close Editor

Press **Ctrl + O**, **Enter**, **Ctrl + X**

### Test Wofi Application Listing

To test or trigger Wofi with native image parsing to verify the application listing:

```bash
wofi --show drun --allow-images
```

---

## Step 3: Create Manual Shorthand Command (gbkp)

To instantly execute an incremental backup on-demand, hook a custom alias into the native Fish Shell configuration.

### Open Fish Environment Initialization Script

```bash
nano ~/.config/fish/config.fish
```

### Insert Alias Configuration

Navigate to the bottom of the file and insert the exact structural string using single quotes:

```fish
# Manual On-Demand Google Drive Backup Solution
alias gbkp 'rclone copy /mnt/Files/Backup ousl-bkp2026:BackUp/ousl-bkp2026 --progress'
```

### Save and Exit

Press **Ctrl + O**, **Enter**, **Ctrl + X**

### Apply Configuration to Current Session

```bash
source ~/.config/fish/config.fish
```

### Execute On-Demand Backup

To execute at any time, simply type:

```bash
gbkp
```

---

## Step 4: Establish Automated Hourly Background Engine

Arch-based environments utilize Systemd user-level timers to schedule background tasks safely without lingering cron daemon overhead.

### 4.1: Create Background Execution Unit (Service File)

```bash
mkdir -p ~/.config/systemd/user
nano ~/.config/systemd/user/rclone-backup.service
```

### Paste Service Configuration

```ini
[Unit]
Description=Automated Hourly Google Drive Incremental Backup
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
ExecStart=/usr/bin/rclone copy /mnt/Files/Backup ousl-bkp2026:BackUp/ousl-bkp2026

[Install]
WantedBy=default.target
```

### Save and Exit

Press **Ctrl + O**, **Enter**, **Ctrl + X**

### 4.2: Create Temporal Scheduling Unit (Timer File)

```bash
nano ~/.config/systemd/user/rclone-backup.timer
```

### Paste Timer Configuration

```ini
[Unit]
Description=Triggers Rclone Backup Service Every 1 Hour

[Timer]
OnCalendar=hourly
Persistent=true

[Install]
WantedBy=timers.target
```

### Save and Exit

Press **Ctrl + O**, **Enter**, **Ctrl + X**

### 4.3: Initialize and Activate Automation Configuration

Instruct Systemd to reload its schema cache, enable the daemon globally on user initialization, and activate the runtime timer:

```bash
systemctl --user daemon-reload
systemctl --user enable --now rclone-backup.timer
```

---

## Step 5: Verification, Operations & Diagnostics

### Verify Active Timers

To ensure the hourly clock scheduler is tracking and to inspect how many minutes remain until the next automatic replication window:

```bash
systemctl --user list-timers
```

**Expected Output Example:**
```
NEXT                         LEFT      LAST                         PASSED UNIT                 ACTIVATES
Thu 2026-06-19 15:00:00 UTC  1min 30s  Thu 2026-06-19 14:00:00 UTC  30s    rclone-backup.timer rclone-backup.service
```

### Manually Trigger Service for Testing

To run a manual test tracking the automated configuration execution pipeline instantly without waiting for the automated calendar turn:

```bash
systemctl --user start rclone-backup.service
```

### Inspect Running Logs

To query log histories, transfer updates, or view upload exceptions if your network configuration changes, review the journal pipeline:

```bash
journalctl --user -u rclone-backup.service -n 50 --no-pager
```

**Optional:** For continuous monitoring:

```bash
journalctl --user -u rclone-backup.service -f
```

---

## Troubleshooting & Common Issues

### Timer Not Triggering

**Symptom:** Timer listed but not activating hourly.

**Solution:**
```bash
systemctl --user restart rclone-backup.timer
systemctl --user status rclone-backup.timer
```

### Network Offline Issues

If backups fail due to network unavailability, the `Persistent=true` directive in the timer ensures missed schedules are executed when connectivity resumes.

### Authentication Expired

If Google authentication expires:

```bash
rclone config
# Select existing remote 'ousl-bkp2026' and re-authenticate
```

### Permission Denied on Rclone

Ensure Rclone is executable:

```bash
sudo chmod +x /usr/bin/rclone
```

---

## Maintenance & Updates

### Check Rclone Version

```bash
rclone --version
```

### Update Rclone (CachyOS)

```bash
sudo pacman -Syu rclone
systemctl --user daemon-reload
```

### Verify Backup Success

```bash
rclone ls ousl-bkp2026:BackUp/ousl-bkp2026 | wc -l
```

---

## Backup Recovery

### List Remote Files

```bash
rclone ls ousl-bkp2026:BackUp/ousl-bkp2026
```

### Download Specific File from Backup

```bash
rclone copy ousl-bkp2026:BackUp/ousl-bkp2026/filename /mnt/Files/Recovery/
```

### Full Backup Download (Use with Caution)

```bash
rclone sync ousl-bkp2026:BackUp/ousl-bkp2026 /mnt/Files/Recovery/ --progress
```

---

**Last Updated:** 2026-06-19  
**Maintained By:** System Documentation Team  
**Repository:** CachyOS Documentation Hub
