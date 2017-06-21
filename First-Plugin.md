# Developer guide - First plugin

If you want to develop your own module you can checkout this guidelines. We will teach you how to register the plugin and listening for events.

## Maven dependency

First you have to download and compile the source-code.
After compiling you can use the "centauricloud-master" as an dependency in Maven:

>     <dependency>
>       <groupId>org.centauri.cloud</groupId>
>       <artifactId>centauricloud-master</artifactId>
>       <version>1.0-SNAPSHOT</version> //Always use the newest snapshot!
>       <scope>provided</scope>
>     </dependency>

## Define the main class

The master has to know the main class of your module. To let the master know the main class we must define the following file:
> <your module>/src/main/resources/META-INF/services/org.centauri.cloud.cloud.module.Module

In this file you have to write the path of your main class.

> Example: org.centauri.cloud.logger.CentauriCloudLogger

## Writing the main class

Example:

public classCentauriCloudLoggere extends AbstractModule {
	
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


