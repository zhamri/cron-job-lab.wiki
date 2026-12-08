# Module 03: File Synchronization Using rsync

## 1. Learning Objectives

By the end of this module, students should be able to:

- Explain the concept of file synchronization.
- Understand the purpose of rsync.
- Create source and destination directories.
- Perform file synchronization using rsync.
- Understand common rsync options.
- Verify file synchronization results.

## 2. What is rsync?

**rsync (Remote Synchronization)** is a command-line utility used to copy and synchronize files and directories efficiently.

It can be used to synchronize files between:

- Two directories on the same computer.
- Two different storage devices.
- A local computer and a remote server.
- Two remote locations using an appropriate execution host.

Unlike basic file copying, rsync can identify differences between source and destination files and avoid transferring unchanged files.

## 3. cp vs rsync

Both `cp` and `rsync` can be used to copy files.

However, rsync provides additional features that make it suitable for file synchronization and automated backup.

| Feature | cp | rsync |
|---------|----|-------|
| Copy files | Yes | Yes |
| Copy directories | Yes | Yes |
| Skip unchanged files | Limited | Yes |
| Incremental transfer | No | Yes |
| Remote file transfer | No | Yes |
| Compression during transfer | No | Yes |
| Dry run simulation | No | Yes |
| Automated backup | Supported | Highly suitable |

## 4. How Does rsync Work?

In this module, we will synchronize files between two directories on the same computer.

```mermaid
flowchart LR
    A["Source Directory"] -->|rsync| B["Backup Directory"]
```

The synchronization process consists of the following steps:

1. rsync examines the source directory.
2. rsync compares source and destination files.
3. New or modified files are transferred.
4. Unchanged files are skipped.
5. The destination directory is updated.

By default, rsync normally uses file size and modification time to determine whether a file needs to be transferred.

## 5. Basic rsync Syntax

The general syntax is:

```bash
rsync [options] source destination
```

Example:

```bash
rsync -av source/ backup/
```

Where:

| Component | Description |
|-----------|-------------|
| `rsync` | File synchronization command |
| `-av` | Command options |
| `source/` | Source directory |
| `backup/` | Destination directory |

## 6. Common rsync Options

| Option | Description |
|--------|-------------|
| `-a` | Archive mode; copies directories recursively and preserves common file attributes |
| `-v` | Verbose mode; displays transfer information |
| `-z` | Compresses file data during transfer |
| `-h` | Displays file sizes in human-readable format |
| `-r` | Copies directories recursively |
| `-n` | Performs a dry run without making changes |
| `--progress` | Displays file transfer progress |
| `--delete` | Removes destination files that no longer exist in the source |

Example:

```bash
rsync -avh source/ backup/
```

> [!WARNING]
> Use the `--delete` option carefully because it may permanently remove files from the destination directory.

## 7. Hands-on Exercise: Local File Synchronization

### Step 1: Check rsync Availability

Open Terminal and execute:

```bash
which rsync
```

Example output:

```text
/usr/bin/rsync
```

Check the installed version:

```bash
rsync --version
```

If rsync is not installed on Ubuntu, execute:

```bash
sudo apt update
sudo apt install rsync
```

For macOS, rsync is normally available by default.

### Step 2: Create Two Directories

Create the source and backup directories.

```bash
mkdir -p ~/cron-demo/source
mkdir -p ~/cron-demo/backup
```

Directory structure:

```text
cron-demo/
├── source/
└── backup/
```

The purpose of each directory is:

| Directory | Purpose |
|-----------|---------|
| `source/` | Stores original files |
| `backup/` | Stores synchronized files |

### Step 3: Create Sample Files

Create three sample files inside the source directory.

```bash
echo "Student Information" > ~/cron-demo/source/student.txt

echo "Course Information" > ~/cron-demo/source/course.txt

echo "Academic Report" > ~/cron-demo/source/report.txt
```

Verify the files:

```bash
ls -l ~/cron-demo/source/
```

Expected files:

```text
student.txt
course.txt
report.txt
```

### Step 4: Check the Backup Directory

```bash
ls -l ~/cron-demo/backup/
```

The backup directory should currently be empty.

### Step 5: Perform File Synchronization

Execute the following command:

```bash
rsync -av ~/cron-demo/source/ ~/cron-demo/backup/
```

rsync will copy all files from the source directory to the backup directory.

### Step 6: Verify the Synchronization

```bash
ls -l ~/cron-demo/backup/
```

Expected files:

```text
student.txt
course.txt
report.txt
```

The directory structure should now be:

```text
cron-demo/
├── source/
│   ├── student.txt
│   ├── course.txt
│   └── report.txt
└── backup/
    ├── student.txt
    ├── course.txt
    └── report.txt
```

## 8. Understanding Incremental Synchronization

One of the main advantages of rsync is its ability to skip unchanged files.

### Step 1: Synchronize Again

Execute the same command without modifying any files.

```bash
rsync -av ~/cron-demo/source/ ~/cron-demo/backup/
```

Observe the output.

No file contents should need to be transferred because the files have not changed.

### Step 2: Create a New File

```bash
echo "Attendance Information" > ~/cron-demo/source/attendance.txt
```

### Step 3: Modify an Existing File

```bash
echo "Updated Student Information" >> ~/cron-demo/source/student.txt
```

### Step 4: Synchronize Again

```bash
rsync -av ~/cron-demo/source/ ~/cron-demo/backup/
```

The following files should be transferred:

```text
attendance.txt
student.txt
```

The unchanged files should be skipped.

```mermaid
flowchart LR
    subgraph A["Source Directory"]
        A1["student.txt - Modified"]
        A2["attendance.txt - New"]
        A3["course.txt - Unchanged"]
        A4["report.txt - Unchanged"]
    end

    subgraph B["Backup Directory"]
        B1["student.txt"]
        B2["attendance.txt"]
        B3["course.txt"]
        B4["report.txt"]
    end

    A1 -->|Transfer| B1
    A2 -->|Transfer| B2
    A3 -.->|Skip| B3
    A4 -.->|Skip| B4
```

### Step 5: Verify the Updated File

```bash
cat ~/cron-demo/backup/student.txt
```

Expected output:

```text
Student Information
Updated Student Information
```

## 9. Understanding the Trailing Slash

The trailing slash (`/`) in the source directory is important when using rsync.

### Example 1: With Trailing Slash

```bash
rsync -av ~/cron-demo/source/ ~/cron-demo/backup/
```

This command copies the contents of the source directory into the backup directory.

```text
backup/
├── student.txt
├── course.txt
├── report.txt
└── attendance.txt
```

### Example 2: Without Trailing Slash

```bash
rsync -av ~/cron-demo/source ~/cron-demo/backup/
```

This command copies the source directory itself into the backup directory.

```text
backup/
└── source/
    ├── student.txt
    ├── course.txt
    ├── report.txt
    └── attendance.txt
```

The second diagram shows the newly copied directory only. Existing files in the backup directory will remain.

### Comparison

| Source Path | Behaviour |
|-------------|-----------|
| `source/` | Copies the contents of the directory |
| `source` | Copies the directory itself |

> [!IMPORTANT]
> Throughout this lab, we will use a trailing slash to synchronize the contents of the source directory.

## 10. Performing a Dry Run

A dry run allows users to preview the synchronization process without making actual changes.

Create another sample file:

```bash
echo "Examination Information" > ~/cron-demo/source/exam.txt
```

Perform a dry run:

```bash
rsync -avn ~/cron-demo/source/ ~/cron-demo/backup/
```

The output should indicate that `exam.txt` would be transferred.

Check the backup directory:

```bash
ls ~/cron-demo/backup/
```

The `exam.txt` file should not exist in the backup directory yet.

Perform the actual synchronization:

```bash
rsync -av ~/cron-demo/source/ ~/cron-demo/backup/
```

Verify the result:

```bash
ls ~/cron-demo/backup/
```

The `exam.txt` file should now exist in the backup directory.

> [!TIP]
> Always perform a dry run before executing rsync commands that may affect important files.

## 11. Synchronization with File Deletion

By default, rsync does not delete destination files when the corresponding source files are removed.

### Step 1: Delete a Source File

```bash
rm ~/cron-demo/source/report.txt
```

### Step 2: Perform Normal Synchronization

```bash
rsync -av ~/cron-demo/source/ ~/cron-demo/backup/
```

Check the backup directory:

```bash
ls ~/cron-demo/backup/
```

The `report.txt` file should still exist in the backup directory.

### Step 3: Preview Synchronization with Deletion

```bash
rsync -avn --delete ~/cron-demo/source/ ~/cron-demo/backup/
```

Observe which files or directories would be deleted.

### Step 4: Perform Synchronization with Deletion

For this lab environment only, execute:

```bash
rsync -av --delete ~/cron-demo/source/ ~/cron-demo/backup/
```

Verify the result:

```bash
ls ~/cron-demo/backup/
```

The `report.txt` file should no longer exist in the backup directory.

### Comparison

| Command | Behaviour |
|---------|-----------|
| `rsync -av` | Copies new and modified files |
| `rsync -av --delete` | Copies new and modified files and removes destination files that no longer exist in the source |
| `rsync -avn --delete` | Previews synchronization and deletion without making changes |

> [!CAUTION]
> The `--delete` option is useful for directory mirroring but may not be suitable for backup purposes because deleted source files will also be removed from the destination.

## 12. Practical Exercise

Complete the following tasks independently.

| Task | Requirement |
|------|-------------|
| 1 | Create a file named `staff.txt` in the source directory. |
| 2 | Write sample staff information into the file. |
| 3 | Synchronize the source directory with the backup directory. |
| 4 | Verify that `staff.txt` exists in the backup directory. |
| 5 | Modify the contents of `staff.txt` in the source directory. |
| 6 | Perform another synchronization. |
| 7 | Verify the updated contents in the backup directory. |
| 8 | Create another file named `department.txt`. |
| 9 | Perform a dry run and observe the output. |
| 10 | Perform the actual synchronization and verify the result. |

## 13. Review Questions

1. What is rsync?
2. What is the difference between cp and rsync?
3. What is the purpose of the `-a` option?
4. What is the purpose of the `-v` option?
5. What is incremental synchronization?
6. What is the difference between `source/` and `source`?
7. What is the purpose of a dry run?
8. What is the purpose of the `--delete` option?
9. Why should the `--delete` option be used carefully?
10. Why is rsync suitable for automated file synchronization?

## 14. Summary

In this module, you have learned:

- The fundamental concept of file synchronization.
- The differences between cp and rsync.
- Basic rsync syntax and options.
- File synchronization between two local directories.
- Incremental synchronization.
- The importance of trailing slashes.
- Dry run simulation.
- Synchronization with file deletion.

Currently, the synchronization process must be executed manually.

In the next module, you will automate this process using Cron Jobs.

> [!IMPORTANT]
> Do not delete the `cron-demo` directory. The source and backup directories will be reused in Module 04 and Module 05.

## 15. Additional References

| Resource | Description |
|----------|-------------|
| [Official rsync Website](https://rsync.samba.org/) | Official website for the rsync utility. |
| [Official rsync Manual](https://download.samba.org/pub/rsync/rsync.1) | Comprehensive reference for rsync commands and options. |
| [Linux rsync Manual](https://man7.org/linux/man-pages/man1/rsync.1.html) | Technical documentation for rsync usage. |
| [DigitalOcean – How to Use Rsync](https://www.digitalocean.com/community/tutorials/how-to-use-rsync-to-sync-local-and-remote-directories) | Practical tutorial on local and remote file synchronization. |
| [ArchWiki – Rsync](https://wiki.archlinux.org/title/Rsync) | Additional examples and practical applications of rsync. |
