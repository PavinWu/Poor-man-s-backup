# Poor Man's Backup
Backup solution for a (relatively) poor man.

## Why?
I'm poor ... (or rather too frugal).

I've got
- a few unused HDDs lying around. Scavenged from other PCs.
- a few SATA to USB adapters (HDD enclosures).
- an unused linux PC/SBC, with 2 or more USB ports.

Just using that one single HDD without redundancy feels a bit ... unsafe.

This is an attempt to do backup safer, without extra (monetary) costs.

### Why not?

Why not use a cloud provider?
- I'm too frugal. Don't want to pay for a subscription.

Why not use a NAS?
- A NAS runs all the time. It wastes electricity (yes, I'm very frugal), and I don't access the backup data that often.

Why not use RAID?
- RAID is not a backup solution. You effectively couple the two HDDs through out their lives, and if one HDD is compromised, another is also compromised (sounds like marriage ..).

### Solution
At a high level:

- One primary HDD drive: This is the 'main interface' where you get files across.
- One other (or more) HDD drives: Backup of the primary HDD.
- Linux PC/SBC: plug the drives in when you want to 'backup the backup'. It should do the backup automatically. A one time setup is OK.

## Pre-requisites

- A Linux PC/SBC, with borg installed.
  - Access to the PC is required for a one time setup.
- At least two backup drives which you can connect to the PC.
- A desire to be frugal.

## Notes
### Drives format
I'm using macOS alongside other OSes. Which drive format to use?

Settled with NTFS:
- Because it's journaled - to minimise risk of data gone when there's a powerloss.
- Seems best supported across operating systems
  - for macOS, use https://github.com/macos-fuse-t/fuse-t
  - for Windows and (relatively new) Linux, NTFS is natively supported. 