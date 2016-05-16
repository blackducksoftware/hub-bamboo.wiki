## Documentation
Please see the [Development Notes ](https://github.com/blackducksoftware/hub-bamboo/wiki/Development-Notes) page for the latest information for developers to build the plugin.

0.1.0 - Requires Atlassian Plugin SDK version 5.0.13. You must install the SDK before you can build this version of the plugin. To build the Bamboo plugin you will need to do the following:

1. atlas-mvn clean - this will remove the target folder and its contents if it exists providing you with a clean workspace to build

2. atlas-mvn package - this will create the target folder locally, compile the source and create the plugin jar file.  You will then install this plugin jar file (i.e. hub-bamboo-0.1.0.jar) into the Add-Ons section of your Bamboo server.
    
3. You can use the atlas-run command to run the plugin locally on your machine.

Please see the Atlassian SDK documentation for further information on installing and using the Atlassian SDK.

https://developer.atlassian.com/docs/getting-started/set-up-the-atlassian-plugin-sdk-and-build-a-project
 

## Release Notes

### 0.1.1 
* Addresses issue regarding the installation and configuration of the plugin.
* Addresses the NullPointerException when installing the Hub Scan CLI during the execution of the Black Duck Hub Scan Task.

### 0.1.0 
* Black Duck Hub Admin configuration located in the Add-Ons section of the Bamboo server.
* Black Duck Hub Admin supports configuring the Hub URL, username, and password.
* Black Duck Hub Scan Task to configure scanning a project and uploading data to the Black Duck Hub
* Supports build failure on Black Duck Hub Policy Violations.
* Requires the Atlassian Plugin SDK version 5.0.13 for development purposes. 