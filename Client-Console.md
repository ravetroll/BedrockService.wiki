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
