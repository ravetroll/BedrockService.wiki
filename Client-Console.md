Once the service is running you may wish to issue commands to individual instances of bedrock_server.exe.  This is now possible as the BedrockService is running a WCF server with a connection port for each instance of bedrock_server.exe running under it.  You configure an individual server port on BedrockService for each instance of bedrock_server.exe that is running.  You then configure instances of the client application with the respective port you wish it to connect to and you can send your messages to each bedrock_server.exe individually.

Configuration is performed for each server via the ServerConfig section of the config file
`
<ServerConfig>
      <BedrockServerExeLocation>C:\Program Files (x86)\Bedrock\BedrockServer\bedrock_server.exe</BedrockServerExeLocation>
      <WCFPortNumber>19134</WCFPortNumber>
      <BackupFolderName>BedrockServiceBackup</BackupFolderName>
      <StartupCommands>
        <CommandText>
          help 1
        </CommandText>
        <CommandText>
          help 2
        </CommandText>
      </StartupCommands>
    </ServerConfig> 
`  