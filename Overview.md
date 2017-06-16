A network built with the CentauriCloud project is built up by several components. All of these components listed below are required to get your network up and running. However, there are several additional components called modules you can install.

## Centauri Cloud Master
The master is the heart of the whole system. Its job is to control and load balance the whole network. It is able to start and stop servers via the connected daemons. The master is also the part which is actually getting expanded via modules. You can use the officially supported modules build by the Centauri Cloud Team, search for community developed or build your own.

Since your network should be up 24/7, the master should also be running all the time. 

### Templates
Templates are basically instances of Spigot servers. You can configure them locally with your own plugins and settings. When the master is started it will share copies of your templates with all connected daemons. The daemons now will be able to start these preconfigured servers. 

[Read more...](https://github.com/CentauriCloud/CentauriCloud/wiki/Templates)

### Modules
Modules can be used to expand the core functionality of the CentauriCloud-Master. You can use several officially supported modules built by the CentauriCloud-Team or search for community-powered ones. If you're a Java developer you can use the CentauriCloud API to build your own modules. 

[Read more...](https://github.com/CentauriCloud/CentauriCloud/wiki/Modules)

## Centauri Cloud Daemon
The daemon is the part of the cloud which is connected to the master. You can install the daemon on any piece of hardware where you want to run your Minecraft server. The master is sharing the templates with the daemon, so any template is available on every server. The master is also telling the daemon when to start which server. So you can take full control over your network via master modules. 

To prevent overloading, the daemon is reporting resource usage to the master server. The master server can be configured to decide when the daemon is able to handle another server instance and when not. The server running the daemon can be fully independent of the master server. However, it has to be able to communicate with the master server. 

## Centauri Cloud Spigot-Connector
The Spigot connector is basically a Spigot plugin. It has to be loaded with every server which should be connected to the cloud. Its job is to connect to master server and take commands. All interaction with the Minecraft servers is done via this plugin. 

## Centauri Cloud Bungee-Connector
The BungeeCord connector is similar to the Spigot plugin. Its job is to communicate with the master server. However, as soon as a new Spigot server instance is launched, the server is added to the BungeeCord proxy. As soon as it stopped, it will be removed from there. 