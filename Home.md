## Documentation
Please see the [Development Notes ](https://github.com/blackducksoftware/hub-bamboo/wiki/Development-Notes) page for the latest developer information for building the plugin.

Requirement:  Bamboo Server must be restarted when upgrading versions of this plugin.

2.0.0 - Added support for Bamboo 5.10.0 and higher.  Requires JDK 1.8 and Atlassian SDK 6.2.4 or higher.  Requires the hub-atlassian-config plugin which can be downloaded here:
https://github.com/blackducksoftware/hub-atlassian-config/releases/tag/1.0.0

1.0.0 - Requires the hub-atlassian-config plugin to be installed prior to installation of this plugin.  The hub-atlassian-config plugin can be downloaded here:
https://github.com/blackducksoftware/hub-atlassian-config/releases/tag/1.0.0

0.1.0 - Requires Atlassian Plugin SDK version 5.0.13. You must install the SDK before you can build this version of the plugin. To build the Bamboo plugin, you must do the following:

1. atlas-mvn clean - This removes the target folder and its contents (if it exists), providing you with a clean workspace in which to build.

2. atlas-mvn package - This creates the local target folder, compiles the source, and create the plugin jar file.  Then, you install this plugin jar file (file name hub-bamboo-0.1.0.jar) into the Add-Ons section of your Bamboo server.
    
3. You can use the atlas-run command to run the plugin locally on your machine.

Refer to the Atlassian SDK documentation for further information on installing and using the Atlassian SDK, located at:

https://developer.atlassian.com/docs/getting-started/set-up-the-atlassian-plugin-sdk-and-build-a-project
 

## Release Notes

### 2.0.1
* Fixing the Report view, Users will need to clear the browser cache if the report does not render correctly.

### 2.0.0
* Addressed issue #13 Proxy Settings Cached
* Addressed issue #11 Policy Violation Error Message Missing
* Supports Bamboo 5.10.0 and higher
* Requires Atlassian SDK 6.2.4 or higher to compile.
* Requires the hub-atlassian-config plugin to be installed prior to installation of this plugin.
### 1.0.0
* Requires the hub-atlassian-config plugin to be installed prior to installation of this plugin.
* Generate Hub Risk Report
* Addressed an issue regarding the installation and configuration of the plugin.
* Addressed the NullPointerException when installing the Hub Scan CLI during the execution of the Black Duck Hub Scan Task.
### 0.1.1 
* Addresses an issue regarding the installation and configuration of the plugin.
* Addresses the NullPointerException when installing the Hub Scan CLI during the execution of the Black Duck Hub Scan Task.

### 0.1.0 
* Black Duck Hub Admin configuration located in the Add-Ons section of the Bamboo server.
* Black Duck Hub Admin supports configuring the Hub URL, username, and password.
* Black Duck Hub Scan Task to configure scanning a project and uploading data to the Black Duck Hub.
* Supports build failure on Black Duck Hub policy violations.
* Requires the Atlassian Plugin SDK version 5.0.13 for development purposes. 