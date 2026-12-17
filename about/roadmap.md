---
sidebar_position: 3
---

# Roadmap

Agama is a project under constant development and priorities are re-evaluated every few weeks. This
page offers an overview of the current state of the ever-changing development plans.

## Agama 26 (latest released version)

- Finish the changes so Agama can be used as the Tumbleweed installer.
- Improve the compatibility between different versions of the Agama server and command-line
  interface.
- Reduce the dependencies on YaST packages.
- Use online repositories if possible when using the offline medium.
- Better management of network connections and ports.
- New user interface for storage management.
- Improve the automatic generation of GPT GUIDs and LUKS device-mapper names.

## Agama 27 (end of January)

- First prototype for security profiles support (e.g., [DISA STIGs](https://www.cyber.mil/stigs/)).
- Allow selecting which boot loader to install using the web user interface.
- Make it possible to set a password for GRUB 2 using a profile.
- Add support for modifying the configuration, in JSON format, through the web user interface.

## Mid term plans

- Support for NVMeOF.
- Improve integration with other tools.
- More convenient encryption settings in unattended installations.

## Long term plans

- Show individual licenses of packages.
- Improve the mechanism to ask for existing encryption passwords (allow to reuse the password).
- Re-evaluate some aspects of storage handling:
  - Support for GPT IDs (fstab-less systems).
  - Reconsider version of RAID metadata.
  - Better logic for automatically calculated file system sizes.
- Extend the "Storage" section of the user interface:
  - Management of MD RAID devices.
  - Advanced handling of Btrfs.
  - Option to re-install a system (equivalent to YaST's "import mount points").
- Profile-based (unattended) installation:
  - Management of Btrfs subvolumes.
  - Define multi-device Btrfs file systems (RAID).
