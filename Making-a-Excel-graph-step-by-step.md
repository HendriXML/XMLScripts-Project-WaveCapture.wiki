# Making a Excel graph step by step
## Cloning the repository
git clone --recurse-submodules https://github.com/HendriXML/XMLScripts-Project-WaveCapture.git C:\WaveCaptureDemo

## Setup/show traces on scope

## Execute tool
"C:\WaveCaptureDemo\Run.cmd"

## Edit config parameters
Open config tab and change parameters. Set ValidParameters=1. Otherwise the script is halted. 
This ensures that the parameters are valid. These parameters can be changed in the scriptfile, or loaded from an external ini-file. Check the [executable wiki](https://github.com/HendriXML/XMLScriptInterpreter/wiki) for the command-line options.
***
![ChangeConfig](https://github.com/HendriXML/XMLScripts-Project-WaveCapture/wiki/Images/ChangeConfig.png)
***

## Execute the script
Push the execute button

## Check the output directory
I had 2 traces active on CH2 and CH4. The WaveForm.xsd is copied and is used by Excel.
"C:\Demo\CH2.xml"
"C:\Demo\CH4.xml"
"C:\Demo\WaveForm.xsd"

## Open Excel

## Make sure the developers tab is enabled
This gives more control on what to import

## Create XML mappings
Create two mappings by importing the WaveForm.xsd. Give the mappings a meaningful name.
***
![XML_mappings](https://github.com/HendriXML/XMLScripts-Project-WaveCapture/wiki/Images/XML_mappings.png)
***
![XML_Mappings_Renamed](https://github.com/HendriXML/XMLScripts-Project-WaveCapture/wiki/Images/XML_Mappings_Renamed.png)
***
## Drag XML mapping to create tables (2x)
***
![CreateTableCH4](https://github.com/HendriXML/XMLScripts-Project-WaveCapture/wiki/Images/CreateTableCH4.png)
***
## Rename the data tables
This allows using easy table referencing when adding datasets.

## Import XML files into each table
Right click on each table, and choose XML import.

## Add table descriptions
These descriptions can be used when adding datasets.

## Create scatter diagram
Place cell cursor outside tables. And push the diagram button.

## Add datasets
***
![AddTableCH2ToDiagram](https://github.com/HendriXML/XMLScripts-Project-WaveCapture/wiki/Images/AddTableCH2ToDiagram.png)
***
![AddTableCH4ToDiagram](https://github.com/HendriXML/XMLScripts-Project-WaveCapture/wiki/Images/AddTableCH4ToDiagram.png)
***

## Finalize the diagram
Change CH4 to secondary axis
Add titles, etc..
***
![FinalizeDiagram](https://github.com/HendriXML/XMLScripts-Project-WaveCapture/wiki/Images/FinalizeDiagram.png)
