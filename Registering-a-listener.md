## Adding an event listener

In order to listen for events occurring on the master server, you'll have to register an event listener. 
```java
Cloud.getInstance().getEventManager().registerEventHandler(new EventListener());
```

## Listening for events
In order to listen for events, you have to annotate your class methods as shown below. 
```java 
@Listener
public void onServerConnect(ServerConnectEvent event) {
	if(config.getServerConnect().isConsole())
	this.log.info("Server connected: {}", event.getServer().getName());
}
```

### Event types
There are several event types you can listen for. You can listen for each event in multiple methods.
Event types include:
* ServerConnectEvent
* ServerDisconnectEvent
* ServerDenyEvent
* DeamonLoadEvent
* RequestServerEvent

Next: Calling own events
