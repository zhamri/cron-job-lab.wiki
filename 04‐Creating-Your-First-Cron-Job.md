# Module 04: Creating Your First Cron Job

## 1. Learning Objectives

By the end of this module, students should be able to:

- Create a Cron Job using crontab.
- Schedule automated file synchronization.
- Verify Cron Job execution.
- Modify an existing Cron Job.
- Disable and remove a Cron Job.
- Identify common Cron Job execution problems.

## 2. Introduction

In Module 03, we performed file synchronization manually using the following command:

```bash
rsync -av ~/cron-demo/source/ ~/cron-demo/backup/
```

However, this command must be executed manually whenever files are created or modified.

In this module, we will use a Cron Job to execute the command automatically every minute.

### Manual File Synchronization

```mermaid
flowchart LR
    A[User] -->|Execute manually| B[rsync]
    B --> C[File Synchronization]
```

### Automated File Synchronization

```mermaid
flowchart LR
    A[Cron Job] -->|Every minute| B[rsync]
    B --> C[File Synchronization]
```

Once the Cron Job has been configured, file synchronization can be performed automatically without manual intervention.

## 3. Lab Architecture

We will continue using the directories created in Module 03.

```mermaid
flowchart TD
    A[Cron Service] -->|Every minute| B[rsync Command]
    C[Source Directory] --> B
    B --> D[Backup Directory]
```

| Component | Description |
|-----------|-------------|
| Cron Service | Executes scheduled tasks |
| Cron Expression | Defines the execution schedule |
| rsync | Synchronizes files |
| Source Directory | `~/cron-demo/source/` |
| Backup Directory | `~/cron-demo/backup/` |
| Execution Interval | Every minute |

## 4. Prepare the Lab Environment

### Step 1: Verify the Existing Directories

Open Terminal and execute:

```bash
ls -l ~/cron-demo/
```

Expected directories:

```text
source
backup
```

If the directories do not exist, create them:

```bash
mkdir -p ~/cron-demo/source
mkdir -p ~/cron-demo/backup
```

### Step 2: Check the Source Directory

```bash
ls -l ~/cron-demo/source/
```

### Step 3: Check the Backup Directory

```bash
ls -l ~/cron-demo/backup/
```

Both directories may contain files created in Module 03.

### Step 4: Identify the rsync Executable

```bash
which rsync
```

Example output:

```text
/usr/bin/rsync
```

> [!IMPORTANT]
> The executable path may vary depending on your operating system and installation method. Use the actual path returned by the `which rsync` command when configuring your Cron Job.

### Step 5: Identify Your Home Directory

```bash
echo $HOME
```

Example output on Ubuntu:

```text
/home/student
```

Example output on macOS:

```text
/Users/student
```

## 5. Create Your First Cron Job

### Step 1: Open Crontab

Execute the following command:

```bash
crontab -e
```

If this is your first time using crontab on Ubuntu, you may be asked to select a text editor.

Select `nano` if it is available.

Alternatively, you can open crontab directly using nano on Ubuntu or macOS:

```bash
EDITOR=nano crontab -e
```

### Step 2: Add the Cron Job

Add the following line:

```bash
* * * * * /usr/bin/rsync -av "$HOME/cron-demo/source/" "$HOME/cron-demo/backup/"
```

This Cron Job synchronizes files from the source directory to the backup directory every minute.

### Understanding the Command

| Component | Description |
|-----------|-------------|
| `* * * * *` | Execute every minute |
| `/usr/bin/rsync` | Absolute path to the rsync executable |
| `-a` | Archive mode |
| `-v` | Verbose mode |
| `$HOME/cron-demo/source/` | Source directory |
| `$HOME/cron-demo/backup/` | Destination directory |

> [!NOTE]
> Cron normally provides the HOME environment variable for the current user. Using `$HOME` allows the same command to work on both Ubuntu and macOS.

### Step 3: Save the Crontab

If you are using nano:

1. Press `Ctrl + O` to save.
2. Press `Enter` to confirm.
3. Press `Ctrl + X` to exit.

If you are using vi:

1. Press `i` to enter insert mode before adding the command.
2. Press `Esc`.
3. Type `:wq`.
4. Press `Enter`.

## 6. Verify the Cron Job

Display the current Cron Job configuration:

```bash
crontab -l
```

Expected output:

```bash
* * * * * /usr/bin/rsync -av "$HOME/cron-demo/source/" "$HOME/cron-demo/backup/"
```

If the command appears in the output, the Cron Job has been installed.

However, this does not necessarily mean that the scheduled command has executed successfully.

The next section will verify its actual execution.

## 7. Test Automated File Synchronization

### Step 1: Create a New File

Create a new file inside the source directory:

```bash
echo "My First Cron Job" > ~/cron-demo/source/cron-test.txt
```

### Step 2: Verify the Source File

```bash
ls -l ~/cron-demo/source/cron-test.txt
```

### Step 3: Wait for Cron Job Execution

Wait until the next minute, allowing sufficient time for the synchronization to complete.

Do not execute rsync manually.

### Step 4: Check the Backup Directory

```bash
ls -l ~/cron-demo/backup/cron-test.txt
```

Expected result:

```text
cron-test.txt
```

### Step 5: Verify the File Contents

```bash
cat ~/cron-demo/backup/cron-test.txt
```

Expected output:

```text
My First Cron Job
```

If the file exists in the backup directory with the correct contents, the Cron Job has executed successfully.

```mermaid
flowchart LR
    A[Create cron-test.txt] --> B[Source Directory]
    B -->|Cron Job + rsync| C[Backup Directory]
    C --> D[Verify File]
```

## 8. Test Automatic File Updates

Cron Jobs can also synchronize modified files automatically.

### Step 1: Modify the Source File

```bash
echo "Cron Job is working successfully" >> ~/cron-demo/source/cron-test.txt
```

### Step 2: Wait for the Next Execution

Wait approximately one minute.

### Step 3: Verify the Backup File

```bash
cat ~/cron-demo/backup/cron-test.txt
```

Expected output:

```text
My First Cron Job
Cron Job is working successfully
```

This demonstrates that new and modified files can be synchronized automatically.

## 9. Modify the Cron Job Schedule

The current Cron Job executes every minute.

To change the execution interval, open crontab:

```bash
crontab -e
```

Replace the existing Cron Job with one of the following examples.

### Example 1: Every Five Minutes

```bash
*/5 * * * * /usr/bin/rsync -av "$HOME/cron-demo/source/" "$HOME/cron-demo/backup/"
```

### Example 2: Every Ten Minutes

```bash
*/10 * * * * /usr/bin/rsync -av "$HOME/cron-demo/source/" "$HOME/cron-demo/backup/"
```

### Example 3: Every Hour

```bash
0 * * * * /usr/bin/rsync -av "$HOME/cron-demo/source/" "$HOME/cron-demo/backup/"
```

### Example 4: Every Day at 2:00 AM

```bash
0 2 * * * /usr/bin/rsync -av "$HOME/cron-demo/source/" "$HOME/cron-demo/backup/"
```

### Schedule Comparison

| Cron Expression | Execution Schedule |
|-----------------|--------------------|
| `* * * * *` | Every minute |
| `*/5 * * * *` | Every five minutes |
| `*/10 * * * *` | Every ten minutes |
| `0 * * * *` | Every hour |
| `0 2 * * *` | Every day at 2:00 AM |

> [!IMPORTANT]
> Replace the existing Cron Job instead of adding multiple entries that perform the same synchronization task.

## 10. Disable a Cron Job

A Cron Job can be temporarily disabled without removing its configuration.

Open crontab:

```bash
crontab -e
```

Add a `#` character at the beginning of the Cron Job:

```bash
# * * * * * /usr/bin/rsync -av "$HOME/cron-demo/source/" "$HOME/cron-demo/backup/"
```

The Cron Job is now disabled.

To enable it again, remove the `#` character.

### Enabled Cron Job

```bash
* * * * * /usr/bin/rsync -av "$HOME/cron-demo/source/" "$HOME/cron-demo/backup/"
```

### Disabled Cron Job

```bash
# * * * * * /usr/bin/rsync -av "$HOME/cron-demo/source/" "$HOME/cron-demo/backup/"
```

## 11. Remove a Cron Job

### Remove a Specific Cron Job

Open crontab:

```bash
crontab -e
```

Delete the corresponding Cron Job entry, then save and exit.

### Remove All Cron Jobs

```bash
crontab -r
```

> [!CAUTION]
> The `crontab -r` command removes all Cron Jobs belonging to the current user. To remove only a specific Cron Job, use `crontab -e` instead.

## 12. Basic Troubleshooting

If the Cron Job does not execute successfully, perform the following checks.

### 12.1 Check the Cron Job Configuration

```bash
crontab -l
```

Ensure that the Cron Expression and command are correct.

### 12.2 Check the rsync Executable

```bash
which rsync
```

Ensure that the executable path matches the path specified in crontab.

### 12.3 Check the Cron Service on Ubuntu

```bash
sudo systemctl status cron
```

If the service is not running:

```bash
sudo systemctl start cron
```

Enable the service to start automatically during system boot:

```bash
sudo systemctl enable cron
```

### 12.4 Check the Cron Service on macOS

```bash
sudo launchctl print system/com.vix.cron
```

Alternatively, check the Cron process:

```bash
pgrep -lf cron
```

The Cron process may not be running continuously when no scheduled tasks are configured.

### 12.5 Test the Command Manually

```bash
/usr/bin/rsync -av "$HOME/cron-demo/source/" "$HOME/cron-demo/backup/"
```

If the command fails during manual execution, resolve the problem before scheduling it.

### 12.6 Check the System Time

```bash
date
```

Cron Jobs normally execute according to the system time zone.

### 12.7 Record Execution Output

Temporarily replace the existing Cron Job with the following entry:

```bash
* * * * * /usr/bin/rsync -av "$HOME/cron-demo/source/" "$HOME/cron-demo/backup/" >> "$HOME/cron-demo/backup.log" 2>&1
```

Wait approximately one minute and check the log:

```bash
cat ~/cron-demo/backup.log
```

The log file may contain execution information or error messages.

Detailed logging and troubleshooting will be covered in Module 07.

> [!NOTE]
> Ensure that your computer is powered on and awake during the scheduled execution time. Cron generally does not execute missed tasks while the computer is switched off or asleep.

## 13. Practical Exercise

Complete the following tasks independently.

| Task | Requirement |
|------|-------------|
| 1 | Create a Cron Job that synchronizes files every minute. |
| 2 | Create a file named `assignment.txt` in the source directory. |
| 3 | Verify that the file is automatically copied to the backup directory. |
| 4 | Modify the contents of `assignment.txt`. |
| 5 | Verify that the backup file is automatically updated. |
| 6 | Change the Cron Job schedule to every five minutes. |
| 7 | Display the updated Cron Job configuration. |
| 8 | Temporarily disable the Cron Job. |
| 9 | Enable the Cron Job again. |
| 10 | Verify that the Cron Job executes successfully. |

## 14. Review Questions

1. What is the purpose of the `crontab -e` command?
2. What is the purpose of the `crontab -l` command?
3. Why should absolute executable paths be used in Cron Jobs?
4. How can you verify that a Cron Job has executed successfully?
5. How can you temporarily disable a Cron Job?
6. What is the difference between `crontab -e` and `crontab -r`?
7. What happens if the computer is switched off during the scheduled execution time?
8. Write a Cron Job that synchronizes files every ten minutes.
9. Write a Cron Job that synchronizes files every day at 3:00 AM.
10. What are the advantages of automated file synchronization?

## 15. Summary

In this module, you have learned:

- How to create a Cron Job.
- How to automate file synchronization using rsync.
- How to verify scheduled task execution.
- How to synchronize new and modified files automatically.
- How to modify Cron Job schedules.
- How to disable and remove Cron Jobs.
- How to perform basic troubleshooting.

The file synchronization process can now be executed automatically according to a predefined schedule.

In the next module, you will learn how to organize automation commands using shell scripts.

> [!IMPORTANT]
> Before proceeding to Module 05, disable the Cron Job created in this module to avoid duplicate scheduled tasks.
>
> Do not delete the `cron-demo` directory because it will be reused in the next module.

## 16. Additional References

| Resource | Description |
|----------|-------------|
| [Ubuntu Cron How-To](https://help.ubuntu.com/community/CronHowto) | Guide to creating and managing Cron Jobs in Ubuntu. |
| [Linux Crontab Manual](https://man7.org/linux/man-pages/man1/crontab.1.html) | Technical reference for crontab commands. |
| [Cron Expression Manual](https://man7.org/linux/man-pages/man5/crontab.5.html) | Reference for Cron Job configuration and scheduling syntax. |
| [macOS Crontab Manual](https://keith.github.io/xcode-man-pages/crontab.1.html) | Reference for managing Cron Jobs on macOS. |
| [Official rsync Website](https://rsync.samba.org/) | Official documentation for rsync. |
| [Crontab Guru](https://crontab.guru/) | Interactive tool for constructing and interpreting Cron Expressions. |
| [Apple Developer – Scheduling Timed Jobs](https://developer.apple.com/library/archive/documentation/MacOSX/Conceptual/BPSystemStartup/Chapters/ScheduledJobs.html) | Documentation on scheduled tasks in macOS. |
