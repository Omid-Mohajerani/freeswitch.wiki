## Defining a SIP profile in FreeSWITCH: 
vim /etc/freeswitch/sip_profiles/omid.xml

```XML
<profile name="omid">
        <aliases></aliases>
        <domains>
                <domain name="all" alias="true" parse="false"/>
        </domains>
        <settings>
                <param name="sip-ip" value="139.59.210.202"/>
                <param name="rtp-ip" value="139.59.210.202"/>
                <param name="sip-port" value="5070"/>
                <param name="context" value="public"/>
                <param name="auth-calls" value="true"/>
        </settings>
</profile>

```
Note: Change the IP address to the IP address of your server

## Starting a SIP profile in FreeSWITCH:

```
fs_cli
```
```
sofia profile omid start
```
![](https://github.com/Omid-Mohajerani/freeswitch/blob/main/screenshots/Learn_FreeSWITCH_part6_01_start_sip_profile.png?raw=true)

## Checking if profile is running

We can check if the server is listening on the port specified in the omid.xml sip profile by netstats command

```
netstats -na | grep 5070
```
![](https://github.com/Omid-Mohajerani/freeswitch/blob/main/screenshots/Learn_FreeSWITCH_part6_02_netstats.png?raw=true)