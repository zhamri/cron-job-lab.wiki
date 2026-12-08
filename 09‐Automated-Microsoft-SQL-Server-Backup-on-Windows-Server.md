# Module 09: Automated Microsoft SQL Server Backup on Windows Server

## 1. Learning Objectives

By the end of this module, students should be able to:

- Understand Microsoft SQL Server backup concepts.
- Compare Linux and Windows automation technologies.
- Perform manual SQL Server database backups.
- Execute SQL commands using sqlcmd.
- Develop automated backup scripts using PowerShell.
- Schedule database backups using Windows Task Scheduler.
- Understand SQL Server Agent as an alternative scheduler.
- Transfer backup files to remote servers using Robocopy and SSH.
- Implement backup logging and retention policies.
- Perform database backup verification and restoration.
- Apply database backup and recovery best practices.

## 2. Introduction

In Module 08, we learned how to automate PostgreSQL database backups using Cron Job, Bash, pg_dump, rsync, and SSH.

However, many organizations operate Microsoft SQL Server databases on Windows Server.

Although Windows Server does not normally use Cron Job, similar automation can be implemented using:

- Windows Task Scheduler.
- PowerShell.
- Microsoft SQL Server.
- sqlcmd.
- Robocopy.
- OpenSSH.
- SQL Server Agent.

The fundamental principles of automated database backup remain the same regardless of the operating system or database management system.

```mermaid
flowchart LR
    A[Task Scheduler] --> B[Automation Script]
    B --> C[Database Backup]
    C --> D[Local Backup Storage]
    D --> E[Remote Backup Storage]
    E --> F[Database Recovery]
```

## 3. PostgreSQL vs Microsoft SQL Server Backup

| Component | PostgreSQL | Microsoft SQL Server |
|-----------|------------|----------------------|
| Operating System in This Lab | Linux / macOS | Windows Server |
| Task Scheduler | Cron Job | Windows Task Scheduler |
| Alternative Scheduler | systemd timer | SQL Server Agent |
| Scripting Language | Bash | PowerShell |
| Script Extension | .sh | .ps1 |
| Backup Command | pg_dump | BACKUP DATABASE |
| Restore Command | pg_restore | RESTORE DATABASE |
| Command Line Tool | psql | sqlcmd |
| Backup File | .dump / .sql | .bak |
| Remote Transfer | rsync | Robocopy / SCP / SFTP |
| Remote Protocol | SSH | SMB / SSH |
| Authentication | .pgpass | Windows Authentication |
| Logging | Shell redirection | PowerShell logging |
| Retention Management | find | Get-ChildItem |
| Backup Verification | pg_restore and restore test | RESTORE VERIFYONLY and restore test |

Both approaches implement similar automation workflows using different platform-specific technologies.

## 4. Lab Architecture

### 4.1 Architecture Overview

The lab consists of a Windows production server and a separate backup server.

```mermaid
flowchart LR

    subgraph A["Server A - Windows Production Server"]
        direction TB

        TASK["Windows Task Scheduler<br/>Daily at 2:00 AM"]
        SCRIPT["PowerShell Script<br/>mssql-backup.ps1"]
        SQLCMD["sqlcmd"]
        DB[("Microsoft SQL Server<br/>StudentDB")]
        BACKUP["BACKUP DATABASE"]
        LOCAL["Local Backup Storage<br/>D:/Backup/MSSQL"]
        VERIFY["RESTORE VERIFYONLY"]
        LOG["Execution Log<br/>mssql-backup.log"]
        TRANSFER["Robocopy / SCP"]
        RETENTION["Local Backup Retention<br/>30 Days"]
        AUTH["Windows Authentication"]

        TASK --> SCRIPT
        SCRIPT --> SQLCMD
        AUTH -.-> SQLCMD
        SQLCMD --> BACKUP
        DB --> BACKUP
        BACKUP --> LOCAL
        LOCAL --> VERIFY
        VERIFY --> TRANSFER
        SCRIPT --> LOG
        TRANSFER --> RETENTION
        RETENTION -.-> LOCAL
    end

    subgraph B["Server B - Backup Server"]
        direction TB

        PROTOCOL["SMB / SSH"]
        REMOTE["Remote Backup Storage<br/>Timestamped .bak Files"]

        PROTOCOL --> REMOTE
    end

    subgraph C["Database Recovery"]
        direction TB

        RESTORE["RESTORE DATABASE"]
        RECOVERY[("Recovery Database<br/>StudentDB_Restore")]
        VALIDATE["Data Verification"]

        RESTORE --> RECOVERY
        RECOVERY --> VALIDATE
    end

    TRANSFER -->|"Secure Remote Transfer"| PROTOCOL
    REMOTE -->|"Retrieve Backup File"| RESTORE

    style A fill:#eff6ff,stroke:#2563eb,color:#1e3a8a
    style B fill:#f0fdf4,stroke:#16a34a,color:#14532d
    style C fill:#fff7ed,stroke:#ea580c,color:#9a3412

    classDef database fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef storage fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef logging fill:#f3e8ff,stroke:#9333ea,color:#581c87
    classDef security fill:#fef3c7,stroke:#d97706,color:#78350f

    class DB,RECOVERY database
    class LOCAL,REMOTE storage
    class LOG logging
    class AUTH security
```

**Figure 1: Automated Microsoft SQL Server Backup and Recovery Architecture**

### 4.2 Server Configuration

| Component | Server A | Server B |
|-----------|----------|----------|
| Role | Production Server | Backup Server |
| IP Address | 192.168.1.10 | 192.168.1.20 |
| Operating System | Windows Server | Windows / Linux / NAS |
| Database | Microsoft SQL Server | Not required |
| Database Name | StudentDB | Not applicable |
| Scheduler | Windows Task Scheduler | Optional |
| Scripting | PowerShell | Optional |
| Remote Protocol | SMB / SSH Client | SMB / SSH Server |
| Backup Storage | D:\Backup\MSSQL | Remote Backup Directory |

### 4.3 Execution Workflow

1. Windows Task Scheduler triggers the backup script.
2. PowerShell executes the sqlcmd utility.
3. sqlcmd connects to Microsoft SQL Server.
4. SQL Server creates a timestamped database backup.
5. RESTORE VERIFYONLY checks the backup.
6. Robocopy or SCP transfers the backup to Server B.
7. Execution results are recorded in a log file.
8. Old local backups are removed according to the retention policy.
9. Backup files can be retrieved and restored when required.

> [!NOTE]
> The IP addresses, database names, server names, and directory paths are examples.
>
> Replace them with the actual configuration of your lab environment.

## 5. Prepare the Windows Server Environment

### 5.1 Software Requirements

Ensure that the following software is available on Server A.

| Software | Purpose |
|----------|---------|
| Windows Server | Operating system |
| Microsoft SQL Server | Database management system |
| SQL Server Management Studio (SSMS) | Database administration |
| sqlcmd | Command line SQL execution |
| Windows PowerShell | Automation scripting |
| Windows Task Scheduler | Task scheduling |
| Robocopy | Remote file transfer through SMB |
| OpenSSH Client | Optional remote transfer through SSH |

### 5.2 Check PowerShell

Open Windows PowerShell.

```powershell
$PSVersionTable
```

### 5.3 Check SQL Server Services

```powershell
Get-Service -Name "MSSQL*"
```

For a default SQL Server instance:

```powershell
Get-Service MSSQLSERVER
```

For SQL Server Express:

```powershell
Get-Service 'MSSQL$SQLEXPRESS'
```

### 5.4 Check sqlcmd

```powershell
Get-Command sqlcmd
```

Display the available command options.

```powershell
sqlcmd -?
```

Install the Microsoft sqlcmd utility if it is not available.

### 5.5 Check Robocopy

```powershell
robocopy /?
```

### 5.6 Check OpenSSH Client

```powershell
Get-Command ssh
Get-Command scp
```

If OpenSSH Client is not installed, execute the following command using an administrative PowerShell session on a supported Windows Server version.

```powershell
Add-WindowsCapability -Online `
    -Name OpenSSH.Client~~~~0.0.1.0
```

### 5.7 Create Lab Directories

```powershell
New-Item -ItemType Directory `
    -Path "D:\Backup\MSSQL" -Force

New-Item -ItemType Directory `
    -Path "D:\Scripts" -Force

New-Item -ItemType Directory `
    -Path "D:\Logs" -Force

New-Item -ItemType Directory `
    -Path "D:\Recovery" -Force
```

Expected directory structure:

```text
D:\
├── Backup\
│   └── MSSQL\
├── Scripts\
├── Logs\
└── Recovery\
```

> [!IMPORTANT]
> If drive D: is unavailable, use another suitable drive and update all paths throughout this module.
>
> The SQL Server service account must have permission to write to the backup directory.
>
> The Windows account executing the PowerShell script must have permission to access the scripts, backup files, log directory, and remote storage.
>
> Restrict directory permissions to authorized accounts.

## 6. Create a Sample SQL Server Database

Open SQL Server Management Studio (SSMS) and connect to the SQL Server instance.

### Step 1: Create a Database

```sql
CREATE DATABASE StudentDB;
GO
```

### Step 2: Select the Database

```sql
USE StudentDB;
GO
```

### Step 3: Create a Students Table

```sql
CREATE TABLE students (
    id BIGINT IDENTITY(1,1) PRIMARY KEY,
    matric_no VARCHAR(20) NOT NULL UNIQUE,
    name NVARCHAR(100) NOT NULL,
    email VARCHAR(100) NOT NULL UNIQUE
);
GO
```

### Step 4: Insert Sample Data

```sql
INSERT INTO students (matric_no, name, email)
VALUES
    ('S001', 'Ahmad', 'ahmad@example.com'),
    ('S002', 'Siti', 'siti@example.com'),
    ('S003', 'Kumar', 'kumar@example.com'),
    ('S004', 'Mei Ling', 'meiling@example.com'),
    ('S005', 'Daniel', 'daniel@example.com');
GO
```

### Step 5: Verify the Data

```sql
SELECT * FROM students;
GO
```

Expected result:

| id | matric_no | name | email |
|----|-----------|------|-------|
| 1 | S001 | Ahmad | ahmad@example.com |
| 2 | S002 | Siti | siti@example.com |
| 3 | S003 | Kumar | kumar@example.com |
| 4 | S004 | Mei Ling | meiling@example.com |
| 5 | S005 | Daniel | daniel@example.com |

## 7. Understanding Microsoft SQL Server Backup

Microsoft SQL Server supports several types of database backups.

### 7.1 Full Backup

A full backup contains the database data and sufficient transaction log information to recover the database to a consistent state.

```sql
BACKUP DATABASE StudentDB
TO DISK = N'D:\Backup\MSSQL\StudentDB_full.bak'
WITH CHECKSUM, STATS = 10;
```

### 7.2 Differential Backup

A differential backup contains changes made since the most recent applicable full backup.

```sql
BACKUP DATABASE StudentDB
TO DISK = N'D:\Backup\MSSQL\StudentDB_diff.bak'
WITH DIFFERENTIAL, CHECKSUM, STATS = 10;
```

### 7.3 Transaction Log Backup

A transaction log backup records transaction log information and supports point-in-time recovery when an appropriate backup chain is available.

```sql
BACKUP LOG StudentDB
TO DISK = N'D:\Backup\MSSQL\StudentDB_log.trn'
WITH CHECKSUM, STATS = 10;
```

Transaction log backups require the FULL or BULK_LOGGED recovery model and an established backup chain.

### Backup Type Comparison

| Criteria | Full | Differential | Transaction Log |
|----------|------|--------------|-----------------|
| Backup Extension | .bak | .bak | .trn |
| Backup Scope | Entire database | Changes since full backup base | Transaction log |
| Typical Frequency | Daily / Weekly | Daily | Every 15–60 minutes |
| Backup Size | Generally largest | Variable | Variable |
| Point-in-Time Recovery | Not by itself | Not by itself | Supported with appropriate backup chain |

### Example Backup Strategy

```mermaid
flowchart LR
    A["Sunday<br/>Full Backup"] --> B["Monday<br/>Differential"]
    B --> C["Tuesday<br/>Differential"]
    C --> D["Wednesday<br/>Differential"]
    D --> E["Thursday<br/>Differential"]
    E --> F["Friday<br/>Differential"]
    F --> G["Saturday<br/>Differential"]
```

Transaction log backups may also be scheduled throughout each day.

> [!NOTE]
> This module focuses on full database backups to simplify the learning process.
>
> Production backup strategies should be designed according to database size, recovery objectives, and operational requirements.

## 8. Perform a Manual Database Backup

### Step 1: Execute the Backup Command

In SQL Server Management Studio:

```sql
BACKUP DATABASE StudentDB
TO DISK = N'D:\Backup\MSSQL\StudentDB_manual.bak'
WITH INIT, CHECKSUM, STATS = 10;
GO
```

### Step 2: Understand the Backup Options

| Option | Description |
|--------|-------------|
| BACKUP DATABASE | Creates a database backup |
| TO DISK | Specifies the backup file location |
| INIT | Overwrites existing backup sets on the specified backup media |
| CHECKSUM | Generates backup checksums and checks applicable page checksums |
| STATS = 10 | Reports progress at approximately 10% intervals |
| COMPRESSION | Compresses backup data when supported |
| COPY_ONLY | Creates an independent full backup without changing the differential backup base |

> [!CAUTION]
> The INIT option may overwrite existing backup sets.
>
> Use unique timestamped filenames to preserve previous backup versions.

### Step 3: Verify the Backup File

Open PowerShell.

```powershell
Get-ChildItem "D:\Backup\MSSQL"
```

Expected output:

```text
StudentDB_manual.bak
```

### Step 4: Verify the Backup Archive

Execute the following SQL command.

```sql
RESTORE VERIFYONLY
FROM DISK = N'D:\Backup\MSSQL\StudentDB_manual.bak'
WITH CHECKSUM;
GO
```

Expected result:

```text
The backup set on file 1 is valid.
```

### Step 5: Inspect Backup Information

```sql
RESTORE HEADERONLY
FROM DISK = N'D:\Backup\MSSQL\StudentDB_manual.bak';
GO
```

### Step 6: Inspect Logical Database Files

```sql
RESTORE FILELISTONLY
FROM DISK = N'D:\Backup\MSSQL\StudentDB_manual.bak';
GO
```

> [!IMPORTANT]
> RESTORE VERIFYONLY does not perform an actual database restoration.
>
> A successful restoration test is still required.

## 9. Understanding sqlcmd

sqlcmd is a command line utility for executing SQL statements against Microsoft SQL Server.

It allows SQL Server operations to be integrated into scripts and automated tasks.

### Basic Syntax

```powershell
sqlcmd -S server_name -E -Q "SQL statement"
```

### Common Options

| Option | Description |
|--------|-------------|
| -S | SQL Server instance |
| -E | Windows Authentication |
| -U | SQL Server username |
| -d | Database name |
| -Q | Executes a query and exits |
| -i | Executes SQL statements from a file |
| -o | Writes output to a file |
| -b | Returns an error exit status when applicable SQL errors occur |
| -l | Login timeout in seconds |

### Step 1: Test SQL Server Connectivity

For a default SQL Server instance:

```powershell
sqlcmd -S localhost -E -b `
    -Q "SELECT @@VERSION;"
```

For SQL Server Express:

```powershell
sqlcmd -S "localhost\SQLEXPRESS" -E -b `
    -Q "SELECT @@VERSION;"
```

### Step 2: List Databases

```powershell
sqlcmd -S localhost -E -b `
    -Q "SELECT name FROM sys.databases;"
```

### Step 3: Query the Sample Database

```powershell
sqlcmd -S localhost -E -b `
    -d StudentDB `
    -Q "SELECT * FROM students;"
```

### Step 4: Perform a Database Backup

```powershell
sqlcmd -S localhost -E -b `
    -Q "BACKUP DATABASE StudentDB TO DISK = N'D:\Backup\MSSQL\StudentDB_sqlcmd.bak' WITH INIT, CHECKSUM;"
```

### Step 5: Check the Exit Status

Immediately execute:

```powershell
$LASTEXITCODE
```

Expected output:

```text
0
```

An exit status of zero indicates successful command execution.

> [!NOTE]
> Recent sqlcmd versions may enforce encrypted connections and certificate validation.
>
> Configure a trusted SQL Server certificate if certificate-related connection errors occur.
>
> Do not permanently disable certificate validation as a general troubleshooting solution.

## 10. Introduction to PowerShell

PowerShell is a scripting and automation platform commonly used for Windows system administration.

It is comparable to Bash scripting in Linux environments.

### Bash vs PowerShell

| Operation | Bash | PowerShell |
|-----------|------|------------|
| Display text | echo | Write-Output |
| List files | ls | Get-ChildItem |
| Create directory | mkdir | New-Item |
| Copy files | cp | Copy-Item |
| Remove files | rm | Remove-Item |
| Current date | date | Get-Date |
| Search text | grep | Select-String |
| Append output | >> | Out-File -Append |
| Exit status | $? | $LASTEXITCODE for native commands |
| Script extension | .sh | .ps1 |

### Step 1: Create a Simple Script

Open Notepad.

```powershell
notepad "D:\Scripts\hello.ps1"
```

Add the following code.

```powershell
Write-Output "Hello PowerShell"

Write-Output "Current Date and Time:"

Get-Date
```

Save the file.

### Step 2: Execute the Script

```powershell
powershell.exe -NoProfile `
    -File "D:\Scripts\hello.ps1"
```

Example output:

```text
Hello PowerShell
Current Date and Time:
Tuesday, December 8, 2026 4:30:00 PM
```

### Step 3: Check Execution Policy

```powershell
Get-ExecutionPolicy -List
```

If required and permitted by organizational policy, configure the current user's execution policy.

```powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```

> [!IMPORTANT]
> Do not override organizational Group Policy or disable script security controls unnecessarily.
>
> Production environments should use approved or signed PowerShell scripts where appropriate.

## 11. Configure Secure Database Authentication

Windows Authentication allows SQL Server to authenticate users using their Windows accounts.

This avoids storing database passwords directly inside PowerShell scripts.

```mermaid
flowchart LR
    A[Windows Task Scheduler] --> B[Windows Service Account]
    B --> C[PowerShell Script]
    C --> D["sqlcmd -E"]
    D --> E[(Microsoft SQL Server)]
```

### Recommended Authentication Approach

| Component | Authentication |
|-----------|----------------|
| SQL Server | Windows Authentication |
| Task Scheduler | Dedicated Windows account |
| SMB Backup Server | Authorized Windows / domain account |
| SSH Backup Server | SSH Key Authentication |

### Example Database Backup Permission

A database administrator may create a dedicated Windows login.

Replace the example account with an existing Windows account.

```sql
USE master;
GO

CREATE LOGIN [DOMAIN\backupuser]
FROM WINDOWS;
GO

USE StudentDB;
GO

CREATE USER [DOMAIN\backupuser]
FOR LOGIN [DOMAIN\backupuser];
GO

ALTER ROLE db_backupoperator
ADD MEMBER [DOMAIN\backupuser];
GO
```

The db_backupoperator role allows database backup operations.

Backup verification and restoration operations may require additional permissions.

A database administrator should configure the required permissions according to the principle of least privilege.

> [!WARNING]
> Do not automatically grant sysadmin privileges to an automation account.
>
> Ensure that the scheduled account has the required permissions for backup and verification.
>
> SQL Server service account permissions and scheduled Windows account permissions are separate requirements.

## 12. Create Timestamped Backup Files

Timestamped filenames allow multiple backup versions to be retained.

### Step 1: Generate a Timestamp

```powershell
Get-Date -Format "yyyyMMdd_HHmmss"
```

Example output:

```text
20261208_163000
```

### Step 2: Define Backup Variables

```powershell
$Database = "StudentDB"

$Timestamp = Get-Date -Format "yyyyMMdd_HHmmss"

$BackupDir = "D:\Backup\MSSQL"

$BackupFile = Join-Path `
    $BackupDir `
    "${Database}_${Timestamp}.bak"
```

### Step 3: Display the Backup Filename

```powershell
$BackupFile
```

Example output:

```text
D:\Backup\MSSQL\StudentDB_20261208_163000.bak
```

### Step 4: Create a Timestamped Backup

```powershell
$Query = @"
BACKUP DATABASE [$Database]
TO DISK = N'$BackupFile'
WITH INIT, CHECKSUM, STATS = 10;
"@

sqlcmd -S localhost -E -b -Q $Query
```

### Step 5: Verify Backup Versions

```powershell
Get-ChildItem "D:\Backup\MSSQL" |
    Sort-Object LastWriteTime -Descending
```

Example backup files:

```text
StudentDB_20261208_163000.bak
StudentDB_20261208_163500.bak
StudentDB_20261208_164000.bak
```

## 13. Create a Database Backup PowerShell Script

### Step 1: Create the Script

```powershell
notepad "D:\Scripts\mssql-backup.ps1"
```

### Step 2: Write the Backup Script

```powershell
$ErrorActionPreference = "Stop"

# Database configuration
$Server = "localhost"
$Database = "StudentDB"

# Directory configuration
$BackupDir = "D:\Backup\MSSQL"
$LogDir = "D:\Logs"

$Timestamp = Get-Date -Format "yyyyMMdd_HHmmss"

$BackupFile = Join-Path `
    $BackupDir "${Database}_${Timestamp}.bak"

$TempFile = "$BackupFile.tmp"

$LogFile = Join-Path $LogDir "mssql-backup.log"

$StartTime = Get-Date

New-Item -ItemType Directory `
    -Path $BackupDir -Force | Out-Null

New-Item -ItemType Directory `
    -Path $LogDir -Force | Out-Null

# Logging function
function Write-Log {
    param(
        [string]$Level,
        [string]$Message
    )

    $Time = Get-Date -Format "yyyy-MM-dd HH:mm:ss"

    $Entry = "[$Time] [$Level] $Message"

    Write-Output $Entry

    Add-Content -Path $LogFile -Value $Entry
}

try {

    $SqlCmd = (Get-Command sqlcmd `
        -CommandType Application).Source

    Write-Log "INFO" "Database backup started"

    Write-Log "INFO" "Database: $Database"

    $BackupQuery = @"
BACKUP DATABASE [$Database]
TO DISK = N'$TempFile'
WITH INIT, CHECKSUM, STATS = 10;
"@

    & $SqlCmd -S $Server -E -b `
        -Q $BackupQuery 2>&1 |
        Out-File -FilePath $LogFile -Append

    if ($LASTEXITCODE -ne 0) {
        throw "Database backup failed"
    }

    if (-not (Test-Path -LiteralPath $TempFile)) {
        throw "Backup file does not exist"
    }

    if ((Get-Item -LiteralPath $TempFile).Length -eq 0) {
        throw "Backup file is empty"
    }

    $VerifyQuery = @"
RESTORE VERIFYONLY
FROM DISK = N'$TempFile'
WITH CHECKSUM;
"@

    & $SqlCmd -S $Server -E -b `
        -Q $VerifyQuery 2>&1 |
        Out-File -FilePath $LogFile -Append

    if ($LASTEXITCODE -ne 0) {
        throw "Backup verification failed"
    }

    Move-Item -LiteralPath $TempFile `
        -Destination $BackupFile

    Write-Log "SUCCESS" "Database backup completed"

    Write-Log "INFO" "Backup file: $BackupFile"

    $Duration = ((Get-Date) - $StartTime).TotalSeconds

    Write-Log "INFO" "Duration: $Duration seconds"

    exit 0

}
catch {

    Write-Log "ERROR" $_.Exception.Message

    exit 1

}
finally {

    if (Test-Path -LiteralPath $TempFile) {
        Remove-Item -LiteralPath $TempFile -Force
    }

}
```

### Step 3: Execute the Script

```powershell
powershell.exe -NoProfile -NonInteractive `
    -File "D:\Scripts\mssql-backup.ps1"
```

### Step 4: Check the Exit Status

```powershell
$LASTEXITCODE
```

Expected output:

```text
0
```

### Step 5: Verify Backup Files

```powershell
Get-ChildItem "D:\Backup\MSSQL"
```

### Step 6: Verify Execution Logs

```powershell
Get-Content "D:\Logs\mssql-backup.log"
```

Example output:

```text
[2026-12-08 16:30:00] [INFO] Database backup started
[2026-12-08 16:30:00] [INFO] Database: StudentDB
[2026-12-08 16:30:02] [SUCCESS] Database backup completed
[2026-12-08 16:30:02] [INFO] Backup file: D:\Backup\MSSQL\StudentDB_20261208_163000.bak
[2026-12-08 16:30:02] [INFO] Duration: 2 seconds
```

### Understanding the Script

| Component | Responsibility |
|-----------|----------------|
| Get-Date | Generates timestamps |
| Join-Path | Constructs file paths |
| New-Item | Creates directories |
| Write-Log | Records execution messages |
| Get-Command | Locates sqlcmd |
| Test-Path | Checks file availability |
| Get-Item | Obtains file information |
| Move-Item | Finalizes the backup filename |
| try | Executes backup operations |
| catch | Handles execution errors |
| finally | Cleans up incomplete backup files |
| exit 0 | Indicates successful execution |
| exit 1 | Indicates unsuccessful execution |

> [!NOTE]
> Temporary backup files use the .tmp extension.
>
> Only successfully created and checked backup files are renamed to .bak.

## 14. Automate Backup Using Windows Task Scheduler

Windows Task Scheduler provides functionality similar to Cron Job in Linux.

### Cron Job vs Windows Task Scheduler

| Cron Job | Windows Task Scheduler |
|----------|------------------------|
| crontab | Scheduled Task |
| Cron Expression | Trigger |
| Shell Command | Action |
| Bash Script | PowerShell Script |
| Cron Log | Task History |
| crontab -l | Get-ScheduledTask |

### Step 1: Open Task Scheduler

Press Windows + R.

Enter:

```text
taskschd.msc
```

### Step 2: Create a New Task

Select:

```text
Task Scheduler
└── Task Scheduler Library
    └── Create Task
```

### Step 3: Configure General Settings

| Setting | Value |
|---------|-------|
| Name | MSSQL Automated Backup |
| Description | Automated SQL Server database backup |
| User Account | Authorized Windows backup account |
| Run whether user is logged on or not | Enabled |
| Run with highest privileges | Only if required |

### Step 4: Configure the Trigger

Select the Triggers tab and create a new trigger.

| Setting | Value |
|---------|-------|
| Begin the task | On a schedule |
| Schedule | Daily |
| Start Time | 2:00 AM |
| Recur every | 1 day |
| Enabled | Yes |

For lab testing, configure the task to repeat every minute for a limited duration.

### Step 5: Configure the Action

Select the Actions tab and create a new action.

| Setting | Value |
|---------|-------|
| Action | Start a program |
| Program/script | powershell.exe |
| Start in | D:\Scripts |

Add the following arguments.

```text
-NoProfile -NonInteractive -File "D:\Scripts\mssql-backup.ps1"
```

### Step 6: Configure Task Settings

Recommended settings:

- Allow task to be run on demand.
- Run task as soon as possible after a scheduled start is missed, if appropriate.
- Do not start a new instance if the task is already running.
- Configure suitable retry settings.
- Configure an execution timeout appropriate for the database size.

### Step 7: Save the Scheduled Task

Provide the Windows account credentials if requested.

### Step 8: Test the Scheduled Task

Right-click the task and select:

```text
Run
```

### Step 9: Verify Task Execution

Check the following information.

- Last Run Time.
- Last Run Result.
- Next Run Time.
- Task History.
- Database backup files.
- PowerShell execution logs.

A Last Run Result of 0x0 normally indicates that the scheduled process returned a successful exit status.

### Task Scheduler Workflow

```mermaid
flowchart TD
    A[Scheduled Trigger] --> B[Windows Task Scheduler]
    B --> C[PowerShell Script]
    C --> D[sqlcmd]
    D --> E[SQL Server Backup]
    E --> F{Backup Successful?}
    F -->|Yes| G[Record Success]
    F -->|No| H[Record Error]
    G --> I[Exit Code 0]
    H --> J[Exit Code 1]
```

## 15. Manage Scheduled Tasks Using PowerShell

Scheduled tasks can also be managed from the command line.

### List Scheduled Tasks

```powershell
Get-ScheduledTask
```

### Display the Backup Task

```powershell
Get-ScheduledTask `
    -TaskName "MSSQL Automated Backup"
```

### Display Task Execution Information

```powershell
Get-ScheduledTaskInfo `
    -TaskName "MSSQL Automated Backup"
```

### Execute the Task Manually

```powershell
Start-ScheduledTask `
    -TaskName "MSSQL Automated Backup"
```

### Disable the Task

```powershell
Disable-ScheduledTask `
    -TaskName "MSSQL Automated Backup"
```

### Enable the Task

```powershell
Enable-ScheduledTask `
    -TaskName "MSSQL Automated Backup"
```

### Scheduled Task Commands

| Command | Responsibility |
|---------|----------------|
| Get-ScheduledTask | Lists scheduled tasks |
| Get-ScheduledTaskInfo | Displays execution information |
| Start-ScheduledTask | Starts a scheduled task |
| Stop-ScheduledTask | Stops a running task |
| Disable-ScheduledTask | Disables a scheduled task |
| Enable-ScheduledTask | Enables a scheduled task |
| Register-ScheduledTask | Creates a scheduled task |
| Unregister-ScheduledTask | Removes a scheduled task |

## 16. SQL Server Agent as an Alternative

SQL Server Agent is a Microsoft SQL Server component used to automate database administration tasks.

It supports:

- Scheduled database backups.
- SQL statement execution.
- Database maintenance.
- Job history.
- Alerts and notifications.
- PowerShell job steps.

### SQL Server Agent Architecture

```mermaid
flowchart LR
    A[SQL Server Agent] --> B[Scheduled Job]
    B --> C[T-SQL Job Step]
    C --> D[BACKUP DATABASE]
    D --> E[Backup File]
    B --> F[Job History]
```

### Windows Task Scheduler vs SQL Server Agent

| Criteria | Windows Task Scheduler | SQL Server Agent |
|----------|------------------------|------------------|
| Windows Automation | Yes | Limited to configured job steps |
| SQL Execution | Through sqlcmd | Native T-SQL job steps |
| PowerShell | Yes | Supported |
| Job History | Yes | Yes |
| SQL Server Express | Supported | Not available |
| SQL Server Standard | Supported | Supported |
| SQL Server Enterprise | Supported | Supported |
| Database Maintenance | Custom scripts | Database-oriented automation |

### Create a SQL Server Agent Backup Job

In SQL Server Management Studio:

1. Expand SQL Server Agent.
2. Right-click Jobs.
3. Select New Job.
4. Enter a job name.
5. Create a new Transact-SQL job step.
6. Enter the backup SQL command.
7. Configure the job schedule.
8. Save and test the job.
9. Review the job history.

Example job step:

```sql
DECLARE @BackupFile NVARCHAR(4000);

SET @BackupFile =
    N'D:\Backup\MSSQL\StudentDB_' +
    CONVERT(CHAR(8), GETDATE(), 112) +
    N'_' +
    REPLACE(CONVERT(CHAR(8), GETDATE(), 108), ':', '') +
    N'.bak';

BACKUP DATABASE StudentDB
TO DISK = @BackupFile
WITH INIT, CHECKSUM, STATS = 10;

RESTORE VERIFYONLY
FROM DISK = @BackupFile
WITH CHECKSUM;
```

> [!NOTE]
> SQL Server Agent is not available in SQL Server Express.
>
> Windows Task Scheduler is used as the primary automation mechanism in this module because it also supports SQL Server Express and operating system tasks.
>
> Do not schedule the same backup workflow independently through both schedulers.

## 17. Remote Backup Using Robocopy

Robocopy is a Windows utility used to copy files and directories reliably.

It is suitable for transferring backup files to:

- Another Windows Server.
- Synology NAS.
- SMB-compatible storage.
- Linux servers configured with Samba.

### 17.1 Robocopy Architecture

```mermaid
flowchart LR
    subgraph A["Windows Production Server"]
        DB[(SQL Server)]
        BACKUP["Local .bak Files"]
        ROBO[Robocopy]

        DB --> BACKUP
        BACKUP --> ROBO
    end

    subgraph B["Remote Backup Server"]
        SMB[SMB Network Share]
        STORAGE[Backup Storage]

        SMB --> STORAGE
    end

    ROBO -->|"SMB - TCP Port 445"| SMB
```

### Step 1: Prepare the Remote Backup Share

Assume the remote backup server provides the following SMB share.

```text
\\192.168.1.20\SQLBackup
```

Configure appropriate share permissions and filesystem permissions.

The Windows account running the scheduled task must have access to the share.

### Step 2: Test Remote Connectivity

```powershell
Test-NetConnection 192.168.1.20 -Port 445
```

### Step 3: Verify the Remote Directory

```powershell
Test-Path "\\192.168.1.20\SQLBackup"
```

Expected output:

```text
True
```

### Step 4: Perform a Dry Run

```powershell
robocopy "D:\Backup\MSSQL" `
    "\\192.168.1.20\SQLBackup" `
    "StudentDB_*.bak" /L /Z /R:3 /W:5
```

The /L option lists the intended operations without copying files.

### Step 5: Transfer Backup Files

```powershell
robocopy "D:\Backup\MSSQL" `
    "\\192.168.1.20\SQLBackup" `
    "StudentDB_*.bak" /Z /R:3 /W:5
```

### Step 6: Verify Remote Files

```powershell
Get-ChildItem "\\192.168.1.20\SQLBackup"
```

### Common Robocopy Options

| Option | Description |
|--------|-------------|
| /L | Lists operations without copying |
| /Z | Uses restartable mode |
| /R:3 | Retries failed copies three times |
| /W:5 | Waits five seconds between retries |
| /LOG | Writes output to a log file |
| /LOG+ | Appends output to a log file |
| /MT | Enables multithreaded copying |
| /MIR | Mirrors source and destination directories |
| /PURGE | Removes destination files absent from the source |

### Understanding Robocopy Exit Codes

Robocopy uses different exit codes from most command line utilities.

| Exit Code | Meaning |
|-----------|---------|
| 0 | No files copied and no failures |
| 1 | Files copied successfully |
| 2 | Extra destination files detected |
| 3–7 | Combinations of copy, extra file, or mismatch conditions |
| 8 or higher | At least one copy failure |

Example error handling:

```powershell
robocopy "D:\Backup\MSSQL" `
    "\\192.168.1.20\SQLBackup" `
    "StudentDB_*.bak" /Z /R:3 /W:5

$Status = $LASTEXITCODE

if ($Status -ge 8) {
    Write-Output "Remote backup failed"
} else {
    Write-Output "No Robocopy copy failures reported"
}
```

> [!CAUTION]
> Avoid /MIR and /PURGE when storing historical backup files.
>
> These options may delete remote backup copies when local files are removed.
>
> SMB should be restricted to trusted networks or VPN connections. Do not expose TCP port 445 directly to the public Internet.
>
> Use SMB 3 encryption where supported and required.

## 18. Remote Backup Using SCP and SSH

SCP provides an alternative when the backup server runs Linux or supports SSH.

### SSH Backup Architecture

```mermaid
flowchart LR
    subgraph A["Windows Server"]
        DB[(Microsoft SQL Server)]
        BACKUP["Database Backup Files"]
        SCP["OpenSSH SCP Client"]

        DB --> BACKUP
        BACKUP --> SCP
    end

    subgraph B["Linux Backup Server"]
        SSH["OpenSSH Server"]
        STORAGE["Remote Backup Directory"]

        SSH --> STORAGE
    end

    SCP -->|"Encrypted SSH Connection"| SSH
```

### Step 1: Prepare the Linux Backup Server

On Server B:

```bash
sudo apt update
sudo apt install openssh-server
```

Create a dedicated backup account if required.

```bash
sudo adduser backupuser
```

Create the backup directory.

```bash
sudo -u backupuser mkdir -p \
    /home/backupuser/mssql-backup

sudo chmod 700 /home/backupuser/mssql-backup
```

### Step 2: Test SSH Connectivity

On Windows Server:

```powershell
ssh backupuser@192.168.1.20
```

Verify the remote server's SSH host fingerprint before accepting the connection.

### Step 3: Generate an SSH Key

Execute the following command under the Windows account that will run the scheduled task.

```powershell
ssh-keygen -t ed25519 `
    -f "$HOME\.ssh\mssql_backup_ed25519" `
    -C "mssql-backup"
```

For an unattended lab exercise, a dedicated key without a passphrase may be used if appropriately protected.

Production environments should use an approved secure key management approach.

### Step 4: Install the Public Key

```powershell
Get-Content "$HOME\.ssh\mssql_backup_ed25519.pub" |
    ssh backupuser@192.168.1.20 `
    "umask 077; mkdir -p ~/.ssh; cat >> ~/.ssh/authorized_keys"
```

### Step 5: Test Non-Interactive Authentication

```powershell
ssh -i "$HOME\.ssh\mssql_backup_ed25519" `
    -o BatchMode=yes `
    backupuser@192.168.1.20 "hostname"
```

### Step 6: Configure an SSH Host Alias

Open the SSH configuration file.

```powershell
notepad "$HOME\.ssh\config"
```

Add:

```text
Host mssql-backup-server
    HostName 192.168.1.20
    User backupuser
    Port 22
    IdentityFile ~/.ssh/mssql_backup_ed25519
    IdentitiesOnly yes
    BatchMode yes
    ConnectTimeout 10
```

### Step 7: Test the Host Alias

```powershell
ssh mssql-backup-server "hostname"
```

### Step 8: Transfer a Backup File

```powershell
scp "D:\Backup\MSSQL\StudentDB_manual.bak" `
    "mssql-backup-server:mssql-backup/"
```

### Step 9: Verify Remote Backup Files

```powershell
ssh mssql-backup-server `
    "ls -lh ~/mssql-backup/"
```

> [!IMPORTANT]
> Protect the SSH private key using appropriate Windows file permissions.
>
> Configure and test SSH authentication under the same Windows account used by Task Scheduler.
>
> Never upload SSH private keys to GitHub.

## 19. Implement a Backup Retention Policy

Backup retention defines how long backup files are stored.

### Example Retention Policy

| Backup Type | Example Retention |
|-------------|-------------------|
| Hourly Backup | 24 hours |
| Daily Backup | 30 days |
| Weekly Backup | 12 weeks |
| Monthly Backup | 12 months |
| Annual Backup | According to organizational policy |

For this lab, we will implement a 30-day local backup retention policy.

### Step 1: Define the Retention Period

```powershell
$RetentionDays = 30

$CutoffDate = (Get-Date).AddDays(-$RetentionDays)
```

### Step 2: Identify Old Backup Files

```powershell
Get-ChildItem "D:\Backup\MSSQL" `
    -Filter "StudentDB_*.bak" -File |
    Where-Object {
        $_.LastWriteTime -lt $CutoffDate
    }
```

### Step 3: Preview Backup Deletion

```powershell
Get-ChildItem "D:\Backup\MSSQL" `
    -Filter "StudentDB_*.bak" -File |
    Where-Object {
        $_.LastWriteTime -lt $CutoffDate
    } |
    Remove-Item -WhatIf
```

The -WhatIf option previews the intended deletion.

### Step 4: Remove Old Backup Files

Only after verifying the matching files and confirming that required remote backup copies are available:

```powershell
Get-ChildItem "D:\Backup\MSSQL" `
    -Filter "StudentDB_*.bak" -File |
    Where-Object {
        $_.LastWriteTime -lt $CutoffDate
    } |
    Remove-Item
```

### Retention Workflow

```mermaid
flowchart TD
    A[Database Backup] --> B{Backup Successful?}
    B -->|No| C[Record Error]
    B -->|Yes| D[Backup Verification]
    D --> E{Verification Successful?}
    E -->|No| C
    E -->|Yes| F[Remote Backup Transfer]
    F --> G{Transfer Successful?}
    G -->|No| H[Retain Local Backups]
    G -->|Yes| I[Check Local Backup Age]
    I --> J{Older Than 30 Days?}
    J -->|No| K[Keep Backup]
    J -->|Yes| L[Remove Eligible Backup]
```

> [!IMPORTANT]
> Local backup cleanup should occur only after successful remote backup transfer and verification.
>
> Remote backup retention must be managed independently.
>
> For production environments using differential and transaction log backups, retention must preserve complete recoverable backup chains.

## 20. Complete Automated MSSQL Backup Script

The following script combines:

- Timestamped database backups.
- Windows Authentication.
- Backup verification.
- Remote backup using Robocopy.
- SHA-256 verification.
- Local backup retention.
- Structured logging.
- Error handling.

This version assumes that Server B provides an SMB network share.

Replace the contents of:

```text
D:\Scripts\mssql-backup.ps1
```

with the following script.

```powershell
$ErrorActionPreference = "Stop"

# ==========================================
# Database Configuration
# ==========================================

$Server = "localhost"

$Database = "StudentDB"

# ==========================================
# Directory Configuration
# ==========================================

$BackupDir = "D:\Backup\MSSQL"

$LogDir = "D:\Logs"

$RemoteDir = "\\192.168.1.20\SQLBackup"

$RetentionDays = 30

# ==========================================
# Backup Filename
# ==========================================

$Timestamp = Get-Date -Format "yyyyMMdd_HHmmss"

$BackupName = "${Database}_${Timestamp}.bak"

$BackupFile = Join-Path $BackupDir $BackupName

$TempFile = "$BackupFile.tmp"

$LogFile = Join-Path $LogDir "mssql-backup.log"

$StartTime = Get-Date

# ==========================================
# Prepare Directories
# ==========================================

New-Item -ItemType Directory `
    -Path $BackupDir -Force | Out-Null

New-Item -ItemType Directory `
    -Path $LogDir -Force | Out-Null

# ==========================================
# Logging Function
# ==========================================

function Write-Log {

    param(
        [string]$Level,
        [string]$Message
    )

    $Time = Get-Date -Format "yyyy-MM-dd HH:mm:ss"

    $Entry = "[$Time] [$Level] $Message"

    Write-Output $Entry

    Add-Content -Path $LogFile -Value $Entry

}

# ==========================================
# SQL Execution Function
# ==========================================

function Invoke-BackupSql {

    param(
        [string]$Query
    )

    & $SqlCmd -S $Server -E -b `
        -Q $Query 2>&1 |
        Out-File -FilePath $LogFile -Append

    if ($LASTEXITCODE -ne 0) {

        throw "SQL execution failed: $LASTEXITCODE"

    }

}

try {

    # ======================================
    # Start Backup
    # ======================================

    $SqlCmd = (Get-Command sqlcmd `
        -CommandType Application).Source

    $Robocopy = (Get-Command robocopy `
        -CommandType Application).Source

    Write-Log "INFO" "MSSQL backup started"

    Write-Log "INFO" "Database: $Database"

    Write-Log "INFO" "SQL Server: $Server"

    # ======================================
    # Create Database Backup
    # ======================================

    $BackupQuery = @"
BACKUP DATABASE [$Database]
TO DISK = N'$TempFile'
WITH INIT, CHECKSUM, STATS = 10;
"@

    Invoke-BackupSql -Query $BackupQuery

    # ======================================
    # Validate Backup File
    # ======================================

    if (-not (Test-Path -LiteralPath $TempFile)) {

        throw "Backup file does not exist"

    }

    if ((Get-Item -LiteralPath $TempFile).Length -eq 0) {

        throw "Backup file is empty"

    }

    # ======================================
    # Verify Backup Archive
    # ======================================

    $VerifyQuery = @"
RESTORE VERIFYONLY
FROM DISK = N'$TempFile'
WITH CHECKSUM;
"@

    Invoke-BackupSql -Query $VerifyQuery

    Write-Log "SUCCESS" "Backup verification completed"

    # ======================================
    # Finalize Backup File
    # ======================================

    Move-Item -LiteralPath $TempFile `
        -Destination $BackupFile

    Write-Log "SUCCESS" "Local backup completed"

    Write-Log "INFO" "Backup file: $BackupFile"

    # ======================================
    # Check Remote Backup Storage
    # ======================================

    if (-not (Test-Path -LiteralPath $RemoteDir)) {

        throw "Remote backup directory unavailable"

    }

    # ======================================
    # Transfer Completed Backup Files
    # ======================================

    Write-Log "INFO" "Remote backup transfer started"

    & $Robocopy $BackupDir $RemoteDir `
        "${Database}_*.bak" `
        /Z /R:3 /W:5 2>&1 |
        Out-File -FilePath $LogFile -Append

    $CopyStatus = $LASTEXITCODE

    if ($CopyStatus -ge 8) {

        throw "Robocopy failed: $CopyStatus"

    }

    # ======================================
    # Verify Remote Backup Files
    # ======================================

    $LocalFiles = Get-ChildItem `
        -LiteralPath $BackupDir `
        -Filter "${Database}_*.bak" -File

    foreach ($File in $LocalFiles) {

        $RemoteFile = Join-Path `
            $RemoteDir $File.Name

        if (-not (Test-Path -LiteralPath $RemoteFile)) {

            throw "Remote backup missing: $($File.Name)"

        }

        $LocalHash = (Get-FileHash `
            -LiteralPath $File.FullName `
            -Algorithm SHA256).Hash

        $RemoteHash = (Get-FileHash `
            -LiteralPath $RemoteFile `
            -Algorithm SHA256).Hash

        if ($LocalHash -ne $RemoteHash) {

            throw "Checksum mismatch: $($File.Name)"

        }

    }

    Write-Log "SUCCESS" "Remote backup verified"

    # ======================================
    # Local Backup Retention
    # ======================================

    Write-Log "INFO" "Local retention started"

    $CutoffDate = (Get-Date).AddDays(-$RetentionDays)

    $OldFiles = $LocalFiles |
        Where-Object {
            $_.LastWriteTime -lt $CutoffDate -and
            $_.Name -ne $BackupName
        }

    foreach ($File in $OldFiles) {

        Write-Log "INFO" "Removing old backup: $($File.Name)"

        Remove-Item -LiteralPath $File.FullName

    }

    Write-Log "SUCCESS" "Local retention completed"

    # ======================================
    # Execution Summary
    # ======================================

    $Duration = [Math]::Round(
        ((Get-Date) - $StartTime).TotalSeconds, 2
    )

    Write-Log "INFO" "Execution duration: $Duration seconds"

    Write-Log "SUCCESS" "MSSQL backup process completed"

    exit 0

}
catch {

    Write-Log "ERROR" $_.Exception.Message

    Write-Log "WARNING" "Completed local backups retained"

    exit 1

}
finally {

    if (Test-Path -LiteralPath $TempFile) {

        Remove-Item -LiteralPath $TempFile -Force

    }

}
```

### Test the Complete Script

```powershell
powershell.exe -NoProfile -NonInteractive `
    -File "D:\Scripts\mssql-backup.ps1"
```

### Verify Local Backup Files

```powershell
Get-ChildItem "D:\Backup\MSSQL"
```

### Verify Remote Backup Files

```powershell
Get-ChildItem "\\192.168.1.20\SQLBackup"
```

### Verify Execution Logs

```powershell
Get-Content "D:\Logs\mssql-backup.log" -Tail 30
```

Example output:

```text
[2026-12-08 02:00:00] [INFO] MSSQL backup started
[2026-12-08 02:00:00] [INFO] Database: StudentDB
[2026-12-08 02:00:02] [SUCCESS] Backup verification completed
[2026-12-08 02:00:02] [SUCCESS] Local backup completed
[2026-12-08 02:00:02] [INFO] Remote backup transfer started
[2026-12-08 02:00:04] [SUCCESS] Remote backup verified
[2026-12-08 02:00:04] [INFO] Local retention started
[2026-12-08 02:00:04] [SUCCESS] Local retention completed
[2026-12-08 02:00:04] [INFO] Execution duration: 4 seconds
[2026-12-08 02:00:04] [SUCCESS] MSSQL backup process completed
```

> [!NOTE]
> The script verifies all matching local backup files against their remote copies before deleting expired local backups.
>
> For large production databases, repeated checksum verification of all historical backup files may consume significant network bandwidth and processing time.
>
> Production implementations may use checksum manifests, incremental verification, and dedicated backup management tools.
>
> The script assumes that only one backup process runs at a time.

## 21. Logging and Monitoring

### Display the Entire Log File

```powershell
Get-Content "D:\Logs\mssql-backup.log"
```

### Display the Latest Twenty Lines

```powershell
Get-Content "D:\Logs\mssql-backup.log" -Tail 20
```

### Monitor Logs in Real Time

```powershell
Get-Content "D:\Logs\mssql-backup.log" `
    -Tail 20 -Wait
```

Press Ctrl + C to stop monitoring.

### Search for Error Messages

```powershell
Select-String `
    -Path "D:\Logs\mssql-backup.log" `
    -Pattern "[ERROR]" -SimpleMatch
```

### Search for Successful Executions

```powershell
Select-String `
    -Path "D:\Logs\mssql-backup.log" `
    -Pattern "MSSQL backup process completed" `
    -SimpleMatch
```

### Count Successful Backup Processes

```powershell
(
    Select-String `
        -Path "D:\Logs\mssql-backup.log" `
        -Pattern "MSSQL backup process completed" `
        -SimpleMatch
).Count
```

### Check Local Disk Space

```powershell
Get-PSDrive -PSProvider FileSystem
```

### Check Backup Directory Size

```powershell
$TotalSize = (
    Get-ChildItem "D:\Backup\MSSQL" -File |
    Measure-Object -Property Length -Sum
).Sum

"{0:N2} GB" -f ($TotalSize / 1GB)
```

### Monitor Task Scheduler Events

Open Windows Event Viewer.

```text
Event Viewer
└── Applications and Services Logs
    └── Microsoft
        └── Windows
            └── TaskScheduler
                └── Operational
```

Alternatively, use PowerShell.

```powershell
Get-WinEvent `
    -LogName "Microsoft-Windows-TaskScheduler/Operational" `
    -MaxEvents 20
```

Enable the operational log or task history if it is disabled and organizational policy permits it.

## 22. Test Database Changes

### Step 1: Insert Additional Records

Execute the following SQL statement.

```sql
USE StudentDB;
GO

INSERT INTO students (matric_no, name, email)
VALUES
    ('S006', 'Aisyah', 'aisyah@example.com'),
    ('S007', 'Hafiz', 'hafiz@example.com');
GO
```

### Step 2: Verify the Updated Data

```sql
SELECT COUNT(*) AS TotalStudents
FROM students;
GO
```

Expected result:

```text
7
```

### Step 3: Execute the Scheduled Backup

```powershell
Start-ScheduledTask `
    -TaskName "MSSQL Automated Backup"
```

Wait until the task has completed.

### Step 4: Identify the Latest Backup

```powershell
Get-ChildItem "D:\Backup\MSSQL" `
    -Filter "StudentDB_*.bak" |
    Sort-Object LastWriteTime -Descending |
    Select-Object -First 1
```

### Step 5: Verify the Remote Backup

```powershell
Get-ChildItem "\\192.168.1.20\SQLBackup" |
    Sort-Object LastWriteTime -Descending |
    Select-Object -First 1
```

Record the filename for the restoration exercise.

## 23. Database Restoration

A backup is useful only if the database can be restored successfully.

### Restoration Workflow

```mermaid
flowchart LR
    A[Backup Storage] --> B[Backup File]
    B --> C[RESTORE VERIFYONLY]
    C --> D[RESTORE DATABASE]
    D --> E[(Recovery Database)]
    E --> F[Data Verification]
    F --> G{Recovery Successful?}
    G -->|Yes| H[Backup Verified]
    G -->|No| I[Troubleshooting]
```

### Step 1: Identify a Backup File

Select a backup created after the additional student records were inserted.

Example:

```text
D:\Backup\MSSQL\StudentDB_20261208_163000.bak
```

Replace the example filename with the actual backup filename.

### Step 2: Inspect the Backup

```sql
RESTORE HEADERONLY
FROM DISK =
N'D:\Backup\MSSQL\StudentDB_20261208_163000.bak';
GO
```

### Step 3: Identify Logical Database Files

```sql
RESTORE FILELISTONLY
FROM DISK =
N'D:\Backup\MSSQL\StudentDB_20261208_163000.bak';
GO
```

Example logical file names:

| LogicalName | Type |
|-------------|------|
| StudentDB | D |
| StudentDB_log | L |

D represents a data file.

L represents a transaction log file.

### Step 4: Prepare a Recovery Directory

```powershell
New-Item -ItemType Directory `
    -Path "D:\Recovery" -Force
```

Ensure the SQL Server service account has the required permissions.

### Step 5: Restore into a Separate Database

```sql
USE master;
GO

RESTORE DATABASE StudentDB_Restore
FROM DISK =
N'D:\Backup\MSSQL\StudentDB_20261208_163000.bak'

WITH

MOVE N'StudentDB'
TO N'D:\Recovery\StudentDB_Restore.mdf',

MOVE N'StudentDB_log'
TO N'D:\Recovery\StudentDB_Restore_log.ldf',

RECOVERY,
CHECKSUM,
STATS = 10;
GO
```

> [!IMPORTANT]
> The logical file names must match the output of RESTORE FILELISTONLY.
>
> Databases containing additional data files require additional MOVE clauses.
>
> Use a new recovery database name and unused physical file paths.
>
> Do not use WITH REPLACE for this lab.

### Step 6: Verify the Restored Database

```sql
USE StudentDB_Restore;
GO

SELECT * FROM students
ORDER BY id;
GO
```

### Step 7: Verify the Record Count

```sql
SELECT COUNT(*) AS TotalStudents
FROM students;
GO
```

Expected result:

```text
7
```

### Step 8: Check Database Integrity

```sql
DBCC CHECKDB ('StudentDB_Restore')
WITH NO_INFOMSGS;
GO
```

Review the output for database integrity errors.

> [!WARNING]
> Never perform restoration testing directly on the original production database.
>
> Always use a separate recovery database or isolated recovery server.

## 24. Restore from a Remote Backup Server

This exercise simulates a situation where the local backup is unavailable.

### Step 1: List Remote Backup Files

```powershell
Get-ChildItem "\\192.168.1.20\SQLBackup"
```

### Step 2: Retrieve a Selected Backup

```powershell
Copy-Item `
    "\\192.168.1.20\SQLBackup\StudentDB_20261208_163000.bak" `
    "D:\Recovery\"
```

For an SSH-based backup server:

```powershell
scp `
    "mssql-backup-server:mssql-backup/StudentDB_20261208_163000.bak" `
    "D:\Recovery\"
```

### Step 3: Verify the Retrieved Backup

```powershell
Get-ChildItem "D:\Recovery\*.bak"
```

### Step 4: Inspect the Backup

```sql
RESTORE VERIFYONLY
FROM DISK =
N'D:\Recovery\StudentDB_20261208_163000.bak'
WITH CHECKSUM;
GO
```

### Step 5: Identify Logical File Names

```sql
RESTORE FILELISTONLY
FROM DISK =
N'D:\Recovery\StudentDB_20261208_163000.bak';
GO
```

### Step 6: Restore the Remote Backup

```sql
USE master;
GO

RESTORE DATABASE StudentDB_RemoteRestore
FROM DISK =
N'D:\Recovery\StudentDB_20261208_163000.bak'

WITH

MOVE N'StudentDB'
TO N'D:\Recovery\StudentDB_RemoteRestore.mdf',

MOVE N'StudentDB_log'
TO N'D:\Recovery\StudentDB_RemoteRestore_log.ldf',

RECOVERY,
CHECKSUM,
STATS = 10;
GO
```

### Step 7: Verify the Restored Data

```sql
USE StudentDB_RemoteRestore;
GO

SELECT * FROM students
ORDER BY id;
GO
```

### Step 8: Verify Database Integrity

```sql
DBCC CHECKDB ('StudentDB_RemoteRestore')
WITH NO_INFOMSGS;
GO
```

### Remote Recovery Architecture

```mermaid
flowchart LR
    A[Remote Backup Server] -->|SMB / SSH| B[Recovery Directory]
    B --> C[Database Backup File]
    C --> D[RESTORE DATABASE]
    D --> E[(Recovery Database)]
    E --> F[SQL Data Verification]
    F --> G[Database Integrity Check]
```

## 25. Backup Verification

Backup verification should involve multiple levels of checking.

| Level | Verification | Tool |
|-------|--------------|------|
| 1 | Backup file exists | Test-Path |
| 2 | Backup file is not empty | Get-Item |
| 3 | Backup metadata is readable | RESTORE HEADERONLY |
| 4 | Backup archive verification | RESTORE VERIFYONLY |
| 5 | Local and remote files match | Get-FileHash |
| 6 | Database restoration | RESTORE DATABASE |
| 7 | Database integrity | DBCC CHECKDB |
| 8 | Data correctness | SQL queries |
| 9 | Application functionality | Application testing |

### Generate a Local SHA-256 Checksum

```powershell
Get-FileHash `
    "D:\Backup\MSSQL\StudentDB_20261208_163000.bak" `
    -Algorithm SHA256
```

### Generate a Remote SHA-256 Checksum

```powershell
Get-FileHash `
    "\\192.168.1.20\SQLBackup\StudentDB_20261208_163000.bak" `
    -Algorithm SHA256
```

For a Linux backup server:

```powershell
ssh mssql-backup-server `
    "sha256sum ~/mssql-backup/StudentDB_20261208_163000.bak"
```

Matching checksum values indicate that the compared backup files contain identical data.

However, matching checksums alone do not prove that the database can be restored successfully.

## 26. Common Problems and Troubleshooting

### Problem 1: sqlcmd Is Not Recognized

Check whether sqlcmd is installed.

```powershell
Get-Command sqlcmd
```

Install sqlcmd or configure its executable path.

### Problem 2: SQL Server Connection Failed

Check SQL Server services.

```powershell
Get-Service -Name "MSSQL*"
```

Test connectivity.

```powershell
sqlcmd -S localhost -E -b `
    -Q "SELECT @@VERSION;"
```

Verify the SQL Server instance name.

### Problem 3: Login Failed

Check the Windows account.

```powershell
whoami
```

Verify that the account has a SQL Server login and the required database permissions.

### Problem 4: Cannot Open Backup Device

Example error:

```text
Cannot open backup device.
Operating system error 5 (Access is denied).
```

Check the backup directory permissions.

```powershell
Get-Acl "D:\Backup\MSSQL"
```

Ensure that the SQL Server service account can write to the directory.

### Problem 5: PowerShell Script Cannot Execute

Check the execution policy.

```powershell
Get-ExecutionPolicy -List
```

Verify that the script complies with organizational security policies.

### Problem 6: Task Scheduler Does Not Execute

Check the scheduled task.

```powershell
Get-ScheduledTaskInfo `
    -TaskName "MSSQL Automated Backup"
```

Verify:

- Task trigger.
- Task action.
- Windows account credentials.
- Script location.
- Execution policy.
- Task history.
- Script exit status.

### Problem 7: Remote Backup Server Is Unreachable

For SMB:

```powershell
Test-NetConnection 192.168.1.20 -Port 445
```

For SSH:

```powershell
Test-NetConnection 192.168.1.20 -Port 22
```

### Problem 8: Remote Directory Access Denied

```powershell
Test-Path "\\192.168.1.20\SQLBackup"
```

Verify SMB share permissions and filesystem permissions.

Use UNC paths instead of mapped drive letters for scheduled tasks.

Mapped drives may not be available in non-interactive Windows sessions.

### Problem 9: Robocopy Reports a Non-Zero Exit Code

Check the exit status.

```powershell
$LASTEXITCODE
```

Robocopy exit codes from 0 to 7 do not indicate a copy failure, although some represent conditions that should be reviewed.

Exit codes of 8 or higher indicate copy failures.

### Problem 10: SSH Authentication Failed

```powershell
ssh -v mssql-backup-server
```

Verify:

- SSH private key location.
- SSH key permissions.
- Remote authorized_keys configuration.
- Windows scheduled account.
- Remote server host key.

### Problem 11: Insufficient Disk Space

```powershell
Get-PSDrive -PSProvider FileSystem
```

Review the backup retention policy and available storage capacity.

### Problem 12: Database Restoration Failed

Check the backup archive.

```sql
RESTORE VERIFYONLY
FROM DISK =
N'D:\Recovery\StudentDB_20261208_163000.bak'
WITH CHECKSUM;
```

Check:

- SQL Server version compatibility.
- Backup file integrity.
- Logical database file names.
- Recovery directory permissions.
- Existing database names.
- Existing physical database files.
- Encryption certificates or keys, if applicable.

SQL Server backups generally cannot be restored to an older SQL Server major version.

### Troubleshooting Workflow

```mermaid
flowchart TD
    A[Backup Failure] --> B[Check Task Scheduler]
    B --> C[Check PowerShell Script]
    C --> D[Check Execution Logs]
    D --> E{Identify Error Type}

    E -->|SQL Error| F[Check Database Connection and Permissions]
    E -->|File Error| G[Check Paths and Disk Space]
    E -->|Network Error| H[Check SMB or SSH]
    E -->|Script Error| I[Check PowerShell Configuration]

    F --> J[Correct Configuration]
    G --> J
    H --> J
    I --> J

    J --> K[Execute Script Manually]
    K --> L{Successful?}

    L -->|No| D
    L -->|Yes| M[Verify Scheduled Execution]
    M --> N[Document Solution]
```

## 27. Recovery Objectives and Backup Strategy

### Recovery Point Objective (RPO)

RPO defines the maximum acceptable amount of data loss measured in time.

### Recovery Time Objective (RTO)

RTO defines the maximum acceptable duration required to restore a system after a failure.

### Example Backup Strategies

| System | Example Backup Schedule | Potential Recovery Point Interval |
|--------|-------------------------|-----------------------------------|
| Development Database | Daily full backup | 24 hours |
| Small Business System | Daily full backup and hourly log backup | 1 hour |
| Enterprise System | Weekly full, daily differential, and 15-minute log backup | 15 minutes |
| Critical System | Frequent log backups and additional recovery technologies | Based on requirements |

The stated recovery intervals assume successful backups and recoverable backup chains.

### 3-2-1 Backup Rule

```mermaid
flowchart TD
    A[(Production SQL Server)]
    A --> B[Local Database Backup]
    A --> C[Remote Backup Copy]

    B --> D[Local Backup Storage]
    C --> E[Off-site Backup Storage]
```

The 3-2-1 backup rule recommends:

- Three copies of important data.
- Two different types of storage media.
- One off-site backup copy.

This lab demonstrates the three-copy concept.

A separate backup server is not necessarily an off-site backup server.

Production environments should also consider immutable or offline backup copies.

## 28. Centralized Backup Architecture

Organizations may operate multiple database management systems across different operating systems.

A centralized backup server can receive backup files from heterogeneous database environments.

```mermaid
flowchart LR

    subgraph A["Linux Production Server"]
        direction TB

        PG[("PostgreSQL")]
        CRON["Cron Job"]
        BASH["Bash Script"]
        DUMP["pg_dump"]
        PGFILE["PostgreSQL .dump Files"]

        CRON --> BASH
        BASH --> DUMP
        PG --> DUMP
        DUMP --> PGFILE
    end

    subgraph B["Windows Production Server"]
        direction TB

        MSSQL[("Microsoft SQL Server")]
        TASK["Windows Task Scheduler"]
        PS["PowerShell Script"]
        SQLBACKUP["BACKUP DATABASE"]
        SQLFILE["MSSQL .bak Files"]

        TASK --> PS
        PS --> SQLBACKUP
        MSSQL --> SQLBACKUP
        SQLBACKUP --> SQLFILE
    end

    subgraph C["Centralized Backup Server"]
        direction TB

        SSH["SSH / SFTP"]
        SMB["SMB Network Share"]
        PGSTORE["PostgreSQL Backup Storage"]
        SQLSTORE["MSSQL Backup Storage"]
        RETENTION["Backup Retention"]
        MONITOR["Monitoring and Reporting"]

        SSH --> PGSTORE
        SMB --> SQLSTORE
        PGSTORE --> RETENTION
        SQLSTORE --> RETENTION
        PGSTORE --> MONITOR
        SQLSTORE --> MONITOR
    end

    PGFILE -->|"rsync + SSH"| SSH
    SQLFILE -->|"Robocopy + SMB"| SMB
    SQLFILE -.->|"Alternative: SCP"| SSH
    SSH -.-> SQLSTORE

    style A fill:#eff6ff,stroke:#2563eb,color:#1e3a8a
    style B fill:#fff7ed,stroke:#ea580c,color:#9a3412
    style C fill:#f0fdf4,stroke:#16a34a,color:#14532d
```

**Figure 2: Centralized Backup Architecture for Heterogeneous Database Systems**

### Example Centralized Backup Directory

```text
centralized-backup/
├── postgresql/
│   ├── server-a/
│   │   ├── cronlab_20261208_020000.dump
│   │   └── cronlab_20261209_020000.dump
│   └── server-b/
│
├── mssql/
│   ├── server-c/
│   │   ├── StudentDB_20261208_020000.bak
│   │   └── StudentDB_20261209_020000.bak
│   └── server-d/
│
├── logs/
├── reports/
└── recovery/
```

### Advantages of Centralized Backup

- Supports multiple database platforms.
- Simplifies backup administration.
- Centralizes backup monitoring.
- Improves storage management.
- Supports consistent retention policies.
- Facilitates disaster recovery planning.
- Supports centralized reporting and auditing.

### Security Considerations

- Use separate backup accounts for each production server.
- Restrict access to individual backup directories.
- Protect backup files using encryption where appropriate.
- Restrict network access to backup services.
- Implement independent backup retention.
- Prevent production accounts from deleting protected historical backups.
- Maintain offline or immutable backup copies.
- Perform regular restoration testing.

## 29. Final Lab Directory Structure

### Server A - Windows Production Server

```text
D:\
├── Backup\
│   └── MSSQL\
│       ├── StudentDB_manual.bak
│       ├── StudentDB_20261208_020000.bak
│       ├── StudentDB_20261209_020000.bak
│       └── StudentDB_20261210_020000.bak
│
├── Scripts\
│   ├── hello.ps1
│   └── mssql-backup.ps1
│
├── Logs\
│   └── mssql-backup.log
│
└── Recovery\
    ├── StudentDB_20261208_020000.bak
    ├── StudentDB_Restore.mdf
    ├── StudentDB_Restore_log.ldf
    ├── StudentDB_RemoteRestore.mdf
    └── StudentDB_RemoteRestore_log.ldf
```

### Server B - Backup Server

```text
SQLBackup/
├── StudentDB_20261208_020000.bak
├── StudentDB_20261209_020000.bak
└── StudentDB_20261210_020000.bak
```

### SQL Server Databases

| Database | Purpose |
|----------|---------|
| StudentDB | Original sample database |
| StudentDB_Restore | Local restoration testing |
| StudentDB_RemoteRestore | Remote restoration testing |

### Scheduled Task

```text
Task Scheduler Library
└── MSSQL Automated Backup
```

## 30. Practical Exercise

Complete the following tasks independently.

| Task | Requirement |
|------|-------------|
| 1 | Create a SQL Server database named StudentDB. |
| 2 | Create a students table. |
| 3 | Insert at least 10 sample records. |
| 4 | Perform a manual full database backup. |
| 5 | Verify the backup using RESTORE VERIFYONLY. |
| 6 | Execute database commands using sqlcmd. |
| 7 | Create timestamped backup files. |
| 8 | Develop mssql-backup.ps1. |
| 9 | Implement structured logging. |
| 10 | Configure Windows Task Scheduler. |
| 11 | Test automated database backup. |
| 12 | Configure a remote backup server. |
| 13 | Transfer backup files using Robocopy or SCP. |
| 14 | Compare local and remote SHA-256 checksums. |
| 15 | Implement a 30-day local backup retention policy. |
| 16 | Insert additional database records. |
| 17 | Restore a local backup into a separate database. |
| 18 | Retrieve and restore a remote backup. |
| 19 | Verify database integrity using DBCC CHECKDB. |
| 20 | Configure the final daily backup schedule. |
| 21 | Document the complete backup architecture. |
| 22 | Explain the proposed RPO and RTO. |

### Optional Advanced Exercise

For students using SQL Server Standard, Developer, or Enterprise editions with SQL Server Agent:

1. Create a SQL Server Agent backup job.
2. Configure a full backup schedule.
3. Configure differential backups.
4. Configure the appropriate recovery model.
5. Establish a valid backup chain.
6. Configure transaction log backups.
7. Perform point-in-time recovery testing.
8. Compare SQL Server Agent with Windows Task Scheduler.

## 31. Expected Deliverables

| Deliverable | Description |
|-------------|-------------|
| Architecture Diagram | Automated MSSQL backup architecture |
| SQL Script | Database schema and sample data |
| PowerShell Script | mssql-backup.ps1 |
| Scheduled Task | Windows Task Scheduler configuration |
| Local Backup Evidence | Timestamped .bak files |
| Remote Backup Evidence | Backup files on the remote server |
| Execution Logs | Successful and failed execution messages |
| Checksum Evidence | Matching SHA-256 checksums |
| Restoration Evidence | Restored database and SQL query results |
| Integrity Evidence | DBCC CHECKDB results |
| Retention Configuration | Local backup retention implementation |
| Recovery Report | Backup and restoration verification results |

> [!WARNING]
> Do not submit database credentials, SSH private keys, sensitive backup files, or confidential server information to public GitHub repositories.

## 32. Review Questions

1. What is the purpose of database backup?
2. What is the difference between Cron Job and Windows Task Scheduler?
3. What is the difference between Bash and PowerShell?
4. What is the purpose of sqlcmd?
5. What is the difference between full, differential, and transaction log backups?
6. What is the purpose of Windows Authentication?
7. Why should timestamped backup filenames be used?
8. What is the purpose of RESTORE VERIFYONLY?
9. Why should incomplete backup files use temporary filenames?
10. What is the purpose of Robocopy?
11. What is the difference between Robocopy and SCP?
12. Why should Robocopy exit codes be handled differently?
13. Why should the /MIR option be avoided for historical backups?
14. What is the purpose of SQL Server Agent?
15. Why is SQL Server Agent unavailable in SQL Server Express?
16. What is a backup retention policy?
17. Why should database restoration be performed in a separate database?
18. What is the purpose of DBCC CHECKDB?
19. What is the difference between RPO and RTO?
20. What are the advantages of a centralized backup server?
21. Why should backup restoration be tested regularly?
22. How can PostgreSQL and SQL Server share a centralized backup infrastructure?

## 33. Best Practices

- Schedule database backups regularly.
- Use timestamped backup filenames.
- Use Windows Authentication where appropriate.
- Use dedicated backup accounts.
- Apply the principle of least privilege.
- Avoid storing passwords inside PowerShell scripts.
- Restrict access to backup files.
- Use backup checksums.
- Verify backups before remote transfer.
- Preserve completed local backups when remote transfer fails.
- Use secure remote transfer protocols.
- Avoid destructive synchronization options.
- Implement appropriate retention policies.
- Prevent overlapping backup executions.
- Monitor execution logs and task history.
- Monitor available storage capacity.
- Perform regular restoration testing.
- Perform database integrity checks.
- Encrypt sensitive backups where appropriate.
- Maintain immutable or offline backup copies.
- Define appropriate RPO and RTO targets.
- Document backup and recovery procedures.

### Production Considerations

A production SQL Server backup strategy may also require:

- Full, differential, and transaction log backup schedules.
- Backup compression.
- Backup encryption.
- Backup of system databases.
- Backup of encryption certificates and private keys.
- SQL Server login and job configuration recovery.
- Centralized monitoring and failure notifications.
- Independent remote backup retention.
- High availability and disaster recovery infrastructure.

The appropriate backup strategy depends on database size, business requirements, SQL Server edition, and recovery objectives.

## 34. Summary

In this module, you have learned:

- Microsoft SQL Server backup concepts.
- Full, differential, and transaction log backups.
- Database backup using BACKUP DATABASE.
- Database restoration using RESTORE DATABASE.
- SQL execution using sqlcmd.
- Automation scripting using PowerShell.
- Backup scheduling using Windows Task Scheduler.
- SQL Server Agent as an alternative scheduler.
- Remote backup using Robocopy and SCP.
- Backup verification using RESTORE VERIFYONLY.
- File verification using SHA-256 checksums.
- Backup retention policies.
- Logging and troubleshooting.
- Database integrity checking using DBCC CHECKDB.
- Centralized backup architecture.
- Cross-platform database backup automation.

By completing this module, you have extended the automated backup solution introduced in Module 08 to Microsoft SQL Server running on Windows Server.

The combination of PostgreSQL and Microsoft SQL Server backup automation demonstrates how heterogeneous database systems can be integrated into a centralized backup and disaster recovery infrastructure.

> [!IMPORTANT]
> Disable temporary scheduled tasks after completing the lab.
>
> Retain only the intended production backup schedule.
>
> Remove unnecessary lab credentials and revoke dedicated SSH keys when the lab environment is no longer required.

## 35. Additional References

| Resource | Description |
|----------|-------------|
| [Microsoft SQL Server Backup and Restore](https://learn.microsoft.com/en-us/sql/relational-databases/backup-restore/back-up-and-restore-of-sql-server-databases) | Official SQL Server backup and recovery documentation. |
| [BACKUP Transact-SQL](https://learn.microsoft.com/en-us/sql/t-sql/statements/backup-transact-sql) | Reference for SQL Server backup commands. |
| [RESTORE Statements](https://learn.microsoft.com/en-us/sql/t-sql/statements/restore-statements-transact-sql) | Reference for database restoration commands. |
| [RESTORE VERIFYONLY](https://learn.microsoft.com/en-us/sql/t-sql/statements/restore-statements-verifyonly-transact-sql) | Documentation for backup verification. |
| [sqlcmd Utility](https://learn.microsoft.com/en-us/sql/tools/sqlcmd/sqlcmd-utility) | Documentation for command line SQL Server operations. |
| [PowerShell Documentation](https://learn.microsoft.com/en-us/powershell/) | Official PowerShell scripting documentation. |
| [Windows Task Scheduler](https://learn.microsoft.com/en-us/windows/win32/taskschd/task-scheduler-start-page) | Documentation for Windows task scheduling. |
| [ScheduledTasks PowerShell Module](https://learn.microsoft.com/en-us/powershell/module/scheduledtasks/) | PowerShell commands for managing scheduled tasks. |
| [SQL Server Agent](https://learn.microsoft.com/en-us/sql/ssms/agent/sql-server-agent) | Documentation for SQL Server job automation. |
| [Robocopy](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/robocopy) | Official Robocopy command reference. |
| [OpenSSH for Windows](https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh-overview) | Documentation for SSH and secure file transfer on Windows. |
| [Get-FileHash](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/get-filehash) | Documentation for file checksum verification. |
| [DBCC CHECKDB](https://learn.microsoft.com/en-us/sql/t-sql/database-console-commands/dbcc-checkdb-transact-sql) | Documentation for SQL Server database integrity checking. |
