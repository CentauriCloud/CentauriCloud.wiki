Modules are able to expand the core functionality of CentauriCloud. These modules can either be [officially supported](#Official-modules), community built or you can build your own. No matter which way you choose, the installation remains the same.

## Installation
Since modules are very similar to Spigot plugins, the installation is as well. You're getting a jar which you'll have to copy into the module directory. If the module depends on libraries which are not part of **CentauriCloud master** they can be loaded as a jar from the **libs** directory. 

## Configuration
The configuration depends on the module you're using. We recommend using a YAML/properties configuration file in a subdirectory with the same name as the module. However, the configuration should be explained in the module documentation. 

## Official modules
Centauri Cloud offers some officially supported open-source modules built by the **Centauri Cloud core team**. All of these can be found on [GitHub](https://github.com/CentauriCloud). The module features contain so far

| name                  |                                                    |
| ----------------------| ---------------------------------------------------|
| CentauriCloud Logger  | https://github.com/CentauriCloud/Centauri-Logger   |
| CentauriCloud RestAPI | https://github.com/CentauriCloud/Centauri-RestAPI  |
| CentauriCloud Webpanel| https://github.com/CentauriCloud/Centauri-WebPanel |

## Development
CentauriCloud comes with a Plugin API called CloudAPI. This API is part of the master and can be used to expand the core functionality. For more information visit the developer guide. 