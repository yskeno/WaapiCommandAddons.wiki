Welcome to the WaapiCommandAddons wiki!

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