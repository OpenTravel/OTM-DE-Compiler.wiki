Developers and contributors to the OTM-DE compiler project will need to setup and configure an Eclipse workspace.  This page describes the configuration of the Eclipse workbench, as well as the steps required to import the compiler projects into an Eclipse workspace.

###Eclipse Workbench Setup
Contributors to the OTM-DE are working as part of an open source effort on behalf of the OpenTravel Alliance.  For this reason, it is important for the appropriate copyright headers and formatting conventions to be setup for their Eclipse workspace.  Generally speaking, OTM-DE contributors should use a different Eclipse workspace for OTM development than they use for other projects.

Follow these steps to properly setup and configure your Eclipse application and workspace:

1. Download and unzip Eclipse Luna, IDE for Java EE Developers.
1. Open the Eclipse application and select a new empty directory for the workspace location.
1. Adjust your perspectives and window layouts to your personal preferences.
1. Update your preferences to avoid XML schema validation during automated builds (this will suppress a bunch of errors that are reported on the compiler's test data)
    * From the main menu, select `Window -> Preferences`
    * Select the `Validation` tab on the left-hand side of the dialog
    * On the row marked `XML Schema Validation`, uncheck the `Build` check box
    * Click the `Ok` button to save your changes.

