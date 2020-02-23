### Note about bedrock_server.exe quirk 
It is possible to run more than one instance of bedrock_server.exe on a single machine.  That way you could have multiple worlds being served from a single machine simultaneously.  There are some quirks to doing this though, one of which is that if you have more than one server you will need to have one of them defined as the primary one, by setting its ports for ipv4 and ipv6 to 19132 and 19133 respectively.  Those are the default ports.  If you try and run multiple servers and one of them is not set to run on those default ports then you will end up with a port conflict. When running multiple servers the primary one with ports set to 19132 and 19133 must be started first.

## Multi Server Configuration
You can configure multiple servers to be run by BedrockService by specifying multiple <ServerConfig> sections for example

`<ServerConfig>
      <BedrockServerExeLocation>C:\Program Files (x86)\Bedrock\BedrockServer\bedrock_server.exe</BedrockServerExeLocation>
      <BackupFolderName>BedrockServiceBackup</BackupFolderName>
</ServerConfig>`

`<ServerConfig>
      <BedrockServerExeLocation>C:\Program Files (x86)\Bedrock\BedrockServer\bedrock_server.exe</BedrockServerExeLocation>
      <BackupFolderName>BedrockServiceBackup</BackupFolderName>
    </ServerConfig>`

BedrockService will identify your primary server by its port configuration and make sure it starts first.  