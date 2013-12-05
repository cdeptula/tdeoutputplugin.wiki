# System Requirements

* Windows
* Pentaho Data Integration 4.3 and above
* Tableau 8.0, 8.1
* The plugin only runs in Windows environments due to Tableau API limitations.

# Installation

## Using the Pentaho Marketplace

Due to licensing concerns the Tableau Data Extract API is not distributed through the Pentaho Marketplace and must be separately downloaded and installed.

1. Install the Tableau Data Exract Output plugin from the Pentaho marketplace.
1. Download the "C/C++/Java" data extract API from Tableau. Choose the 32 bit or 64 bit version based on your Java JDK. - http://www.tableausoftware.com/data-extract-api
1. Unzip the downloaded zip.
1. For PDI 5.0 and above - Copy the contents of the Java directory to ${PDI_HOME}/plugins/steps/TDEOutputPlugin directory.
1. For PDI 4.8 and below - Copy the contents of the Java6 directory to ${PDI_HOME}/plugins/steps/TDEOutputPlugin directory.
1. Add the bin folder to your system path.
1. Right click on "My Computer" and go to "Properties"
1. Select "Advanced system settings"
1. Click the "Environment Variables" button.
1. Under "System variables" select the "Path" variable and clikc "Edit"
1. At the end of the "Variable value" add a ; and the path to the bin directory of the downloaded zip.
1. Click OK
1. Restart PDI

## Manual Install

Due to licensing concerns the Tableua Data Extract API is not distributed through the zip and must be separately downloaded and installed.

1. Unzip TDEOutputPlugin.zip to ${PDI_HOME}/plugins/steps/TDEOutputPlugin
1. Follow steps 2 and above from the "Using the Pentaho Marketplace" instructions