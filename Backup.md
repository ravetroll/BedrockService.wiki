The built in backup functionality will save your **worlds** folder to a backup folder of your choosing at a configurable frequency. The timing of the backup occurs at the interval specified in the app.config file.  When a backup takes place, the managed bedrock_service.exe(s) is(are) ordered to shutdown, the backup(s) is taken, and bedrock_service.exe(s) is(are) restarted.  Understandably for about 10 seconds around the backup time the bedrock_server.exe(s) will not be running and any players connected to it(them) will be disconnected.

## Configuration

Configuration happens in the BedrockService.exe.config file in the `<settings>` section.

### BackupConfig section
There is a single BackupConfig section defined in the app.config file.  It has two elements:

#### BackupOn

The default value is:
`<BackupOn>false</BackupOn>`

If the value is "true" then backups are turned on.  If the value is "false" backups are turned off.

#### BackupIntervalMinutes

The default value is:

`<BackupIntervalMinutes>1440</BackupIntervalMinutes>`  which equates to one backup per day.

### ServerConfig section

There is a further server specific element defined for backups on the ServerConfig section.  This allows different backup locations to be specified per server.

#### BackupFolderName

The default value is:

`<BackupFolderName>BedrockServiceBackup</BackupFolderName>`

This will create a folder called BedrockServiceBackup in the same directory where your bedrock_server.exe file resides.  Backups will be stored in that folder with a timestamp.  If the directory does not exist it will be created.

If you specify a full path like for example "D:\Minecraft_backups" in the  **BackupFolderName** keyvalue then that path will be used to store backups. Backups will be stored in that folder with a timestamp.



