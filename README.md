# CachyOS System Documentation Hub

A comprehensive, centralized repository for system configuration guides, setup procedures, and operational documentation for CachyOS environments.

---

## 📚 Repository Overview

This repository serves as a maintainable documentation hub for:
- **Setup Guides**: Step-by-step configuration procedures for system services
- **System Configurations**: Configuration file templates and examples
- **Operational Procedures**: Maintenance, troubleshooting, and recovery workflows
- **Agent Instructions**: Guidelines for AI agents maintaining this documentation

**Maintained by:** System Administration Team  
**Last Updated:** 2026-06-19  
**Environment:** CachyOS (Arch Linux-based, Wayland)

---

## 🗂️ Directory Structure

```
/doc
├── README.md                           # This file - Repository catalog & index
├── .instructions.md                    # AI Agent guidelines & conventions
├── setup-guides/                       # Step-by-step setup procedures
│   ├── google-drive-backup-cachyos.md # Rclone + Google Drive automated backup
│   └── [future guides...]
├── system-configs/                     # Configuration templates & examples
│   ├── systemd-user-timers/           # Systemd timer configurations
│   ├── fish-shell/                    # Fish shell scripts & aliases
│   ├── wofi-config/                   # Wofi app launcher configs
│   └── [future configs...]
├── templates/                          # Documentation templates
│   ├── guide-template.md              # Template for new setup guides
│   ├── config-template.md             # Template for config documentation
│   └── [future templates...]
└── .git/                              # Git version control

```

---

## 📖 Setup Guides Catalog

### Google Drive Incremental Backup (CachyOS)
- **File:** [setup-guides/google-drive-backup-cachyos.md](setup-guides/google-drive-backup-cachyos.md)
- **Purpose:** Configure automated hourly backups to Google Drive using Rclone
- **Components:** Rclone CLI, Rclone Browser GUI, Systemd User Timers, Fish Shell
- **Automation:** Systemd hourly timer with manual `gbkp` command shorthand
- **Safety Features:** Incremental copy only; one-way upload; deleted files preserved on cloud
- **Duration:** ~30 minutes for complete setup

---

## 🔧 Configuration Templates Included

| Component | Location | Purpose |
|-----------|----------|---------|
| **Rclone Config** | `~/.config/rclone/rclone.conf` | Google Drive remote authentication |
| **Rclone Browser Desktop** | `~/.local/share/applications/rclone-browser.desktop` | Wofi GUI integration |
| **Systemd Service** | `~/.config/systemd/user/rclone-backup.service` | Automated backup execution |
| **Systemd Timer** | `~/.config/systemd/user/rclone-backup.timer` | Hourly scheduling |
| **Fish Alias** | `~/.config/fish/config.fish` | Manual `gbkp` command |

---

## 🤖 AI Agent Guidelines

For AI agents maintaining or updating this documentation:

1. **Before Making Changes:**
   - Read [.instructions.md](.instructions.md) for repository conventions
   - Check directory structure to place content in appropriate folders
   - Review existing similar documents for formatting consistency

2. **When Creating New Documentation:**
   - Use appropriate template from `templates/` directory
   - Follow Markdown best practices with clear headings and organization
   - Include technical specifications tables where applicable
   - Add troubleshooting sections for complex procedures
   - Update this README catalog when adding new guides

3. **Maintenance Guidelines:**
   - Keep README.md current as the single source of truth for catalog
   - Tag documentation with last updated date
   - Maintain consistent formatting across all guides
   - Document both happy-path and troubleshooting scenarios

---

## 🚀 Quick Start

### Set Up Google Drive Backups (First Time)

Follow [Google Drive Incremental Backup Guide](setup-guides/google-drive-backup-cachyos.md):

```bash
# 1. Configure Rclone remote
rclone config

# 2. Create Wofi desktop entry
nano ~/.local/share/applications/rclone-browser.desktop

# 3. Add backup alias to Fish
nano ~/.config/fish/config.fish

# 4. Create and activate Systemd timer
mkdir -p ~/.config/systemd/user
# (Create service and timer files as per guide)
systemctl --user daemon-reload
systemctl --user enable --now rclone-backup.timer
```

### Manual Backup (After Initial Setup)

```bash
gbkp
```

### Monitor Automated Backups

```bash
# View timer schedule
systemctl --user list-timers

# View backup logs
journalctl --user -u rclone-backup.service -n 50 --no-pager
```

---

## 📋 Common Operations

### Check Backup Status
```bash
systemctl --user status rclone-backup.timer
journalctl --user -u rclone-backup.service -f  # Continuous log
```

### Trigger Manual Backup
```bash
systemctl --user start rclone-backup.service
```

### List Backed-Up Files
```bash
rclone ls ousl-bkp2026:BackUp/ousl-bkp2026
```

### Download Specific Backup
```bash
rclone copy ousl-bkp2026:BackUp/ousl-bkp2026/filename /mnt/Files/Recovery/
```

---

## 🔐 Security Considerations

- **OAuth Authentication:** Google Drive credentials handled securely by Rclone
- **One-Way Sync:** Backup never pulls from cloud to overwrite local files
- **Local Deletion Safety:** Files deleted locally persist in cloud backup
- **Systemd Isolation:** User-level timers run with user permissions (no sudo required)
- **Config Storage:** Sensitive tokens stored in `~/.config/rclone/rclone.conf` with restricted permissions

---

## 📝 Contributing to This Repository

### Adding New Documentation

1. Create new guide in appropriate directory (`setup-guides/`, `system-configs/`, or `templates/`)
2. Use Markdown formatting with clear heading hierarchy
3. Include technical specs, step-by-step procedures, and troubleshooting
4. Update README.md catalog section with new document link
5. Commit with descriptive message: `docs: add [guide-name]`

### Updating Existing Documentation

1. Verify changes maintain backward compatibility
2. Update "Last Updated" date in relevant document
3. Update README.md if scope or structure changes
4. Commit with message: `docs: update [guide-name] - [change-description]`

---

## 🐛 Troubleshooting

### Documentation Not Found

- Check directory structure at `/mnt/Projects/GIT/doc/`
- Ensure `.md` file extensions are used consistently
- Verify file permissions: `chmod 644 filename.md`

### Links Not Working

- Use relative paths from repository root: `setup-guides/filename.md`
- Do not include `/mnt/Projects/GIT/doc/` in internal links
- Test links in Git/GitHub markdown preview

---

## 📞 Support & Maintenance

- **Issues:** Review guide troubleshooting sections
- **Questions:** Check this README and relevant setup guide
- **Updates:** Check "Last Updated" dates and follow documented procedures
- **Contributions:** Follow contributing guidelines above

---

## 📅 Maintenance Schedule

| Task | Frequency | Owner |
|------|-----------|-------|
| Update documentation for new CachyOS versions | Quarterly | Admin |
| Review and validate backup procedures | Monthly | Admin |
| Archive old/deprecated guides | Annually | Admin |
| Check external links and tool compatibility | Semi-annually | Admin |

---

**Repository URL:** `/mnt/Projects/GIT/doc/`  
**Shell Environment:** Fish Shell  
**Platform:** CachyOS (Arch Linux-based)  
**Last Updated:** 2026-06-19
