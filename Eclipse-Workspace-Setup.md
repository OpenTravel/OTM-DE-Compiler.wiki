Follow these steps to setup the OTM-DE compiler projects in your Eclipse workspace:

**Import Maven Projects Into Eclipse**

1. If you have not already done so, perform the tasks described in these sections:
    1. [Eclipse Installation](Eclipse-Installation)
    1. [Command-Line Build Instructions](Command-Line-Build-Instructions)

1. Open your Eclipse workbench and select `File -> Import...` from the main menu.

1. Select `Existing Maven Projects` from the list and click `Next`.

1. Select the root directory of the OTM-DE-Compiler codebase that you cloned from GitHub.  Then confirm the import of all projects that are displayed in the dialog.
![Confirm import of Maven projects](https://github.com/OpenTravel/OTM-DE-Docs/blob/master/wiki-images/otm-de-compiler/import-compiler-1.png)

1. When prompted, confirm the setup of Maven plugin connectors.
![Confirm setup of Maven plugin connectors](https://github.com/OpenTravel/OTM-DE-Docs/blob/master/wiki-images/otm-de-compiler/import-compiler-2.png)

1. Confirm the installation of new components when prompted by clicking `Next -> Next -> Accept License Agreement -> Finish`.
![Confirm installation of new components](https://github.com/OpenTravel/OTM-DE-Docs/blob/master/wiki-images/otm-de-compiler/import-compiler-3.png)

1. Confirm Eclipse restart when prompted.

###Post-Import Actions
1. After the Maven projects have been successfully imported, the Eclipse Problems view will contain a number of errors titled `Plugin execution not covered by lifecycle configuration...`.  To resolve these error, perform the following steps:
    1. Right-click on error in the Eclipse Problems view and select Quick-Fix
    1. Select option "Mark goal single as ignored in Eclipse build in Eclipse preferences (experimental)
    1. Click Finish and repeat for the remaining errors of the same type

1. Some build errors may still remain, but they should not impact the proper function or build process for the compiler.
