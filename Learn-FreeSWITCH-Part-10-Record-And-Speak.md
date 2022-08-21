In the Next Video, I want to talk about how we define IVR, so we need to learn 2 useful applications in FreeSWITCH

## Record Application in FreeSWITCH
Record application is used to record voice messages

![Record Application in FreeSWITCH](https://github.com/Omid-Mohajerani/freeswitch/blob/main/screenshots/Learn_FreeSWITCH_part10_01_record.png?raw=true)

![](https://github.com/Omid-Mohajerani/freeswitch/blob/main/screenshots/Learn_FreeSWITCH_part10_02_record.png?raw=true)

### Example: 
```XML
  <extension name="Record">
    <condition field="destination_number" expression = "^50001$">
     <!--default terminator is *. Keyword 'none' disables on-key termination /-->
     <!--following line will set # as recording session terminator /-->
     <action application="set" data="playback_terminators=#"/>
     <action application="record" data="/tmp/myrecording.wav 20 200"/>
     <action application="playback" data="/tmp/myrecording.wav" />
    </condition>
  </extension>
```