Templates are preconfigured Spigot server instances which connect to the master server. The templates are stored on the master server and shared with all connected daemons. s

## Generating a template
Template generation is done on the master. You can simply type a command to generate a new template
```
templates create <name>
```
After execution, the new template is stored in your template directory. The folder initially contains a single **centauricloud.properties** file. This file contains some information about the server template.

| option        | description 
|---------------|--------------
| shared_files  | The shared files which will be copied from the [shared files directory](#shared-files)
| start_command | The command which will be used to start the server
| minServersFree| The minimum amount of servers with this instance
| maxPlayers    | The maximum player amount for an single instance

## Shared files
Shared files are stored by default inside the *shared/* directory of your installation. These are files which are meant to be identical across all templates (for example **eula.txt**). These files can be added in the **shared_files** option of the template configuration. If you decide to change the shared_files option, you have to rebuild and redistribute the new version to the daemons. 

> **Important!** In order to redistribute the templates, the daemons have to restart!  


## Template commands
The master offers some commands to make the administration of templates much easier. 

| command                 | description
| ------------------------|---------------------------------------------|
| template create <name>  | Generates a new template with a given name  |
| template remove <name>  | Removes a template with a given name        |
| template build <name>   | Copies shared files and packs the template  |
| template compress <name>| Compresses the template with a given name   |
| template list           | Lists all templates currently installed     |

