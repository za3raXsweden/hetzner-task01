# Task 01 - Hetzner Backup and Recovery

**Author:** Taha Nihad

## Project Objective

The objective of this project was to create a portable
backup of a Hetzner server and restore it outside
Hetzner using VirtualBox.

## Technologies Used

- Ubuntu Server 24.04 LTS
- Relax-and-Recover (ReaR)
- Oracle VirtualBox
- Windows Subsystem for Linux (WSL2)
- SSH and SCP
- Apache2
- MySQL
- WordPress
- Netplan
- SHA256
- Git and GitHub

## Selected Solution

ReaR was selected because it is an open-source disaster
recovery tool that can create bootable recovery media
and system backups without depending on Hetzner's
built-in backup service.

VirtualBox was selected to restore and test the server
on a local computer.

A separate MySQL backup was created to provide an
additional database recovery option.

## Implementation Summary

1. Investigated different backup solutions.
2. Inspected the original Hetzner server.
3. Configured ReaR.
4. Created two recovery ISO files.
5. Created a separate WordPress database backup.
6. Downloaded the backup files using SCP.
7. Restored the server in VirtualBox.
8. Resolved boot and console access problems.
9. Configured an isolated host-only network.
10. Verified the restored WordPress application.
11. Verified backup integrity using SHA256.

## Final Results

| Test | Result |
| --- | --- |
| Local server recovery | Passed |
| Ubuntu boot | Passed |
| Root access | Passed |
| Apache2 | Passed |
| MySQL | Passed |
| Database integrity | 12/12 tables passed |
| HTTPS response | HTTP 200 OK |
| Browser demonstration | Passed |
| SHA256 verification | 3/3 files passed |

## Limitations

VirtualBox experienced intermittent performance
problems and CPU stalls. Pausing and resuming the
virtual machine restored responsiveness.

Hardware optimization was performed, but a permanent
solution to the performance problem was not confirmed.

HTTPS connectivity was verified, but certificate
validation was bypassed during the curl test.

The backup covered the system disk. The additional
unmounted disk was excluded.

## Conclusion

The Hetzner server was successfully backed up,
downloaded and restored on a local computer.

The recovered operating system, database and WordPress
application worked outside the original hosting provider.

The main objective of the assignment was achieved.

## Repository Contents

- docs/ - Project documentation
- scripts/ - Recovery configuration examples
- evidence/ - Screenshots and verification results

Backup archives, database dumps, private keys and
passwords are not included in this repository.
