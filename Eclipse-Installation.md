Contributors to the OTM-DE are working as part of an open source effort on behalf of the OpenTravel Alliance.  For this reason, it is important for the appropriate copyright headers and formatting conventions to be setup for their Eclipse workspace.  Generally speaking, OTM-DE contributors should use a different Eclipse workspace for OTM development than they use for other projects.

Follow these steps to properly setup and configure your Eclipse application and workspace:

1. Download and unzip [Eclipse Luna, IDE for Java EE Developers](https://eclipse.org/downloads/packages/eclipse-ide-java-ee-developers/lunasr2).

1. Open the Eclipse application and select a new empty directory for the workspace location.

1. Adjust your perspectives and window layouts to your personal preferences.

1. Update your preferences to avoid XML schema validation during automated builds (this will suppress a bunch of errors that are reported on the compiler's test data)
    1. Open the Preferences dialog by selecting `Window -> Preferences` from the main menu
    1. Select the `Validation` tab on the left-hand side of the dialog
    1. On the row marked `XML Schema Validation`, uncheck the `Build` check box
    1. Click the `Ok` button to save your changes.
1. Import the OTM-DE Java Code Templates and Formatter settings
    1. Download and save the files [otm-codetemplates.xml](https://github.com/OpenTravel/OTM-DE-Docs/blob/master/wiki-downloads/otm-codetemplates.xml) and [otm-java-formatter.xml](https://github.com/OpenTravel/OTM-DE-Docs/blob/master/wiki-downloads/otm-java-formatter.xml).
    1. Open the Preferences dialog and navigate to `Java -> Code Style -> Code Templates`
    1. Click the `Import...` button and select the `otm-codetemplates.xml` file
    1. Navigate to `Java -> Code Style -> Formatter` in the Preferences dialog
    1. Click the `Import...` button and select the `otm-java-formatter.xml` file
    1. Click the `Ok` button to save your changes.

1. Ensure the correct JDK version is installed
    1. Open the Preferences dialog and navigate to `Java -> Installed JREs`
    1. Ensure that installed JDK is either version 1.6.x or 1.7.x (also make sure it is a JDK - not a JRE)
    1. If necessary, download and install the correct JDK version on your system
    1. Once the correct JDK version is installed, add it to Eclipse by clicking the `Add...` button in the `Installed JREs` preferences and selecting the directory where the JDK was installed on your system
    1. Ensure the check box next to your new JRE's name is checked.
    1. Click the `Ok` button to save your changes.

1. Install and configure the correct Maven version
    1. Ensure that Maven 3.0.5 is installed on your system (this should have been done in order to run a command-line build of the OTM compiler)
    1. Open the Preferences dialog and navigate to `Maven -> Installations`
    1. Click the `Add...` button and select the directory where your Maven installation is located
    1. Ensure that the `External` installation type is selected and click `Finish`.
    1. Check the check box next to your Maven 3.0.5 installation
    1. Click the `Ok` button to save your changes.
