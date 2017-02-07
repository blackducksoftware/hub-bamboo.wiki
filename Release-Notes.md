## Release Notes

### 3.0.1
* Fix for Risk Report not properly rendering due to "missing path"

### 3.0.0
* Atlassian Configuration requirement dropped.  Hub Bamboo now has its own Hub configuration section.
* Users can now globally configure scanning within workspaces.
* Added the option to automatically remove log files for successful scans.
* Added the option to exclude specific directories during scans.
* Added support for code location configuration.
* Added the option for dry run scanning.

### 2.1.0
* Rare proxy bug fixed, caused connection cycling
* ClassNotFoundException: com.sun.net.httpserver.HttpHandler issue fixed

### 2.0.1
* Fixing the Report view, Users will need to clear the browser cache if the report does not render correctly.
* JRE preserves certificates (https://github.com/blackducksoftware/hub-jenkins/wiki/Preserving-custom-JAVA-certificates)
* Phase 'In Development' bug fix.
* Report shows component violations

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