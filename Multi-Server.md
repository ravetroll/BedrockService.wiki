### Note about bedrock_server.exe quirk 
It is possible to run more than one instance of bedrock_server.exe on a single machine.  That way you could have multiple worlds being served from a single machine simultaneously.  There are some quirks to doing this though, one of which is that if you have more than one server you will need to have one of them defined as the primary one, by setting its ports for ipv4 and ipv6 to 19132 and 19133 respectively.  Those are the default ports.  If you try and run multiple servers and one of them is not set to run on those default ports then you will end up with a port conflict. When running multiple servers the primary one with ports set to 19132 and 19133 must be started first.

## Multi Server Configuration
You can configure multiple servers to be run by BedrockService by specifying multiple <ServerConfig> sections for example the config below would run two bedrock_server.exe instances from their respective directories.

`<ServerConfig>
      <BedrockServerExeLocation>C:\br1\bedrock_server.exe</BedrockServerExeLocation>
      <BackupFolderName>BedrockServiceBackup</BackupFolderName>
</ServerConfig>`

`<ServerConfig>
      <BedrockServerExeLocation>C:\br2\bedrock_server.exe</BedrockServerExeLocation>
      <BackupFolderName>BedrockServiceBackup</BackupFolderName>
    </ServerConfig>`

Its is really important to ensure that you have no conflicts between the ports specified for your multiple servers and each must have a unique server name too.  These are configured in your bedrock_server.exe root directories in the file named server.properties.  Take time to ensure that you get this right.  These are the names of those config items:

* server-name
* server-port
* server-portv6


BedrockService will identify your primary server by its port configuration and make sure it starts first.  It will also make checks to make sure you do not have duplicate ports and server names and if it finds any, it will exit with an exception that you will be able to find in the Windows Event viewer.

BedrockService has been tested running 5 simultaneous bedrock_server.exe instances.  YMMV.

**NB! Make sure each instance of bedrock_server.exe runs correctly by running it manually before trying to run it from BedrockService**