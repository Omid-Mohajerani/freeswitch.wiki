## Introduction
When we install FreeSWITCH from source by default it will be installed in /usr/local/freeswitch

FreeSWITCH ships with a large number of configuration files. Today I will help to explain the various configuration files and their default contents. Most of the FreeSWITCH configuration files are formatted in XML. We will learn about XML in the late videos. When FreeSWITCH starts or when the reloadxml command is issued to the API, FreeSWITCH compiles all configuration files into one huge file that is kept in memory.

log/freeswitch.xml.fsxml contains all the individual configuration files concatenated together into one huge file. When FreeSWITCH reports a configuration file error, the line number in the error message refers to this file, which can have more than 10 thousand lines.

## FreeSWITCH Folder Structure
The table below describes the Configuration Folders in the FreeSWITCH. 
   
|       Configuration Folder       |     Description                                                             | 
|:---------------------------------|:----------------------------------------------------------------------------| 
|       autoload_configs           | It contains configuration information for all the core modules and these configuration files will automatically load into FreeSWITCH.|                                   | 
|         dialplan                 | The dialplan section is where you setup all your call-routing rules.        |
|        Directory                 | It will hold all of the users allowed access to make calls via FreeSWITCH.  | 
|       jingle_profiles            | This is a module that handles XMPP                                          | 
|          lang                    | It tells FreeSWITCH in which language to say the like currency, etc.        | 
|        mrcp_profiles             | MRCP is used to allow FreeSWITCH to use speech recognition and TTS.         | 
|        sip_profile               | Tells FreeSWITCH how to talk sip. Each profile has its own port.            | 
|         chatplan                 | Here you setup routing rules for SMS and other chatting platforms.          | 
|         ivr_menus                | IVR menu config directory.     | 

![FreeSWITCH Folder and Files Structure](https://raw.githubusercontent.com/Omid-Mohajerani/freeswitch/main/screenshots/03_FreeSWITCH-Directory_structure.png)