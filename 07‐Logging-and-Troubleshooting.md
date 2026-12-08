# Module 07: Logging and Troubleshooting

## 1. Learning Objectives

By the end of this module, students should be able to:

- Explain the importance of logging in automated tasks.
- Understand standard output and standard error.
- Configure Cron Jobs to record execution logs.
- Monitor and analyze log files.
- Identify successful and failed task executions.
- Troubleshoot common Cron Job problems.
- Implement basic log management and rotation.
- Apply best practices for reliable automation.

## 2. Introduction

In previous modules, we learned how to automate file synchronization using Cron Job, Bash Shell Script, rsync, and SSH.

However, automated tasks may fail due to various reasons, including:

- Incorrect commands.
- Invalid file paths.
- Insufficient permissions.
- Network connectivity problems.
- SSH authentication failures.
- Missing software dependencies.
- Insufficient disk space.
- Incorrect Cron Job configuration.

Since Cron Jobs execute in the background, users may not immediately notice when a task fails.

Logging and troubleshooting are therefore essential for maintaining reliable automation systems.

### Without Logging

```mermaid
flowchart LR
    A[Cron Job] --> B[Shell Script]
    B --> C[Task Execution]
    C --> D[Unknown Result]
```

### With Logging

```mermaid
flowchart LR
    A[Cron Job] --> B[Shell Script]
    B --> C[Task Execution]
    C --> D{Execution Result}
    D -->|Success| E[Success Log]
    D -->|Failure| F[Error Log]
    E --> G[Monitoring]
    F --> G
```

## 3. Understanding Logging

Logging is the process of recording information about system activities, application events, and task execution.

A log file may contain:

- Execution date and time.
- Task name.
- Execution status.
- Error messages.
- Warning messages.
- Execution duration.
- File transfer information.

### Example Log File

```text
[2026-12-08 10:00:00] [INFO] Backup started
[2026-12-08 10:00:01] [INFO] Synchronizing files
[2026-12-08 10:00:02] [SUCCESS] Backup completed

[2026-12-08 10:05:00] [INFO] Backup started
[2026-12-08 10:05:10] [ERROR] SSH connection failed
```

### Common Log Levels

| Log Level | Description |
|-----------|-------------|
| DEBUG | Detailed information for troubleshooting |
| INFO | General execution information |
| SUCCESS | Successful task completion |
| WARNING | Potential problems requiring attention |
| ERROR | Task execution failure |
| CRITICAL | Serious system or application failure |

These labels can be defined according to the requirements of the automation script.

## 4. Logging and Monitoring Architecture

The following diagram illustrates how logging is integrated into an automated remote backup system.

```mermaid
flowchart LR

    subgraph A["Server A - Production Server"]
        direction TB

        CRON["Cron Job"]
        SCRIPT["remote-backup.sh"]
        RSYNC["rsync"]
        SOURCE["Source Files"]
        LOG["remote-backup.log"]

        CRON --> SCRIPT
        SCRIPT --> RSYNC
        SOURCE --> RSYNC
        SCRIPT --> LOG
        RSYNC --> LOG
    end

    subgraph B["Server B - Backup Server"]
        direction TB

        SSH["SSH Server"]
        BACKUP["Backup Files"]

        SSH --> BACKUP
    end

    subgraph C["Monitoring and Troubleshooting"]
        direction TB

        MONITOR["Log Monitoring"]
        ANALYSIS["Log Analysis"]
        STATUS{"Execution Status"}
        SUCCESS["Successful Execution"]
        ERROR["Troubleshooting"]

        MONITOR --> ANALYSIS
        ANALYSIS --> STATUS
        STATUS -->|Success| SUCCESS
        STATUS -->|Failure| ERROR
    end

    RSYNC -->|SSH Connection| SSH
    LOG --> MONITOR
    ERROR -.->|Correct Configuration| SCRIPT

    style A fill:#eff6ff,stroke:#2563eb,color:#1e3a8a
    style B fill:#f0fdf4,stroke:#16a34a,color:#14532d
    style C fill:#fff7ed,stroke:#ea580c,color:#9a3412

    classDef logging fill:#f3e8ff,stroke:#9333ea,color:#581c87
    classDef success fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef error fill:#fee2e2,stroke:#dc2626,color:#991b1b

    class LOG logging
    class SUCCESS success
    class ERROR error
```

**Figure 1: Logging and Monitoring Architecture for Automated Remote Backup**

### Architecture Components

| Component | Responsibility |
|-----------|----------------|
| Cron Job | Schedules automated tasks |
| Shell Script | Executes automation commands |
| rsync | Synchronizes files |
| SSH | Provides secure remote communication |
| Log File | Records execution information |
| Log Monitoring | Observes execution activities |
| Log Analysis | Identifies errors and execution status |
| Troubleshooting | Resolves identified problems |

## 5. Prepare the Lab Environment

We will reuse the lab environment created in previous modules.

### Step 1: Verify the Lab Directory

```bash
ls -l ~/cron-demo/
```

Example directory structure:

```text
cron-demo/
├── source/
├── backup/
├── hello.sh
├── backup.sh
├── backup.log
├── remote-backup.sh
└── remote-backup.log
```

### Step 2: Create a Log Directory

```bash
mkdir -p ~/cron-demo/logs
```

### Step 3: Verify the Directory

```bash
ls -ld ~/cron-demo/logs
```

A dedicated log directory makes log files easier to organize and manage.

### Step 4: Check Existing Cron Jobs

```bash
crontab -l
```

Disable temporary Cron Jobs from previous modules before proceeding.

## 6. Understanding Standard Output and Standard Error

Linux and macOS provide three standard data streams.

| Stream | Name | File Descriptor | Purpose |
|--------|------|-----------------|---------|
| stdin | Standard Input | 0 | Receives input |
| stdout | Standard Output | 1 | Displays normal output |
| stderr | Standard Error | 2 | Displays error messages |

```mermaid
flowchart LR
    A["Standard Input (0)"] --> B[Command]
    B --> C["Standard Output (1)"]
    B --> D["Standard Error (2)"]
```

### Example of Standard Output

```bash
echo "Backup completed successfully"
```

Output:

```text
Backup completed successfully
```

### Example of Standard Error

```bash
ls /nonexistent-directory
```

Example output:

```text
ls: /nonexistent-directory: No such file or directory
```

Standard output and standard error can be redirected to different files or combined into a single log file.

## 7. Understanding Output Redirection

### 7.1 Redirect Standard Output

```bash
echo "Backup started" > ~/cron-demo/logs/test.log
```

Display the log:

```bash
cat ~/cron-demo/logs/test.log
```

The `>` operator creates a file or replaces its existing contents.

### 7.2 Append Standard Output

```bash
echo "Backup completed" >> ~/cron-demo/logs/test.log
```

Display the log:

```bash
cat ~/cron-demo/logs/test.log
```

Expected output:

```text
Backup started
Backup completed
```

The `>>` operator appends new information without removing existing contents.

### 7.3 Redirect Standard Error

```bash
ls /nonexistent-directory 2> ~/cron-demo/logs/error.log
```

Display the error log:

```bash
cat ~/cron-demo/logs/error.log
```

### 7.4 Redirect Both Output and Error

```bash
ls ~/cron-demo/source/ /nonexistent-directory \
    >> ~/cron-demo/logs/combined.log 2>&1
```

Display the combined log:

```bash
cat ~/cron-demo/logs/combined.log
```

### Redirection Summary

| Operator | Description |
|----------|-------------|
| `>` | Redirect and overwrite standard output |
| `>>` | Append standard output |
| `2>` | Redirect and overwrite standard error |
| `2>>` | Append standard error |
| `2>&1` | Redirect standard error to the current standard output destination |
| `>> file 2>&1` | Append both output and error to a file |
| `/dev/null` | Discard redirected output |

> [!IMPORTANT]
> For Cron Job logging, use `>>` instead of `>` when previous execution records must be preserved.

## 8. Improve the Backup Shell Script

We will improve the local backup script by introducing structured log messages, timestamps, exit statuses, and execution duration.

### Step 1: Edit the Backup Script

```bash
nano ~/cron-demo/backup.sh
```

### Step 2: Replace the Existing Script

```bash
#!/bin/bash

SOURCE="$HOME/cron-demo/source/"
DESTINATION="$HOME/cron-demo/backup/"
RSYNC="/usr/bin/rsync"

# Record execution start time
START_TIME=$(date +%s)

# Logging function
log() {
    local LEVEL="$1"
    local MESSAGE="$2"

    echo "[$(date '+%Y-%m-%d %H:%M:%S')] [$LEVEL] $MESSAGE"
}

log "INFO" "Backup started"
log "INFO" "Source: $SOURCE"
log "INFO" "Destination: $DESTINATION"

# Validate source directory
if [ ! -d "$SOURCE" ]; then
    log "ERROR" "Source directory does not exist"
    exit 1
fi

# Validate destination directory
if [ ! -d "$DESTINATION" ]; then
    log "ERROR" "Destination directory does not exist"
    exit 1
fi

# Validate rsync executable
if [ ! -x "$RSYNC" ]; then
    log "ERROR" "rsync executable not found"
    exit 1
fi

# Perform file synchronization
"$RSYNC" -av "$SOURCE" "$DESTINATION"

STATUS=$?

# Check execution status
if [ "$STATUS" -eq 0 ]; then
    log "SUCCESS" "Backup completed successfully"
else
    log "ERROR" "Backup failed with exit status $STATUS"
fi

# Calculate execution duration
END_TIME=$(date +%s)
DURATION=$((END_TIME - START_TIME))

log "INFO" "Execution duration: $DURATION seconds"
log "INFO" "Backup process finished"

echo "----------------------------------------"

exit "$STATUS"
```

> [!NOTE]
> Use `which rsync` to identify the actual executable path and update the RSYNC variable if necessary.

### Step 3: Grant Execution Permission

```bash
chmod +x ~/cron-demo/backup.sh
```

### Step 4: Check Script Syntax

```bash
/bin/bash -n ~/cron-demo/backup.sh
```

### Step 5: Execute the Script Manually

```bash
~/cron-demo/backup.sh
```

Example output:

```text
[2026-12-08 10:00:00] [INFO] Backup started
[2026-12-08 10:00:00] [INFO] Source: /home/student/cron-demo/source/
[2026-12-08 10:00:00] [INFO] Destination: /home/student/cron-demo/backup/

sending incremental file list

[2026-12-08 10:00:01] [SUCCESS] Backup completed successfully
[2026-12-08 10:00:01] [INFO] Execution duration: 1 seconds
[2026-12-08 10:00:01] [INFO] Backup process finished
----------------------------------------
```

### Understanding the Additional Commands

| Command | Description |
|---------|-------------|
| `log()` | Defines a reusable logging function |
| `$1` | First function argument |
| `$2` | Second function argument |
| `local` | Defines a function-local variable |
| `date +%s` | Returns the current Unix timestamp |
| `$((...))` | Performs arithmetic operations |
| `$?` | Returns the previous command's exit status |
| `-x` | Checks whether a file is executable |

## 9. Configure Cron Job Logging

### Step 1: Open Crontab

```bash
EDITOR=nano crontab -e
```

### Step 2: Add the Cron Job

```bash
* * * * * /bin/bash "$HOME/cron-demo/backup.sh" >> "$HOME/cron-demo/logs/backup.log" 2>&1
```

This Cron Job executes the backup script every minute and appends its output to the log file.

### Step 3: Verify the Configuration

```bash
crontab -l
```

### Step 4: Create a Sample File

```bash
echo "Logging Test" > ~/cron-demo/source/log-test.txt
```

### Step 5: Wait for Cron Job Execution

Wait until the next scheduled minute.

### Step 6: Verify the Backup File

```bash
cat ~/cron-demo/backup/log-test.txt
```

Expected output:

```text
Logging Test
```

### Step 7: Verify the Log File

```bash
cat ~/cron-demo/logs/backup.log
```

The log file should contain information about the scheduled backup execution.

## 10. Monitor and Analyze Log Files

### 10.1 Display the Entire Log File

```bash
cat ~/cron-demo/logs/backup.log
```

### 10.2 Read a Large Log File

```bash
less ~/cron-demo/logs/backup.log
```

Press `q` to exit.

### 10.3 Display the First Ten Lines

```bash
head -n 10 ~/cron-demo/logs/backup.log
```

### 10.4 Display the Latest Twenty Lines

```bash
tail -n 20 ~/cron-demo/logs/backup.log
```

### 10.5 Monitor Logs in Real Time

```bash
tail -f ~/cron-demo/logs/backup.log
```

Press `Ctrl + C` to stop monitoring.

### 10.6 Search for Error Messages

```bash
grep -F "[ERROR]" ~/cron-demo/logs/backup.log
```

### 10.7 Search for Successful Executions

```bash
grep -F "[SUCCESS]" ~/cron-demo/logs/backup.log
```

### 10.8 Count Failed Executions

```bash
grep -Fc "[ERROR]" ~/cron-demo/logs/backup.log
```

### 10.9 Count Successful Executions

```bash
grep -Fc "[SUCCESS]" ~/cron-demo/logs/backup.log
```

### 10.10 Search Logs by Date

```bash
grep "$(date '+%Y-%m-%d')" ~/cron-demo/logs/backup.log
```

### Log Analysis Commands

| Command | Purpose |
|---------|---------|
| `cat` | Display the entire log |
| `less` | Read logs interactively |
| `head` | Display the beginning of a log |
| `tail` | Display the end of a log |
| `tail -f` | Monitor a log in real time |
| `grep` | Search for specific messages |
| `grep -c` | Count matching lines |
| `grep -F` | Search using literal text |
| `wc -l` | Count total log lines |
| `du -h` | Display log file size |

## 11. Simulate Backup Failure

Troubleshooting skills can be developed by intentionally introducing controlled errors into the lab environment.

### Step 1: Disable the Scheduled Backup

Open crontab:

```bash
EDITOR=nano crontab -e
```

Comment out the active backup entry.

### Step 2: Temporarily Rename the Source Directory

```bash
mv ~/cron-demo/source ~/cron-demo/source-temp
```

### Step 3: Execute the Backup Script

```bash
~/cron-demo/backup.sh >> ~/cron-demo/logs/backup.log 2>&1
```

### Step 4: Check the Exit Status

Immediately execute:

```bash
echo $?
```

Expected output:

```text
1
```

### Step 5: Examine the Error Log

```bash
tail -n 10 ~/cron-demo/logs/backup.log
```

Example output:

```text
[2026-12-08 10:10:00] [INFO] Backup started
[2026-12-08 10:10:00] [ERROR] Source directory does not exist
```

### Step 6: Restore the Source Directory

```bash
mv ~/cron-demo/source-temp ~/cron-demo/source
```

### Step 7: Execute the Script Again

```bash
~/cron-demo/backup.sh >> ~/cron-demo/logs/backup.log 2>&1
```

### Step 8: Check the Exit Status

```bash
echo $?
```

Expected output:

```text
0
```

### Step 9: Verify Successful Recovery

```bash
tail -n 10 ~/cron-demo/logs/backup.log
```

### Step 10: Re-enable the Cron Job

Open crontab and remove the comment from the backup entry.

> [!CAUTION]
> Perform failure simulation only in the lab environment. Do not rename or modify production directories to simulate errors.

## 12. Understanding Exit Status

Every Linux or macOS command returns an exit status after execution.

An exit status of zero normally indicates successful execution.

A non-zero exit status indicates an error or another unsuccessful execution condition.

### Example of Successful Execution

```bash
ls ~/cron-demo/source/
echo $?
```

Expected output for the exit status:

```text
0
```

### Example of Failed Execution

```bash
ls /nonexistent-directory
echo $?
```

The exit status should be non-zero.

### Common Exit Status Codes

| Exit Status | Description |
|-------------|-------------|
| 0 | Successful execution |
| 1 | General error |
| 126 | Command found but cannot be executed |
| 127 | Command not found |

The meaning of other exit codes depends on the command or application.

### Common rsync Exit Codes

| Exit Code | Description |
|-----------|-------------|
| 0 | Success |
| 1 | Syntax or usage error |
| 3 | Error selecting input or output files |
| 10 | Socket I/O error |
| 11 | File I/O error |
| 12 | Error in rsync protocol data stream |
| 23 | Partial transfer due to error |
| 24 | Partial transfer due to vanished source files |
| 30 | Timeout in data transmission |

> [!IMPORTANT]
> Capture the exit status immediately after executing the command because `$?` always represents the most recently executed command.

## 13. Check Cron System Logs

Application logs and system logs serve different purposes.

| Log Type | Purpose |
|----------|---------|
| Application Log | Records script execution and application errors |
| System Log | Records operating system and Cron service activities |

### 13.1 Ubuntu

Check the Cron service:

```bash
sudo systemctl status cron
```

Display Cron service logs:

```bash
sudo journalctl -u cron
```

Display the latest twenty entries:

```bash
sudo journalctl -u cron -n 20
```

Display today's entries:

```bash
sudo journalctl -u cron --since today
```

Monitor Cron service logs in real time:

```bash
sudo journalctl -u cron -f
```

On systems where syslog is available:

```bash
sudo grep CRON /var/log/syslog
```

### 13.2 macOS

Check the Cron service configuration:

```bash
sudo launchctl print system/com.vix.cron
```

Check the Cron process:

```bash
pgrep -lf cron
```

Search the macOS unified logging system:

```bash
sudo log show --last 1h \
    --predicate 'process == "cron"'
```

Monitor available Cron-related system log messages:

```bash
sudo log stream \
    --predicate 'process == "cron"'
```

> [!NOTE]
> System log availability and detail may vary depending on the operating system version and logging configuration.
>
> Explicit application logging through crontab remains the recommended approach for this lab.

## 14. Troubleshooting Methodology

Troubleshooting should follow a systematic process rather than randomly changing configurations.

```mermaid
flowchart TD
    A[Cron Job Problem] --> B[Check Crontab Configuration]
    B --> C{Configuration Correct?}

    C -->|No| D[Correct Crontab]
    C -->|Yes| E[Check Cron Service]

    E --> F{Service Available?}

    F -->|No| G[Resolve Service Problem]
    F -->|Yes| H[Execute Script Manually]

    H --> I{Script Successful?}

    I -->|No| J[Check Error Messages]
    J --> K[Check Paths and Permissions]
    K --> L[Check Dependencies and Network]
    L --> H

    I -->|Yes| M[Check Cron Environment]
    M --> N[Check Execution Logs]
    N --> O[Verify Scheduled Execution]

    D --> B
    G --> E

    O --> P{Problem Resolved?}
    P -->|Yes| Q[Document the Solution]
    P -->|No| N

    classDef success fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef error fill:#fee2e2,stroke:#dc2626,color:#991b1b

    class Q success
    class A,J error
```

**Figure 2: Cron Job Troubleshooting Workflow**

### Recommended Troubleshooting Sequence

1. Check the Cron Job configuration.
2. Check the Cron service.
3. Execute the script manually.
4. Check script syntax.
5. Check file paths.
6. Check file permissions.
7. Check environment variables.
8. Check software dependencies.
9. Check network connectivity.
10. Analyze execution logs.
11. Verify scheduled execution.
12. Document the solution.

## 15. Common Cron Job Problems and Solutions

### Problem 1: Cron Job Is Not Configured

Check the current configuration:

```bash
crontab -l
```

Add or correct the Cron Job:

```bash
crontab -e
```

### Problem 2: Incorrect Cron Expression

Incorrect example:

```text
60 * * * *
```

The minute field must be between 0 and 59.

Correct example for hourly execution:

```text
0 * * * *
```

### Problem 3: Incorrect Executable Path

Example error:

```text
rsync: command not found
```

Check the executable path:

```bash
which rsync
```

Use the correct absolute path in the script.

### Problem 4: Permission Denied

Check file permissions:

```bash
ls -l ~/cron-demo/backup.sh
```

Grant execution permission:

```bash
chmod +x ~/cron-demo/backup.sh
```

Also verify that the user has permission to access the source and destination directories.

### Problem 5: Shell Script Syntax Error

Check script syntax:

```bash
/bin/bash -n ~/cron-demo/backup.sh
```

Execute the script in debugging mode:

```bash
/bin/bash -x ~/cron-demo/backup.sh
```

> [!CAUTION]
> Debugging mode may display sensitive variable values. Avoid using it on scripts containing passwords, tokens, or other credentials.

### Problem 6: Incorrect Working Directory

Cron may execute a script from a different working directory than the interactive Terminal.

Avoid relying on relative paths.

Less reliable:

```bash
rsync -av source/ backup/
```

Recommended:

```bash
/usr/bin/rsync -av \
    "$HOME/cron-demo/source/" \
    "$HOME/cron-demo/backup/"
```

### Problem 7: Insufficient Disk Space

Check available disk space:

```bash
df -h
```

Check the size of the lab directory:

```bash
du -sh ~/cron-demo/
```

Check the size of log files:

```bash
du -sh ~/cron-demo/logs/
```

### Problem 8: Incorrect System Time

Check the current system time:

```bash
date
```

On Ubuntu:

```bash
timedatectl
```

On macOS:

```bash
sudo systemsetup -gettimezone
```

Ensure that the server time zone matches the intended execution schedule.

### Problem 9: SSH Authentication Failure

Test non-interactive SSH authentication:

```bash
ssh -o BatchMode=yes cron-backup-server "hostname"
```

Enable verbose SSH output:

```bash
ssh -v cron-backup-server
```

Check the SSH private key permissions:

```bash
chmod 600 ~/.ssh/cron_lab_ed25519
```

### Problem 10: Remote Server Unreachable

Check network connectivity:

```bash
ping -c 4 192.168.1.20
```

Check the SSH port:

```bash
nc -vz 192.168.1.20 22
```

Replace the example IP address with the actual backup server IP address.

### Problem 11: Computer Is Powered Off or Asleep

Cron generally does not execute missed tasks while the computer is powered off or asleep.

Ensure that the computer remains available during the scheduled execution time.

### Problem 12: macOS Privacy Restrictions

macOS may restrict access to protected directories such as Desktop, Documents, and Downloads.

If the script reports `Operation not permitted`, check the relevant permissions under:

```text
System Settings
└── Privacy & Security
```

For this lab, use the `~/cron-demo/` directory instead of protected folders.

## 16. Understanding the Cron Environment

Cron Jobs may have a different execution environment from an interactive Terminal session.

Environment differences may include:

- PATH.
- Shell.
- Working directory.
- Environment variables.
- Authentication agents.

### Step 1: Check the Interactive PATH

```bash
echo "$PATH"
```

### Step 2: Record the Cron Environment

Add the following temporary entry to crontab:

```bash
* * * * * /usr/bin/env > "$HOME/cron-demo/logs/cron-env.log"
```

### Step 3: Wait for Execution

Wait until the next scheduled minute.

### Step 4: Display Selected Environment Variables

```bash
grep -E '^(HOME|PATH|SHELL|USER|LOGNAME)=' \
    ~/cron-demo/logs/cron-env.log
```

Example output:

```text
HOME=/home/student
LOGNAME=student
PATH=/usr/bin:/bin
SHELL=/bin/sh
```

The actual values may vary.

### Step 5: Compare Both Environments

Observe the differences between the interactive Terminal and Cron environment.

### Step 6: Remove the Temporary Cron Job

```bash
crontab -e
```

Remove the environment-testing entry.

Remove the temporary environment log:

```bash
rm ~/cron-demo/logs/cron-env.log
```

> [!IMPORTANT]
> Use absolute executable paths and explicitly configure required environment variables when developing automation scripts.
>
> Environment logs may contain sensitive information. Do not upload them to public repositories.

## 17. Daily Log Files

A single log file may become very large when Cron Jobs execute frequently.

One simple approach is to create a separate log file for each day.

### Step 1: Open Crontab

```bash
EDITOR=nano crontab -e
```

### Step 2: Replace the Existing Backup Entry

```bash
* * * * * /bin/bash "$HOME/cron-demo/backup.sh" >> "$HOME/cron-demo/logs/backup-$(date +\%Y-\%m-\%d).log" 2>&1
```

### Step 3: Verify the Generated Log Files

Wait until the next scheduled minute.

```bash
ls -lh ~/cron-demo/logs/
```

Example output:

```text
backup-2026-12-08.log
backup-2026-12-09.log
backup-2026-12-10.log
```

A new daily log file will be created when the task executes on a different date.

### Step 4: Display Today's Log

Execute the following command in Terminal:

```bash
cat ~/cron-demo/logs/backup-$(date +%Y-%m-%d).log
```

### Step 5: Monitor Today's Log

```bash
tail -f ~/cron-demo/logs/backup-$(date +%Y-%m-%d).log
```

> [!IMPORTANT]
> The percent character has a special meaning inside crontab.
>
> Use `\%` inside crontab when a literal percent character is required.
>
> Inside a normal shell script or Terminal command, the percent character does not require this escaping.

## 18. Log Management and Retention

Log retention defines how long log files should be stored.

Without a retention policy, log files may consume excessive disk space.

### Example Retention Policy

| Log Type | Retention Period |
|----------|------------------|
| Development Logs | 7 days |
| Testing Logs | 14 days |
| Backup Logs | 30 days |
| Production Logs | 90 days |
| Audit Logs | According to organizational policy |

These retention periods are examples and should be adjusted according to operational and compliance requirements.

### Step 1: Check Log Directory Size

```bash
du -sh ~/cron-demo/logs/
```

### Step 2: Find Old Daily Backup Logs

```bash
find ~/cron-demo/logs/ -type f \
    -name "backup-*.log" -mtime +30 -print
```

This command lists matching log files whose modification age exceeds the specified threshold.

### Step 3: Remove Old Daily Backup Logs

Only after reviewing the previous output:

```bash
find ~/cron-demo/logs/ -type f \
    -name "backup-*.log" -mtime +30 -delete
```

### Step 4: Automate Log Cleanup

Open crontab:

```bash
EDITOR=nano crontab -e
```

Add the following entry:

```bash
0 3 * * * /usr/bin/find "$HOME/cron-demo/logs/" -type f -name "backup-*.log" -mtime +30 -delete
```

This Cron Job checks for old daily backup logs every day at 3:00 AM.

> [!CAUTION]
> Always use `-print` to preview matching files before using `-delete`.
>
> Verify the directory path, filename pattern, and retention period carefully.
>
> Do not delete audit logs or production logs without an approved retention policy.

## 19. Introduction to Log Rotation

Log rotation is the process of managing log files by periodically archiving, renaming, compressing, or removing old logs.

```mermaid
flowchart LR
    A[Active Log] --> B[Rotate Log]
    B --> C[Archived Log]
    C --> D[Compress Log]
    D --> E{Retention Expired?}
    E -->|No| F[Keep Archive]
    E -->|Yes| G[Remove Archive]
```

### Example Log Rotation

```text
backup.log
backup.log.1
backup.log.2.gz
backup.log.3.gz
backup.log.4.gz
```

### Common Log Management Approaches

| Approach | Description |
|----------|-------------|
| Daily Log Files | Creates a separate log file each day |
| Size-Based Rotation | Rotates logs when a size threshold is reached |
| Time-Based Rotation | Rotates logs at scheduled intervals |
| Compression | Reduces the size of archived logs |
| Retention Policy | Removes logs after an approved retention period |

### Common Log Rotation Tools

| Operating System | Tool |
|------------------|------|
| Ubuntu / Linux | logrotate |
| macOS | newsyslog |
| Linux / macOS | Custom Shell Script |

For this lab, daily log files and scheduled cleanup provide a simple introduction to log management.

Production environments should consider dedicated log rotation and centralized logging tools.

## 20. Prevent Overlapping Cron Jobs

A Cron Job may start a new execution before the previous execution has completed.

For example, a backup is scheduled every minute but requires three minutes to complete.

```mermaid
flowchart TD
    A["10:00 - Backup 1 Started"]
    B["10:01 - Backup 2 Started"]
    C["10:02 - Backup 3 Started"]
    D[Overlapping Backup Processes]
    E[Resource Contention]

    A --> D
    B --> D
    C --> D
    D --> E
```

### Potential Problems

- Increased CPU utilization.
- Increased memory utilization.
- Network congestion.
- Duplicate backup processes.
- Conflicting file operations.
- Reduced system performance.

### Using flock on Ubuntu

Linux provides the `flock` command to prevent overlapping executions.

Check availability:

```bash
which flock
```

Example Cron Job:

```bash
* * * * * /usr/bin/flock -n "$HOME/cron-demo/backup.lock" /bin/bash "$HOME/cron-demo/backup.sh" >> "$HOME/cron-demo/logs/backup.log" 2>&1
```

### Understanding flock

| Component | Description |
|-----------|-------------|
| `flock` | Acquires a file lock |
| `-n` | Does not wait if the lock is already held |
| `backup.lock` | Lock file used to coordinate executions |
| `backup.sh` | Script executed after acquiring the lock |

If the previous backup is still running, the new execution will be skipped.

### Execution Workflow

```mermaid
flowchart TD
    A[Cron Job Triggered] --> B{Lock Available?}
    B -->|Yes| C[Acquire Lock]
    C --> D[Execute Backup]
    D --> E[Release Lock]
    B -->|No| F[Skip Execution]
```

> [!NOTE]
> The `flock` command is commonly available on Linux but is not included by default in macOS.
>
> On macOS, use an appropriate locking mechanism or a scheduling interval that reduces the likelihood of overlapping executions.
>
> A longer scheduling interval alone does not guarantee that overlapping executions cannot occur.

## 21. Monitor Remote Backup Logs

This section continues the remote backup exercise from Module 06.

### Step 1: Verify the Remote Backup Script

```bash
ls -l ~/cron-demo/remote-backup.sh
```

### Step 2: Test SSH Connectivity

```bash
ssh cron-backup-server "hostname"
```

### Step 3: Configure Remote Backup Logging

Open crontab:

```bash
EDITOR=nano crontab -e
```

Add or replace the remote backup entry:

```bash
*/5 * * * * /bin/bash "$HOME/cron-demo/remote-backup.sh" >> "$HOME/cron-demo/logs/remote-backup.log" 2>&1
```

### Step 4: Monitor Remote Backup Logs

```bash
tail -f ~/cron-demo/logs/remote-backup.log
```

Run this command after the first scheduled execution has created the log file.

### Step 5: Search for Remote Backup Errors

```bash
grep "ERROR" ~/cron-demo/logs/remote-backup.log
```

### Step 6: Search for Successful Remote Backups

```bash
grep "SUCCESS" ~/cron-demo/logs/remote-backup.log
```

### Step 7: Verify Remote Files

```bash
ssh cron-backup-server "ls -lh ~/cron-demo/backup/"
```

### Step 8: Check Remote Disk Space

```bash
ssh cron-backup-server "df -h"
```

### Step 9: Check Remote Backup Directory Size

```bash
ssh cron-backup-server "du -sh ~/cron-demo/backup/"
```

> [!IMPORTANT]
> A successful execution log should be supported by verification of the actual backup files.
>
> Successful file synchronization does not guarantee that all data can be restored correctly.

## 22. Final Lab Directory Structure

After completing this module, the lab directory may contain the following files:

```text
cron-demo/
├── source/
│   ├── student.txt
│   ├── course.txt
│   ├── remote-test.txt
│   └── log-test.txt
│
├── backup/
│   ├── student.txt
│   ├── course.txt
│   └── log-test.txt
│
├── logs/
│   ├── test.log
│   ├── error.log
│   ├── combined.log
│   ├── backup.log
│   ├── backup-2026-12-08.log
│   └── remote-backup.log
│
├── hello.sh
├── backup.sh
├── remote-backup.sh
├── backup.lock
├── backup.log
└── remote-backup.log
```

The actual files will depend on the exercises completed and the operating system used.

## 23. Practical Exercise

Complete the following tasks independently.

| Task | Requirement |
|------|-------------|
| 1 | Create a dedicated log directory. |
| 2 | Modify `backup.sh` to include timestamps. |
| 3 | Implement INFO, SUCCESS, and ERROR log messages. |
| 4 | Record the backup execution duration. |
| 5 | Schedule the backup script every minute. |
| 6 | Record output and errors in a log file. |
| 7 | Monitor the log file in real time. |
| 8 | Simulate a missing source directory. |
| 9 | Identify the error message and exit status. |
| 10 | Restore the source directory and verify recovery. |
| 11 | Count successful and failed backup executions. |
| 12 | Configure daily log files. |
| 13 | Configure a 30-day log retention policy. |
| 14 | Verify remote backup logs. |
| 15 | Document the troubleshooting process. |

### Troubleshooting Report

Students should prepare a simple troubleshooting report using the following format.

| Item | Description |
|------|-------------|
| Problem | Describe the identified problem |
| Error Message | Record the actual error message |
| Root Cause | Explain the cause of the problem |
| Diagnostic Command | List the commands used |
| Solution | Explain how the problem was resolved |
| Verification | Provide evidence of successful execution |
| Preventive Action | Explain how similar problems can be prevented |

### Example Troubleshooting Report

| Item | Description |
|------|-------------|
| Problem | Backup script failed |
| Error Message | Source directory does not exist |
| Root Cause | Incorrect source directory path |
| Diagnostic Command | `ls -ld ~/cron-demo/source/` |
| Solution | Restore the correct source directory |
| Verification | Exit status 0 and successful backup log |
| Preventive Action | Validate directories before execution |

## 24. Review Questions

1. What is logging?
2. Why is logging important for Cron Jobs?
3. What is the difference between standard output and standard error?
4. What is the difference between `>` and `>>`?
5. What is the purpose of `2>&1`?
6. How can you monitor a log file in real time?
7. How can you search for error messages in a log file?
8. What does an exit status of zero indicate?
9. Why should absolute paths be used in Cron Jobs?
10. What is the difference between application logs and system logs?
11. What is log rotation?
12. What is a log retention policy?
13. Why should overlapping Cron Jobs be avoided?
14. What is the purpose of the `flock` command?
15. How can you troubleshoot an SSH authentication failure?
16. Why should backup restoration be tested regularly?

## 25. Best Practices

- Record execution timestamps.
- Use meaningful log messages.
- Include execution status and duration.
- Capture standard output and standard error.
- Use a dedicated log directory.
- Use absolute executable paths.
- Validate source and destination directories.
- Test shell scripts before scheduling them.
- Monitor successful and failed executions.
- Configure appropriate log retention policies.
- Prevent overlapping backup processes.
- Monitor available disk space.
- Protect log files from unauthorized access.
- Avoid recording passwords, tokens, and private keys.
- Document problems and troubleshooting solutions.
- Verify backup files and perform restoration tests.

## 26. Summary

In this module, you have learned:

- The importance of logging in automation.
- Standard output and standard error.
- Output redirection.
- Structured logging using shell scripts.
- Log monitoring and analysis.
- Exit status and error handling.
- Cron system logs.
- Systematic troubleshooting.
- Cron environment configuration.
- Daily log files.
- Log management and retention.
- Log rotation.
- Prevention of overlapping Cron Jobs.
- Remote backup monitoring.

Logging and troubleshooting are essential components of reliable automation, system administration, and DevOps practices.

In the next module, you will apply the knowledge acquired throughout this lab to automate PostgreSQL database backup using Cron Job, Bash Shell Script, pg_dump, rsync, and SSH.

> [!IMPORTANT]
> Disable temporary Cron Jobs after completing this lab exercise.
>
> Retain the lab directories, shell scripts, SSH configuration, and relevant log files for Module 08.

## 27. Additional References

| Resource | Description |
|----------|-------------|
| [GNU Bash Reference Manual](https://www.gnu.org/software/bash/manual/bash.html) | Official documentation for Bash scripting and output redirection. |
| [GNU Coreutils Manual](https://www.gnu.org/software/coreutils/manual/coreutils.html) | Documentation for commands such as cat, tail, head, date, and chmod. |
| [GNU Grep Manual](https://www.gnu.org/software/grep/manual/grep.html) | Reference for searching and analyzing text files. |
| [GNU Findutils Manual](https://www.gnu.org/software/findutils/manual/html_mono/find.html) | Documentation for finding and managing files. |
| [Linux Crontab Manual](https://man7.org/linux/man-pages/man5/crontab.5.html) | Technical reference for Cron Job configuration. |
| [Journalctl Manual](https://man7.org/linux/man-pages/man1/journalctl.1.html) | Reference for viewing Linux system logs. |
| [Logrotate Manual](https://man7.org/linux/man-pages/man8/logrotate.8.html) | Reference for managing and rotating log files. |
| [Flock Manual](https://man7.org/linux/man-pages/man1/flock.1.html) | Reference for file locking and preventing overlapping processes. |
| [Official rsync Manual](https://download.samba.org/pub/rsync/rsync.1) | Documentation for rsync options and exit codes. |
| [ShellCheck](https://www.shellcheck.net/) | Online tool for identifying shell script problems. |
| [macOS Log Manual](https://keith.github.io/xcode-man-pages/log.1.html) | Reference for the macOS unified logging system. |
