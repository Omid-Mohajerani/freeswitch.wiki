After a default installation, out of the box, you'll find that FreeSWITCH is already able to do a lot of things. Example demo configuration is not intended at all to be used in a production system but it gives us a way to test and learn FreeSWITCH.
In today's tutorial we will learn:
* how to use FreeSWITCH Command-Line Interface(fs_cli) 
* Configuring a phone to work with FreeSWITCH
* Calling various extensions in the system

## FreeSWITCH Command-Line Interface(fs_cli)
The fs_cli program is a Command-Line Interface that allows a user to connect to a running FreeSWITCH™ instance. The fs_cli program can connect to the FreeSWITCH™ process on the local machine or on a remote system. (Network connectivity to the remote system is, of course, required.)

In order to run the fs_cli if you have already created bash_profile as I described [here](https://github.com/Omid-Mohajerani/freeswitch/wiki/FreeSWITCH-1.10-installation-guide-from-source-on-debian-11#set-fs_cli-bash-profile) you just need to run fs_cli command. If you have installed freeSWITCH from source fs_cli program is located in /usr/local/freeswitch/bin folder.

Here are some useful commands in FreeSWITCH Command-Line Interface:

|       Command                    |     Meaning.                                                                | 
|:---------------------------------|:----------------------------------------------------------------------------| 
| ... (three consecutive points)   | exit fs_cli.                                                                | 
|         ctrl-d  or /exit                 | exit fs_cli.                                                                |
|         shutdown            | shutdown FreeSWITCH                                                         | 
|       hupall                     | hangup all calls                                                            | 
|          fsctl loglevel [0-7]  or /log   | change which log messages are visualized                            | 
|          /nolog                  | Disable logging.                                                            |
|        status                    | tells some basic statistics                                                 | 
|        version               | which code base            | 
|        show channels                 | visualize all call legs grouped by complete bridged calls (A+B)          | 
|        help               | List available fs_cli  commands.     | 


You will normally use a loglevel of 3: all messages categorized as "ERROR" or even more important (eg, level 2, "CRITICAL") are visualized. Many admins like to run their FreeSWITCHes at log level 4, visualizing messages starting at level "WARNING". But when you want to understand the cause of a problem or report a bug, you pump up the log level to 7, "DEBUG" and then copy and paste all that will scroll by in your terminal (or that gets written in logfile).

## Configuring a phone to work with FreeSWITCH
The first thing to do with a new installation is to change the default password for the demo users. The default password is 1234 and it is saved in /usr/local/freeswitch/vars.xml. Change to a complex password and restart FreeSWITCH using "systemctl restart freeswitch" command. 

![FreeSWITCH default password in vars.xml](https://raw.githubusercontent.com/Omid-Mohajerani/freeswitch/main/screenshots/05_vars-xml-default-password.png)

In order to generate a complex password, you can use. uuid-runtime program.

```
apt-get install uuid-runtime
```

![uuidgen to generate secure password](https://raw.githubusercontent.com/Omid-Mohajerani/freeswitch/main/screenshots/11_uuidgen.png)

Example demo users are named by the 20 consecutive numbers 1000-1019. That is 1001, 1002...1019. Their collective password is the one we just edited in vars.xml

### Configure Zoiper on a Desktop to register in FreeSWITCH 

### Configure a Yealink SIP "real" phone

### Configure Zoiper on IOS phone to register in FreeSWITCH

## Calling various extensions in the system

### 9386, Funny Prompts

```
    <extension name="laugh break">
      <condition field="destination_number" expression="^9386$">
        <action application="answer"/>
        <action application="sleep" data="1500"/>
        <action application="playback" data="phrase:funny_prompts"/>
        <action application="hangup"/>
      </condition>
    </extension>
```

### 1000...1019, Phone to Phone Local Call

### 5000, Calling the Demo Example IVR

```
    <!-- a sample IVR  -->
    <extension name="ivr_demo">
      <condition field="destination_number" expression="^5000$">
        <action application="answer"/>
        <action application="sleep" data="2000"/>
        <action application="ivr" data="demo_ivr"/>
      </condition>
    </extension>
```

### 3000, Conference Call

## Reference:
https://freeswitch.org/confluence/pages/viewpage.action?pageId=1048948


