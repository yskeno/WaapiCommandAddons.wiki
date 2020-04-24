Welcome to the WaapiCommandAddons wiki!

# How to Install
Copy following 2 files to %WWISEROOT%\Authoring\Data\Add-ons\Commands  
(If there isn't existed, create as new folders.)
* WaapiCommandAddons.exe
* WaapiCommandAddons.json

# Functions
### Remote Connection
![Remote Connection on WAAPI Menu](https://github.com/yskeno/WaapiCommandAddons/blob/master/Wiki/Menu_WAAPI.png)
* H: Connect to Localhost
* Alt+H: Disconnect from current session.

### Convert Container
![Convert Container Menu](https://github.com/yskeno/WaapiCommandAddons/blob/master/Wiki/Menu_ConvertContainer.png)
* Alt+A: Convert to ActorMixer
* Alt+D: Convert to BlendContainer
* Alt+W: Convert to SequenceContainer
* Alt+R: Convert to RandomContainer
* Alt+W: Convert to SwitchContainer

# Files
## WaapiCommandAddons.exe
WaapiCommandAddons \<command\> \<options\>  
Command|Option 1|Option 2| |
-----------|-|-|-------------
-h, --help|||Show this usage.
-x, --exe|-pn, --projname|\<application path\>|Launch \<application path\>with Wwise Project Name as argument
r, --remote|-c, --connect||Connect to Localhost.
| |-c, --connect|\<option:IP Address\>|Connect to IP address.
| |d, --disconnect||Disconnect from current session.
-c, --convert|ActorMixer||Convert to ActorMixer
| |BlendContainer||Convert to BlendContainer
| |SwitchContainer||Convert to SqitchContainer
| |RandomContainer||Convert to RandomContainer
| |SequenceContainer||Convert to SequenceContainer

## WaapiCommandAddons.json
This file assigns functions of WaapiCommandAddons.exe to Wwise Command with shortcut key settings.  
