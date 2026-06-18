# [GUIDE TITLE: Descriptive Name for Setup Procedure]

**Environment:** CachyOS (Arch Linux-based, Wayland environment)  
**Shell:** Fish Shell  
**Duration:** ~[X] minutes  

[2-3 sentence introduction explaining what this guide accomplishes and who should use it]

---

## Overview & Purpose

[Paragraph explaining the purpose, benefits, and use case for this procedure. What problem does it solve?]

---

## Technical Specifications

| Component | Specification |
|-----------|---------------|
| **OS Platform** | CachyOS (Arch Linux-based) |
| **Shell Environment** | Fish Shell |
| **Primary Tool** | [Tool Name] |
| **Configuration Location** | [Path to config] |
| **Data Location** | [Where data is stored] |
| **Automation Method** | [How it's automated, if applicable] |

---

## Prerequisites & Requirements

### Required Knowledge
- [Skill or knowledge required]
- [Another skill]

### Required Software
```bash
# Check if installed:
which [tool-name]
```

Required packages:
- `[package-name]` — [What it provides]
- `[package-name]` — [What it provides]

### System Requirements
- [Hardware requirement]
- [Network requirement]
- [Storage requirement]

### File Permissions & Directories
```bash
# Ensure directories exist:
mkdir -p ~/.config/[tool]/
# If needed: mkdir -p /mnt/[required-path]/
```

---

## Step 1: [First Major Step]

[Introductory sentence explaining what this step accomplishes]

### [Step 1.1: Specific Action]

[Explanation of what you're doing and why]

```bash
[command to execute]
```

**Expected Output:**
```
[What user should see on success]
```

### [Step 1.2: Next Action]

[Explanation]

```bash
[command]
```

**Configuration:**
```ini
[Section]
Option=value
# Comment explaining option
```

**Save and Exit:** Press **Ctrl + O**, **Enter**, **Ctrl + X**

---

## Step 2: [Second Major Step]

[Introductory explanation]

### Numbered Subsections
1. First sub-action
   ```bash
   command
   ```

2. Second sub-action
   ```bash
   command
   ```

---

## Step 3: Enable & Activate

[Explanation of activation]

### Reload Configuration

```bash
[reload command]
```

### Verify Activation

```bash
[verification command]
```

**Expected Output:**
```
[What success looks like]
```

---

## Verification & Testing

### Check Status

```bash
[status command]
```

**Expected:** Active and enabled

### Manual Test

```bash
[test command]
```

**Expected Behavior:** [What happens on success]

### Log Review

```bash
[log viewing command]
```

---

## Troubleshooting

### Issue: [Common Problem]

**Symptom:** [What the user observes]

**Cause:** [Why this happens]

**Solution:**
```bash
[command to fix]
```

**Verification:**
```bash
[command to confirm fix]
```

---

### Issue: [Another Common Problem]

**Symptom:** [Observable behavior]

**Solution:**
```bash
[resolution steps]
```

---

## Maintenance & Updates

### Check Version

```bash
[tool-name] --version
```

### Update Tool

```bash
# For CachyOS (Arch-based):
sudo pacman -Syu [package-name]

# After update, reload:
[reload-command]
```

### Scheduled Maintenance

[If applicable: What maintenance is needed and when]

---

## Advanced Configuration

### [Optional Advanced Topic]

[Explanation for advanced users]

```ini
[Advanced Configuration Block]
```

---

## Recovery & Rollback

### Revert to Previous Configuration

```bash
[command to revert]
```

### Restore from Backup

[If applicable: How to restore if something breaks]

---

## Related Guides

- [Link to related setup guide](./other-guide.md)
- [External reference](https://example.com/)

---

**Last Updated:** [DATE]  
**Maintained By:** System Documentation Team  
**Repository:** CachyOS Documentation Hub

---

## Appendix: Full Configuration Files

### Complete [Configuration File Name]

Save to: `~/.config/[tool]/[filename]`

```ini
[Unit]
Description=Full configuration example
# All options from this guide in one place
```

### Complete [Another File]

[Additional full examples if helpful]
