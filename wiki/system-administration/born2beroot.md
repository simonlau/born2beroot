# Born2beRoot

> Sources: 42, Born2beRoot project brief v5.2, Unknown
> Raw: [Born2beRoot project brief](../../raw/system-administration/2026-11-30-born2beroot.md)
> Updated: 2026-11-30

## Overview

Born2beRoot is a system-administration exercise focused on building a virtualized, minimal Linux server and understanding the security and operational choices behind it. The v5.2 brief defines mandatory platform, storage, access-control, monitoring, documentation, and evaluation requirements, with optional bonus services.

## Learning goals and AI guidance

The project introduces virtualization and server setup. Its learning guidance prioritizes reasoning, foundational technical skills, and peer learning: students should try to reason through tasks before turning to AI, should not ask AI for direct answers, and should be able to explain and modify their work. The brief warns that copying solutions without understanding them undermines learning and leaves students unprepared for evaluation and exams.

## Mandatory server requirements

### Platform and storage

- Use VirtualBox, or UTM if VirtualBox cannot be used.
- Choose the latest stable Debian release (not testing or unstable) or the latest stable Rocky release. Debian is recommended for newcomers to system administration.
- Do not install a graphical interface, including X.org, Wayland, or an equivalent graphics server.
- Create at least 2 encrypted partitions using LVM. The sample layouts are illustrative; choose sizes that support the system without unnecessary disk use.
- Keep AppArmor running at startup on Debian. On Rocky, keep SELinux running at startup and adapt its configuration to the project. KDump setup is not required for Rocky.

### Network access and firewall

- Run SSH on port 4242 and prohibit SSH root login.
- Use UFW on Debian or firewalld on Rocky. Leave only port 4242 open for the mandatory setup, and ensure the firewall is active when the VM starts.
- Be ready to demonstrate SSH by creating a new account during defense.

### Hostname, users, and passwords

- Set the VM hostname to the student login with `42` appended (the brief gives `wil42` as an example); be prepared to change it during peer review.
- Keep both the root account and an account named for the student login. The student account must belong to `user42` and `sudo`.
- Be prepared to create a user and assign it to a group during peer review.
- Apply the specified password policy: passwords expire every 30 days; the minimum interval between changes is 2 days; warn users 7 days before expiry; require at least 10 characters, including uppercase, lowercase, and a number; disallow more than 3 consecutive identical characters; and do not allow the username in the password.
- Require at least 7 characters that were not part of the previous password, except for root. The root password must still satisfy the other policy requirements. After configuring the policy, change all account passwords, including root.

### Sudo controls

The brief requires sudo authentication to stop after 3 incorrect-password attempts, a custom incorrect-password message, input and output logging under `/var/log/sudo/`, TTY mode, and a restricted command search path. These settings are requirements to implement and explain, rather than a prescribed configuration recipe.

### Monitoring

Create a Bash script named `monitoring.sh`. It must broadcast to all terminals at startup and every 10 minutes, with no errors displayed; the banner is optional. It must report OS architecture and kernel, physical and virtual processor counts, available RAM and its utilization percentage, available storage and its utilization percentage, CPU utilization, last reboot time, LVM status, active connections, users, IPv4 and MAC addresses, and the number of commands run with sudo. Students should understand how the script works and how to interrupt it without modifying it; the brief points to cron.

## README and submission

Provide a `README.md` at the repository root. Its first line must be italicized and state that the project was created as part of the 42 curriculum by the listed login(s). Include Description, Instructions, and Resources sections; explain how AI was used; and describe the operating-system choice, its tradeoffs, and key setup decisions. Compare Debian with Rocky Linux, AppArmor with SELinux, UFW with firewalld, and VirtualBox with UTM. English is recommended, but the main language of the campus is also allowed.

Submit the README and a root-level `signature.txt` containing the SHA-1 signature of the VM disk (`.vdi`, or `.qcow2` for UTM). The brief provides OS-specific hash commands and VM storage locations. Do not include the VM itself in the Git repository. The disk signature changes when the VM is started again, so plan how to preserve a verifiable disk for evaluation.

Evaluations must begin without snapshots. A defense-specific snapshot may be created and removed during the defense; the brief encourages testing snapshot use before submission. Be prepared for a small, time-bounded project modification during evaluation and be able to explain the affected part.

## Bonus work

Bonus work is assessed only after every mandatory requirement is fully complete and working. The examples include a more segmented LVM layout, a functional WordPress site using lighttpd, MariaDB, and PHP, and another useful service of the student's choice (not NGINX or Apache2) that can be justified during defense. Extra services may require additional open firewall ports and corresponding UFW/firewalld rules.

## Evaluation readiness

The brief emphasizes understanding the chosen operating system and tools, including differences such as `aptitude` versus `apt`, and what AppArmor or SELinux does. Peer review may require changing the hostname, creating users and groups, and demonstrating SSH. The monitoring script and the submitted disk signature are also part of evaluation readiness.
