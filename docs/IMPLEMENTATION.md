# Implementation - Hetzner Backup and Recovery

**Author:** Taha Nihad

## 1. Source Server

The original server was hosted by Hetzner and
provided a working WordPress installation.

| Component | Specification |
| --- | --- |
| Operating system | Ubuntu Server 24.04.5 LTS |
| Virtualization | KVM |
| CPU | 2 vCPU |
| RAM | 4 GB |
| System disk | Approximately 38 GB |
| Additional disk | 100 GB, unmounted |
| Web server | Apache2 |
| Database | MySQL 8.0.46 |
| Application | WordPress |
| Boot mode | BIOS |

The server was accessed through SSH using a
private key and root access.

The system disk, available storage, installed
software, running services and database were
inspected before starting the backup.

The additional unmounted disk was excluded.

## 2. Database Backup

A separate logical backup of the WordPress
database was created using mysqldump.

The following command represents the backup
method used:

```bash
mysqldump \
    --single-transaction \
    --quick \
    --skip-lock-tables \
    --no-tablespaces \
    --set-gtid-purged=OFF \
    --databases wordpress | gzip \
    > Taha-Nihad-WordPress.sql.gz
```

The database contained 12 InnoDB tables.

The single-transaction option was selected
to improve database consistency without
locking the tables during normal operation.

The compressed backup was checked using gzip
and SHA256.

Result: A separate 771 KiB database backup.

This backup was retained as an additional
recovery option.

## 3. ReaR Configuration

Relax-and-Recover version 2.7 was used.

A separate configuration directory and a
uniquely named backup directory were created
to reduce interference with other users.

The main configuration settings were:

```bash
OUTPUT=ISO
OUTPUT_URL=null
BACKUP=NETFS
BACKUP_URL=iso:///backup

ISO_PREFIX="Taha-Nihad-Task01-Recovery"
ISO_MKISOFS_BIN="/usr/bin/xorrisofs"
ISO_FILE_SIZE_LIMIT=4294967296
ISO_MAX_SIZE=3500
ISO_DEFAULT="manual"

AUTOEXCLUDE_DISKS=y
KEEP_BUILD_DIR=no

BACKUP_PROG_EXCLUDE+=( '/var/tmp/*' )
```

The ISO output directory was configured
separately inside the backup directory.

### Configuration Decisions

- ISO: Portable and bootable recovery media.
- NETFS: File-level system backup.
- ISO size limit: Split large backup archives.
- AUTOEXCLUDE_DISKS: Exclude unused disks.
- Temporary directory exclusion: Avoid including
  temporary backup files in the system backup.
- Manual recovery mode: Prevent automatic recovery
  without operator control.

Although a separate configuration directory was
used, ReaR still updated its shared disk layout
file and standard log files.

## 4. Backup Execution

Before starting the backup, available disk
space was checked and no other active ReaR
process was detected.

The following command was used:

```bash
nice -n 10 rear -c "$BACKUP_DIR/config" -v mkbackup
```

The lower process priority was selected to
reduce potential interference with the
original server.

The backup was created without shutting down
Apache or MySQL.

ReaR completed successfully and produced
two ISO files.

| File | Size |
| --- | --- |
| Taha-Nihad-Task01-Recovery.iso | 3.5 GiB |
| Taha-Nihad-Task01-Recovery_01.iso | 1.5 GiB |
| Taha-Nihad-WordPress.sql.gz | 771 KiB |

ReaR reported an archive size of approximately
4885 MiB and an archive creation time of
295 seconds.

SHA256 checksums were generated for all three
backup files on the source server.

## 5. Backup Download

The backup files were transferred to the
local computer using SCP over SSH.

The files were stored outside the Git
repository because they contained server
data and potentially sensitive information.

The ISO contents were inspected using xorriso.

The two archive components were identified:

- backup.tar.gz.00
- backup.tar.gz.01

Both archive components were extracted
successfully for inspection.

## 6. Local Recovery Environment

Oracle VirtualBox 7.2.22 was installed on
the Windows computer.

WSL2 was used as the administration terminal
for VirtualBox commands.

Initial virtual machine configuration:

| Component | Configuration |
| --- | --- |
| Virtual machine | Hetzner-Task01-Recovery |
| CPU | 2 vCPU |
| RAM | 3072 MB |
| Virtual disk | 50 GiB, dynamically allocated |
| Disk format | VDI |
| Boot mode | BIOS |
| Network | Disabled |

The virtual disk provided sufficient capacity
for the original system disk.

Networking was disabled initially to prevent
the recovered server from communicating with
the production environment.

## 7. System Recovery

The backup was restored to the local virtual
machine.

After the restoration, the recovery media
was disconnected and the virtual machine
was configured to boot from its VDI disk.

The restored Ubuntu system reached the login
prompt independently of Hetzner.

Local root access was established using
GRUB recovery parameters and a local
password reset.

The original Hetzner server credentials
were not changed.

The WordPress configuration wizard appeared
after login and was interrupted to preserve
the existing installation.

## 8. Virtual Machine Troubleshooting

The recovered virtual machine experienced
intermittent freezes and significant delays.

VirtualBox logs showed NEM execution mode,
guest heartbeat interruptions and timing
delays. Linux also reported RCU CPU stalls.

Serial logging and headless operation were
used to observe the boot process.

Pausing and resuming the virtual machine
restored responsiveness.

```bash
"$VBOX" controlvm "$VM" pause
sleep 3
"$VBOX" controlvm "$VM" resume
```

The virtual hardware was subsequently optimized.

| Component | Before | After |
| --- | --- | --- |
| CPU | 2 vCPU | 1 vCPU |
| RAM | 3072 MB | 3072 MB |
| SATA ports | 30 | 2 |
| Graphics controller | VBoxVGA | VMSVGA |
| 3D acceleration | - | Disabled |

The virtual machine remained operational,
although the performance problem was not
permanently resolved.

## 9. Local Network Configuration

A VirtualBox host-only network was used
to access WordPress from Windows.

| Parameter | Value |
| --- | --- |
| Network | 192.168.56.0/24 |
| Windows host | 192.168.56.1 |
| Recovered server | 192.168.56.10 |
| Interface | enp0s3 |
| Gateway | None |
| DHCP | Disabled on the recovered server |

The original Netplan configuration was
backed up inside the recovered server.

Cloud-init network configuration was
disabled locally to prevent it from
overwriting the new network settings.

The new Netplan configuration was:

```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      addresses:
        - 192.168.56.10/24
      dhcp4: false
      dhcp6: false
      accept-ra: false
      link-local: []
      optional: true
```

The virtual network cable was connected
after the new configuration was prepared.

The network interface was brought up
and Windows successfully reached the
restored server.

No NAT or bridged networking was used.

## 10. Application Verification

The following services were verified
inside the recovered server:

```bash
systemctl is-active apache2 mysql
mysqlcheck --check wordpress
```

Apache and MySQL were active.

All 12 WordPress database tables passed
the MySQL integrity check.

The HTTPS connection was tested using
the original WordPress hostname mapped
to the local IP address.

The result was HTTP 200 OK.

A separate Microsoft Edge browser profile
was used with a local hostname override.

The WordPress website was successfully
displayed in the browser.

The curl test bypassed TLS certificate
validation, so it verified application
connectivity rather than certificate trust.

## 11. Final Backup Verification

The original SHA256 manifest was checked
against the downloaded backup files.

```bash
sha256sum -c SHA256SUMS-all
```

Results:

```text
iso/Taha-Nihad-Task01-Recovery_01.iso: OK
iso/Taha-Nihad-Task01-Recovery.iso: OK
Taha-Nihad-WordPress.sql.gz: OK
```

All three files matched their original
SHA256 checksums.

## 12. Implementation Summary

The Hetzner system backup was created,
downloaded and restored outside the
original hosting provider.

Ubuntu, Apache, MySQL and WordPress
were successfully operated locally.

Only local recovery configuration changes
were required after restoration.

The main objective of the assignment
was achieved.
