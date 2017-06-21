# Developer Guide - First plugin

If you want to develop your own module you can check out this guide. We will teach you how to register the plugin and listen for events.

## Maven dependency

First, you'll have to download and compile the source-code.
After compiling the source you can use the "centauricloud-master" as a dependency in Maven:
```xml
<dependency>
    <groupId>org.centauri.cloud</groupId>
    <artifactId>centauricloud-master</artifactId>
    <version>1.0-SNAPSHOT</version> //Always use the newest snapshot!
    <scope>provided</scope>
</dependency>

```
   
## Define the main class

In order for the module to work, you have to configure the main class. In order to do that, you need to add the following file to your package.
> <your module>/src/main/resources/META-INF/services/org.centauri.cloud.cloud.module.Module

In this file you have to write the path of your main class.

> Example: org.centauri.cloud.logger.CentauriCloudLogger

## Writing the main class

Example:
```java
public class YourModule extends AbstractModule {
	
	@Override
	public void onEnable() {
            Cloud.getLogger().info("Module enabled!");
	}
	
	@Override
	public String getName() {
	    return "<Module name>";
	}

	@Override
	public String getVersion() {
	    return "1.0";
	}

	@Override
	public String getAuthor() {
	    return "<Your name>";
	}

}
```

