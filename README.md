# YubiKey U2F PAM Configuration for Ubuntu 24.04

Ansible playbook to configure YubiKey U2F authentication for all PAM services on Ubuntu 24.04.

## Prerequisites

- Ubuntu 24.04
- YubiKey already registered in `/etc/Yubico/u2f_keys`
- At least 2 YubiKeys registered (backup recommended)
- Ansible installed

**Note**: The playbook automatically installs the latest libpam-u2f from Yubico's official PPA.

## What It Configures

This playbook modifies `/etc/pam.d/common-auth` to add YubiKey U2F authentication. This single change automatically affects **ALL** services that use common-auth, including:
- `sudo`, `sudo-i`, `su` - Command-line privilege escalation
- `polkit-1` - PolicyKit (software manager, system settings, GUI prompts)
- `gdm-password` - Graphical login (GDM)
- `login` - TTY terminal login
- `sshd` - SSH login
- `cups`, `samba`, `cron`, `ppp` - Various services
- And any other PAM service using common-auth

This centralized approach is simpler, more maintainable, and ensures comprehensive coverage.

## Usage

### Complete command sequence (copy-paste friendly)

```bash
# Step 1: Activate sudo (enter password when prompted)
sudo ls

# Step 2: If check looks good, execute
ansible-playbook playbook.yml
```

**Important**: Run all commands in the same terminal within the sudo timeout window (usually 15 minutes).

### 3. Test immediately

**DO NOT log out or restart before testing!**

Open a **new terminal** and test:
```bash
# Test sudo (requires YubiKey touch)
sudo ls

# Test screen lock/unlock (requires YubiKey touch)
# Super+L to lock, then unlock

# Test TTY login (optional)
# Ctrl+Alt+F3, login with YubiKey, Ctrl+Alt+F2 to return
```

## Safety Features

- **Latest version**: Installs latest libpam-u2f from Yubico PPA (includes CVE-2025-23013 fix)
- **Automatic backup**: All PAM files backed up to `pam_backup_[timestamp]/` in project directory
- **Verification**: Checks YubiKey registration before any changes
- **Idempotent**: Safe to run multiple times

## Recovery

If locked out:
1. Boot from live USB
2. Mount system partition
3. Restore PAM files from backup directory:
   ```bash
   sudo cp /path/to/ansible-yubico-pam/pam_backup_*/[file] /etc/pam.d/
   ```

## Files Modified

The playbook modifies a single file:
- `/etc/pam.d/common-auth`

This file is included by all authentication services, so modifying it once affects everything.

## Cleanup Command

To remove YubiKey configuration and reset to default:
```bash
sudo sed -i '/pam_u2f.so/d' /etc/pam.d/common-auth
```
