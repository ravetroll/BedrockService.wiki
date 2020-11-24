Once the service is running you may wish to issue commands to individual instances of bedrock_server.exe.  This is now possible as the BedrockService is running a WCF server with a connection port for each instance of bedrock_server.exe running under it.  You configure an individual server port on BedrockService for each instance of bedrock_server.exe that is running.  You then configure instances of the client application with the respective port you wish it to connect to and you can send your messages to each bedrock_server.exe individually.

## Server Configuration

Configuration happens in the BedrockService.exe.config file in the `<settings>` section.

### ServerConfig section
There is a `<ServerConfig>` section defined in the BedrockService.exe.config file for each instance of bedrock_server.exe.

#### WCFPortNumber

The default value is:
`<WCFPortNumber>19134</BackupOnWCFPortNumber>`

Make sure you do not have repeated port numbers in your config file, and check your server.properties file for each server to make sure the ports specified for bedrock_server.exe do not conflict with the WCF port numbers.

## Client Configuration

### ServerConfig section
There is a `<ServerConfig>` section defined in the BedrockClient.exe.config file for each instance of BedrockClient.exe

#### WCFPortNumber

The default value is:
`<WCFPortNumber>19134</BackupOnWCFPortNumber>`

Set this port to the corresponding port as defined in the server configuration.

## Passing parameters automatically
You can use external scripts/apps to pass parameters to BedrockClient.exe without having to open the client and type them manually. These commands must begin with a hyphen (`-`) and it is allowed to send as many as you want. 

Example:

`C:\folder\path\BeckrockClient.exe -stop`

This will send the "stop" command to the servers currently running.

To send multiple words as one command, you must place the entire command to be run inside quotes, starting each with a hyphen:

`C:\folder\path\BedrockClient.exe -"say spawning boss" -"difficulty 3" -"summon EnderDragon 0 0 0"`
