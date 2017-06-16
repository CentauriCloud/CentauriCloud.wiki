The daemon is the part of the cloud which is actually starting the servers. The master is telling the server when to start which template. Since the daemon is connected to the master server, the Web panel can control the servers. 

## Installation
The installation is very basic, just extract the **CentauriCloudDeamon.jar** from your package and start it with 
```sh
java -jar CentauriCloudDeamon.jar
```
If the daemon is running on the same machine and the master is using the default settings, the daemon will automatically connect. After the connection is established, the daemon will receive the templates and will start as many serves as configured. 

Next: [Webinterface installation](https://github.com/CentauriCloud/CentauriCloud/wiki/Webinterface-installation)