Learn FreeSWITCH - Part 9 - Bridge Application 

## Bridge an incoming call to an external SIP address or termination provider.
```XML
   <extension name="pstn">
    <condition field="destination_number" expression="^(60175649736)$">
     <action application="bridge" data="sofia/gateway/signalwire/+$1"/>
    </condition>
   </extension>
```
