# sp_AllNightLog
Customized version of https://www.brentozar.com/sp_allnightlog/

https://github.com/BrentOzarULTD/SQL-Server-First-Responder-Kit/tree/dev/Deprecated/sp_AllNightLog.sql

## Restore path usage

This fork no longer reads the restore source path from global restore configuration.

- `sp_AllNightLog @PollDiskForNewDatabases = 1` now requires `@RestorePathBase`.
- The disk poller stores that value in `msdb.dbo.restore_worker.restore_path_base`.
- Restore workers read the path from each `restore_worker` row, so multiple restore source paths can share the same queue table.
- `**PLACEHOLDER**` path expansion is not supported.

Example:

```sql
EXEC dbo.sp_AllNightLog
    @PollDiskForNewDatabases = 1,
    @RestorePathBase = N'\\backup-server-01\sql\restores';
```

## Setup usage

`sp_AllNightLog_Setup @RestorePath = ...` now uses that value to configure the `sp_AllNightLog_PollDiskForNewDatabases` SQL Agent job step so it passes `@RestorePathBase` to `sp_AllNightLog`.

Example:

```sql
EXEC dbo.sp_AllNightLog_Setup
    @RunSetup = 1,
    @BackupPath = N'E:\SQLBackups',
    @RestorePath = N'\\backup-server-01\sql\restores',
    @EnableRestoreJobs = 1;
```

For existing installs, run `sp_AllNightLog_Setup @UpdateSetup = 1, @RestorePath = ...` to update the poller job step and backfill `restore_worker.restore_path_base` for rows where it is currently `NULL`.
