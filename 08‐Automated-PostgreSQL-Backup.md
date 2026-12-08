# Module 08: Automated PostgreSQL Backup

## 1. Learning Objectives

By the end of this module, students should be able to:

- Understand the importance of database backup.
- Perform PostgreSQL backup using pg_dump.
- Restore a PostgreSQL database using pg_restore.
- Configure secure database authentication using .pgpass.
- Create an automated database backup shell script.
- Schedule database backups using Cron Job.
- Transfer database backup files to a remote server using rsync and SSH.
- Implement backup logging and retention policies.
- Verify database backup and restoration.
- Apply database backup best practices.

## 2. Introduction

Databases are critical components of modern information systems.

Database failure or data loss may occur due to:

- Hardware failure.
- Software failure.
- Human error.
- Accidental data deletion.
- Cybersecurity incidents.
- Database corruption.
- Natural disasters.

Regular database backups help organizations recover data and reduce operational disruption.

In this module, we will automate PostgreSQL database backup using the following technologies.

| Technology | Responsibility |
|------------|----------------|
| PostgreSQL | Database management system |
| pg_dump | Creates database backup files |
| pg_restore | Restores database backup files |
| Bash | Implements backup automation |
| Cron Job | Schedules database backups |
| rsync | Transfers backup files |
| SSH | Provides secure remote communication |
| Logging | Records backup execution results |
| find | Implements local backup retention |

## 3. Database Backup Concepts

### 3.1 Manual Backup

A database administrator executes the backup command manually.

```mermaid
flowchart LR
    A[Database Administrator] --> B[pg_dump]
    C[(PostgreSQL Database)] --> B
    B --> D[Backup File]
```

### 3.2 Automated Backup

A Cron Job executes a shell script according to a predefined schedule.

```mermaid
flowchart LR
    A[Cron Job] --> B[Backup Shell Script]
    B --> C[pg_dump]
    D[(PostgreSQL Database)] --> C
    C --> E[Backup File]
    E --> F[Remote Backup Server]
```

### 3.3 Logical vs Physical Backup

| Criteria | Logical Backup | Physical Backup |
|----------|----------------|-----------------|
| Backup content | Database objects and data | Database cluster files |
| PostgreSQL tool | pg_dump | pg_basebackup |
| Backup scope | Individual database | Entire database cluster |
| Portability | Generally higher | More version-dependent |
| Selective restoration | Supported with suitable formats | Limited |
| Point-in-time recovery | Not supported by pg_dump alone | Supported with appropriate WAL archiving |
| Complexity | Lower | Higher |

This module focuses on logical backup using pg_dump because it is suitable for learning database backup and automation.

## 4. Lab Architecture

The lab consists of two servers.

- Server A hosts the PostgreSQL database and executes the backup process.
- Server B stores remote copies of database backup files.

### 4.1 Architecture Overview

```mermaid
flowchart LR

    subgraph A["Server A - Production Server"]
        direction TB

        DB[("PostgreSQL Database<br/>cronlab")]
        CRON["Cron Job<br/>Daily at 2:00 AM"]
        SCRIPT["Shell Script<br/>postgres-backup.sh"]
        DUMP["pg_dump"]
        LOCAL["Local Backup Storage<br/>postgres-backup/"]
        AUTH["Database Authentication<br/>.pgpass"]
        LOG["Execution Log<br/>postgres-backup.log"]
        RETENTION["Local Backup Retention<br/>30 Days"]
        RSYNC["rsync"]

        CRON --> SCRIPT
        SCRIPT --> DUMP
        DB --> DUMP
        AUTH -.-> DUMP
        DUMP --> LOCAL
        LOCAL --> RSYNC
        SCRIPT --> RSYNC
        SCRIPT --> LOG
        SCRIPT --> RETENTION
        RETENTION -.-> LOCAL
    end

    subgraph B["Server B - Backup Server"]
        direction TB

        SSH["SSH Server<br/>TCP Port 22"]
        REMOTE["Remote Backup Storage<br/>postgres-backup/"]

        SSH --> REMOTE
    end

    subgraph C["Database Recovery"]
        direction TB

        RESTORE["pg_restore"]
        RECOVERY[("Restored Database<br/>cronlab_restore")]

        RESTORE --> RECOVERY
    end

    RSYNC -->|"Encrypted SSH Connection"| SSH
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

**Figure 1: Automated PostgreSQL Backup and Recovery Architecture**

### 4.2 Server Configuration

| Component | Server A | Server B |
|-----------|----------|----------|
| Role | Production Server | Backup Server |
| IP Address | 192.168.1.10 | 192.168.1.20 |
| Operating System | Ubuntu / macOS | Ubuntu |
| Username | student | backupuser |
| PostgreSQL | Required | Not required |
| PostgreSQL Client Tools | Required | Optional |
| Cron Job | Required | Optional |
| rsync | Required | Required |
| SSH | Client | Server |

### 4.3 Execution Workflow

1. Cron triggers the database backup script.
2. The shell script executes pg_dump.
3. pg_dump connects to PostgreSQL using database credentials.
4. A timestamped backup file is created.
5. The backup archive is checked.
6. rsync transfers the backup file to Server B through SSH.
7. Execution results are recorded in a log file.
8. Old local backup files are removed according to the retention policy.
9. Backup files can be retrieved and restored when required.

> [!NOTE]
> The IP addresses and usernames are examples. Replace them with your actual server configuration.
>
> This module reuses the SSH configuration created in Module 06.

## 5. Prepare the PostgreSQL Environment

### Step 1: Check PostgreSQL Client Tools

Execute the following commands on Server A.

```bash
psql --version
pg_dump --version
pg_restore --version
```

Identify their executable locations.

```bash
which psql
which pg_dump
which pg_restore
```

Example output on Ubuntu:

```text
/usr/bin/psql
/usr/bin/pg_dump
/usr/bin/pg_restore
```

Example output on macOS using Homebrew:

```text
/opt/homebrew/bin/psql
/opt/homebrew/bin/pg_dump
/opt/homebrew/bin/pg_restore
```

### Step 2: Install PostgreSQL if Required

For Ubuntu:

```bash
sudo apt update
sudo apt install postgresql postgresql-client
```

For macOS using Homebrew:

```bash
brew install postgresql
```

Follow the installation instructions for the installed PostgreSQL version.

### Step 3: Check PostgreSQL Availability

```bash
pg_isready -h localhost -p 5432
```

Expected output:

```text
localhost:5432 - accepting connections
```

### Step 4: Verify PostgreSQL Version Compatibility

The pg_dump version must not be older than the major version of the PostgreSQL server being backed up.

Using client tools from the same PostgreSQL major version is recommended for this lab.

> [!NOTE]
> If PostgreSQL is running inside Docker, ensure that the database port is accessible from the host running the backup script.
>
> Alternatively, pg_dump can be executed inside the PostgreSQL container.

## 6. Create a Sample PostgreSQL Database

Connect to PostgreSQL using an administrative account.

For Ubuntu:

```bash
sudo -u postgres psql
```

For macOS, depending on the installation:

```bash
psql -d postgres
```

### Step 1: Create a Database User

```sql
CREATE ROLE cronuser WITH LOGIN;
```

Set a password interactively.

```sql
\password cronuser
```

Enter a suitable password when prompted.

### Step 2: Create a Database

```sql
CREATE DATABASE cronlab OWNER cronuser;
```

Exit PostgreSQL.

```sql
\q
```

### Step 3: Connect to the Sample Database

```bash
psql -h localhost -p 5432 -U cronuser -d cronlab
```

Enter the password when prompted.

### Step 4: Create a Sample Table

```sql
CREATE TABLE students (
    id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    matric_no varchar(20) NOT NULL UNIQUE,
    name varchar(100) NOT NULL,
    email varchar(100) NOT NULL UNIQUE
);
```

### Step 5: Insert Sample Data

```sql
INSERT INTO students (matric_no, name, email)
VALUES
    ('S001', 'Ahmad', 'ahmad@example.com'),
    ('S002', 'Siti', 'siti@example.com'),
    ('S003', 'Kumar', 'kumar@example.com'),
    ('S004', 'Mei Ling', 'meiling@example.com'),
    ('S005', 'Daniel', 'daniel@example.com');
```

### Step 6: Verify the Data

```sql
SELECT * FROM students;
```

Expected result:

| id | matric_no | name | email |
|----|-----------|------|-------|
| 1 | S001 | Ahmad | ahmad@example.com |
| 2 | S002 | Siti | siti@example.com |
| 3 | S003 | Kumar | kumar@example.com |
| 4 | S004 | Mei Ling | meiling@example.com |
| 5 | S005 | Daniel | daniel@example.com |

Exit PostgreSQL.

```sql
\q
```

## 7. Understanding pg_dump

pg_dump is a PostgreSQL utility used to create a logical backup of a database.

### Basic Syntax

```bash
pg_dump [options] database_name
```

### Common Options

| Option | Description |
|--------|-------------|
| -h | Database server hostname |
| -p | Database server port |
| -U | Database username |
| -d | Database name |
| -F | Backup file format |
| -f | Output filename |
| -v | Verbose output |
| -w | Never prompt for a password |
| --schema-only | Backup database structure only |
| --data-only | Backup database data only |

### PostgreSQL Backup Formats

| Format | Option | Description | Restore Tool |
|--------|--------|-------------|--------------|
| Plain SQL | -Fp | SQL text file | psql |
| Custom | -Fc | Flexible archive format | pg_restore |
| Directory | -Fd | Directory-based archive | pg_restore |
| Tar | -Ft | Tar archive format | pg_restore |

The custom format supports compression and flexible restoration of database objects.

This module uses the custom format for automated database backups.

## 8. Perform a Manual Database Backup

### Step 1: Create a Backup Directory

```bash
mkdir -p ~/cron-demo/postgres-backup
chmod 700 ~/cron-demo/postgres-backup
```

### Step 2: Create a Plain SQL Backup

```bash
pg_dump -h localhost -p 5432 \
    -U cronuser -d cronlab \
    -Fp \
    -f ~/cron-demo/postgres-backup/cronlab.sql
```

Enter the database password when prompted.

### Step 3: Verify the Backup File

```bash
ls -lh ~/cron-demo/postgres-backup/
```

View the beginning of the SQL backup file.

```bash
head -n 20 ~/cron-demo/postgres-backup/cronlab.sql
```

### Step 4: Create a Custom Format Backup

```bash
pg_dump -h localhost -p 5432 \
    -U cronuser -d cronlab \
    -Fc \
    -f ~/cron-demo/postgres-backup/cronlab.dump
```

### Step 5: Verify the Custom Backup File

```bash
ls -lh ~/cron-demo/postgres-backup/
```

Example output:

```text
cronlab.sql
cronlab.dump
```

### Step 6: Inspect the Backup Archive

```bash
pg_restore -l ~/cron-demo/postgres-backup/cronlab.dump
```

The command displays the archive's table of contents, including database objects such as tables, sequences, constraints, and table data.

> [!IMPORTANT]
> A readable backup archive does not guarantee that all data can be restored successfully.
>
> A restoration test is required to verify backup usability.

## 9. Configure Passwordless Database Authentication

Cron Jobs execute without manual interaction.

Therefore, the backup script must be able to connect to PostgreSQL without requesting a password interactively.

PostgreSQL provides a password file named `.pgpass`.

### Step 1: Create the Password File

```bash
nano ~/.pgpass
```

### Step 2: Add Database Credentials

The format is:

```text
hostname:port:database:username:password
```

Example:

```text
localhost:5432:cronlab:cronuser:YOUR_DATABASE_PASSWORD
```

Replace `YOUR_DATABASE_PASSWORD` with the actual password.

Save and exit.

### Step 3: Set Secure File Permissions

```bash
chmod 600 ~/.pgpass
```

Verify the permissions.

```bash
ls -l ~/.pgpass
```

Expected permissions:

```text
-rw-------
```

### Step 4: Test Database Authentication

```bash
psql -h localhost -p 5432 \
    -U cronuser -d cronlab -w \
    -c "SELECT COUNT(*) FROM students;"
```

Expected output:

```text
 count
-------
     5
```

The command should execute without requesting a password.

### Step 5: Test Automated Backup Authentication

```bash
pg_dump -h localhost -p 5432 \
    -U cronuser -d cronlab \
    -w -Fc \
    -f ~/cron-demo/postgres-backup/auth-test.dump
```

### Authentication Architecture

```mermaid
flowchart LR
    A[Cron Job] --> B[Backup Script]
    B --> C[pg_dump]
    D[".pgpass"] -.->|Database Credentials| C
    C --> E[(PostgreSQL Database)]
    C --> F[Backup File]
```

> [!WARNING]
> The .pgpass file stores database passwords in plain text.
>
> Protect it using file permissions and operating system access controls.
>
> Never upload .pgpass to GitHub or include database passwords directly inside shell scripts.

## 10. Create Timestamped Backup Files

Using the same backup filename repeatedly may overwrite previous backup copies.

Timestamped filenames allow multiple backup versions to be retained.

### Step 1: Generate a Timestamp

```bash
date +%Y%m%d_%H%M%S
```

Example output:

```text
20261208_163000
```

### Step 2: Define a Backup Filename

```bash
BACKUP_FILE="cronlab_$(date +%Y%m%d_%H%M%S).dump"
```

Display the filename.

```bash
echo "$BACKUP_FILE"
```

Example output:

```text
cronlab_20261208_163000.dump
```

### Step 3: Create a Timestamped Backup

```bash
pg_dump -h localhost -p 5432 \
    -U cronuser -d cronlab \
    -w -Fc \
    -f "$HOME/cron-demo/postgres-backup/$BACKUP_FILE"
```

### Step 4: Verify Backup Versions

```bash
ls -lh ~/cron-demo/postgres-backup/
```

Example backup files:

```text
cronlab_20261208_163000.dump
cronlab_20261208_163500.dump
cronlab_20261208_164000.dump
```

Each execution creates a separately identifiable backup file.

## 11. Create a PostgreSQL Backup Shell Script

### Step 1: Prepare the Log Directory

```bash
mkdir -p ~/cron-demo/logs
chmod 700 ~/cron-demo/logs
```

### Step 2: Create the Backup Script

```bash
nano ~/cron-demo/postgres-backup.sh
```

### Step 3: Write the Script

```bash
#!/bin/bash

set -u
umask 077

# Database configuration
DB_HOST="localhost"
DB_PORT="5432"
DB_NAME="cronlab"
DB_USER="cronuser"

# PostgreSQL executable paths
PG_DUMP="/usr/bin/pg_dump"
PG_RESTORE="/usr/bin/pg_restore"

# Backup configuration
BACKUP_DIR="$HOME/cron-demo/postgres-backup"
TIMESTAMP=$(date +%Y%m%d_%H%M%S)

BACKUP_FILE="$BACKUP_DIR/${DB_NAME}_${TIMESTAMP}.dump"
TEMP_FILE="${BACKUP_FILE}.tmp"

START_TIME=$(date +%s)

export PGPASSFILE="$HOME/.pgpass"

# Logging function
log() {
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] [$1] $2"
}

# Remove incomplete backup files when the script exits
trap 'rm -f "$TEMP_FILE"' EXIT

log "INFO" "PostgreSQL backup started"
log "INFO" "Database: $DB_NAME"

# Create backup directory
if ! mkdir -p "$BACKUP_DIR"; then
    log "ERROR" "Unable to create backup directory"
    exit 1
fi

# Validate PostgreSQL tools
if [ ! -x "$PG_DUMP" ] || [ ! -x "$PG_RESTORE" ]; then
    log "ERROR" "PostgreSQL client tools not found"
    exit 1
fi

# Create database backup
"$PG_DUMP" \
    -h "$DB_HOST" \
    -p "$DB_PORT" \
    -U "$DB_USER" \
    -d "$DB_NAME" \
    -w -Fc \
    -f "$TEMP_FILE"

STATUS=$?

if [ "$STATUS" -ne 0 ]; then
    log "ERROR" "Database backup failed: exit status $STATUS"
    exit "$STATUS"
fi

# Check backup archive
if [ ! -s "$TEMP_FILE" ]; then
    log "ERROR" "Backup file is empty"
    exit 1
fi

if ! "$PG_RESTORE" -l "$TEMP_FILE" > /dev/null; then
    log "ERROR" "Backup archive check failed"
    exit 1
fi

# Rename the completed backup file
if ! mv "$TEMP_FILE" "$BACKUP_FILE"; then
    log "ERROR" "Unable to finalize backup file"
    exit 1
fi

log "SUCCESS" "Database backup completed"
log "INFO" "Backup file: $BACKUP_FILE"

# Calculate backup duration
END_TIME=$(date +%s)
DURATION=$((END_TIME - START_TIME))

log "INFO" "Execution duration: $DURATION seconds"

echo "----------------------------------------"

exit 0
```

> [!IMPORTANT]
> Update PG_DUMP and PG_RESTORE using the actual executable paths obtained from `which pg_dump` and `which pg_restore`.
>
> This is particularly important for macOS users who installed PostgreSQL through Homebrew.

### Step 4: Grant Execution Permission

```bash
chmod 700 ~/cron-demo/postgres-backup.sh
```

### Step 5: Check Script Syntax

```bash
/bin/bash -n ~/cron-demo/postgres-backup.sh
```

### Step 6: Execute the Script Manually

```bash
~/cron-demo/postgres-backup.sh
```

Example output:

```text
[2026-12-08 16:30:00] [INFO] PostgreSQL backup started
[2026-12-08 16:30:00] [INFO] Database: cronlab
[2026-12-08 16:30:01] [SUCCESS] Database backup completed
[2026-12-08 16:30:01] [INFO] Backup file: /home/student/cron-demo/postgres-backup/cronlab_20261208_163000.dump
[2026-12-08 16:30:01] [INFO] Execution duration: 1 seconds
----------------------------------------
```

### Step 7: Verify the Backup Files

```bash
ls -lht ~/cron-demo/postgres-backup/
```

### Step 8: Check the Exit Status

Execute the script again and immediately check its exit status.

```bash
~/cron-demo/postgres-backup.sh
echo $?
```

Expected exit status:

```text
0
```

### Understanding the Script

| Component | Purpose |
|-----------|---------|
| set -u | Detects references to undefined variables |
| umask 077 | Restricts permissions on newly created files |
| PGPASSFILE | Specifies the PostgreSQL password file |
| TIMESTAMP | Generates a unique timestamp for backup filenames |
| TEMP_FILE | Stores the backup while it is being created |
| trap | Removes incomplete temporary files when the script exits |
| pg_dump | Creates the database backup |
| pg_restore -l | Checks whether the archive table of contents is readable |
| mv | Renames a completed backup file |
| log() | Records structured execution messages |
| exit | Returns the execution result |

## 12. Automate PostgreSQL Backup Using Cron Job

### Step 1: Open Crontab

```bash
EDITOR=nano crontab -e
```

Disable temporary Cron Jobs from previous modules if they are still active.

### Step 2: Add the PostgreSQL Backup Job

```bash
* * * * * /bin/bash "$HOME/cron-demo/postgres-backup.sh" >> "$HOME/cron-demo/logs/postgres-backup.log" 2>&1
```

This Cron Job executes the database backup script every minute for testing purposes.

### Step 3: Verify the Cron Job

```bash
crontab -l
```

### Step 4: Wait for Scheduled Execution

Wait until the next scheduled minute.

### Step 5: Verify Backup Files

```bash
ls -lht ~/cron-demo/postgres-backup/
```

Example output:

```text
cronlab_20261208_163000.dump
cronlab_20261208_163100.dump
cronlab_20261208_163200.dump
```

### Step 6: Verify Execution Logs

```bash
tail -n 20 ~/cron-demo/logs/postgres-backup.log
```

### Step 7: Monitor Logs in Real Time

```bash
tail -f ~/cron-demo/logs/postgres-backup.log
```

Press `Ctrl + C` to stop monitoring.

> [!IMPORTANT]
> Running a full database backup every minute is intended only for this small lab database.
>
> Production backup frequency must consider database size, performance, storage capacity, and recovery requirements.

## 13. Test Database Changes

We will insert a new record and verify that a subsequent database backup contains the updated data.

### Step 1: Connect to PostgreSQL

```bash
psql -h localhost -p 5432 \
    -U cronuser -d cronlab -w
```

### Step 2: Insert a New Record

```sql
INSERT INTO students (matric_no, name, email)
VALUES ('S006', 'Aisyah', 'aisyah@example.com');
```

### Step 3: Verify the Updated Data

```sql
SELECT COUNT(*) FROM students;
```

Expected result:

```text
 count
-------
     6
```

Exit PostgreSQL.

```sql
\q
```

### Step 4: Wait for the Next Scheduled Backup

Wait until a new backup file has been generated.

### Step 5: Verify the Latest Backup

```bash
ls -lht ~/cron-demo/postgres-backup/
```

Record the filename of the latest completed backup.

The backup will be used in the restoration exercise.

## 14. Transfer Database Backups to a Remote Server

In Module 06, we configured SSH Key Authentication and an SSH host alias named `cron-backup-server`.

We will reuse that configuration.

### Step 1: Test SSH Connectivity

```bash
ssh cron-backup-server "hostname"
```

### Step 2: Create the Remote Backup Directory

```bash
ssh cron-backup-server \
    "mkdir -p ~/cron-demo/postgres-backup && chmod 700 ~/cron-demo/postgres-backup"
```

### Step 3: Verify the Remote Directory

```bash
ssh cron-backup-server \
    "ls -ld ~/cron-demo/postgres-backup/"
```

### Step 4: Perform a Dry Run

```bash
rsync -avn \
    --include='cronlab_*.dump' \
    --exclude='*' \
    ~/cron-demo/postgres-backup/ \
    cron-backup-server:cron-demo/postgres-backup/
```

### Step 5: Transfer Completed Backup Files

```bash
rsync -av \
    --include='cronlab_*.dump' \
    --exclude='*' \
    ~/cron-demo/postgres-backup/ \
    cron-backup-server:cron-demo/postgres-backup/
```

### Step 6: Verify Remote Backup Files

```bash
ssh cron-backup-server \
    "ls -lht ~/cron-demo/postgres-backup/"
```

### Remote Database Backup Architecture

```mermaid
flowchart LR
    A[(PostgreSQL Database)] --> B[pg_dump]
    B --> C[Completed Backup File]
    C --> D[rsync]
    D -->|SSH| E[Remote Backup Server]
    E --> F[Remote Backup Storage]
```

> [!NOTE]
> The backup files are transferred instead of the live PostgreSQL data directory.
>
> Do not use ordinary rsync to copy an active PostgreSQL data directory as a substitute for a consistent database backup.
>
> The --delete option is intentionally excluded to prevent local file deletion from automatically removing remote backup copies.

## 15. Integrate Remote Backup into the Shell Script

### Step 1: Edit the Backup Script

```bash
nano ~/cron-demo/postgres-backup.sh
```

### Step 2: Add Remote Backup Configuration

Add the following variables after the existing backup configuration.

```bash
RSYNC="/usr/bin/rsync"
SSH="/usr/bin/ssh"

REMOTE_DESTINATION="cron-backup-server:cron-demo/postgres-backup/"
```

### Step 3: Add Remote Synchronization

Insert the following code after the local backup file has been finalized and before the execution duration is calculated.

```bash
log "INFO" "Remote backup synchronization started"

"$RSYNC" -av \
    -e "$SSH -o BatchMode=yes" \
    --include="${DB_NAME}_*.dump" \
    --exclude='*' \
    "$BACKUP_DIR/" \
    "$REMOTE_DESTINATION"

REMOTE_STATUS=$?

if [ "$REMOTE_STATUS" -ne 0 ]; then
    log "ERROR" "Remote synchronization failed: exit status $REMOTE_STATUS"
    log "WARNING" "Local backup files have been retained"
    exit "$REMOTE_STATUS"
fi

log "SUCCESS" "Remote backup synchronization completed"
```

Save and exit.

### Step 4: Test the Updated Script

```bash
~/cron-demo/postgres-backup.sh
```

### Step 5: Verify the Remote Backup

```bash
ssh cron-backup-server \
    "ls -lht ~/cron-demo/postgres-backup/"
```

The script now creates a local database backup and synchronizes completed backup files to Server B.

If a previous remote transfer failed, subsequent executions can transfer the retained local backup files.

## 16. Implement a Backup Retention Policy

A retention policy defines how long backup files should be stored.

Without a retention policy, backup files may eventually consume all available disk space.

### Example Backup Retention Policy

| Backup Type | Example Retention |
|-------------|-------------------|
| Hourly Backup | 24 hours |
| Daily Backup | 30 days |
| Weekly Backup | 12 weeks |
| Monthly Backup | 12 months |
| Annual Backup | According to organizational policy |

For this lab, we will implement a 30-day local backup retention policy.

### Step 1: Preview Old Backup Files

```bash
find ~/cron-demo/postgres-backup/ \
    -type f \
    -name "cronlab_*.dump" \
    -mtime +30 \
    -print
```

### Step 2: Remove Old Backup Files

Only after verifying the matching files:

```bash
find ~/cron-demo/postgres-backup/ \
    -type f \
    -name "cronlab_*.dump" \
    -mtime +30 \
    -delete
```

The -mtime option uses file modification age in completed 24-hour periods.

### Step 3: Integrate Retention into the Backup Script

Add the following variable to the configuration section.

```bash
RETENTION_DAYS=30
```

Insert the following code after successful remote synchronization and before the execution duration is calculated.

```bash
log "INFO" "Local backup retention started"

if ! /usr/bin/find "$BACKUP_DIR" \
    -type f \
    -name "${DB_NAME}_*.dump" \
    -mtime "+$RETENTION_DAYS" \
    -print \
    -delete; then

    log "ERROR" "Local backup retention failed"
    exit 1
fi

log "SUCCESS" "Local backup retention completed"
```

### Retention Workflow

```mermaid
flowchart TD
    A[Database Backup] --> B{Local Backup Successful?}
    B -->|No| C[Record Error]
    B -->|Yes| D[Remote Synchronization]
    D --> E{Remote Synchronization Successful?}
    E -->|No| F[Retain Local Backup Files]
    E -->|Yes| G[Check Local Backup Age]
    G --> H{Retention Expired?}
    H -->|No| I[Keep Backup]
    H -->|Yes| J[Remove Old Local Backup]
```

> [!IMPORTANT]
> Local backup cleanup is performed only after successful remote synchronization.
>
> Remote backup retention must be managed separately on Server B.
>
> A 30-day local retention policy does not automatically implement a 30-day remote retention policy.

## 17. Complete PostgreSQL Backup Script

The following script combines database backup, archive checking, remote synchronization, logging, and local retention.

Replace the existing contents of `postgres-backup.sh` with this complete version.

```bash
#!/bin/bash

set -u
umask 077

# ==========================================
# Database Configuration
# ==========================================

DB_HOST="localhost"
DB_PORT="5432"
DB_NAME="cronlab"
DB_USER="cronuser"

export PGPASSFILE="$HOME/.pgpass"

# ==========================================
# Executable Paths
# ==========================================

PG_DUMP="/usr/bin/pg_dump"
PG_RESTORE="/usr/bin/pg_restore"
RSYNC="/usr/bin/rsync"
SSH="/usr/bin/ssh"

# ==========================================
# Backup Configuration
# ==========================================

BACKUP_DIR="$HOME/cron-demo/postgres-backup"

REMOTE_DESTINATION="cron-backup-server:cron-demo/postgres-backup/"

RETENTION_DAYS=30

TIMESTAMP=$(date +%Y%m%d_%H%M%S)

BACKUP_FILE="$BACKUP_DIR/${DB_NAME}_${TIMESTAMP}.dump"

TEMP_FILE="${BACKUP_FILE}.tmp"

START_TIME=$(date +%s)

# ==========================================
# Logging Function
# ==========================================

log() {
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] [$1] $2"
}

# ==========================================
# Temporary File Cleanup
# ==========================================

trap 'rm -f "$TEMP_FILE"' EXIT

# ==========================================
# Start Backup
# ==========================================

log "INFO" "PostgreSQL backup started"
log "INFO" "Database: $DB_NAME"

# ==========================================
# Validate Required Tools
# ==========================================

for TOOL in "$PG_DUMP" "$PG_RESTORE" "$RSYNC" "$SSH"
do
    if [ ! -x "$TOOL" ]; then
        log "ERROR" "Executable not found: $TOOL"
        exit 1
    fi
done

# ==========================================
# Prepare Backup Directory
# ==========================================

if ! mkdir -p "$BACKUP_DIR"; then
    log "ERROR" "Unable to create backup directory"
    exit 1
fi

# ==========================================
# Create Database Backup
# ==========================================

"$PG_DUMP" \
    -h "$DB_HOST" \
    -p "$DB_PORT" \
    -U "$DB_USER" \
    -d "$DB_NAME" \
    -w -Fc \
    -f "$TEMP_FILE"

STATUS=$?

if [ "$STATUS" -ne 0 ]; then
    log "ERROR" "Database backup failed: $STATUS"
    exit "$STATUS"
fi

# ==========================================
# Validate Backup Archive
# ==========================================

if [ ! -s "$TEMP_FILE" ]; then
    log "ERROR" "Backup file is empty"
    exit 1
fi

if ! "$PG_RESTORE" -l "$TEMP_FILE" > /dev/null; then
    log "ERROR" "Backup archive check failed"
    exit 1
fi

if ! mv "$TEMP_FILE" "$BACKUP_FILE"; then
    log "ERROR" "Unable to finalize backup file"
    exit 1
fi

log "SUCCESS" "Local database backup completed"
log "INFO" "Backup file: $BACKUP_FILE"

# ==========================================
# Remote Backup Synchronization
# ==========================================

log "INFO" "Remote synchronization started"

"$RSYNC" -av \
    -e "$SSH -o BatchMode=yes" \
    --include="${DB_NAME}_*.dump" \
    --exclude='*' \
    "$BACKUP_DIR/" \
    "$REMOTE_DESTINATION"

STATUS=$?

if [ "$STATUS" -ne 0 ]; then
    log "ERROR" "Remote synchronization failed: $STATUS"
    log "WARNING" "Local backup files have been retained"
    exit "$STATUS"
fi

log "SUCCESS" "Remote synchronization completed"

# ==========================================
# Local Backup Retention
# ==========================================

log "INFO" "Local backup retention started"

if ! /usr/bin/find "$BACKUP_DIR" \
    -type f \
    -name "${DB_NAME}_*.dump" \
    -mtime "+$RETENTION_DAYS" \
    -print \
    -delete; then

    log "ERROR" "Local backup retention failed"
    exit 1
fi

log "SUCCESS" "Local backup retention completed"

# ==========================================
# Execution Summary
# ==========================================

END_TIME=$(date +%s)

DURATION=$((END_TIME - START_TIME))

log "INFO" "Execution duration: $DURATION seconds"

log "SUCCESS" "PostgreSQL backup process completed"

echo "========================================"

exit 0
```

### Test the Complete Script

```bash
/bin/bash -n ~/cron-demo/postgres-backup.sh
```

Execute the script.

```bash
~/cron-demo/postgres-backup.sh
```

Example output:

```text
[2026-12-08 16:30:00] [INFO] PostgreSQL backup started
[2026-12-08 16:30:00] [INFO] Database: cronlab
[2026-12-08 16:30:01] [SUCCESS] Local database backup completed
[2026-12-08 16:30:01] [INFO] Remote synchronization started
[2026-12-08 16:30:02] [SUCCESS] Remote synchronization completed
[2026-12-08 16:30:02] [INFO] Local backup retention started
[2026-12-08 16:30:02] [SUCCESS] Local backup retention completed
[2026-12-08 16:30:02] [INFO] Execution duration: 2 seconds
[2026-12-08 16:30:02] [SUCCESS] PostgreSQL backup process completed
========================================
```

## 18. Configure the Final Backup Schedule

After successful testing, change the Cron Job schedule to execute once every day at 2:00 AM.

### Standard Cron Job

```bash
0 2 * * * /bin/bash "$HOME/cron-demo/postgres-backup.sh" >> "$HOME/cron-demo/logs/postgres-backup.log" 2>&1
```

### Ubuntu Cron Job with File Locking

To prevent overlapping backup executions:

```bash
0 2 * * * /usr/bin/flock -n "$HOME/cron-demo/postgres-backup.lock" /bin/bash "$HOME/cron-demo/postgres-backup.sh" >> "$HOME/cron-demo/logs/postgres-backup.log" 2>&1
```

### Daily Log Files

```bash
0 2 * * * /bin/bash "$HOME/cron-demo/postgres-backup.sh" >> "$HOME/cron-demo/logs/postgres-backup-$(date +\%Y-\%m-\%d).log" 2>&1
```

### Example Backup Schedules

| Cron Expression | Execution Schedule |
|-----------------|--------------------|
| * * * * * | Every minute |
| */5 * * * * | Every five minutes |
| 0 * * * * | Every hour |
| 0 */6 * * * | Every six hours |
| 0 2 * * * | Every day at 2:00 AM |
| 0 2 * * 0 | Every Sunday at 2:00 AM |
| 0 2 1 * * | First day of every month at 2:00 AM |

> [!IMPORTANT]
> Select only one active backup schedule.
>
> The flock command is not installed by default on macOS. An alternative locking mechanism is required when guaranteed prevention of overlapping executions is necessary.
>
> Use the appropriate server time zone for the intended backup schedule.

## 19. Understanding Database Restoration

A backup is useful only if the data can be restored when required.

PostgreSQL provides two common restoration approaches.

| Backup Format | Restore Tool |
|---------------|--------------|
| Plain SQL (.sql) | psql |
| Custom archive (.dump) | pg_restore |
| Directory archive | pg_restore |
| Tar archive | pg_restore |

### Database Restoration Architecture

```mermaid
flowchart LR
    A[Backup Storage] --> B[Backup File]
    B --> C[pg_restore]
    C --> D[(Recovery Database)]
    D --> E[Data Verification]
    E --> F{Recovery Successful?}
    F -->|Yes| G[Backup Verified]
    F -->|No| H[Troubleshooting]
```

## 20. Restore a PostgreSQL Database

We will restore a backup into a separate database named `cronlab_restore`.

This ensures that the original database remains unchanged.

### Step 1: Identify a Backup File

```bash
ls -lht ~/cron-demo/postgres-backup/
```

Select a completed backup created after the sixth student record was inserted.

### Step 2: Define the Backup File

```bash
BACKUP_FILE="$HOME/cron-demo/postgres-backup/cronlab_20261208_163000.dump"
```

Replace the example filename with the actual backup filename.

### Step 3: Inspect the Backup Archive

```bash
pg_restore -l "$BACKUP_FILE"
```

### Step 4: Create a Recovery Database

Connect to PostgreSQL using an administrative account.

For Ubuntu:

```bash
sudo -u postgres psql
```

For macOS, depending on the installation:

```bash
psql -d postgres
```

Create a new database.

```sql
CREATE DATABASE cronlab_restore OWNER cronuser;
```

Exit PostgreSQL.

```sql
\q
```

### Step 5: Configure Recovery Database Authentication

Edit the password file.

```bash
nano ~/.pgpass
```

Add another entry for the recovery database.

```text
localhost:5432:cronlab:cronuser:YOUR_DATABASE_PASSWORD
localhost:5432:cronlab_restore:cronuser:YOUR_DATABASE_PASSWORD
```

Verify file permissions.

```bash
chmod 600 ~/.pgpass
```

### Step 6: Restore the Database

```bash
pg_restore \
    -h localhost \
    -p 5432 \
    -U cronuser \
    -d cronlab_restore \
    -w \
    --no-owner \
    --no-privileges \
    --exit-on-error \
    "$BACKUP_FILE"
```

### Step 7: Check the Restore Exit Status

```bash
echo $?
```

Expected output:

```text
0
```

### Step 8: Connect to the Restored Database

```bash
psql -h localhost -p 5432 \
    -U cronuser -d cronlab_restore -w
```

### Step 9: Verify the Database Tables

```sql
\dt
```

### Step 10: Verify Restored Data

```sql
SELECT * FROM students ORDER BY id;
```

Expected result:

| id | matric_no | name | email |
|----|-----------|------|-------|
| 1 | S001 | Ahmad | ahmad@example.com |
| 2 | S002 | Siti | siti@example.com |
| 3 | S003 | Kumar | kumar@example.com |
| 4 | S004 | Mei Ling | meiling@example.com |
| 5 | S005 | Daniel | daniel@example.com |
| 6 | S006 | Aisyah | aisyah@example.com |

### Step 11: Verify the Number of Records

```sql
SELECT COUNT(*) FROM students;
```

Expected result:

```text
 count
-------
     6
```

Exit PostgreSQL.

```sql
\q
```

The successful restoration demonstrates that the selected backup contains usable database data.

> [!WARNING]
> Always perform restoration testing in a separate database.
>
> Do not restore directly into a production database without an approved recovery procedure.
>
> Use a newly created empty recovery database for each independent restoration test.

## 21. Restore a Database from the Remote Backup Server

This exercise simulates a situation where the local backup is unavailable but a remote backup copy still exists.

### Step 1: Create a Recovery Directory

```bash
mkdir -p ~/cron-demo/recovery
chmod 700 ~/cron-demo/recovery
```

### Step 2: List Remote Backup Files

```bash
ssh cron-backup-server \
    "ls -lht ~/cron-demo/postgres-backup/"
```

### Step 3: Retrieve a Selected Backup File

```bash
rsync -av \
    cron-backup-server:cron-demo/postgres-backup/cronlab_20261208_163000.dump \
    ~/cron-demo/recovery/
```

Replace the example filename with an actual remote backup filename.

### Step 4: Verify the Retrieved File

```bash
ls -lh ~/cron-demo/recovery/
```

### Step 5: Inspect the Backup Archive

```bash
pg_restore -l \
    ~/cron-demo/recovery/cronlab_20261208_163000.dump
```

### Step 6: Create a Separate Recovery Database

Using a PostgreSQL administrative account:

```sql
CREATE DATABASE cronlab_remote_restore OWNER cronuser;
```

Add the corresponding database entry to `.pgpass`.

```text
localhost:5432:cronlab_remote_restore:cronuser:YOUR_DATABASE_PASSWORD
```

### Step 7: Restore the Remote Backup

```bash
pg_restore \
    -h localhost \
    -p 5432 \
    -U cronuser \
    -d cronlab_remote_restore \
    -w \
    --no-owner \
    --no-privileges \
    --exit-on-error \
    ~/cron-demo/recovery/cronlab_20261208_163000.dump
```

### Step 8: Verify the Restored Data

```bash
psql -h localhost -p 5432 \
    -U cronuser \
    -d cronlab_remote_restore \
    -w \
    -c "SELECT * FROM students ORDER BY id;"
```

The restored records should match the data contained in the selected remote backup.

### Remote Recovery Workflow

```mermaid
flowchart LR
    A[Remote Backup Server] -->|rsync over SSH| B[Recovery Directory]
    B --> C[Backup Archive]
    C --> D[pg_restore]
    D --> E[(Recovery Database)]
    E --> F[Verify Tables and Data]
```

## 22. Backup Verification

Backup verification should involve more than checking whether a backup file exists.

### Verification Levels

| Level | Verification | Method |
|-------|--------------|--------|
| 1 | File exists | ls |
| 2 | File is not empty | test -s |
| 3 | Archive contents are readable | pg_restore -l |
| 4 | Local and remote files match | SHA-256 checksum |
| 5 | Database can be restored | pg_restore |
| 6 | Restored data is correct | SQL queries |
| 7 | Application works correctly | Application testing |

### Verify File Size

```bash
ls -lh "$BACKUP_FILE"
```

### Generate a SHA-256 Checksum

For Ubuntu:

```bash
sha256sum "$BACKUP_FILE"
```

For macOS:

```bash
shasum -a 256 "$BACKUP_FILE"
```

### Compare with the Remote Backup

```bash
ssh cron-backup-server \
    "sha256sum ~/cron-demo/postgres-backup/cronlab_20261208_163000.dump"
```

Ensure that the local and remote filenames refer to the same backup.

Matching SHA-256 checksum values indicate that the file contents are identical.

However, matching checksums alone do not prove that the database can be restored successfully.

> [!IMPORTANT]
> Restoration testing is an essential part of a reliable database backup strategy.

## 23. Recovery Point Objective and Recovery Time Objective

### 23.1 Recovery Point Objective (RPO)

RPO defines the maximum acceptable amount of data loss measured in time.

For example, if a database is backed up once every 24 hours, the potential data loss may approach 24 hours when a failure occurs before the next successful backup.

### 23.2 Recovery Time Objective (RTO)

RTO defines the maximum acceptable duration required to restore a system after a failure.

Recovery activities may include:

- Retrieving backup files.
- Preparing the recovery environment.
- Restoring the database.
- Verifying data integrity.
- Testing application functionality.
- Returning the system to operation.

### Example

```mermaid
flowchart LR
    A["2:00 AM<br/>Successful Backup"] --> B["10:00 AM<br/>Database Failure"]
    B --> C["10:30 AM<br/>Recovery Started"]
    C --> D["11:00 AM<br/>System Restored"]
```

In this example:

- Potential data loss: 8 hours.
- Actual recovery time: 1 hour.
- Backup recovery point: 2:00 AM.

### Comparison

| Criteria | RPO | RTO |
|----------|-----|-----|
| Full name | Recovery Point Objective | Recovery Time Objective |
| Focus | Acceptable data loss | Acceptable downtime |
| Measurement | Time before failure | Time after failure |
| Influenced by | Backup frequency | Recovery process |
| Example target | Maximum 24 hours of data loss | Restore within 2 hours |

> [!NOTE]
> RPO and RTO are recovery targets, not guaranteed outcomes.
>
> Failed backups, unavailable remote storage, and slow restoration may cause actual recovery results to exceed these targets.

## 24. Understanding the 3-2-1 Backup Rule

The 3-2-1 backup rule is a widely used backup strategy.

It recommends maintaining:

- 3 copies of important data, including the original.
- 2 different types of storage media.
- 1 copy stored off-site.

```mermaid
flowchart TD
    A[(Original PostgreSQL Database)]

    A --> B[Local Backup Copy]
    A --> C[Off-site Backup Copy]

    B --> D[Local Storage]
    C --> E[Remote or Cloud Storage]
```

### Application to This Lab

| Copy | Location |
|------|----------|
| Copy 1 | Original PostgreSQL database |
| Copy 2 | Local database backup directory |
| Copy 3 | Remote backup server |

This lab demonstrates the three-copy concept.

To fully implement the 3-2-1 rule, the organization must also ensure that different storage media are used and that at least one backup copy is located off-site.

Production environments should additionally consider immutable or offline backup copies to reduce the risk of ransomware and unauthorized deletion.

## 25. Logging and Monitoring

### Display the Latest Backup Logs

```bash
tail -n 30 ~/cron-demo/logs/postgres-backup.log
```

### Search for Errors

```bash
grep -F "[ERROR]" ~/cron-demo/logs/postgres-backup.log
```

### Search for Completed Backup Processes

```bash
grep -F "PostgreSQL backup process completed" \
    ~/cron-demo/logs/postgres-backup.log
```

### Count Completed Backup Processes

```bash
grep -Fc "PostgreSQL backup process completed" \
    ~/cron-demo/logs/postgres-backup.log
```

### Monitor Local Disk Space

```bash
df -h
```

### Check Local Backup Directory Size

```bash
du -sh ~/cron-demo/postgres-backup/
```

### Monitor Remote Disk Space

```bash
ssh cron-backup-server "df -h"
```

### Check Remote Backup Directory Size

```bash
ssh cron-backup-server \
    "du -sh ~/cron-demo/postgres-backup/"
```

### Monitoring Checklist

| Item | Expected Result |
|------|-----------------|
| Cron Job | Correct schedule |
| Database connection | Available |
| pg_dump execution | Successful |
| Backup file | Exists and is not empty |
| Archive check | Successful |
| Remote synchronization | Successful |
| Backup retention | Working |
| Local disk space | Sufficient |
| Remote disk space | Sufficient |
| Restoration test | Successful |

## 26. PostgreSQL Running Inside Docker

PostgreSQL is frequently deployed using Docker containers.

The backup process can also be automated when PostgreSQL runs inside Docker.

### Docker Backup Architecture

```mermaid
flowchart LR
    subgraph A["Docker Host"]
        CRON[Cron Job]
        SCRIPT[Backup Script]

        subgraph B["PostgreSQL Container"]
            DB[(PostgreSQL)]
            DUMP[pg_dump]
            DB --> DUMP
        end

        LOCAL[Local Backup File]

        CRON --> SCRIPT
        SCRIPT -->|docker exec| DUMP
        DUMP --> LOCAL
    end

    LOCAL -->|rsync over SSH| REMOTE[Remote Backup Server]
```

### Step 1: Identify the PostgreSQL Container

```bash
docker ps
```

Assume the container name is `postgres-db`.

### Step 2: Perform a Database Backup

```bash
docker exec postgres-db \
    pg_dump -U cronuser -d cronlab -w -Fc \
    > ~/cron-demo/postgres-backup/docker-cronlab.dump
```

This command executes pg_dump inside the PostgreSQL container and writes the backup file to the Docker host.

Do not use the `-t` option when redirecting a binary backup archive.

### Step 3: Verify the Backup File

```bash
ls -lh ~/cron-demo/postgres-backup/docker-cronlab.dump
```

### Step 4: Create a Timestamped Docker Backup

```bash
BACKUP_FILE="$HOME/cron-demo/postgres-backup/cronlab_$(date +%Y%m%d_%H%M%S).dump"

docker exec postgres-db \
    pg_dump -U cronuser -d cronlab -w -Fc \
    > "${BACKUP_FILE}.tmp"

STATUS=$?

if [ "$STATUS" -eq 0 ] && [ -s "${BACKUP_FILE}.tmp" ]; then
    mv "${BACKUP_FILE}.tmp" "$BACKUP_FILE"
    echo "Docker database backup created"
else
    rm -f "${BACKUP_FILE}.tmp"
    echo "Docker database backup failed"
fi
```

### Step 5: Inspect the Docker Backup Archive

If pg_restore is installed on the Docker host:

```bash
pg_restore -l "$BACKUP_FILE"
```

Alternatively, use pg_restore inside the container:

```bash
docker exec -i postgres-db pg_restore -l < "$BACKUP_FILE"
```

### Step 6: Restore into a Separate Database

Create an empty recovery database inside the PostgreSQL instance using an administrative account.

```sql
CREATE DATABASE cronlab_docker_restore OWNER cronuser;
```

Restore the backup.

```bash
docker exec -i postgres-db \
    pg_restore \
    -U cronuser \
    -d cronlab_docker_restore \
    -w \
    --no-owner \
    --no-privileges \
    --exit-on-error \
    < "$BACKUP_FILE"
```

### Native PostgreSQL vs Docker PostgreSQL

| Criteria | Native PostgreSQL | Docker PostgreSQL |
|----------|-------------------|-------------------|
| Backup command | pg_dump | docker exec + pg_dump |
| Script location | Operating system | Docker host |
| Cron Job location | Operating system | Docker host |
| Backup storage | Host directory | Host directory |
| Remote transfer | rsync | rsync |
| Restore tool | pg_restore | docker exec + pg_restore |

> [!IMPORTANT]
> The database user must have appropriate database permissions.
>
> Authentication inside the container depends on PostgreSQL configuration. The host's .pgpass file is not automatically available inside the container.
>
> Configure secure authentication inside the container if required.
>
> Ensure the user executing the Cron Job has permission to access Docker.
>
> Docker daemon access can provide extensive privileges and must be restricted appropriately.
>
> On macOS, Docker Desktop must be running for docker exec to work.

## 27. Common Problems and Troubleshooting

### Problem 1: pg_dump Command Not Found

Check the executable location.

```bash
which pg_dump
```

Update the executable path inside the backup script.

### Problem 2: Database Connection Refused

Check PostgreSQL availability.

```bash
pg_isready -h localhost -p 5432
```

For Ubuntu:

```bash
sudo systemctl status postgresql
```

For Docker:

```bash
docker ps
```

### Problem 3: Password Authentication Failed

Verify database credentials and the `.pgpass` file.

```bash
ls -l ~/.pgpass
```

Set the required permissions.

```bash
chmod 600 ~/.pgpass
```

Test non-interactive authentication.

```bash
psql -h localhost -p 5432 \
    -U cronuser -d cronlab -w \
    -c "SELECT current_database();"
```

### Problem 4: PostgreSQL Version Mismatch

Check the client version.

```bash
pg_dump --version
```

Check the server version.

```bash
psql -h localhost -p 5432 \
    -U cronuser -d cronlab -w \
    -c "SHOW server_version;"
```

Install compatible PostgreSQL client tools if necessary.

### Problem 5: Backup File Is Empty

Check the backup execution log.

```bash
tail -n 30 ~/cron-demo/logs/postgres-backup.log
```

Check available disk space.

```bash
df -h
```

Execute the backup script manually and inspect the reported errors.

### Problem 6: Remote Backup Failed

Test SSH connectivity.

```bash
ssh -o BatchMode=yes cron-backup-server "hostname"
```

Check remote disk space.

```bash
ssh cron-backup-server "df -h"
```

Check remote backup directory permissions.

```bash
ssh cron-backup-server \
    "ls -ld ~/cron-demo/postgres-backup/"
```

### Problem 7: Backup Restoration Failed

Inspect the backup archive.

```bash
pg_restore -l "$BACKUP_FILE"
```

Verify that the recovery database exists and is empty.

Check database permissions, required extensions, PostgreSQL version compatibility, and the actual restoration error.

### Problem 8: Cron Job Does Not Execute

Check the Cron Job configuration.

```bash
crontab -l
```

Check script syntax.

```bash
/bin/bash -n ~/cron-demo/postgres-backup.sh
```

Execute the script manually.

```bash
/bin/bash ~/cron-demo/postgres-backup.sh
```

Check execution logs.

```bash
tail -n 30 ~/cron-demo/logs/postgres-backup.log
```

Refer to Module 07 for additional troubleshooting techniques.

## 28. Final Lab Directory Structure

### Server A - Production Server

```text
cron-demo/
├── source/
├── backup/
├── postgres-backup/
│   ├── cronlab.sql
│   ├── cronlab.dump
│   ├── cronlab_20261208_163000.dump
│   ├── cronlab_20261208_163100.dump
│   └── cronlab_20261208_163200.dump
│
├── recovery/
│   └── cronlab_20261208_163000.dump
│
├── logs/
│   ├── backup.log
│   ├── remote-backup.log
│   └── postgres-backup.log
│
├── hello.sh
├── backup.sh
├── remote-backup.sh
├── postgres-backup.sh
└── postgres-backup.lock
```

Database authentication:

```text
~/.pgpass
```

SSH configuration:

```text
~/.ssh/
├── config
├── cron_lab_ed25519
├── cron_lab_ed25519.pub
└── known_hosts
```

### Server B - Backup Server

```text
cron-demo/
├── backup/
└── postgres-backup/
    ├── cronlab_20261208_163000.dump
    ├── cronlab_20261208_163100.dump
    └── cronlab_20261208_163200.dump
```

### PostgreSQL Databases

| Database | Purpose |
|----------|---------|
| cronlab | Original sample database |
| cronlab_restore | Local restoration testing |
| cronlab_remote_restore | Remote restoration testing |
| cronlab_docker_restore | Optional Docker restoration testing |

## 29. Practical Exercise

Complete the following tasks independently.

| Task | Requirement |
|------|-------------|
| 1 | Create a PostgreSQL database named cronlab. |
| 2 | Create a students table. |
| 3 | Insert at least 10 sample records. |
| 4 | Perform a manual SQL backup. |
| 5 | Perform a custom format backup. |
| 6 | Configure .pgpass authentication. |
| 7 | Create a timestamped database backup. |
| 8 | Develop postgres-backup.sh. |
| 9 | Implement structured logging. |
| 10 | Schedule database backup every minute. |
| 11 | Transfer backup files to a remote server. |
| 12 | Implement a 30-day local backup retention policy. |
| 13 | Insert additional database records. |
| 14 | Verify that a new backup is generated. |
| 15 | Restore a local backup into a separate database. |
| 16 | Retrieve and restore a remote backup. |
| 17 | Verify the restored database records. |
| 18 | Change the backup schedule to daily at 2:00 AM. |
| 19 | Document the complete backup architecture. |
| 20 | Explain the proposed RPO and RTO. |

### Optional Advanced Exercise

For students using Docker:

1. Deploy PostgreSQL using Docker.
2. Create a sample database inside the container.
3. Execute pg_dump using docker exec.
4. Store the backup file on the Docker host.
5. Transfer the backup to a remote server.
6. Restore the backup into a separate database.
7. Verify the restored data.

## 30. Expected Deliverables

Students should provide the following evidence after completing the practical exercise.

| Deliverable | Description |
|-------------|-------------|
| Architecture Diagram | Complete automated database backup architecture |
| SQL Script | Database schema and sample data |
| Shell Script | postgres-backup.sh |
| Cron Configuration | Automated backup schedule |
| Local Backup Evidence | List of timestamped backup files |
| Remote Backup Evidence | List of files on the remote server |
| Execution Log | Successful backup execution messages |
| Restoration Evidence | SQL query results from the restored database |
| Retention Configuration | Backup retention implementation |
| Recovery Report | Backup and restoration verification results |

> [!WARNING]
> Do not submit database passwords, .pgpass files, SSH private keys, or backup files containing sensitive information to GitHub.

## 31. Review Questions

1. Why are database backups important?
2. What is the difference between logical and physical backup?
3. What is the purpose of pg_dump?
4. What is the purpose of pg_restore?
5. What is the difference between plain SQL and custom backup formats?
6. Why is .pgpass required for non-interactive password authentication?
7. Why must .pgpass have restricted file permissions?
8. What are the advantages of timestamped backup filenames?
9. Why should incomplete backup files use temporary filenames?
10. What is the purpose of a backup retention policy?
11. Why should database backups be stored on a separate server?
12. Why should --delete be avoided for remote backup synchronization?
13. What is the difference between RPO and RTO?
14. What is the 3-2-1 backup rule?
15. Why is checking the backup file size insufficient?
16. Why should restoration testing use a separate database?
17. How can PostgreSQL running inside Docker be backed up?
18. What happens when remote backup synchronization fails?
19. Why should overlapping backup executions be prevented?
20. Why is restoration testing essential for database backup verification?

## 32. Best Practices

- Perform database backups regularly.
- Use timestamped backup filenames.
- Use secure database authentication.
- Avoid storing passwords inside shell scripts.
- Restrict backup file permissions.
- Use compatible PostgreSQL client tools.
- Validate backup archives before transferring them.
- Preserve local backups when remote synchronization fails.
- Store backup copies on a separate server.
- Use SSH Key Authentication for remote transfers.
- Implement appropriate local and remote retention policies.
- Avoid overlapping backup executions.
- Monitor backup execution logs.
- Monitor local and remote storage capacity.
- Test database restoration regularly.
- Encrypt sensitive backup files at rest where appropriate.
- Consider offline or immutable backup storage.
- Document backup and recovery procedures.
- Define appropriate RPO and RTO targets.
- Follow the organization's security and disaster recovery policies.

### Production Considerations

This lab demonstrates a basic automated logical backup solution.

A production PostgreSQL backup strategy may also require:

- Backup of cluster-wide roles and tablespaces using pg_dumpall --globals-only.
- Physical database backups using pg_basebackup.
- Write-Ahead Log (WAL) archiving.
- Point-in-Time Recovery (PITR).
- Centralized monitoring and failure notifications.
- Backup encryption and key management.
- Independent remote retention policies.
- High availability and disaster recovery infrastructure.

These requirements depend on database size, operational needs, security requirements, and recovery objectives.

## 33. Complete Lab Learning Journey

The following diagram summarizes the progression from Module 01 to Module 08.

```mermaid
flowchart TD

    A["Module 01<br/>Introduction to Cron Job"]

    B["Module 02<br/>Understanding Cron Expression"]

    C["Module 03<br/>File Synchronization Using rsync"]

    D["Module 04<br/>Creating Your First Cron Job"]

    E["Module 05<br/>Cron Job Using Shell Script"]

    F["Module 06<br/>Cron Job Between Two Servers"]

    G["Module 07<br/>Logging and Troubleshooting"]

    H["Module 08<br/>Automated PostgreSQL Backup"]

    I["Complete Automated Backup<br/>and Recovery Solution"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
    H --> I

    classDef basic fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef intermediate fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef advanced fill:#dcfce7,stroke:#16a34a,color:#14532d

    class A,B,C,D basic
    class E,F,G intermediate
    class H,I advanced
```

| Module | Main Competency |
|--------|-----------------|
| Module 01 | Understand task automation |
| Module 02 | Define execution schedules |
| Module 03 | Synchronize files |
| Module 04 | Automate file synchronization |
| Module 05 | Develop reusable automation scripts |
| Module 06 | Implement remote synchronization |
| Module 07 | Monitor and troubleshoot automation |
| Module 08 | Implement automated database backup and recovery |

## 34. Summary

In this module, you have learned:

- Database backup concepts.
- PostgreSQL logical backup.
- Database backup using pg_dump.
- Database restoration using pg_restore.
- Secure authentication using .pgpass.
- Timestamped database backups.
- Database backup automation using Bash.
- Backup scheduling using Cron Job.
- Remote database backup using rsync and SSH.
- Backup retention policies.
- Backup logging and monitoring.
- Local and remote database restoration.
- Backup verification.
- Recovery Point Objective and Recovery Time Objective.
- The 3-2-1 backup rule.
- PostgreSQL backup in Docker environments.

By completing this module, you have successfully integrated Cron Job, Bash Shell Script, PostgreSQL, rsync, SSH, logging, and recovery procedures into a complete automated database backup lab.

These skills are applicable to system administration, database administration, cloud computing, DevOps, and disaster recovery.

> [!IMPORTANT]
> Disable temporary Cron Jobs after completing the lab.
>
> Retain only the intended backup schedule if the backup system will continue to operate.
>
> Remove unnecessary lab credentials and revoke dedicated SSH keys when the lab environment is no longer required.

## 35. Additional References

| Resource | Description |
|----------|-------------|
| [PostgreSQL Backup and Restore](https://www.postgresql.org/docs/current/backup.html) | Official documentation for PostgreSQL backup and recovery. |
| [PostgreSQL pg_dump](https://www.postgresql.org/docs/current/app-pgdump.html) | Official documentation for logical database backup. |
| [PostgreSQL pg_restore](https://www.postgresql.org/docs/current/app-pgrestore.html) | Official documentation for database restoration. |
| [PostgreSQL pg_dumpall](https://www.postgresql.org/docs/current/app-pg-dumpall.html) | Documentation for backing up multiple databases and global objects. |
| [PostgreSQL Password File](https://www.postgresql.org/docs/current/libpq-pgpass.html) | Documentation for .pgpass authentication. |
| [PostgreSQL pg_basebackup](https://www.postgresql.org/docs/current/app-pgbasebackup.html) | Documentation for physical database backup. |
| [PostgreSQL Continuous Archiving and PITR](https://www.postgresql.org/docs/current/continuous-archiving.html) | Documentation for WAL archiving and point-in-time recovery. |
| [Official PostgreSQL Docker Image](https://hub.docker.com/_/postgres) | Documentation for PostgreSQL deployment using Docker. |
| [Docker Exec Documentation](https://docs.docker.com/reference/cli/docker/container/exec/) | Reference for executing commands inside Docker containers. |
| [Official rsync Manual](https://download.samba.org/pub/rsync/rsync.1) | Documentation for remote file synchronization. |
| [GNU Bash Reference Manual](https://www.gnu.org/software/bash/manual/bash.html) | Official Bash scripting documentation. |
| [Linux Crontab Manual](https://man7.org/linux/man-pages/man5/crontab.5.html) | Reference for automated task scheduling. |
