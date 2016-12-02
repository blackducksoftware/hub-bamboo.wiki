# Setup
## hub-bamboo 2.0.0+
* Download Java 8 SDK.
* Download Atlassian SDK - 6.2.4 or higher

## hub-bamboo 0.1.0 - 1.0.0
* Download Java 7 SDK.
* Download Atlassian SDK - 5.0.13.  This project requires the 5.0.13 version to compile a plugin for Bamboo version 5.4.2 with the Java SDK 7. 
 
## Atlassian SDK Download 

Below are links for your convenience to download the SDK:
* Linux (TGZ tar ball):
    * https://marketplace.atlassian.com/plugins/atlassian-plugin-sdk-tgz/versions
* Mac OSX:
    * https://marketplace.atlassian.com/plugins/atlassian-plugin-sdk-mac/versions
* Windows:
    * https://marketplace.atlassian.com/plugins/atlassian-plugin-sdk-windows/versions
* Debian:
    * https://marketplace.atlassian.com/plugins/atlassian-plugin-sdk-deb/versions

## Setup Documentation
* Atlassian SDK setup:
    * https://developer.atlassian.com/docs/getting-started/set-up-the-atlassian-plugin-sdk-and-build-a-project
* IDE setup:
    * https://developer.atlassian.com/docs/getting-started/set-up-the-atlassian-plugin-sdk-and-build-a-project/set-up-the-eclipse-ide-for-windows

These setup steps are provided in the documentation located at: https://developer.atlassian.com/docs/getting-started/set-up-the-atlassian-plugin-sdk-and-build-a-project

# Importing the project into Eclipse
After you have setup your system, you can import the project into your IDE.  Below are instructions for the Eclipse IDE.  If you use another IDE, you must find the appropriate documentation for importing a Maven project into your IDE.

1. Download a copy of the source code.
    * If you use git, then clone the GitHub repository.
    * If you do not use git, then you can download and extract the latest source code from https://github.com/blackducksoftware/hub-bamboo/archive/master.zip 
2. In Eclipse, import a 'General Project.'
3. Select the folder where the source code you cloned from GitHub or downloaded is located.
4. Convert the project to a Faceted for and select the Java runtime to be 1.7.
5. Convert to a Maven project.

**Note:** By following these steps, Eclipse should generate a .classpath file that is generic and allows you to add entries to the POM file without changing the Eclipse .classpath file.

If you use the atlas-mvn eclipse:eclipse command from the 5.0.13 SDK, then the .classpath file will have hardcoded file paths for the compile classpath.  When you edit the POM file, the Eclipse project's .classpath file will not automatically pickup the dependency, resulting in compiler errors in Eclipse. You cannot import the correct packages.  To resolve this, you must modify the .classpath file manually with the updated dependency.  This is not recommended; therefore, importing the project in the manner described above is preferred.

# Building using the Command Line
Now that you have the source code and IDE set up, you can make changes to the code and compile it.

1. Open a command prompt window.
2. Navigate to the directory containing the source code for the plugin.
3. Confirm the SDK is installed by executing the `atlas-version` command.
    * The version of the SDK, along with additional information, is printed.  It should be 5.0.13.
4. Execute the `atlas-mvn clean` command.
    * This command removes the target sub-directory, if it exists. 
    * Provides a clean workspace for building.
    * The `atlas-clean` command has the same result.
5. Execute the `atlas-mvn package` command.
    * This command creates the target folder if it does not exist.
    * Compiles the source code, executes unit tests, and creates the plugin jar file.
    * The plugin jar file is named hub-bamboo-<version>.jar, as defined in the POM file (hub-bamboo-0.1.0.jar).

# References
* [Bamboo Plugin Guide](https://developer.atlassian.com/bamboodev/bamboo-plugin-guide)
* [Set Up the Eclipse IDE for Linux](https://developer.atlassian.com/docs/getting-started/set-up-the-atlassian-plugin-sdk-and-build-a-project/set-up-the-eclipse-ide-for-linux)