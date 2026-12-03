# Testing and Results

**Author:** Taha Nihad

## 1. Testing Objective

The objective was to verify that the downloaded
Hetzner backup could be restored outside the
original hosting provider and that the recovered
application remained operational.

## 2. Test Environment

| Component | Configuration |
| --- | --- |
| Host operating system | Windows 10 |
| Administration terminal | Ubuntu WSL2 |
| Virtualization | VirtualBox 7.2.22 |
| Guest operating system | Ubuntu 24.04.5 LTS |
| Final CPU allocation | 1 vCPU |
| RAM | 3072 MB |
| Virtual disk | 50 GiB VDI |
| Network | Host-only |
| Local server IP | 192.168.56.10 |

## 3. Test Results

| ID | Test | Result |
| --- | --- | --- |
| T01 | ReaR backup creation | Passed |
| T02 | Database backup creation | Passed |
| T03 | Compressed SQL archive validation | Passed |
| T04 | Backup download | Passed |
| T05 | ISO archive extraction | Passed |
| T06 | Independent VDI boot | Passed |
| T07 | Local root authentication | Passed |
| T08 | Apache service | Passed |
| T09 | MySQL service | Passed |
| T10 | WordPress database availability | Passed |
| T11 | Database table integrity | Passed |
| T12 | HTTP redirect | Passed |
| T13 | Local HTTPS response | Passed |
| T14 | Host-only network connectivity | Passed |
| T15 | Windows HTTPS connectivity | Passed |
| T16 | Browser demonstration | Passed |
| T17 | Controlled system shutdown | Passed |
| T18 | SHA256 backup verification | Passed |

## 4. Operating System Verification

The virtual machine successfully booted from
its restored VDI disk without the recovery
ISO attached.

The recovered Ubuntu operating system reached
the login prompt and local root authentication
was successful.

Commands used:

```bash
whoami
hostname
uname -r
```

Result: Passed.

## 5. Application Service Verification

The following command was executed inside
the recovered virtual machine:

```bash
systemctl is-active apache2 mysql
```

Observed result:

```text
active
active
```

Apache and MySQL were both operational.

Result: Passed.

## 6. Database Verification

The WordPress database and its tables were
identified using mysqlshow.

The database integrity check was performed
using:

```bash
mysqlcheck --check wordpress
```

Observed results:

| Database table | Result |
| --- | --- |
| wp_commentmeta | OK |
| wp_comments | OK |
| wp_links | OK |
| wp_options | OK |
| wp_postmeta | OK |
| wp_posts | OK |
| wp_term_relationships | OK |
| wp_term_taxonomy | OK |
| wp_termmeta | OK |
| wp_terms | OK |
| wp_usermeta | OK |
| wp_users | OK |

Total: 12 of 12 tables passed.

This confirmed that the restored tables passed
the MySQL integrity check.

The separate SQL backup was not imported
because the recovered database was operational.

Result: Passed.

## 7. Local HTTP and HTTPS Verification

The initial HTTP request returned:

```text
HTTP/1.1 301 Moved Permanently
```

The redirect preserved the original HTTPS
configuration.

A local HTTPS request was then performed
using a hostname resolution override.

Observed result:

```text
HTTP/1.1 200 OK
Server: Apache/2.4.58 (Ubuntu)
Content-Type: text/html; charset=UTF-8
```

The response also included a WordPress REST
API link.

Result: Passed.

## 8. Host-Only Network Verification

The recovered virtual machine was connected
to a VirtualBox host-only network.

| Device | IP address |
| --- | --- |
| Windows host | 192.168.56.1 |
| Recovered Ubuntu server | 192.168.56.10 |

No NAT or bridged networking was configured.

The recovered server was configured without
a default gateway.

Windows successfully established an HTTPS
connection to the recovered virtual machine.

Result: Passed.

## 9. Windows Application Verification

A Windows curl request was executed with
the original WordPress hostname mapped
to the local virtual machine IP address.

The proxy was bypassed to ensure a direct
local connection.

Observed result:

```text
HTTP/1.1 200 OK
Server: Apache/2.4.58 (Ubuntu)
Content-Type: text/html; charset=UTF-8
```

This confirmed that the application responded
through the local host-only network.

TLS certificate validation was bypassed
during this curl test.

Result: Passed for application connectivity.

## 10. Browser Demonstration

Microsoft Edge was launched using a separate
browser profile and a local hostname override.

The recovered WordPress website was
successfully displayed in the browser.

The existing WordPress domain configuration
did not need to be changed.

Result: Passed.

## 11. Controlled Shutdown

The recovered server was shut down using:

```bash
sync
systemctl poweroff
```

The shutdown log confirmed that Apache,
MySQL and the operating system services
were stopped.

VirtualBox reported:

```text
VMState="poweroff"
```

Result: Passed.

## 12. Backup Integrity Verification

On December 3, 2026, the downloaded files
were checked against the SHA256 manifest
generated on the original Hetzner server.

Command:

```bash
sha256sum -c SHA256SUMS-all
```

Actual output:

```text
iso/Taha-Nihad-Task01-Recovery_01.iso: OK
iso/Taha-Nihad-Task01-Recovery.iso: OK
Taha-Nihad-WordPress.sql.gz: OK
```

All three files matched their original
SHA256 checksums.

Result: Passed.

## 13. Known Limitations

- VirtualBox experienced intermittent freezes
  and CPU scheduling delays.
- Pause and resume restored responsiveness,
  but the underlying performance problem
  was not permanently resolved.
- A system logging service reported a timeout.
- The separate SQL backup was not independently
  tested through a database import.
- TLS certificate trust was not verified
  by the curl tests.
- The additional unmounted 100 GB disk
  was excluded from the backup.

## 14. Final Test Summary

All 18 defined recovery checks passed
within their documented scope.

The recovered operating system, web server,
database and WordPress application were
operational outside Hetzner.

Database integrity: 12/12 tables passed.

Backup integrity: 3/3 files passed.

The main objective of the assignment
was successfully achieved.
