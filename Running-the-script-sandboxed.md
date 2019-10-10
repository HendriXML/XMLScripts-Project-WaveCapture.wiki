# Using the following steps, the script can be executed in a Windows sandbox

## Make sure the Windows Sandbox option is enabled

## Edit the RunSandboxed.wsb configuration file to set directories
These directories must exist.

## Run the RunSandboxed.wsb configuration file
***
![SandboxStartup](https://github.com/HendriXML/XMLScripts-Project-WaveCapture/wiki/Images/SandboxStartup.png)
***

## Install the VISA drivers
Before executing the script the visa divers should be installed, these can be found at:
[NI VISA drivers](https://www.ni.com/nl-nl/support/downloads/drivers/download/packaged.ni-visa.305862.html)
No additional components are required, thus deselecting all is OK. Do NOT reboot.
***
![SandboxVerify](https://github.com/HendriXML/XMLScripts-Project-WaveCapture/wiki/Images/SandboxVerify.png)
***
![SandboxVISAFinalization](https://github.com/HendriXML/XMLScripts-Project-WaveCapture/wiki/Images/SandboxVISAFinalization.png)
***

## Verify the script configuration during VISA installation
Note that the directories are now "located at the desktop".
***
![SandboxScriptConfig](https://github.com/HendriXML/XMLScripts-Project-WaveCapture/wiki/Images/SandboxScriptConfig.png)
***
## Execute the script