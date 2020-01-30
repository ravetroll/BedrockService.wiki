Unzip the BedrockService.exe zip to a directory on your computer.

You have to put the path to your copy of bedrock_server.exe in the BedrockService.exe.config file. Make sure you have run your bedrock server in console mode first to be sure it works.

You need to give permissions to SYSTEM to Modify both the directory with BedrockService as well as the directory containing bedrock_server.exe

Start a command prompt console with admin priviledges and navigate to the directory where you unzipped BedrockService.

    Type: bedrockservice install   
    then
    Type: bedrockservice start
If you need to uninstall bedrockservice Start a command prompt console with admin priviledges and navigate to the directory where you unzipped BedrockService.

    Type: bedrockservice stop
    then
    Type: bedrockservice uninstall
If you have some problems getting the service running Check in Windows Event Log in the Application Events for events related to BedrockService. That might help you find the problem.