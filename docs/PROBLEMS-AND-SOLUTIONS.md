# Problems and Solutions

**Author:** Taha Nihad

## 1. Hosting Provider Dependency

### Problem
Hetzner's standard backup and snapshot recovery
process depends on the original hosting platform.

### Root Cause
The standard cloud backup service is designed
for recovery within the provider's infrastructure.

### Alternative Solutions
- Hetzner snapshots
- Clonezilla
- Manual disk imaging
- File-level backup using tar or rsync
- Relax-and-Recover

### Selected Solution
Relax-and-Recover (ReaR).

### Reason
ReaR supports portable recovery media and
Linux disaster recovery outside Hetzner.

### Verification
The server was restored and operated locally
in VirtualBox.

Status: Resolved.

---

## 2. Missing Local Virtualization Software

### Problem
VirtualBox was not initially available on
the local Windows computer.

### Root Cause
The required virtualization software
had not been installed.

### Alternative Solutions
- VirtualBox
- VMware Workstation
- Microsoft Hyper-V

### Selected Solution
Install Oracle VirtualBox using winget
from the WSL terminal.

### Reason
VirtualBox was the requested local recovery
environment for the assignment.

### Verification
VirtualBox 7.2.22 was installed and the
recovery virtual machine was created.

Status: Resolved.

---

## 3. SSH Authentication

### Problem
The SSH private key needed to be prepared
before accessing the original server.

### Root Cause
The required authentication key was not
initially available in the local SSH directory.

### Alternative Solutions
- Password authentication
- SSH private key authentication

### Selected Solution
Use the provided SSH private key with
restricted file permissions.

### Reason
This allowed authorized root access without
changing the original server authentication.

### Verification
The SSH connection succeeded and the original
server could be inspected.

Status: Resolved.

---

## 4. Shared Server Environment

### Problem
The original Hetzner server was shared
with other users.

### Risk
Changing global configuration, stopping
services or running concurrent backup
processes could affect other users.

### Alternative Solutions
- Use the global ReaR configuration.
- Stop services during the backup.
- Use a separate configuration directory
  and uniquely named backup files.

### Selected Solution
Use a dedicated configuration directory,
temporary working directory and unique
backup filenames.

Available disk space and active ReaR
processes were checked before execution.

### Reason
This reduced the risk of interfering
with other users and running services.

### Verification
The backup completed without intentionally
stopping Apache or MySQL.

### Limitation
ReaR still updated its standard shared
disk layout and log files.

Complete isolation between concurrent
users was therefore not guaranteed.

Status: Managed with limitations.

---

## 5. Database Consistency

### Problem
A live system backup does not automatically
guarantee database consistency.

### Root Cause
MySQL can modify database files while
the backup process is reading them.

### Alternative Solutions
- Stop MySQL before backup.
- Lock database tables.
- Create a separate logical database backup.

### Selected Solution
Create a compressed MySQL dump using
the single-transaction option.

### Reason
The WordPress database used InnoDB tables,
allowing a transactional logical backup
without requiring a database shutdown.

### Verification
- The compressed SQL backup passed gzip testing.
- The SQL backup passed SHA256 verification.
- All 12 tables in the recovered database
  passed mysqlcheck.

### Limitation
The separate SQL dump was retained as an
additional recovery option. A separate
SQL import was not required or verified.

Status: Recovery checks passed.

---

## 6. Additional Unmounted Disk

### Problem
The original server contained an additional
100 GB disk that was not mounted.

### Risk
Including an unnecessary disk could increase
backup size and recovery complexity.

### Alternative Solutions
- Include both disks.
- Exclude the unmounted disk.

### Selected Solution
Use ReaR's automatic disk exclusion.

### Reason
The operating system and WordPress application
were located on the system disk.

### Verification
ReaR reported that /dev/sdb was excluded.

Status: Resolved within the selected backup scope.

---

## 7. Large Backup Archive

### Problem
The compressed system archive was larger
than the configured ISO file size limit.

### Root Cause
The server contained several gigabytes
of operating system and application data.

### Alternative Solutions
- Create a larger single recovery image.
- Store the backup separately from the ISO.
- Split the archive across multiple ISO files.

### Selected Solution
Configure ReaR to split the backup archive.

### Reason
This allowed the recovery data to be stored
in manageable portable ISO files.

### Verification
Two ISO files were created:

- Taha-Nihad-Task01-Recovery.iso
- Taha-Nihad-Task01-Recovery_01.iso

Both archive components were successfully
extracted using xorriso.

Both ISO files later passed SHA256 verification.

Status: Resolved.

---

## 8. Recovery Environment Library Warning

### Problem
ReaR reported a missing library:

libsystemd-shared-255.so

### Possible Cause
A required systemd library was not included
or detected correctly in the generated
recovery environment.

### Alternative Solutions
- Investigate and include the missing library.
- Rebuild the recovery media.
- Evaluate the generated media through recovery.

### Selected Solution
Continue evaluating the generated backup
and local recovery result.

### Reason
ReaR completed the backup process successfully,
despite reporting the library warning.

### Verification
The recovered operating system was eventually
booted and its application services verified.

### Limitation
The library warning itself was not
independently resolved.

Status: Warning documented.

---

## 9. Bootloader and Firmware Differences

### Problem
The original server was running in BIOS mode,
but ReaR guessed an EFI bootloader.

### Possible Cause
The original disk contained both BIOS-related
and EFI-related partition information.

### Alternative Solutions
- Configure VirtualBox for EFI boot.
- Configure VirtualBox for BIOS boot.
- Investigate bootloader compatibility.

### Selected Solution
Use a BIOS-based VirtualBox recovery machine.

### Reason
The original server was confirmed to be
running in BIOS mode.

### Verification
The recovered virtual machine successfully
booted from its VDI disk without the
recovery ISO attached.

Status: Successful boot verified.

---

## 10. Slow Backup Transfer

### Problem
Downloading several gigabytes of backup
data through SCP was relatively slow.

### Possible Causes
- Network throughput limitations.
- Server or local disk performance.
- SSH transfer overhead.

The exact cause was not established.

### Alternative Solutions
- SCP
- SFTP
- rsync over SSH

### Selected Solution
Continue using SCP.

### Reason
The existing authorized SSH connection
provided a straightforward transfer method.

### Verification
All required files were downloaded and
their SHA256 checksums matched the
original checksums.

Status: Transfer completed successfully.

---

## 11. VirtualBox Performance and Freezing

### Problem
The virtual machine repeatedly became
unresponsive during boot, login and
database testing.

### Evidence
VirtualBox reported:

- NEM execution mode.
- Significant virtual machine timing delays.
- Guest heartbeat interruptions.
- Guest responsiveness returning after delays.

Linux reported RCU CPU stall warnings.

### Suspected Root Cause
VirtualBox operating through the Windows
Hyper-V virtualization environment may
have contributed to the performance problem.

The exact root cause was not conclusively
established.

### Alternative Solutions
- Disable Hyper-V temporarily.
- Use a different virtualization platform.
- Optimize the virtual hardware.
- Pause and resume the virtual machine.

### Selected Solution
Use pause and resume as an immediate
workaround and optimize virtual hardware.

### Reason
This allowed the recovery process to continue
without disabling WSL2 or changing the
requested virtualization platform.

### Successful Workaround

    "$VBOX" controlvm "$VM" pause
    sleep 3
    "$VBOX" controlvm "$VM" resume

### Hardware Optimization

- Reduced CPU allocation from 2 to 1 vCPU.
- Reduced SATA controller ports from 30 to 2.
- Changed the graphics controller.
- Disabled 3D acceleration.
- Retained 3072 MB of RAM.

### Verification
The virtual machine became responsive again.
The operating system, database and WordPress
application could be verified successfully.

### Limitation
A permanent solution to the performance
problem was not confirmed.

Status: Functional workaround established.

---

## 12. Unresponsive Graphical Console

### Problem
The VirtualBox console sometimes stopped
updating during system operation.

### Possible Cause
Graphics handling and virtual CPU delays
may have contributed to the issue.

### Alternative Solutions
- Direct keyboard input through VBoxManage.
- Boot using nomodeset.
- Headless operation.
- Serial console logging.
- Interactive serial connection using PuTTY.

### Selected Solution
Use serial logging for boot diagnostics
and pause/resume to restore responsiveness.

### Reason
Serial logging provided information about
the operating system independently of the
graphical console.

### Verification
The serial log reached the Ubuntu login
prompt even when the graphical display
appeared to be frozen.

The graphical console later became usable.

### Limitation
PuTTY was installed and the named pipe
was configured, but a working interactive
PuTTY session was not confirmed.

Status: Diagnostic workaround established.

---

## 13. VirtualBox Configuration Lock

### Problem
VirtualBox rejected hardware configuration
changes with error code 0x80bb0007.

### Root Cause
The virtual machine was still running
and its configuration was locked.

The headless virtual machine had no
visible window but was still active.

### Alternative Solutions
- Request an ACPI shutdown.
- Force the virtual machine to power off.
- Perform a controlled shutdown from Ubuntu.

### Selected Solution
Use controlled shutdown and verify the
virtual machine state before making
hardware changes.

### Verification

    VMState="poweroff"

Hardware configuration changes succeeded
after the machine was fully powered off.

Status: Resolved.

---

## 14. Incorrect VBoxManage Command Syntax

### Problem
Some VirtualBox commands were rejected
because of incorrect argument syntax.

### Examples
- Invalid UART number.
- Too few parameters for storagectl.

### Root Cause
The commands used an argument format
that was not accepted by the installed
VirtualBox command-line interface.

### Selected Solution
Correct the UART command and pass storage
controller arguments separately.

### Examples

    "$VBOX" controlvm "$VM" changeuartmode1 server ...

    "$VBOX" storagectl "$VM" --name SATA --portcount 2

### Verification
The named pipe was configured successfully
and the SATA controller was reduced to
two ports.

Status: Resolved.

---

## 15. Missing Local Root Password

### Problem
The recovered server required a password
for local console authentication.

### Root Cause
The original cloud server was accessed
using SSH key authentication rather than
a known local root password.

### Alternative Solutions
- Configure SSH access to the recovered machine.
- Use a recovery environment.
- Reset the local password using GRUB.

### Selected Solution
Use GRUB recovery parameters to obtain
a local root shell and establish root access.

### Reason
This avoided connecting the recovered server
to a network before local validation.

### Verification
Root console access was successfully
established in the recovered machine.

The original Hetzner authentication
configuration was not changed.

Status: Resolved.

---

## 16. WordPress Configuration Wizard

### Problem
A WordPress setup wizard appeared after
logging into the recovered server.

### Risk
Continuing the wizard could change the
existing WordPress configuration.

### Alternative Solutions
- Complete the setup wizard.
- Interrupt the wizard.

### Selected Solution
Interrupt the wizard using Ctrl+C.

### Reason
The objective was to recover the existing
application, not create a new installation.

### Verification
The root terminal became available and
the existing WordPress application was
later verified successfully.

Status: Resolved.

---

## 17. System Service Timeout

### Problem
The recovered system reported that
dmesg.service had failed.

### Evidence
The system journal reported a timeout
during the service startup operation.

### Suspected Cause
The virtual machine's performance and CPU
delays may have contributed to the timeout.

### Selected Solution
Document the failure and continue checking
the services required by the assignment.

### Reason
Apache, MySQL and WordPress were operational
despite the failed logging service.

### Verification
The required application services and
database checks passed.

### Limitation
A permanent fix for the logging service
timeout was not verified.

Status: Non-blocking issue documented.

---

## 18. Original Network Configuration

### Problem
The recovered server retained network
settings from the original Hetzner environment.

### Risk
Reusing the original network identity could
cause configuration conflicts or unwanted
communication with the original environment.

### Alternative Solutions
- NAT networking.
- Bridged networking.
- Host-only networking.

### Selected Solution
Configure a VirtualBox host-only network
with a new MAC address and local static IP.

The original Netplan configuration was
backed up and replaced locally.

Cloud-init network configuration was
disabled in the recovered machine.

### Reason
Host-only networking allowed access
from Windows without directly connecting
the virtual machine to the production network.

### Verification
The recovered server was successfully
accessed at 192.168.56.10 from Windows.

Status: Resolved.

---

## 19. Network Interface Down

### Problem
The enp0s3 network interface initially
reported a DOWN state.

### Possible Cause
The interface was not active after
the new network configuration was applied.

### Alternative Solutions
- Reapply Netplan.
- Reconnect the virtual network cable.
- Manually activate the network interface.

### Selected Solution
Verify the virtual cable connection and
bring the interface up manually.

    ip link set enp0s3 up

### Verification
The interface reported UP and Windows
successfully reached the web application.

Status: Resolved.

---

## 20. WordPress Domain and HTTPS Redirect

### Problem
Accessing the web server directly through
its IP address triggered a redirect to
the original WordPress hostname.

### Root Cause
The recovered application retained its
original domain and HTTPS configuration.

### Alternative Solutions
- Change the WordPress site URL.
- Modify the Windows hosts file.
- Use a local hostname override.

### Selected Solution
Use curl hostname resolution overrides
and a separate Edge browser profile with
a local hostname mapping.

### Reason
This allowed testing the existing application
without changing its stored WordPress URLs
or the normal Windows hostname configuration.

### Verification
- Local HTTPS response: HTTP 200 OK.
- Windows HTTPS response: HTTP 200 OK.
- WordPress displayed in the browser.

### Limitation
The curl test used the -k option, so TLS
certificate trust was not verified by curl.

Status: Application access verified.

---

## 21. Backup Transfer Integrity

### Problem
Large downloaded backup files needed
to be checked for corruption or changes.

### Alternative Solutions
- Compare file sizes.
- Use MD5 checksums.
- Use SHA256 checksums.

### Selected Solution
Generate SHA256 checksums on the original
server and compare them locally.

### Reason
File size alone cannot confirm that file
contents are unchanged.

### Verification

    sha256sum -c SHA256SUMS-all

All three files returned OK.

Status: Resolved.

---

## Final Assessment

The project encountered several technical
challenges involving backup portability,
database consistency, virtualization,
boot configuration and networking.

The required recovery was completed
successfully despite these challenges.

The most significant remaining limitation
is intermittent VirtualBox performance.

The recovered operating system, Apache,
MySQL and WordPress were verified.

All 12 database tables passed their checks
and all three downloaded backup files
passed SHA256 verification.

The main objective of restoring the
Hetzner server outside the original
hosting provider was achieved.
