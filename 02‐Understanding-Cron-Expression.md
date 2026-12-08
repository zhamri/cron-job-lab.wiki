# Module 02: Understanding Cron Expression

## 1. Learning Objectives

By the end of this module, students should be able to:

- Understand the structure of a Cron Expression.
- Identify the five scheduling fields.
- Understand special characters used in Cron Expressions.
- Construct Cron Expressions for different scheduling requirements.
- Interpret existing Cron Expressions.

## 2. What is a Cron Expression?

A **Cron Expression** is a string that defines when a scheduled task should be executed.

It consists of five scheduling fields followed by a command or script.

The general syntax is:

```text
* * * * * command
```

For example:

```bash
0 2 * * * /home/user/backup.sh
```

This Cron Job executes the `backup.sh` script every day at 2:00 AM.

## 3. Cron Expression Structure

A standard Cron Expression consists of five fields.

```text
* * * * * command
│ │ │ │ │
│ │ │ │ └── Day of Week  (0-6)
│ │ │ └──── Month        (1-12)
│ │ └────── Day of Month (1-31)
│ └──────── Hour         (0-23)
└────────── Minute       (0-59)
```

| Position | Field | Allowed Values |
|----------|-------|----------------|
| 1 | Minute | 0-59 |
| 2 | Hour | 0-23 |
| 3 | Day of Month | 1-31 |
| 4 | Month | 1-12 |
| 5 | Day of Week | 0-6 |

### Day of Week

| Value | Day |
|-------|-----|
| 0 | Sunday |
| 1 | Monday |
| 2 | Tuesday |
| 3 | Wednesday |
| 4 | Thursday |
| 5 | Friday |
| 6 | Saturday |

> [!NOTE]
> Cron uses the 24-hour time format. For example, 14 represents 2:00 PM and 23 represents 11:00 PM.

## 4. Special Characters

Cron Expressions use special characters to define flexible schedules.

| Character | Description | Example | Meaning |
|-----------|-------------|---------|---------|
| `*` | Any value | `*` | Every allowed value |
| `,` | List of values | `1,3,5` | Values 1, 3, and 5 |
| `-` | Range of values | `1-5` | Values from 1 to 5 |
| `/` | Step value | `*/5` | Every 5 units |

### 4.1 Asterisk (*)

The asterisk represents every allowed value in a field.

```bash
* * * * *
```

Execution: Every minute.

### 4.2 Comma (,)

The comma specifies multiple values.

```bash
0 8,12,17 * * *
```

Execution: Every day at:

- 8:00 AM
- 12:00 PM
- 5:00 PM

### 4.3 Hyphen (-)

The hyphen specifies a range of values.

```bash
0 8 * * 1-5
```

Execution: Every Monday to Friday at 8:00 AM.

### 4.4 Slash (/)

The slash specifies an interval or step value.

```bash
*/5 * * * *
```

Execution: Every five minutes.

For example:

```text
10:00
10:05
10:10
10:15
10:20
```

## 5. Common Cron Expressions

### 5.1 Minute-Based Scheduling

| Cron Expression | Description |
|-----------------|-------------|
| `* * * * *` | Every minute |
| `*/5 * * * *` | Every 5 minutes |
| `*/10 * * * *` | Every 10 minutes |
| `*/15 * * * *` | Every 15 minutes |
| `*/30 * * * *` | Every 30 minutes |

### 5.2 Hour-Based Scheduling

| Cron Expression | Description |
|-----------------|-------------|
| `0 * * * *` | Every hour |
| `0 */2 * * *` | Every 2 hours |
| `0 */4 * * *` | Every 4 hours |
| `0 */6 * * *` | Every 6 hours |
| `0 */12 * * *` | Every 12 hours |

### 5.3 Daily Scheduling

| Cron Expression | Description |
|-----------------|-------------|
| `0 0 * * *` | Every day at midnight |
| `0 2 * * *` | Every day at 2:00 AM |
| `0 8 * * *` | Every day at 8:00 AM |
| `30 12 * * *` | Every day at 12:30 PM |
| `0 18 * * *` | Every day at 6:00 PM |
| `30 23 * * *` | Every day at 11:30 PM |

### 5.4 Weekly Scheduling

| Cron Expression | Description |
|-----------------|-------------|
| `0 2 * * 0` | Every Sunday at 2:00 AM |
| `0 8 * * 1` | Every Monday at 8:00 AM |
| `0 17 * * 5` | Every Friday at 5:00 PM |
| `0 8 * * 1-5` | Every weekday at 8:00 AM |
| `0 9 * * 0,6` | Every weekend at 9:00 AM |

### 5.5 Monthly and Yearly Scheduling

| Cron Expression | Description |
|-----------------|-------------|
| `0 0 1 * *` | First day of every month at midnight |
| `0 2 15 * *` | 15th day of every month at 2:00 AM |
| `0 0 1 */3 *` | First day of January, April, July, and October |
| `0 0 1 1 *` | Every January 1 at midnight |
| `0 0 31 12 *` | Every December 31 at midnight |

## 6. Special Cron Keywords

Cron also supports predefined scheduling keywords.

| Keyword | Equivalent Expression | Description |
|---------|-----------------------|-------------|
| `@hourly` | `0 * * * *` | Every hour |
| `@daily` | `0 0 * * *` | Every day |
| `@midnight` | `0 0 * * *` | Every day at midnight |
| `@weekly` | `0 0 * * 0` | Every Sunday at midnight |
| `@monthly` | `0 0 1 * *` | First day of every month |
| `@yearly` | `0 0 1 1 *` | First day of every year |
| `@reboot` | Not applicable | When the Cron daemon starts |

Example:

```bash
@daily /home/user/backup.sh
```

The above command is equivalent to:

```bash
0 0 * * * /home/user/backup.sh
```

> [!NOTE]
> Special keyword support may vary depending on the Cron implementation and operating system.

## 7. Practical Examples

The following examples demonstrate how Cron Expressions can be applied to real-world tasks.

| Task | Cron Expression |
|------|-----------------|
| Synchronize files every minute | `* * * * *` |
| Monitor server status every 5 minutes | `*/5 * * * *` |
| Generate reports every hour | `0 * * * *` |
| Back up PostgreSQL every day at 2:00 AM | `0 2 * * *` |
| Synchronize files every day at midnight | `0 0 * * *` |
| Perform server maintenance every Sunday at 3:00 AM | `0 3 * * 0` |
| Generate monthly reports | `0 8 1 * *` |

## 8. Hands-on Exercise

### Step 1: Open Cron Expression Editor

Visit the following website:

https://crontab.guru/

Crontab Guru is an online tool for constructing and interpreting Cron Expressions.

### Step 2: Test a Cron Expression

Enter the following expression:

```text
*/5 * * * *
```

Expected interpretation:

```text
At every 5th minute.
```

### Step 3: Test Different Expressions

Enter each of the following expressions and observe the results.

```text
0 2 * * *
```

```text
30 8 * * 1-5
```

```text
0 8,12,17 * * *
```

```text
0 0 1 * *
```

```text
*/15 8-17 * * 1-5
```

### Step 4: Construct Your Own Cron Expressions

Complete the following table.

| No. | Scheduling Requirement | Cron Expression |
|-----|------------------------|-----------------|
| 1 | Every minute | |
| 2 | Every 10 minutes | |
| 3 | Every hour | |
| 4 | Every day at 3:00 AM | |
| 5 | Every day at 10:30 PM | |
| 6 | Every Monday at 8:00 AM | |
| 7 | Every weekday at 9:00 AM | |
| 8 | Every Sunday at midnight | |
| 9 | First day of every month at 2:00 AM | |
| 10 | Every 15 minutes during hours 8 to 17 on weekdays | |

Use Crontab Guru to verify your answers.

## 9. Common Mistakes

### Mistake 1: Incorrect Field Order

Incorrect:

```text
2 0 * * *
```

This expression executes every day at 12:02 AM.

Correct expression for 2:00 AM:

```text
0 2 * * *
```

### Mistake 2: Using the 12-Hour Time Format

Incorrect expression for 2:00 PM:

```text
0 2 * * *
```

Correct:

```text
0 14 * * *
```

### Mistake 3: Confusing a Specific Minute with an Interval

The following expression executes at minute 5 of every hour:

```text
5 * * * *
```

The following expression executes every five minutes:

```text
*/5 * * * *
```

### Mistake 4: Using Invalid Values

Incorrect:

```text
60 25 * * *
```

The minute field must be between 0 and 59, while the hour field must be between 0 and 23.

### Mistake 5: Combining Day of Month and Day of Week

Consider the following expression:

```text
0 8 1 * 1
```

In standard Unix Cron, this expression executes at 8:00 AM on the first day of every month OR every Monday.

It does not mean the first Monday of every month.

> [!IMPORTANT]
> When both Day of Month and Day of Week are restricted, standard Unix Cron uses OR logic between these two fields.

### Mistake 6: Ignoring the Server Time Zone

Cron Jobs normally execute according to the time zone of the machine running Cron.

Check the current system date and time:

```bash
date
```

Check the current time zone:

```bash
date +%Z
```

For Ubuntu users:

```bash
timedatectl
```

For macOS users:

```bash
sudo systemsetup -gettimezone
```

> [!WARNING]
> A Cron Job scheduled at 2:00 AM on a server using UTC will execute at 10:00 AM in Malaysia (UTC+8).

## 10. Review Questions

1. What is a Cron Expression?
2. How many scheduling fields are used in a standard Cron Expression?
3. What is the purpose of the asterisk (*) character?
4. What is the difference between `5` and `*/5` in the minute field?
5. Write a Cron Expression that executes every day at midnight.
6. Write a Cron Expression that executes every Friday at 5:00 PM.
7. Write a Cron Expression that executes every 30 minutes.
8. Why is the server time zone important when configuring Cron Jobs?

## 11. Summary

In this module, you have learned:

- The structure of a Cron Expression.
- The five scheduling fields.
- Special characters used in Cron Expressions.
- Minute-based, hourly, daily, weekly, and monthly scheduling.
- Special Cron keywords.
- Common scheduling mistakes.
- How to construct and validate Cron Expressions.

Understanding Cron Expressions is essential for configuring automated tasks accurately and efficiently.

In the next module, you will learn how to synchronize files between two locations using `rsync`.


## 12. Additional References

The following resources provide additional information, examples, and interactive tools to help you understand Cron Expressions.

| Resource | Description |
|----------|-------------|
| [Crontab Guru](https://crontab.guru/) | Interactive tool for constructing and interpreting Cron Expressions. |
| [Linux Crontab Manual](https://man7.org/linux/man-pages/man5/crontab.5.html) | Technical reference for Cron syntax, scheduling fields, and special characters. |
| [Debian Crontab Manual](https://manpages.debian.org/unstable/cron/crontab.5.en.html) | Detailed documentation on Cron configuration and scheduling examples. |
| [macOS Crontab Manual](https://keith.github.io/xcode-man-pages/crontab.5.html) | Reference for Crontab syntax and scheduling on macOS. |
| [Apple Developer – Scheduling Timed Jobs](https://developer.apple.com/library/archive/documentation/MacOSX/Conceptual/BPSystemStartup/Chapters/ScheduledJobs.html) | Apple documentation on task scheduling using Cron and launchd. |
| [Cron FAQs](https://www.cronguru.com/faqs/) | Frequently asked questions about Cron Jobs and scheduling. |

> [!TIP]
> Use Crontab Guru to construct, interpret, and validate Cron Expressions before adding them to your crontab configuration.

