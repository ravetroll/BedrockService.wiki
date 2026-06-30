The built in backup functionality saves your **worlds** folder to a backup folder of your choosing at a configurable frequency, set in the settings.config file. Backups are taken while the bedrock_server.exe(s) stay running, so connected players are not disconnected.

Two scheduling options are available: a minute based interval and a cron expression. Use only one at a time. To use the cron scheduler, set the minute based scheduler to zero like this: `<BackupIntervalMinutes>0</BackupIntervalMinutes>`. To use the minute based scheduler, leave the cron setting blank like this: `<BackupIntervalCron></BackupIntervalCron>`. If both are set, both schedulers run at the same time. See [https://crontab.guru/](https://crontab.guru/) for assistance writing and testing cron expressions.

## Configuration

Configuration happens in the settings.config file in the `<settings>` section.

### BackupConfig section
There is a single BackupConfig section defined in the settings.config file.  It has three elements:

#### BackupOn

The default value is:
`<BackupOn>false</BackupOn>`

If the value is "true" then backups are turned on.  If the value is "false" backups are turned off.

#### BackupIntervalMinutes

The default value is:

`<BackupIntervalMinutes>0</BackupIntervalMinutes>`  which is the off setting.  A value of 1440 would mean every 24 hours.

#### BackupIntervalCron

The default value is:

`<BackupIntervalCron>0 1 * * *</BackupIntervalCron>` This means backup every day at 1am.    

See [https://crontab.guru/](https://crontab.guru/) for assistance in how to write cron string

### ServerConfig section

There is a further server specific element defined for backups on the ServerConfig section.  This allows different backup locations to be specified per server.

#### BackupFolderName

The default value is:

`<BackupFolderName>BedrockServiceBackup</BackupFolderName>`

This will create a folder called BedrockServiceBackup in the same directory where your bedrock_server.exe file resides.  Backups will be stored in that folder with a timestamp.  If the directory does not exist it will be created.

If you specify a full path like for example "D:\Minecraft_backups" in the  **BackupFolderName** keyvalue then that path will be used to store backups. Backups will be stored in that folder with a timestamp.



