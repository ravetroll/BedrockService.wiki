The built in backup functionality will save your **worlds** folder to a backup folder of your choosing at a configurable frequency. The timing of the backup used the last modified timestamp of the backup folder to determine the time of the last backup.  If that timestamp is longer than the configured backup interval, then a backup is triggered.  When a backup takes place, the bedrock_service.exe is ordered to shutdown, the backup is taken, and bedrock_service.exe is restarted.  Understandably for about 10 seconds around the backup time the bedrock_server.exe will not be running and any players connected to it will be disconnented.

## Configuration

Configuration happens in the BedrockService.exe.config file in the <appSettings> section.

### BackupOn

The default value is:
`<add key="BackupOn" value="true"/>`

If the value is "true" then backups are turned on.  If the value is "false" backups are turned off.

### BackupFolderName

The default value is:

`<add key="BackupFolderName" value="BedrockServiceBackup"/>`

This will create a folder called BedrockServiceBackup in the same directory where your bedrock_server.exe file resides.  Backups will be stored in that folder with a timestamp.  If the directory does not exist it will be created.

If you specify a full path like for example "D:\Minecraft_backups" in the  **BackupFolderName** keyvalue then that path will be used to store backups. Backups will be stored in that folder with a timestamp.

### BackupIntervalMinutes

The default value is:

`<add key="BackupIntervalMinutes" value="1440"/>`  which equates to one backup per day.

The timing of the backup used the last modified timestamp of the backup folder to determine the time of the last backup.  If that timestamp is longer than the configured backup interval, then a backup is triggered.  Whenever files are copied by the backup procedure to the backup folder the last modified timestamp of the backup folder is set to the timestamp that the backup occurred at.