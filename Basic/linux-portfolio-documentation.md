# Practical Linux Systems Administration & CLI Portfolio

This repository documents my hands-on practice, technical implementation, and system administration workflows across modern Linux environments. The project covers core competencies required for entry-level systems administration, DevOps engineering, and Linux infrastructure management, including file hierarchy manipulation, advanced file searching, I/O stream redirection, user identity lifecycle, fine-grained POSIX access controls, and software package management.

---

## 1. File Hierarchy & Directory Management Operations

Effective Linux system administration requires complete proficiency in navigating, creating, copying, and maintaining the Linux filesystem hierarchy. During this practical module, I built, restructured, and managed complex directory trees using core POSIX command-line utilities.

### Key Workflows Implemented

1. **Directory Tree Construction**: Created nested directory structures under `/root/Exercise` using `mkdir` to model multi-tier application environments (`Folder1`, `Folder2`, and `Folder3`).
2. **File Provisioning & Cleanup**: Provisioned placeholder files using `touch` across subdirectories (such as `VORNAME` and `NACHNAME` under `Folder1`, and language runtime files `Bash`, `CPP`, `JS`, and `Python` inside `Folder2/Programming`). Practice operations included targeted removal using `rm -r` to cleanly dismantle test structures.
3. **Recursive Directory Replication**: Created isolated sub-environments such as `/root/Exercise/Folder2/Linux`, generated test payloads (`testfile` and `testfile2` via `cp`), and executed recursive directory duplication (`cp -r`) across target root paths.
4. **Directory Removal Mechanics**: Analyzed filesystem constraints when handling directory objects. Verified that standard `rmdir` fails on non-empty directories, enforcing the use of recursive removal flags (`rm -r`) to ensure safe directory teardown.

### Command Execution Reference

```bash
# Provisioning root workspace hierarchy
mkdir -p /root/Exercise/Folder1 /root/Exercise/Folder2 /root/Exercise/Folder3

# Creating project subdirectories and language files
mkdir -p /root/Exercise/Folder2/Programming
touch /root/Exercise/Folder2/Programming/{Bash,CPP,JS,Python}

# Restructuring and creating nested lab folders
mkdir -p /root/Exercise/Folder2/Linux
touch /root/Exercise/Folder2/Linux/testfile

# Duplicating payloads and recursive folder copying
cp /root/Exercise/Folder2/Linux/testfile /root/Exercise/Folder2/Linux/testfile2
cp -r /root/Exercise/Folder2 /root/Folder2

# Recursive cleanup of directory structures
rm -r /root/Folder2
```

---

## 2. Advanced Search & File System Artifact Identification

Locating configuration files, identifying file formats, and recognizing non-regular POSIX file types are critical skills for system diagnostics and forensic analysis.

### Search Strategies & Inspection Workflows

- **Targeted Directory Searches**: Utilized `find` with exact path evaluation (`-name "newt"`) and type filtering (`-type d -name "newt"`) within system configuration spaces (`/etc/`) to pinpoint directory locations without scanning unrelated branches.
- **Pattern Matching with Wildcards**: Executed broad file pattern queries using wildcard masks (`find /etc -name "*rces.list*"`) to locate APT repository configuration lists (`/etc/apt/sources.list` and `/etc/apt/sources.list.d`).
- **File Type Header Inspection**: Applied the `file` utility to identify underlying inode abstractions, binary formats, and system socket interfaces across diverse system paths.

### POSIX File Specialization Summary

The table below highlights the diverse system file types I inspected and verified using the `file` command:

| File System Path | Inspected File Format / Inode Type | Technical Description & System Role |
| :--- | :--- | :--- |
| `/root/.bash_history` | `Unicode text, UTF-8 text` | Regular user shell history file storing CLI execution logs. |
| `/root/Exercise/Folder3` | `directory` | Container inode mapping file names to inode numbers. |
| `/bin/bash` | `ELF 64-bit LSB pie executable` | Dynamically linked 64-bit executable ELF binary for the Bash shell. |
| `/dev/console` | `character special (5/1)` | Character device file providing unbuffered character stream access to the system console. |
| `/var/run/initctl` | `fifo (named pipe)` | First-In-First-Out named pipe buffer used for Inter-Process Communication (IPC). |
| `/var/run/dbus/system_bus_socket` | `socket` | UNIX domain socket enabling bidirectional messaging across system services. |

---

## 3. Input/Output Redirection & Stream Chaining

Linux processes utilize standard streams: `stdin` (0), `stdout` (1), and `stderr` (2). Mastering stream redirection and piping enables automated data processing, log generation, and text parsing directly in the terminal.

### Practical Implementation

> **Core Insight**: Combining stdout redirection operators (`>` for truncation/overwrite and `>>` for appending) with UNIX pipeline operators (`|`) allows multi-stage text transformation without storing intermediate files on disk.

1. **Creating & Overwriting Log Targets**: Redirected string outputs to `/root/Exercise/thissystem.txt` using `echo "This Linux System is amazing!" > /root/Exercise/thissystem.txt`.
2. **Sequential Append Operations**: Appended multi-line telemetry entries using the `>>` append operator to aggregate log records cleanly.
3. **Pipeline Data Accounting**: Chained `cat` with the `wc` (word count) utility to analyze system release metadata stored in `/etc/os-release`.

### Command Execution & Results

```bash
# Overwrite stream redirection
echo "This Linux System is amazing!" > /root/Exercise/thissystem.txt

# Sequential stream appending
echo "The CLI is great" >> /root/Exercise/thissystem.txt
echo "The CLI is great" >> /root/Exercise/thissystem.txt
echo "The CLI is great" >> /root/Exercise/thissystem.txt

# Inspecting file content
cat /root/Exercise/thissystem.txt

# Stream pipeline to word count utility
cat /etc/os-release | wc
```

**Pipeline Output Metric Analysis**:
Executing `cat /etc/os-release | wc` produced the output `13  18  400`. This metric directly confirms that the system configuration file comprises **13 text lines**, **18 discrete words**, and a total payload size of **400 bytes**.

---

## 4. Configuration & Command Synthesis with Terminal Editors

Terminal-based text editing is essential for remote system administration where graphical user interfaces are unavailable. I practiced creating and editing environment documentation directly within interactive console sessions.

### Implementation Highlights

- **Editor Operations**: Used `GNU nano` to edit system files (`/root/cli-cheatsheet.txt`), managing navigation, line insertion, string modification, and safe buffer writing.
- **Cheatsheet Synthesis**: Compiled a practical command reference covering navigation (`pwd`, `cd`, `ls`), file operations (`mkdir`, `touch`, `cp`, `rm`, `mv`), user management (`adduser`, `usermod`, `su`), package tools (`apt`), and inspection commands (`find`, `file`, `wc`).

```text
# Practical CLI Command Reference Compiled in Nano
ls | ls -l | ls -a | ls -la
mkdir | touch | pwd | whoami
cp | cp -r | mv -v | rm | rm -r
cat | wc | find | file
apt update | apt upgrade | apt install
```

---

## 5. Enterprise User & Group Identity Administration

Managing user accounts, primary/supplementary group affiliations, account aging policies, and user login shells forms the backbone of Linux system security and access management.

### Account Lifecycle & Group Operations

1. **User Account Provisioning**: Created dedicated user accounts (`accountone`, `accounttwo`, and `accountthree`) using `adduser`, generating corresponding home directories under `/home/` and system UIDs/GIDs.
2. **Group Hierarchy Management**: Formed functional user groups (`amazingusers` and `nvs`) via `addgroup`.
3. **Supplementary Membership Assignment**: Added user accounts to supplementary groups using `usermod -aG`. Practiced modifying group memberships and resetting supplementary groups using `usermod -G ""`.
4. **Shell Customization**: Assigned non-default interactive shells to users (`/bin/sh` for `accountone`, `/bin/zsh` for `accounttwo`, and `/bin/dash` for `accountthree`) using `usermod -s`.
5. **Account Lifecycle & Expiration Security**: Configured account hard expiration limits for compliance (`usermod -e 2027-06-30 accountthree`) and verified aging parameters using `chage -l`.
6. **Privilege Switching & Context Verification**: Evaluated user context switching using `su` and `sudo su`, verifying prompt transformations (switching from root prompt `#` to unprivileged user prompt `$`) and validating user home paths (`pwd` yielding `/home/accounttwo`).

### Identity Administration Summary

```bash
# Provisioning user accounts and groups
adduser accountone
adduser accounttwo
adduser accountthree
addgroup amazingusers
addgroup nvs

# Managing group affiliations
usermod -aG amazingusers accountone
usermod -aG amazingusers accounttwo
usermod -aG amazingusers accountthree

# Stripping supplementary groups and re-assigning nvs group
usermod -G "" accounttwo
usermod -aG nvs accountone
usermod -aG nvs accountthree

# Setting user login shells and expiration dates
usermod -s /bin/zsh accounttwo
usermod -s /bin/dash accountthree
usermod -e 2027-06-30 accountthree
chage -l accountthree

# Verifying user context and home directory resolution
sudo su accounttwo
cd
pwd # Returns /home/accounttwo
exit
```

---

## 6. File System Access Control & Directory Security Architecture

POSIX permissions enforce security boundaries across multi-tenant Linux systems. I implemented numeric octal permission matrices and group-shared directory isolation architectures to establish strong access control controls.

### Octal Permission Matrix Reference

Understanding octal permission representation is vital for establishing least-privilege access:

| Octal Value | String Notation | Owner Access | Group Access | World / Others Access | Common Security Use Case |
| :---: | :---: | :---: | :---: | :---: | :--- |
| **600** | `-rw-------` | Read, Write | None | None | Private SSH keys, sensitive user files |
| **644** | `-rw-r--r--` | Read, Write | Read-only | Read-only | Standard configuration files, web server assets |
| **666** | `-rw-rw-rw-` | Read, Write | Read, Write | Read, Write | Unsafe public read-write files (avoid in production) |
| **700** | `drwx------` | Read, Write, Execute | None | None | Private user root home directories, internal keys |
| **711** | `drwx--x--x` | Read, Write, Execute | Execute-only | Execute-only | Executable traversal directories |
| **744** | `-rwxr--r--` | Read, Write, Execute | Read-only | Read-only | Executable scripts owned by administrator |
| **755** | `drwxr-xr-x` | Read, Write, Execute | Read, Execute | Read, Execute | Standard system binaries and public directories |
| **770** | `drwxrwx---` | Read, Write, Execute | Read, Write, Execute | None | Isolated team project folders |
| **777** | `drwxrwxrwx` | Read, Write, Execute | Read, Write, Execute | Read, Write, Execute | Full public access (high security risk) |

### Shared Folder Architecture Implementation

I established a multi-tenant shared folder structure under `/opt/sharedFolder` designed to enforce strict group isolation:

1. **Public Parent Directory Setup**: Created `/opt/sharedFolder` with wide permissions (`chmod 777`) to permit initial folder creation by authorized users.
2. **Isolated Group Workspaces**:
   - Created `/opt/sharedFolder/nvs`, updated ownership to `accounttwo:nvs`, and restricted access via `chmod 777` parent controls and `chmod 770` folder locks (`drwxrwx---`), allowing access solely to `accounttwo` and members of the `nvs` group.
   - Created `/opt/sharedFolder/amazingusers`, transferred ownership to `accountthree:amazingusers`, and applied `chmod 770` controls (`drwxrwx---`) for isolated group collaboration.
3. **Read-Only System Reference Distribution**: Copied reference cheatsheet documentation to `/opt/sharedFolder/cheatsheet` and applied `chmod 744` (`drwxr-xr-x` / `drwxr--r--`), guaranteeing global read access while preventing non-root modification.
4. **Root-Exclusive Vault**: Provisioned `/opt/sharedFolder/secret` restricted to `chmod 700` (`drwx------`), completely blocking access from non-root accounts.

```bash
# Parent shared workspace initialization
mkdir -p /opt/sharedFolder
chmod 777 /opt/sharedFolder

# Provisioning NVS team workspace
mkdir -p /opt/sharedFolder/nvs
chown accounttwo:nvs /opt/sharedFolder/nvs
chmod 770 /opt/sharedFolder/nvs

# Provisioning AmazingUsers team workspace
mkdir -p /opt/sharedFolder/amazingusers
chown accountthree:amazingusers /opt/sharedFolder/amazingusers
chmod 770 /opt/sharedFolder/amazingusers

# Distributing read-only reference documentation
cp -r /root/cli-cheatsheet.txt /opt/sharedFolder/cheatsheet
chmod 744 /opt/sharedFolder/cheatsheet

# Securing root-restricted secret directory
mkdir -p /opt/sharedFolder/secret
chmod 700 /opt/sharedFolder/secret

# Access Control Verification
ls -ld /opt/sharedFolder/*
```

---

## 7. Software Package Lifecycle & System Diagnostic Tooling

Package management utility training focused on software installation, repository updating, default user shell configuration, interactive diagnostic tool usage, and analyzing lock mechanism behavior across privilege boundaries.

### Implementation & Tool Exploration

- **APT Repository Synchronization**: Updated local package indexes using `apt-get update` to prepare system software sources.
- **Shell Customization & Deployment**: Installed `zsh` and configured it as the default shell for `accounttwo` (`usermod -s /bin/zsh accounttwo`).
- **Network Path & Latency Diagnostics**: Installed `mtr` (My Trace Route) with NCurses interface support (`mtr-tiny`). Executed path tracing to remote endpoints (`mtr cisco.com`) to evaluate real-time packet loss, latency, and route hops across intermediate network gateways.
- **Interactive Disk Usage Analysis**: Deployed `ncdu` (NCurses Disk Usage) and analyzed directory storage utilization under `/root/`, identifying large storage footprint components (such as Conda package caches under `/root/miniconda3/`).
- **Privilege Boundary & Lock Verification**: Evaluated security enforcement during software administration. Attempted execution of `apt-get dist-upgrade` under the unprivileged `accountthree` context, confirming expected system block errors (`E: Could not open lock file /var/lib/dpkg/lock-frontend - Permission denied`). Re-executed successfully under the `root` context to verify administrative privilege lock acquisition.

### Diagnostics & Package Commands

```bash
# Package repository update & zsh installation
apt-get update
apt-get install -y zsh
usermod -s /bin/zsh accounttwo

# Network diagnostic installation and path trace execution
apt-get install -y mtr-tiny
mtr cisco.com

# Disk space analyzer installation and execution
apt-get install -y ncdu
ncdu /root

# Permission boundary check on package locks
su - accountthree
apt-get dist-upgrade # Fails with Permission Denied lock error
exit
apt-get dist-upgrade # Succeeds under root privilege
```

---

## Conclusion & Key Takeaways

Through these comprehensive practical labs, I demonstrated mastery over key Linux administration fundamentals:

- **System Structure**: Fluency with Linux file navigation, structure building, and file type classification.
- **Data Flow & Pipelines**: Practical skills using stream operators (`>`, `>>`) and pipe operations (`|`) to aggregate system logs and analyze text streams.
- **User & Security Architecture**: Complete administrative capabilities for user lifecycle management, group isolation, octal POSIX permissions, and root security locks.
- **Operational Diagnostics**: Competency in installing, utilizing, and analyzing systems with modern terminal utilities (`nano`, `mtr`, `ncdu`, `zsh`).
