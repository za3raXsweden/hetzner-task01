# Conclusion and Lessons Learned

**Author:** Taha Nihad

## 1. Project Conclusion

The objective of this assignment was to create
a portable backup of a Hetzner server and restore
it outside the original hosting provider.

The main objective was successfully achieved.

Using Relax-and-Recover, I created portable
recovery media and restored the Ubuntu server
inside VirtualBox on my local computer.

The recovered WordPress application worked
without depending on Hetzner.

## 2. Final Results

- Two recovery ISO files created successfully.
- Separate WordPress database backup created.
- Backup files downloaded using SCP.
- Ubuntu restored and booted in VirtualBox.
- Local root access established.
- Apache and MySQL operational.
- All 12 database tables passed mysqlcheck.
- WordPress returned HTTP 200 OK.
- Website successfully displayed in a browser.
- All three backup files passed SHA256 verification.

## 3. What I Learned

During this assignment, I gained practical
experience in the following areas:

### Backup and Disaster Recovery

I learned how to create portable Linux backups
and recover a server outside its original
hosting environment.

I also learned the importance of testing
a backup through an actual restoration.

### Linux System Administration

I improved my knowledge of Linux services,
systemd, GRUB, file systems, root access
and system logs.

### Virtualization

I learned how to configure and troubleshoot
virtual machines using VirtualBox and
VBoxManage from the terminal.

### Database Recovery

I learned why database consistency is
important when backing up a running server
and how to create a separate MySQL backup.

### Networking

I configured a host-only network, a static
IP address and Netplan to access the recovered
application from Windows.

### Troubleshooting

I learned how to investigate technical
problems using logs, identify possible
causes and evaluate alternative solutions.

### Backup Integrity

I learned how SHA256 checksums can verify
that downloaded backup files match their
original versions.

## 4. Remaining Limitations

The virtual machine experienced intermittent
performance problems and CPU stalls.

Pausing and resuming the virtual machine
restored responsiveness, but the underlying
performance problem was not permanently solved.

The separate SQL backup was verified but
was not independently restored through
a database import.

The additional unmounted disk was excluded.

TLS certificate validation was bypassed
during the curl connectivity tests.

## 5. Future Improvements

If I repeated this project, I would:

- Automate more of the backup process.
- Verify checksums immediately after downloading.
- Improve virtual machine performance.
- Document the recovery process during each step.
- Reduce manual recovery configuration where possible.

These are possible future improvements,
not additional requirements for this assignment.

## 6. Final Statement

This project demonstrated that a Hetzner
Linux server and its hosted WordPress
application could be recovered and operated
outside Hetzner.

The solution reduced dependency on the
original hosting provider and provided
a practical disaster recovery method.

The successful restoration, application
verification and backup integrity checks
demonstrated that the main project
objective was achieved.
