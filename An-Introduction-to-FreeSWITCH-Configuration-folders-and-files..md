When we install FreeSWITCH from source by default it will be installed in /usr/local/freeswitch

FreeSWITCH ships with a large number of configuration files. Today I will help to explain the various configuration files and their default contents. Most of the FreeSWITCH configuration files are formatted in XML. We will learn about XML in the late videos. When FreeSWITCH starts or when the reloadxml command is issued to the API, FreeSWITCH compiles all configuration files into one huge file that is kept in memory.

log/freeswitch.xml.fsxml contains all the individual configuration files concatenated together into one huge file. When FreeSWITCH reports a configuration file error, the line number in the error message refers to this file, which can have more than 10 thousand lines.

|       Configuration Folder       |     Description                                     | 
|:--------------------------------:|:---------------------------------------------------:| 
|       autoload_configs           |     Triggered    | 
|          dialplan                |     The dialplan section is where you setup all your call-routing rules.           |
|        Directory                 |    It will hold all of the users allowed access to make calls via FreeSWITCH.  | 
|         jingle_profiles         |       This is a module which handles XMPP     | 
|         lang        |  AddedToIncident | 
|         mrcp_profiles         |    ActionFailed  | 
|        sip_profile       | ActionSucceeded  | 
|         chatplan      |  Unacknowledge   | 
|         ivr_menus         |     Cleared      | 