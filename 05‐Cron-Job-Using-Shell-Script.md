# Module 05: Cron Job Using Shell Script

## 1. Learning Objectives

By the end of this module, students should be able to:

- Explain the purpose of shell scripting.
- Create a basic Bash shell script.
- Understand variables and execution permissions.
- Execute a shell script manually.
- Schedule a shell script using Cron Job.
- Implement basic error handling and logging.
- Automate file synchronization using a shell script.

## 2. Introduction

In Module 04, we configured a Cron Job by placing the rsync command directly inside the crontab.

```bash
* * * * * /usr/bin/rsync -av "$HOME/cron-demo/source/" "$HOME/cron-demo/backup/"
```

This approach is suitable for simple tasks.

However, when an automation task involves multiple commands, variables, conditions, and error handling, placing all commands directly inside crontab becomes difficult to manage.

A better approach is to organize the commands inside a shell script and configure Cron to execute the script.

### Direct Command Approach

```mermaid
flowchart LR
    A[Cron Job] --> B[rsync Command]
    B --> C[File Synchronization]
```

### Shell Script Approach

```mermaid
flowchart LR
    A[Cron Job] --> B[backup.sh]
    B --> C[rsync Command]
    C --> D[File Synchronization]
```

The shell script approach separates task scheduling from task implementation.

## 3. What is a Shell Script?

A **Shell Script** is a text file containing a sequence of commands that can be executed by a shell.

Instead of entering multiple commands manually, users can execute a single script containing all the required commands.

A shell script commonly uses the `.sh` file extension.

Examples:

- `backup.sh`
- `deploy.sh`
- `monitor.sh`
- `cleanup.sh`
- `database-backup.sh`

### Common Applications

| Application | Example |
|-------------|---------|
| File Management | Copy, move, and synchronize files |
| Backup Automation | Back up files and databases |
| Server Maintenance | Remove temporary files |
| System Monitoring | Monitor server resources |
| Application Deployment | Deploy applications automatically |
| DevOps | Automate repetitive operational tasks |

## 4. Direct Command vs Shell Script

| Criteria | Direct Command | Shell Script |
|----------|----------------|--------------|
| Configuration | Inside crontab | Separate script file |
| Complexity | Suitable for simple tasks | Suitable for complex tasks |
| Multiple Commands | Difficult to manage | Easy to manage |
| Variables | Limited convenience | Easy to define |
| Error Handling | Difficult to maintain | Easy to implement |
| Logging | Basic | Customizable |
| Reusability | Limited | High |
| Maintainability | Lower for complex tasks | Higher |
| Testing | Test individual commands | Test the entire script |

## 5. Prepare the Lab Environment

We will continue using the directories created in Module 03 and Module 04.

### Step 1: Verify the Existing Directories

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

### Step 2: Check Bash Availability

```bash
which bash
```

Example output:

```text
/bin/bash
```

Check the Bash version:

```bash
bash --version
```

### Step 3: Check rsync Availability

```bash
which rsync
```

Example output:

```text
/usr/bin/rsync
```

> [!NOTE]
> The executable paths may vary depending on your operating system and installation method.

### Step 4: Disable the Previous Cron Job

Open crontab:

```bash
EDITOR=nano crontab -e
```

Disable the Cron Job created in Module 04 by adding `#` at the beginning of the corresponding line.

```bash
# * * * * * /usr/bin/rsync -av "$HOME/cron-demo/source/" "$HOME/cron-demo/backup/"
```

Save and exit.

> [!IMPORTANT]
> Disable the previous file synchronization Cron Job to avoid running duplicate scheduled tasks.

## 6. Create Your First Shell Script

Before creating a backup script, we will create a simple shell script to understand how shell scripting works.

### Step 1: Create a Script File

```bash
nano ~/cron-demo/hello.sh
```

### Step 2: Write the Script

```bash
#!/bin/bash

echo "Hello, Shell Script!"
echo "Welcome to Cron Job Lab"
```

Save and exit:

1. Press `Ctrl + O`.
2. Press `Enter`.
3. Press `Ctrl + X`.

### Step 3: Execute the Script Using Bash

```bash
/bin/bash ~/cron-demo/hello.sh
```

Expected output:

```text
Hello, Shell Script!
Welcome to Cron Job Lab
```

### Step 4: Grant Execution Permission

```bash
chmod +x ~/cron-demo/hello.sh
```

### Step 5: Execute the Script Directly

```bash
~/cron-demo/hello.sh
```

Expected output:

```text
Hello, Shell Script!
Welcome to Cron Job Lab
```

### Understanding the Script

| Component | Description |
|-----------|-------------|
| `#!/bin/bash` | Specifies Bash as the script interpreter |
| `echo` | Displays a message |
| `chmod +x` | Grants execution permission |
| `.sh` | Common shell script file extension |

The first line of the script is known as a **shebang**.

```bash
#!/bin/bash
```

It specifies the interpreter used when executing the script directly.

## 7. Understanding Variables

Variables allow values to be stored and reused inside a shell script.

Example:

```bash
#!/bin/bash

NAME="Student"
COURSE="Cron Job Lab"

echo "Name: $NAME"
echo "Course: $COURSE"
```

Expected output:

```text
Name: Student
Course: Cron Job Lab
```

### Variables for File Synchronization

```bash
SOURCE="$HOME/cron-demo/source/"
DESTINATION="$HOME/cron-demo/backup/"
```

The variables can then be used in the rsync command.

```bash
/usr/bin/rsync -av "$SOURCE" "$DESTINATION"
```

### Advantages of Variables

- Improve script readability.
- Reduce repeated values.
- Simplify configuration changes.
- Improve maintainability.
- Allow scripts to be reused.

> [!IMPORTANT]
> Do not include spaces around the equal sign when assigning a variable in Bash.

Incorrect:

```bash
SOURCE = "/data/"
```

Correct:

```bash
SOURCE="/data/"
```

## 8. Create a File Synchronization Script

### Step 1: Create the Backup Script

```bash
nano ~/cron-demo/backup.sh
```

### Step 2: Write the Script

```bash
#!/bin/bash

SOURCE="$HOME/cron-demo/source/"
DESTINATION="$HOME/cron-demo/backup/"

echo "Starting file synchronization..."

/usr/bin/rsync -av "$SOURCE" "$DESTINATION"
```

Save and exit.

If the rsync executable is located elsewhere, replace `/usr/bin/rsync` with the correct path.

### Step 3: Grant Execution Permission

```bash
chmod +x ~/cron-demo/backup.sh
```

### Step 4: Verify File Permissions

```bash
ls -l ~/cron-demo/backup.sh
```

Example output:

```text
-rwxr-xr-x  1 student  staff  180 Dec 8 10:00 backup.sh
```

The `x` character indicates execution permission.

### Step 5: Create a Sample File

```bash
echo "Shell Script Backup Test" > ~/cron-demo/source/script-test.txt
```

### Step 6: Execute the Backup Script

```bash
~/cron-demo/backup.sh
```

Example output:

```text
Starting file synchronization...
sending incremental file list
script-test.txt
```

The actual rsync output may vary depending on the installed version.

### Step 7: Verify the Result

```bash
cat ~/cron-demo/backup/script-test.txt
```

Expected output:

```text
Shell Script Backup Test
```

The file synchronization script is now working successfully.

## 9. Schedule the Shell Script Using Cron Job

### Step 1: Open Crontab

```bash
EDITOR=nano crontab -e
```

### Step 2: Add the Cron Job

```bash
* * * * * /bin/bash "$HOME/cron-demo/backup.sh"
```

This Cron Job executes the backup script every minute.

Save and exit.

### Step 3: Verify the Cron Job

```bash
crontab -l
```

Expected active entry:

```bash
* * * * * /bin/bash "$HOME/cron-demo/backup.sh"
```

### Execution Architecture

```mermaid
flowchart TD
    A[Cron Service] -->|Every minute| B[backup.sh]
    B --> C[rsync Command]
    D[Source Directory] --> C
    C --> E[Backup Directory]
```

| Component | Description |
|-----------|-------------|
| Cron Service | Executes scheduled tasks |
| Cron Expression | Defines the execution schedule |
| backup.sh | Contains automation commands |
| rsync | Performs file synchronization |
| Source Directory | Stores original files |
| Backup Directory | Stores synchronized files |

## 10. Test the Automated Shell Script

### Step 1: Create a New File

```bash
echo "Automated Shell Script Test" > ~/cron-demo/source/auto-test.txt
```

### Step 2: Wait for the Next Execution

Wait approximately one minute.

Do not execute the backup script manually.

### Step 3: Verify the Backup File

```bash
cat ~/cron-demo/backup/auto-test.txt
```

Expected output:

```text
Automated Shell Script Test
```

### Step 4: Modify the Source File

```bash
echo "Cron and Shell Script are working" >> ~/cron-demo/source/auto-test.txt
```

### Step 5: Verify the Updated File

Wait approximately one minute and execute:

```bash
cat ~/cron-demo/backup/auto-test.txt
```

Expected output:

```text
Automated Shell Script Test
Cron and Shell Script are working
```

This demonstrates that Cron can execute a shell script automatically.

## 11. Improve the Shell Script

A shell script can contain additional commands to provide useful information about the execution process.

We will improve the backup script by adding:

- Execution date and time.
- Directory validation.
- Success and failure messages.
- Basic error handling.

### Step 1: Edit the Backup Script

```bash
nano ~/cron-demo/backup.sh
```

### Step 2: Replace the Existing Script

```bash
#!/bin/bash

SOURCE="$HOME/cron-demo/source/"
DESTINATION="$HOME/cron-demo/backup/"

echo "========================================"
echo "File Synchronization Started"
echo "Date: $(date)"
echo "Source: $SOURCE"
echo "Destination: $DESTINATION"

# Check whether the source directory exists
if [ ! -d "$SOURCE" ]; then
    echo "ERROR: Source directory does not exist."
    exit 1
fi

# Check whether the destination directory exists
if [ ! -d "$DESTINATION" ]; then
    echo "ERROR: Destination directory does not exist."
    exit 1
fi

# Perform file synchronization
/usr/bin/rsync -av "$SOURCE" "$DESTINATION"

# Check the execution result
STATUS=$?

if [ "$STATUS" -eq 0 ]; then
    echo "SUCCESS: File synchronization completed."
else
    echo "ERROR: File synchronization failed."
fi

echo "Completed: $(date)"
echo "========================================"

exit "$STATUS"
```

Save and exit.

### Step 3: Test the Improved Script

```bash
~/cron-demo/backup.sh
```

Example output:

```text
========================================
File Synchronization Started
Date: Tue Dec 8 11:00:00 MYT 2026
Source: /Users/student/cron-demo/source/
Destination: /Users/student/cron-demo/backup/
sending incremental file list
SUCCESS: File synchronization completed.
Completed: Tue Dec 8 11:00:01 MYT 2026
========================================
```

### Understanding the Additional Commands

| Command | Description |
|---------|-------------|
| `$(date)` | Returns the current date and time |
| `if` | Evaluates a condition |
| `[ ! -d "$SOURCE" ]` | Checks whether the directory does not exist |
| `$?` | Returns the exit status of the previous command |
| `-eq` | Compares two integer values |
| `exit 0` | Indicates successful execution |
| `exit 1` | Indicates an execution error |
| `exit "$STATUS"` | Returns the rsync execution status |
| `#` | Defines a comment |

### Exit Status

Linux and macOS commands return an exit status after execution.

| Exit Status | Meaning |
|-------------|---------|
| `0` | Successful execution |
| Non-zero | An error or unsuccessful execution |

The script uses the exit status to determine whether rsync has executed successfully.

## 12. Add Basic Logging

When Cron executes a shell script, the output is not normally displayed in the user's Terminal.

Therefore, execution output should be recorded in a log file.

### Step 1: Open Crontab

```bash
EDITOR=nano crontab -e
```

### Step 2: Replace the Existing Cron Job

```bash
* * * * * /bin/bash "$HOME/cron-demo/backup.sh" >> "$HOME/cron-demo/backup.log" 2>&1
```

Save and exit.

### Understanding Output Redirection

| Operator | Description |
|----------|-------------|
| `>` | Writes output to a file and replaces existing contents |
| `>>` | Appends output to an existing file |
| `2>` | Redirects standard error |
| `2>&1` | Redirects standard error to the same destination as standard output |

The following expression records both normal output and error messages:

```bash
>> "$HOME/cron-demo/backup.log" 2>&1
```

### Step 3: Wait for Cron Job Execution

Wait approximately one minute.

### Step 4: Display the Log File

```bash
cat ~/cron-demo/backup.log
```

### Step 5: Display the Latest Log Entries

```bash
tail -n 20 ~/cron-demo/backup.log
```

### Step 6: Monitor the Log in Real Time

```bash
tail -f ~/cron-demo/backup.log
```

Press `Ctrl + C` to stop monitoring.

### Logging Architecture

```mermaid
flowchart LR
    A[Cron Job] --> B[backup.sh]
    B --> C[rsync]
    C --> D[Backup Directory]
    B --> E[backup.log]
    C --> E
```

> [!NOTE]
> Detailed logging, monitoring, and troubleshooting will be covered in Module 07.

## 13. Change the Execution Schedule

The backup script can be scheduled according to different requirements.

### Every Minute

```bash
* * * * * /bin/bash "$HOME/cron-demo/backup.sh"
```

### Every Five Minutes

```bash
*/5 * * * * /bin/bash "$HOME/cron-demo/backup.sh"
```

### Every Hour

```bash
0 * * * * /bin/bash "$HOME/cron-demo/backup.sh"
```

### Every Day at 2:00 AM

```bash
0 2 * * * /bin/bash "$HOME/cron-demo/backup.sh"
```

### Every Sunday at 3:00 AM

```bash
0 3 * * 0 /bin/bash "$HOME/cron-demo/backup.sh"
```

> [!IMPORTANT]
> Select only one schedule for the backup script. Do not add multiple entries unless multiple execution schedules are intentionally required.
>
> Keep the logging redirection from Section 12 if execution logs are required.

## 14. Final Lab Directory Structure

After completing this module, the lab directory should contain the following files and directories.

```text
cron-demo/
├── source/
│   ├── student.txt
│   ├── course.txt
│   ├── attendance.txt
│   ├── exam.txt
│   ├── cron-test.txt
│   ├── script-test.txt
│   └── auto-test.txt
│
├── backup/
│   ├── student.txt
│   ├── course.txt
│   ├── attendance.txt
│   ├── exam.txt
│   ├── cron-test.txt
│   ├── script-test.txt
│   └── auto-test.txt
│
├── hello.sh
├── backup.sh
└── backup.log
```

Additional files may exist depending on the exercises completed in previous modules.

| File or Directory | Purpose |
|-------------------|---------|
| `source/` | Stores original files |
| `backup/` | Stores synchronized files |
| `hello.sh` | Basic shell script example |
| `backup.sh` | File synchronization script |
| `backup.log` | Stores execution output and error messages |

## 15. Basic Troubleshooting

### Problem 1: Permission Denied

Example error:

```text
Permission denied
```

Solution:

```bash
chmod +x ~/cron-demo/backup.sh
```

Alternatively, execute the script using Bash:

```bash
/bin/bash ~/cron-demo/backup.sh
```

### Problem 2: Command Not Found

Example error:

```text
rsync: command not found
```

Check the executable location:

```bash
which rsync
```

Use the correct absolute path inside the script.

### Problem 3: Script Contains Syntax Errors

Check the script syntax:

```bash
/bin/bash -n ~/cron-demo/backup.sh
```

If no output is displayed and the exit status is zero, no Bash syntax errors were detected.

### Problem 4: Script Does Not Execute Successfully

Run the script in debugging mode:

```bash
/bin/bash -x ~/cron-demo/backup.sh
```

This displays commands as they are executed.

### Problem 5: Cron Job Does Not Execute

Check the Cron Job configuration:

```bash
crontab -l
```

Check the Cron service on Ubuntu:

```bash
sudo systemctl status cron
```

Check the Cron service on macOS:

```bash
sudo launchctl print system/com.vix.cron
```

Check the execution log:

```bash
tail -n 20 ~/cron-demo/backup.log
```

### Problem 6: Duplicate File Synchronization

Check whether multiple Cron Jobs are executing the same task.

```bash
crontab -l
```

Disable or remove unnecessary entries using:

```bash
crontab -e
```

## 16. Practical Exercise

Complete the following tasks independently.

| Task | Requirement |
|------|-------------|
| 1 | Create a shell script named `system-info.sh`. |
| 2 | Display the current date and time. |
| 3 | Display the current username. |
| 4 | Display the computer hostname. |
| 5 | Display the operating system information. |
| 6 | Grant execution permission to the script. |
| 7 | Execute the script manually. |
| 8 | Schedule the script to execute every minute. |
| 9 | Record the output in a file named `system-info.log`. |
| 10 | Verify that the log file is updated automatically. |

### Useful Commands

```bash
date
whoami
hostname
uname -a
```

### Expected Output

```text
========================================
System Information
========================================
Date: Tue Dec 8 11:00:00 MYT 2026
Username: student
Hostname: student-computer
Operating System: Darwin
========================================
```

The actual output will depend on your operating system and computer configuration.

> [!TIP]
> Use the backup script developed in this module as a reference when completing the practical exercise.

## 17. Review Questions

1. What is a shell script?
2. What is the purpose of `#!/bin/bash`?
3. What is the purpose of `chmod +x`?
4. What are the advantages of using variables in shell scripts?
5. What is the difference between a direct Cron command and a scheduled shell script?
6. What is the purpose of `$?`?
7. What does an exit status of zero indicate?
8. What is the difference between `>` and `>>`?
9. What is the purpose of `2>&1`?
10. How can you check a shell script for syntax errors?
11. How can you execute a shell script in debugging mode?
12. Why are shell scripts suitable for automation and DevOps?

## 18. Best Practices

- Use meaningful script filenames.
- Use meaningful variable names.
- Use absolute paths for executable commands.
- Enclose file paths and variables in double quotes.
- Include comments to explain important commands.
- Validate required directories before executing tasks.
- Implement appropriate error handling.
- Return meaningful exit statuses.
- Record execution output in log files.
- Test scripts manually before scheduling them.
- Avoid duplicate Cron Jobs.
- Avoid storing passwords directly inside shell scripts.
- Disable temporary Cron Jobs after completing lab exercises.

## 19. Summary

In this module, you have learned:

- The fundamental concepts of shell scripting.
- How to create and execute Bash shell scripts.
- How to manage execution permissions.
- How to define and use variables.
- How to automate file synchronization using a shell script.
- How to schedule a shell script using Cron Job.
- How to implement basic error handling.
- How to record execution logs.
- How to troubleshoot common shell script problems.

By combining Cron Jobs and shell scripts, automation tasks become more organized, reusable, and maintainable.

In the next module, you will learn how to synchronize files automatically between two different servers using rsync and SSH.

> [!IMPORTANT]
> Before proceeding to Module 06, disable the temporary Cron Jobs created in this module.
>
> Do not delete the `cron-demo` directory, as it may be reused in subsequent modules.

## 20. Additional References

| Resource | Description |
|----------|-------------|
| [GNU Bash Reference Manual](https://www.gnu.org/software/bash/manual/bash.html) | Official documentation for Bash commands, variables, conditions, and shell scripting. |
| [Bash Guide for Beginners](https://tldp.org/LDP/Bash-Beginners-Guide/html/) | Beginner-friendly guide to Bash shell scripting. |
| [Advanced Bash-Scripting Guide](https://tldp.org/LDP/abs/html/) | Additional shell scripting techniques and examples. |
| [ShellCheck](https://www.shellcheck.net/) | Online tool for identifying common shell script errors. |
| [ExplainShell](https://explainshell.com/) | Interactive tool for understanding shell commands and options. |
| [Official rsync Website](https://rsync.samba.org/) | Official documentation for file synchronization using rsync. |
| [Linux chmod Manual](https://man7.org/linux/man-pages/man1/chmod.1.html) | Technical reference for managing file permissions. |
| [Linux Crontab Manual](https://man7.org/linux/man-pages/man5/crontab.5.html) | Technical reference for scheduling commands and shell scripts. |
