# Module 06: Cron Job Between Two Servers

## 1. Learning Objectives

By the end of this module, students should be able to:

- Understand remote file synchronization.
- Establish an SSH connection between two servers.
- Configure SSH Key Authentication.
- Transfer files between servers using rsync.
- Create a remote backup shell script.
- Automate remote file synchronization using Cron Job.
- Verify remote backup execution.

## 2. Introduction

In previous modules, we performed file synchronization between two directories on the same computer.

However, in real-world environments, organizations often store backup files on a separate server to reduce the risk of data loss.

In this module, we will automate file synchronization between two different servers.

### Local File Synchronization

```mermaid
flowchart LR
    subgraph A[Local Computer]
        B[Source Directory] -->|rsync| C[Backup Directory]
    end
```

### Remote File Synchronization

```mermaid
flowchart LR
    subgraph A[Server A]
        B[Source Directory]
    end

    subgraph C[Server B]
        D[Backup Directory]
    end

    B -->|rsync over SSH| D
```

Remote file synchronization is commonly used in:

- Remote server backup.
- Disaster recovery.
- Application deployment.
- Data replication.
- Centralized file storage.
- DevOps automation.

## 3. Lab Architecture

### Architecture Overview

The following diagram illustrates the complete architecture of automated remote file synchronization between two servers using Cron Job, Bash Shell Script, rsync, and SSH.

```mermaid
flowchart LR

    subgraph A["Server A - Production Server (192.168.1.10)"]
        direction TB

        CRON["Cron Job<br/>Every minute"]
        SCRIPT["Shell Script<br/>remote-backup.sh"]
        RSYNC_A["rsync<br/>File Synchronization"]
        SOURCE["Source Files<br/>~/cron-demo/source/"]
        PRIVATE["SSH Private Key<br/>cron_lab_ed25519"]
        LOG["Execution Log<br/>remote-backup.log"]

        CRON --> SCRIPT
        SCRIPT --> RSYNC_A
        SOURCE --> RSYNC_A
        PRIVATE -.-> RSYNC_A
        SCRIPT --> LOG
        RSYNC_A --> LOG
    end

    subgraph B["Server B - Backup Server (192.168.1.20)"]
        direction TB

        PUBLIC["SSH Public Key<br/>authorized_keys"]
        SSH["SSH Server<br/>TCP Port 22"]
        RSYNC_B["rsync<br/>Receive Files"]
        BACKUP["Backup Files<br/>~/cron-demo/backup/"]

        PUBLIC -.-> SSH
        SSH --> RSYNC_B
        RSYNC_B --> BACKUP
    end

    RSYNC_A -->|"Encrypted SSH Connection"| SSH

    style A fill:#eff6ff,stroke:#2563eb,stroke-width:2px,color:#1e3a8a
    style B fill:#f0fdf4,stroke:#16a34a,stroke-width:2px,color:#14532d

    classDef production fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef backup fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef security fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef logging fill:#f3e8ff,stroke:#9333ea,color:#581c87

    class CRON,SCRIPT,RSYNC_A,SOURCE production
    class SSH,RSYNC_B,BACKUP backup
    class PRIVATE,PUBLIC security
    class LOG logging
```

**Figure 1: Automated Remote Backup Architecture Using Cron, Bash, rsync and SSH**

### Execution Workflow

1. Cron triggers the scheduled backup task every minute.
2. Cron executes the `remote-backup.sh` shell script.
3. The shell script validates the source directory.
4. rsync identifies new and modified source files.
5. SSH establishes an encrypted connection to Server B.
6. SSH Key Authentication authenticates the connection without manual interaction.
7. rsync transfers the required files to Server B.
8. Server B stores the synchronized files in the backup directory.
9. Execution results and error messages are recorded in `remote-backup.log`.

### Architecture Components

| Component | Location | Responsibility |
|-----------|----------|----------------|
| Cron Job | Server A | Schedules automated backup execution |
| Shell Script | Server A | Manages the backup process |
| Source Directory | Server A | Stores original files |
| rsync | Both servers | Performs file synchronization |
| SSH Client | Server A | Initiates the secure connection |
| SSH Private Key | Server A | Provides authentication credentials |
| SSH Public Key | Server B | Authorizes SSH authentication |
| SSH Server | Server B | Accepts secure remote connections |
| Backup Directory | Server B | Stores synchronized files |
| Execution Log | Server A | Records execution results and errors |

> [!NOTE]
> This architecture implements the Push Backup approach, where Server A initiates the connection and transfers files to Server B.

> [!IMPORTANT]
> Only Server A requires a Cron Job. Server B receives the synchronized files through SSH.


### Server Configuration

| Component | Server A | Server B |
|-----------|----------|----------|
| Role | Production Server | Backup Server |
| IP Address | 192.168.1.10 | 192.168.1.20 |
| Username | student | backupuser |
| Operating System | Ubuntu / macOS | Ubuntu |
| Directory | ~/cron-demo/source/ | ~/cron-demo/backup/ |
| Cron Job | Required | Not required |
| SSH Client | Required | Optional |
| SSH Server | Optional | Required |
| rsync | Required | Required |

> [!IMPORTANT]
> The IP addresses and usernames used in this module are examples. Replace them with your actual server IP addresses and usernames.

### Possible Lab Environments

| Environment | Server A | Server B |
|-------------|----------|----------|
| Option 1 | macOS Computer | Ubuntu Server |
| Option 2 | Ubuntu Computer | Ubuntu Server |
| Option 3 | Virtual Machine 1 | Virtual Machine 2 |
| Option 4 | Local Computer | DigitalOcean Droplet |
| Option 5 | DigitalOcean Droplet 1 | DigitalOcean Droplet 2 |
| Option 6 | Production Server | Remote Backup Server |

## 4. Understanding SSH

**SSH (Secure Shell)** is a network protocol that provides secure communication between computers over a network.

SSH allows users to:

- Access remote servers.
- Execute remote commands.
- Transfer files securely.
- Perform remote server administration.
- Automate communication between servers.

### Basic SSH Syntax

```bash
ssh username@server-ip
```

Example:

```bash
ssh backupuser@192.168.1.20
```

### Default SSH Port

SSH normally uses TCP port 22.

```mermaid
flowchart LR
    A[SSH Client] -->|Encrypted Connection - TCP Port 22| B[SSH Server]
```

## 5. Prepare Server B (Backup Server)

Perform the following steps on Server B.

### Step 1: Check the Server IP Address

For Ubuntu:

```bash
hostname -I
```

Alternatively:

```bash
ip addr
```

Example IP address:

```text
192.168.1.20
```

### Step 2: Install SSH Server and rsync

```bash
sudo apt update
sudo apt install openssh-server rsync
```

### Step 3: Start the SSH Service

```bash
sudo systemctl start ssh
```

Enable SSH during system startup:

```bash
sudo systemctl enable ssh
```

### Step 4: Verify the SSH Service

```bash
sudo systemctl status ssh
```

Expected status:

```text
Active: active (running)
```

### Step 5: Create a Backup User

If the backup user does not already exist, execute:

```bash
sudo adduser backupuser
```

Follow the instructions to configure the user account.

### Step 6: Create the Backup Directory

```bash
sudo -u backupuser mkdir -p /home/backupuser/cron-demo/backup
```

Verify the directory:

```bash
sudo -u backupuser ls -ld /home/backupuser/cron-demo/backup
```

### Step 7: Check Firewall Configuration

If Ubuntu Firewall (UFW) is enabled:

```bash
sudo ufw status
```

For a private lab network, allow SSH connections from Server A:

```bash
sudo ufw allow from 192.168.1.10 to any port 22 proto tcp
```

> [!NOTE]
> If you are using a cloud server, ensure that the cloud firewall also permits SSH connections from Server A.
>
> Replace the example IP address with the actual source IP address. Do not expose SSH unnecessarily to the entire Internet.

## 6. Prepare Server A (Production Server)

Perform the following steps on Server A.

### Step 1: Verify SSH Availability

```bash
which ssh
```

Example output:

```text
/usr/bin/ssh
```

Check the SSH version:

```bash
ssh -V
```

### Step 2: Verify rsync Availability

```bash
which rsync
```

Check the installed version:

```bash
rsync --version
```

For Ubuntu, install the required tools if necessary:

```bash
sudo apt install openssh-client rsync
```

### Step 3: Verify the Source Directory

We will reuse the source directory created in previous modules.

```bash
ls -l ~/cron-demo/source/
```

If the directory does not exist:

```bash
mkdir -p ~/cron-demo/source
```

### Step 4: Create Sample Files

```bash
echo "Remote Backup Test" > ~/cron-demo/source/remote-test.txt

echo "Production Server Data" > ~/cron-demo/source/production.txt
```

Verify the files:

```bash
ls -l ~/cron-demo/source/
```

## 7. Establish an SSH Connection

On Server A, execute:

```bash
ssh backupuser@192.168.1.20
```

During the first connection, SSH may display a message similar to:

```text
The authenticity of host '192.168.1.20' can't be established.

Are you sure you want to continue connecting (yes/no/[fingerprint])?
```

Verify the server fingerprint before accepting the connection.

The SSH host fingerprint can be checked on Server B using:

```bash
sudo ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

If the fingerprint matches, type:

```text
yes
```

Enter the password for `backupuser`.

Once connected, execute:

```bash
whoami
hostname
pwd
```

Example output:

```text
backupuser
backup-server
/home/backupuser
```

Exit the SSH session:

```bash
exit
```

> [!IMPORTANT]
> Ensure that the SSH connection works successfully before proceeding to SSH Key Authentication.

## 8. Understanding SSH Authentication

SSH supports different authentication methods.

Two common methods are:

- Password Authentication.
- SSH Key Authentication.

### Password Authentication

```mermaid
flowchart LR
    A[Server A] --> B[Enter Password]
    B --> C[Server B]
```

### SSH Key Authentication

```mermaid
flowchart LR
    A[Server A - Private Key] -->|SSH Authentication| B[Server B - Authorized Public Key]
```

### Comparison

| Criteria | Password Authentication | SSH Key Authentication |
|----------|-------------------------|------------------------|
| Authentication | Username and password | Public and private keys |
| Manual interaction | Usually required | Not required when properly configured |
| Automation | Less suitable | Highly suitable |
| Cron Job integration | Difficult | Easy |
| Security | Depends on password strength | Strong when properly managed |
| Recommended for automation | No | Yes |

Cron Jobs normally execute without user interaction. Therefore, SSH Key Authentication is commonly used for automated remote file synchronization.

## 9. Configure SSH Key Authentication

Perform the following steps on Server A.

### Step 1: Generate an SSH Key

Create a dedicated SSH key for this lab.

```bash
ssh-keygen -t ed25519 -f ~/.ssh/cron_lab_ed25519 -C "cron-job-lab"
```

The system will ask for a passphrase.

For this controlled lab exercise, leave the passphrase empty by pressing Enter twice so that Cron can use the key without manual interaction.

> [!CAUTION]
> An SSH private key without a passphrase must be protected carefully.
>
> Use a dedicated key and a restricted backup account. For production environments, follow your organization's SSH security policies.

### Step 2: Verify the Generated SSH Keys

```bash
ls -l ~/.ssh/cron_lab_ed25519*
```

Expected files:

```text
cron_lab_ed25519
cron_lab_ed25519.pub
```

| File | Description |
|------|-------------|
| `cron_lab_ed25519` | Private key |
| `cron_lab_ed25519.pub` | Public key |

> [!WARNING]
> Never share, upload, or commit your private key to GitHub.

### Step 3: Copy the Public Key to Server B

```bash
ssh-copy-id -i ~/.ssh/cron_lab_ed25519.pub backupuser@192.168.1.20
```

Enter the password for `backupuser` when requested.

If `ssh-copy-id` is unavailable, use:

```bash
cat ~/.ssh/cron_lab_ed25519.pub | ssh backupuser@192.168.1.20 'umask 077; mkdir -p ~/.ssh; cat >> ~/.ssh/authorized_keys'
```

### Step 4: Test SSH Key Authentication

```bash
ssh -i ~/.ssh/cron_lab_ed25519 backupuser@192.168.1.20
```

The connection should succeed without requesting the remote account password.

Exit the session:

```bash
exit
```

### Step 5: Test Non-Interactive Authentication

```bash
ssh -i ~/.ssh/cron_lab_ed25519 -o BatchMode=yes backupuser@192.168.1.20 "hostname"
```

Example output:

```text
backup-server
```

The `BatchMode=yes` option prevents SSH from requesting interactive authentication.

This is particularly useful when executing SSH commands through Cron Jobs.

## 10. Configure an SSH Host Alias

Instead of repeatedly entering the IP address, username, and private key path, we can create an SSH configuration.

### Step 1: Open the SSH Configuration File

On Server A:

```bash
nano ~/.ssh/config
```

### Step 2: Add the Configuration

```text
Host cron-backup-server
    HostName 192.168.1.20
    User backupuser
    Port 22
    IdentityFile ~/.ssh/cron_lab_ed25519
    IdentitiesOnly yes
    BatchMode yes
    ConnectTimeout 10
```

Save and exit.

### Step 3: Set File Permissions

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/config
chmod 600 ~/.ssh/cron_lab_ed25519
```

### Step 4: Test the SSH Alias

```bash
ssh cron-backup-server
```

Alternatively, execute a remote command:

```bash
ssh cron-backup-server "hostname"
```

### Understanding the SSH Configuration

| Parameter | Description |
|-----------|-------------|
| `Host` | Defines a convenient SSH alias |
| `HostName` | Specifies the remote server IP address |
| `User` | Specifies the remote username |
| `Port` | Specifies the SSH port |
| `IdentityFile` | Specifies the private key |
| `IdentitiesOnly` | Uses the specified identity for authentication |
| `BatchMode` | Disables interactive authentication |
| `ConnectTimeout` | Limits the connection establishment time |

The following commands are now equivalent when using the configured key and connection options.

Without an alias:

```bash
ssh -i ~/.ssh/cron_lab_ed25519 -o BatchMode=yes backupuser@192.168.1.20
```

With an alias:

```bash
ssh cron-backup-server
```

## 11. Perform Remote File Synchronization

### Step 1: Understand Remote rsync Syntax

```bash
rsync [options] source username@server:destination
```

Example:

```bash
rsync -avz ~/cron-demo/source/ backupuser@192.168.1.20:/home/backupuser/cron-demo/backup/
```

When using a dedicated SSH key, specify the key or use the configured SSH alias.

### Step 2: Perform a Dry Run

Using the SSH alias:

```bash
rsync -avzn ~/cron-demo/source/ cron-backup-server:cron-demo/backup/
```

Observe the files that would be transferred.

No actual changes will be made.

### Step 3: Perform Actual Synchronization

```bash
rsync -avz ~/cron-demo/source/ cron-backup-server:cron-demo/backup/
```

Example output:

```text
sending incremental file list
production.txt
remote-test.txt

sent 350 bytes
received 75 bytes
```

The actual output may vary.

### Understanding the Command

| Component | Description |
|-----------|-------------|
| `rsync` | File synchronization utility |
| `-a` | Archive mode |
| `-v` | Verbose mode |
| `-z` | Compresses data during transfer |
| `-n` | Dry run mode |
| `~/cron-demo/source/` | Local source directory |
| `cron-backup-server` | SSH host alias |
| `cron-demo/backup/` | Remote directory relative to the backup user's home directory |

### Step 4: Verify Remote Files

```bash
ssh cron-backup-server "ls -l ~/cron-demo/backup/"
```

Verify the contents of the transferred file:

```bash
ssh cron-backup-server "cat ~/cron-demo/backup/remote-test.txt"
```

Expected output:

```text
Remote Backup Test
```

The remote file synchronization process is now working successfully.

## 12. Create a Remote Backup Shell Script

In Module 05, we created a shell script for local file synchronization.

We will now create another script for remote file synchronization.

### Step 1: Create the Script

On Server A:

```bash
nano ~/cron-demo/remote-backup.sh
```

### Step 2: Write the Script

```bash
#!/bin/bash

SOURCE="$HOME/cron-demo/source/"
DESTINATION="cron-backup-server:cron-demo/backup/"

echo "========================================"
echo "Remote Backup Started"
echo "Date: $(date)"
echo "Source: $SOURCE"
echo "Destination: $DESTINATION"

# Validate source directory
if [ ! -d "$SOURCE" ]; then
    echo "ERROR: Source directory does not exist."
    exit 1
fi

# Perform remote file synchronization
/usr/bin/rsync -avz -e "/usr/bin/ssh -o BatchMode=yes" \
    "$SOURCE" "$DESTINATION"

# Capture rsync exit status
STATUS=$?

if [ "$STATUS" -eq 0 ]; then
    echo "SUCCESS: Remote backup completed."
else
    echo "ERROR: Remote backup failed."
    echo "Exit Status: $STATUS"
fi

echo "Completed: $(date)"
echo "========================================"

exit "$STATUS"
```

> [!NOTE]
> Verify the executable paths using `which rsync` and `which ssh`. Update the script if the paths are different on your computer.

### Step 3: Grant Execution Permission

```bash
chmod +x ~/cron-demo/remote-backup.sh
```

### Step 4: Check Script Syntax

```bash
/bin/bash -n ~/cron-demo/remote-backup.sh
```

### Step 5: Execute the Script Manually

```bash
~/cron-demo/remote-backup.sh
```

Example output:

```text
========================================
Remote Backup Started
Date: Tue Dec 8 10:00:00 MYT 2026
Source: /home/student/cron-demo/source/
Destination: cron-backup-server:cron-demo/backup/
sending incremental file list
SUCCESS: Remote backup completed.
Completed: Tue Dec 8 10:00:01 MYT 2026
========================================
```

### Step 6: Check the Exit Status

Immediately after executing the script:

```bash
echo $?
```

Expected output:

```text
0
```

An exit status of zero indicates successful execution.

## 13. Automate Remote Backup Using Cron Job

### Step 1: Open Crontab on Server A

```bash
EDITOR=nano crontab -e
```

Disable temporary Cron Jobs from previous modules if they are still active.

### Step 2: Add the Remote Backup Cron Job

```bash
* * * * * /bin/bash "$HOME/cron-demo/remote-backup.sh" >> "$HOME/cron-demo/remote-backup.log" 2>&1
```

This Cron Job executes the remote backup script every minute and records the execution output in a log file.

Save and exit.

### Step 3: Verify the Cron Job

```bash
crontab -l
```

Expected active entry:

```bash
* * * * * /bin/bash "$HOME/cron-demo/remote-backup.sh" >> "$HOME/cron-demo/remote-backup.log" 2>&1
```

### Automated Backup Architecture

```mermaid
flowchart TD
    A[Cron Service] -->|Every minute| B[remote-backup.sh]
    B --> C[rsync]
    D[Local Source Directory] --> C
    C -->|SSH Connection| E[Remote Backup Server]
    B --> F[remote-backup.log]
    C --> F
```

> [!IMPORTANT]
> The Cron Job is configured on Server A only. Server B receives files through SSH and does not require a Cron Job for this exercise.

## 14. Test Automated Remote Backup

### Step 1: Create a New File on Server A

```bash
echo "Automated Remote Backup Test" > ~/cron-demo/source/remote-auto.txt
```

### Step 2: Wait for Cron Job Execution

Wait until the next scheduled minute.

Do not execute rsync or the backup script manually.

### Step 3: Verify the File on Server B

From Server A:

```bash
ssh cron-backup-server "ls -l ~/cron-demo/backup/remote-auto.txt"
```

Verify the contents:

```bash
ssh cron-backup-server "cat ~/cron-demo/backup/remote-auto.txt"
```

Expected output:

```text
Automated Remote Backup Test
```

### Step 4: Modify the Source File

```bash
echo "Remote Cron Job is working" >> ~/cron-demo/source/remote-auto.txt
```

### Step 5: Verify the Updated Remote File

Wait approximately one minute and execute:

```bash
ssh cron-backup-server "cat ~/cron-demo/backup/remote-auto.txt"
```

Expected output:

```text
Automated Remote Backup Test
Remote Cron Job is working
```

### Step 6: Verify the Execution Log

```bash
tail -n 20 ~/cron-demo/remote-backup.log
```

Monitor the log in real time:

```bash
tail -f ~/cron-demo/remote-backup.log
```

Press `Ctrl + C` to stop monitoring.

The successful transfer of new and modified files demonstrates that automated remote file synchronization is working.

## 15. Push vs Pull Backup

Remote backup can be implemented using two different approaches.

### 15.1 Push Backup

The production server sends files to the backup server.

```mermaid
flowchart LR
    subgraph A[Production Server]
        C[Cron Job]
        D[Source Files]
        C --> D
    end

    D -->|Push using rsync| B[Backup Server]
```

Example command executed on the production server:

```bash
rsync -avz /data/ backupuser@backup-server:/backup/
```

### 15.2 Pull Backup

The backup server retrieves files from the production server.

```mermaid
flowchart RL
    subgraph B[Backup Server]
        C[Cron Job]
        D[Backup Directory]
        C --> D
    end

    A[Production Server] -->|Files retrieved using rsync| D
```

Example command executed on the backup server:

```bash
rsync -avz student@production-server:/data/ /backup/
```

### Comparison

| Criteria | Push Backup | Pull Backup |
|----------|-------------|-------------|
| Cron Job location | Production server | Backup server |
| Connection initiated by | Production server | Backup server |
| File transfer | Sends files | Retrieves files |
| SSH private key location | Production server | Backup server |
| Backup management | Distributed | Can be centralized |
| Multiple production servers | Individually configured | Centrally managed |
| Implementation complexity | Lower | Moderate |
| Production access to backup storage | May have write access | Not normally required |

> [!NOTE]
> This module uses the Push Backup approach because it is easier for beginners to configure.
>
> Pull Backup can provide better isolation when production servers are not allowed to access backup storage. However, both approaches require appropriate security controls.

## 16. Change the Backup Schedule

Once remote synchronization has been tested successfully, the execution schedule can be changed.

### Every Five Minutes

```bash
*/5 * * * * /bin/bash "$HOME/cron-demo/remote-backup.sh" >> "$HOME/cron-demo/remote-backup.log" 2>&1
```

### Every Hour

```bash
0 * * * * /bin/bash "$HOME/cron-demo/remote-backup.sh" >> "$HOME/cron-demo/remote-backup.log" 2>&1
```

### Every Day at 2:00 AM

```bash
0 2 * * * /bin/bash "$HOME/cron-demo/remote-backup.sh" >> "$HOME/cron-demo/remote-backup.log" 2>&1
```

### Every Sunday at 3:00 AM

```bash
0 3 * * 0 /bin/bash "$HOME/cron-demo/remote-backup.sh" >> "$HOME/cron-demo/remote-backup.log" 2>&1
```

> [!IMPORTANT]
> Select only one execution schedule.
>
> Cron executes according to the time zone of the server running the Cron Job.
>
> In production environments, prevent overlapping backup executions if a backup may take longer than its scheduling interval.

## 17. Final Lab Directory Structure

### Server A (Production Server)

```text
cron-demo/
├── source/
│   ├── student.txt
│   ├── course.txt
│   ├── production.txt
│   ├── remote-test.txt
│   └── remote-auto.txt
├── backup/
├── hello.sh
├── backup.sh
├── backup.log
├── remote-backup.sh
└── remote-backup.log
```

SSH configuration:

```text
.ssh/
├── config
├── cron_lab_ed25519
├── cron_lab_ed25519.pub
└── known_hosts
```

### Server B (Backup Server)

```text
cron-demo/
└── backup/
    ├── student.txt
    ├── course.txt
    ├── production.txt
    ├── remote-test.txt
    └── remote-auto.txt
```

SSH configuration:

```text
.ssh/
└── authorized_keys
```

Additional files may exist depending on the exercises completed in previous modules.

## 18. Basic Troubleshooting

### Problem 1: Connection Refused

Example error:

```text
ssh: connect to host 192.168.1.20 port 22: Connection refused
```

Check the SSH service on Server B:

```bash
sudo systemctl status ssh
```

Start the service if necessary:

```bash
sudo systemctl start ssh
```

### Problem 2: Connection Timed Out

Example error:

```text
Connection timed out
```

Check:

- Server IP address.
- Network connectivity.
- SSH port.
- Server firewall.
- Cloud firewall configuration.
- VPN or network routing requirements.

Test network connectivity:

```bash
ping -c 4 192.168.1.20
```

Test the SSH port:

```bash
nc -vz 192.168.1.20 22
```

A failed ping does not necessarily indicate that the server is unreachable because ICMP traffic may be blocked.

### Problem 3: Permission Denied (publickey)

Example error:

```text
Permission denied (publickey)
```

Check the SSH connection using verbose mode:

```bash
ssh -v cron-backup-server
```

Verify the private key permissions on Server A:

```bash
chmod 600 ~/.ssh/cron_lab_ed25519
```

On Server B, verify that the correct public key exists in the backup user's `authorized_keys` file.

### Problem 4: Destination Permission Denied

Example error:

```text
rsync: Permission denied
```

Check the destination directory:

```bash
ssh cron-backup-server "ls -ld ~/cron-demo/backup/"
```

On Server B, verify the directory ownership.

If necessary, correct the ownership of the lab backup directory:

```bash
sudo chown backupuser:backupuser /home/backupuser/cron-demo/backup
```

### Problem 5: rsync Command Not Found

Check rsync on Server A:

```bash
which rsync
```

Check rsync on Server B:

```bash
ssh cron-backup-server "command -v rsync"
```

Install rsync on the server where it is missing.

For Ubuntu:

```bash
sudo apt install rsync
```

### Problem 6: Cron Job Does Not Execute

Check the Cron Job configuration:

```bash
crontab -l
```

Test the remote backup script manually:

```bash
/bin/bash ~/cron-demo/remote-backup.sh
```

Check the execution log:

```bash
tail -n 20 ~/cron-demo/remote-backup.log
```

Test non-interactive SSH authentication:

```bash
ssh -o BatchMode=yes cron-backup-server "hostname"
```

### Problem 7: Host Key Verification Failed

Example error:

```text
Host key verification failed.
```

Verify the SSH host fingerprint with the server administrator.

Do not disable SSH host key verification simply to bypass this error.

## 19. Practical Exercise

Complete the following tasks independently.

| Task | Requirement |
|------|-------------|
| 1 | Prepare two computers or servers. |
| 2 | Identify the IP address of Server B. |
| 3 | Configure SSH Server on Server B. |
| 4 | Establish an SSH connection from Server A. |
| 5 | Generate a dedicated SSH key. |
| 6 | Configure SSH Key Authentication. |
| 7 | Create an SSH host alias. |
| 8 | Perform remote file synchronization manually. |
| 9 | Create a shell script named `remote-backup.sh`. |
| 10 | Schedule the script to execute every minute. |
| 11 | Create a file named `assignment-remote.txt` on Server A. |
| 12 | Verify that the file is automatically transferred to Server B. |
| 13 | Modify the source file and verify the remote update. |
| 14 | Verify the remote backup execution log. |
| 15 | Change the backup schedule to every five minutes. |

### Expected Results

After completing the practical exercise:

- SSH Key Authentication works without manual interaction.
- Files are transferred successfully between two servers.
- Cron executes the remote backup script automatically.
- New and modified files are synchronized.
- Execution results are recorded in a log file.

## 20. Review Questions

1. What is remote file synchronization?
2. What is the purpose of SSH?
3. What is the default SSH port?
4. What is the difference between Password Authentication and SSH Key Authentication?
5. What is the difference between a public key and a private key?
6. Why is SSH Key Authentication suitable for Cron Jobs?
7. What is the purpose of an SSH host alias?
8. What is the purpose of `BatchMode=yes`?
9. What is the purpose of the `-z` option in rsync?
10. Why must rsync be installed on both servers?
11. What is the difference between Push Backup and Pull Backup?
12. Which server executes the Cron Job in the Push Backup approach?
13. How can you verify that remote backup has completed successfully?
14. Why should SSH private keys never be uploaded to GitHub?
15. What are the advantages of storing backup files on a separate server?

## 21. Best Practices

- Use SSH Key Authentication for automation.
- Use dedicated SSH keys for different automation tasks.
- Use a dedicated backup user instead of the root account.
- Protect SSH private keys.
- Restrict SSH access using firewall rules.
- Verify SSH host fingerprints.
- Use SSH host aliases for easier configuration.
- Test remote connections before scheduling Cron Jobs.
- Perform a dry run before synchronizing important files.
- Record backup execution logs.
- Avoid overlapping backup processes.
- Avoid storing passwords inside shell scripts.
- Avoid using `--delete` unless directory mirroring is intended.
- Maintain multiple versions of backup files.
- Test backup restoration regularly.

> [!CAUTION]
> File synchronization is not a complete backup strategy. Modified files may overwrite previous copies, and corrupted files may also be synchronized.
>
> Production backup systems should include versioning, retention policies, access controls, and restoration testing.

## 22. Summary

In this module, you have learned:

- The concept of remote file synchronization.
- How to configure an SSH server.
- How to establish an SSH connection.
- How to configure SSH Key Authentication.
- How to create an SSH host alias.
- How to transfer files between two servers using rsync.
- How to create a remote backup shell script.
- How to automate remote backup using Cron Job.
- The differences between Push Backup and Pull Backup.
- How to troubleshoot common remote backup problems.

By combining Cron Job, Bash, rsync, and SSH, organizations can automate file synchronization between geographically separated servers.

In the next module, you will learn how to implement more effective logging, monitoring, and troubleshooting mechanisms.

> [!IMPORTANT]
> Disable temporary Cron Jobs after completing this lab exercise.
>
> Do not delete the shell scripts, SSH configuration, or lab directories because they will be reused in subsequent modules.

## 23. Additional References

| Resource | Description |
|----------|-------------|
| [OpenSSH Official Website](https://www.openssh.com/) | Official documentation and information about OpenSSH. |
| [Ubuntu – OpenSSH Server](https://documentation.ubuntu.com/server/how-to/security/openssh-server/) | Guide to installing and configuring an SSH server on Ubuntu. |
| [SSH Manual](https://man.openbsd.org/ssh) | Technical reference for SSH commands and options. |
| [SSH Configuration Manual](https://man.openbsd.org/ssh_config) | Reference for SSH client configuration. |
| [SSH Keygen Manual](https://man.openbsd.org/ssh-keygen) | Reference for generating and managing SSH keys. |
| [DigitalOcean – How to Set Up SSH Keys](https://www.digitalocean.com/community/tutorials/how-to-set-up-ssh-keys-on-ubuntu-22-04) | Practical tutorial on SSH Key Authentication. |
| [Official rsync Website](https://rsync.samba.org/) | Official website and documentation for rsync. |
| [DigitalOcean – How to Use Rsync](https://www.digitalocean.com/community/tutorials/how-to-use-rsync-to-sync-local-and-remote-directories) | Practical examples of local and remote file synchronization. |
| [Ubuntu Firewall Documentation](https://documentation.ubuntu.com/server/how-to/security/firewalls/) | Guide to configuring firewall rules on Ubuntu. |
| [Linux Crontab Manual](https://man7.org/linux/man-pages/man5/crontab.5.html) | Technical reference for Cron Job configuration. |
