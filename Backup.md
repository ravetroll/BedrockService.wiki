The built in backup functionality saves your **worlds** folder to a backup folder of your choosing at a configurable frequency, set in the settings.config file. Backups are taken while the bedrock_server.exe(s) stay running, so connected players are not disconnected.

Backups are scheduled with a cron expression. Each backup is written to its own timestamped subfolder (`worlds<yyyyMMddHHmmss>`) inside the backup folder. After every backup an optional retention policy prunes old backups.

## Configuration

Configuration happens in the settings.config file in the `<settings>` section.

### BackupConfig section

There is a single `BackupConfig` section in settings.config.

#### BackupOn

The default value is:

`<BackupOn>false</BackupOn>`

If the value is "true" backups are turned on. If "false" they are turned off.

#### BackupIntervalCron

The default value is:

`<BackupIntervalCron>0 1 * * *</BackupIntervalCron>` This means back up every day at 1am.

See [https://crontab.guru/](https://crontab.guru/) for assistance in how to write a cron string.

#### Retention

After each backup, the optional `<Retention>` block decides which backups to keep and deletes the rest. It is a tiered policy modelled on [restic](https://restic.readthedocs.io/en/stable/060_forget.html)'s `forget` and [borg](https://borgbackup.readthedocs.io/en/stable/usage/prune.html)'s `prune`: dense recent backups thinning out with age.

```xml
<Retention>
  <KeepWithin>2h</KeepWithin>
  <KeepLast>0</KeepLast>
  <KeepHourly>48</KeepHourly>
  <KeepDaily>14</KeepDaily>
  <KeepWeekly>8</KeepWeekly>
  <KeepMonthly>12</KeepMonthly>
  <KeepYearly>0</KeepYearly>
</Retention>
```

**How it works.** Each rule selects backups to *keep*. A backup survives if **any** rule wants it; every backup not wanted by any rule is deleted. The periodic rules keep the **newest** backup within each of the most recent N time periods, so the result thins out naturally without the rules conflicting.

| Element | Meaning |
| --- | --- |
| `KeepWithin` | Keep every backup newer than this age. Accepts a number plus a unit: `m` (minutes), `h` (hours), `d` (days), `w` (weeks) — e.g. `2h`, `30m`, `7d`, `1w`. Leave blank to disable. |
| `KeepLast` | Keep the N most recent backups, regardless of age. |
| `KeepHourly` | Keep the newest backup within each of the last N hours. |
| `KeepDaily` | Keep the newest backup within each of the last N days. |
| `KeepWeekly` | Keep the newest backup within each of the last N (ISO) weeks. |
| `KeepMonthly` | Keep the newest backup within each of the last N months. |
| `KeepYearly` | Keep the newest backup within each of the last N years. |

A count of `0` (or less) turns that rule off.

**Keeping everything.** If you omit the `<Retention>` block entirely, or include it but leave every rule at its off value, **no backup is ever deleted** — the policy never interprets "no rules" as "delete all".

**Worked example.** With backups taken every 10 minutes and the policy above, a year of history (52,560 backups) is pruned to 84:

* every 10 minutes for the last 2 hours (`KeepWithin`),
* then hourly back ~2 days (`KeepHourly` 48),
* then daily back 2 weeks (`KeepDaily` 14),
* then weekly back ~2 months (`KeepWeekly` 8),
* then monthly back a year (`KeepMonthly` 12).

### ServerConfig section

There is a further server specific element defined for backups on the `ServerConfig` section. This allows different backup locations to be specified per server.

#### BackupFolderName

The default value is:

`<BackupFolderName>BedrockServiceBackup</BackupFolderName>`

This will create a folder called BedrockServiceBackup in the same directory where your bedrock_server.exe file resides. Backups will be stored in that folder, each in a timestamped subfolder. If the directory does not exist it will be created.

If you specify a full path like for example "D:\Minecraft_backups" in the **BackupFolderName** value then that path will be used to store backups instead.
