Welcome to the WaapiCommandAddons wiki!

# How to Install
Copy following 2 files to %WWISEROOT%\Authoring\Data\Add-ons\Commands
If there isn't exist, create as new folders.
* WaapiCommandAddons.exe
* WaapiCommandAddons.json

# Functions
### Remote Connection


### Convert Container

# Files
## WaapiCommandAddons.exe
WaapiCommandAddons \<command\> \<options\>  
**Command & Options:**  
Command|Option 1|Option 2| |
-----------|-|-|-------------
-h, --help|||Show this usage.
-x, --exe|\<Wwise Info\>|\<application path\>|Launch application with wwise info as argument.
| |-pn, --projname||Get Wwise Project Name as argument for <application path>
r, --remote|\<Connect/Disconnect\>|\<option:IP Address\>|Remote connection functions.
| |-c, --connect||Connect to Localhost or specific host(need following <ip address> option)
| ||\<option:IP Address\>|Connect to IP address.
| |d, --disconnect||Disconnect from current session.
-c, --convert|\<Container Type\>||Convert container on Actor-Mixer Hierarchy.
| |ActorMixer||Convert to ActorMixer
| |BlendContainer||Convert to BlendContainer
| |SwitchContainer||Convert to SqitchContainer
| |RandomContainer||Convert to RandomContainer
| |SequenceContainer||Convert to SequenceContainer

## WaapiCommandAddons.json
Wwise Command Addons Setting File.