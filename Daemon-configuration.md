## Health checking
The daemon is able to run on almost any piece of hardware supporting Java. However, the hardware usage will heavily depend on your Minecraft server. To prevent overloading, the daemon is reporting resource usage to the master. When a new server is started, the master is checking if the daemon has enough free resources to handle another server instance. 

## Prefixing
Inside the daemon configuration, you have the option to define a prefix for your daemon. The default value is *daemon*. You can use the prefix to represent the type of server you're running on if your network is split over multiple hosts. If you decide to use a prefix, it will show up in the **servers** command and on the web panel (if installed).
***

The prefix can only contains following characters: [a-Z][0-9]


## Configuration Options
|config value  |type      |                           |default    |
|--------------|:--------:|---------------------------|-----------|
|*hostname*    | *String* | The hostname of the master| 127.0.0.1 |
|*port*        | *Number* | The port of the master    | 8012      |
|*prefix*      | *String* | The prefix of the deamon  | deamon    |