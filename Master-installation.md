The master host is the heart of your Cloud network. This is the place where most of the administration and configuration happens. In order for it to work on your infrastructure, you have to do some setup. 

## Download
We're offering two download sources. You can either download the [source from GitHub](https://github.com/CentauriCloud/CentauriCloud/releases) or download prebuilt packages from Spigot. After you downloaded everything, you have to extract the files and copy **CentauriCloudMaster** to your installation directory.

## First start
In order to generate all required configuration files and directories, you have to start the master. You can do that by executing
```sh
java -jar CentauriCloudMaster.jar
```
After you started the file, you'll see some new files. You can leave the program running. 

## Generating templates
In order to start and stop new servers automatically, you have to define templates. These templates are configurable exactly like a normal Spigot server and will be shared with all connected deamons. In order to make them visible for the master, you have to install the CentauriCloud-SpigotConnector as a Spigot plugin. 

```
templates create test
```
will generate a new template called "test". You can find it at
```
<installation-directory>/templates/test
```
Here you'll find the CentauriCloud configuration file **centauricloud.properties**. This file contains settings regarding the Spigot server as well as the cloud configuration. 

> **Important!** The prefix in the *centauricloud.properties* file has to be identical to the template name. 

## Configuring the template
The template is a fully working Spigot server. To get it up and running you have to download and install a Spigot server in the template directory. In order to do this, you have to [download](https://getspigotmc.org) or [build Spigot](https://www.spigotmc.org/wiki/buildtools/) yourself. 

After your started the server the first time, you'll have to set eula in the **eula.txt** file to true. After you've done this, you can copy the **eula.txt** file to your shared directory. So it'll be shipped to all templates by default. To connect the Spigot server to the cloud, you have to install the **CentauriCloud-SpigotConnector** plugin. After you've installed the plugin and reloaded the server, Spigot should connect to the master. 

> If you're running the Spigot server on a different host than your master, you have to double check the host inside the plugin configuration. 

After you've configured the Spigot server, you have to pack the build the template with the 
```
templates build test
```
command. 

Next: [BungeeCord installation](https://github.com/CentauriCloud/CentauriCloud/wiki/BungeeCord-setup)