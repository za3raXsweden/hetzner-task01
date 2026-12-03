# Research - Backup and Recovery Solutions

**Author:** Taha Nihad

## 1. Research Objective

The goal was to find a backup solution that allows
a Hetzner Linux server to be restored on a local
computer without depending on Hetzner.

## 2. Requirements

- Create the backup using root access.
- Download the backup as portable files.
- Restore the server outside Hetzner.
- Use VirtualBox as the local recovery environment.
- Recover the operating system and hosted application.
- Minimize disruption to the original server.

## 3. Alternative Solutions

### Hetzner Backups and Snapshots

Advantages:
- Easy to create and manage.
- Can restore or duplicate a cloud server.

Disadvantages:
- The standard recovery process depends on Hetzner.
- Does not directly provide the portable recovery
  media required for this assignment.

Decision: Not selected due to provider dependency.

### Clonezilla

Advantages:
- Free and open source.
- Supports complete disk and partition imaging.
- Images can be stored outside the hosting provider.

Disadvantages:
- The source partition must be unmounted.
- Normally requires downtime to image the system disk.

Decision: Not selected because the original server
was shared and needed to remain operational.

### Manual Backup Using dd

Advantages:
- Creates a block-level disk image.
- Available on Linux without additional software.

Disadvantages:
- Can produce large backup files.
- Imaging a running disk can cause data inconsistency.
- Recovery requires careful manual disk handling.

Decision: Not selected because of the additional
complexity and consistency risks.

### Manual Backup Using tar or rsync

Advantages:
- Flexible file-level backup.
- Files can be transferred to another computer.
- Suitable for individual files and directories.

Disadvantages:
- Does not automatically rebuild the disk layout
  or bootloader.
- Requires additional manual recovery steps.

Decision: Not selected as the primary solution.

### Relax-and-Recover (ReaR)

Advantages:
- Free and open source.
- Designed for Linux disaster recovery.
- Supports bootable ISO recovery media.
- Supports file-level backup using NETFS.
- Can reconstruct the system disk layout.
- Can create backups while the server is running.

Disadvantages:
- Requires configuration and recovery testing.
- Hardware differences can require adjustments.
- Live backups do not automatically guarantee
  database consistency.

Decision: Selected as the primary recovery solution.

## 4. Why ReaR Was Selected

ReaR provided a suitable combination of portability,
system recovery, flexibility and low cost.

It allowed the backup to be created without shutting
down the shared Hetzner server.

The recovery files could then be downloaded and used
outside the original hosting provider.

## 5. Additional Technology Decisions

### MySQL Dump

A separate compressed database backup was created
because copying active database files does not
guarantee transactional consistency.

### VirtualBox

VirtualBox was selected because it allows the
recovered server to run on a local computer without
additional physical hardware or cloud hosting.

### SCP

SCP was used to transfer the backup files securely
through the existing SSH connection.

### SHA256

SHA256 checksums were used to verify that the
downloaded files matched the original backup files.

### Host-only Networking

Host-only networking was selected to allow local
communication between Windows and the restored server
without connecting it directly to the production
network.

## 6. Research Conclusion

ReaR was the most suitable solution for this
assignment because it supported portable Linux
disaster recovery without requiring the original
hosting provider during restoration.

The final recovery test confirmed that Ubuntu,
Apache, MySQL and WordPress could operate locally.

The other solutions were evaluated as alternatives,
but were not individually tested.

## 7. References

- ReaR:
  https://relax-and-recover.org/

- ReaR Configuration:
  https://relax-and-recover.org/rear-user-guide/basics/configuration.html

- Hetzner Backup and Snapshot Documentation:
  https://docs.hetzner.com/cloud/servers/backups-snapshots/overview/

- Hetzner Backup and Snapshot FAQ:
  https://docs.hetzner.com/cloud/servers/backups-snapshots/faq/

- Clonezilla:
  https://clonezilla.org/

- VirtualBox:
  https://www.virtualbox.org/
