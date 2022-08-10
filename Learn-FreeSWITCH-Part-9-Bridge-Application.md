Learn FreeSWITCH - Part 9 - Bridge Application 

## Bridge an incoming call to an external SIP address or termination provider.
```XML
   <extension name="pstn">
    <condition field="destination_number" expression="^(60175649736)$">
     <action application="bridge" data="sofia/gateway/signalwire/+$1"/>
    </condition>
   </extension>
```
## Bridge call to a user
```XML
 <extension name="Brige Call to a User">
  <condition field="destination_number" expression="^1000$">
   <action application="bridge" data="user/1000@company-a.omid.blog"/>
  </condition>
 </extension>
```
## Dial multiple contacts all at once
By using commas to separate the addresses, bridge will dial them simultaneously. no limit to concurrency, first one to answer wins.
```XML
 <extension name="Dial Multiple Contacts at once">
  <condition field="destination_number" expression="^10000$">
   <action application="bridge" data="user/1001@company-a.omid.blog,user/1002@company-a.omid.blog"/>
  </condition>
 </extension>
```
## Dial multiple contacts one at a time
Multiple endpoints sequential -- no limit to failover number. Using pipes, it'll dial one at a time.
```XML
 <extension name="Bridge multiple at once">
  <condition field="destination_number" expression="^1231003$">
    <action application="bridge" data="sofia/gateway/signalwire/+60171212334,sofia/gateway/SignalWire2/+60171212335"/>
  </condition>
</extension>
```
## Implementing Failover
Failover for your outbound gateway is easy to implement at bridge time using the | separator.
```XML
    <extension name="PSTN with failover">
     <condition field="destination_number" expression="^(60175649736)$">
      <action application="bridge" data="sofia/gateway/signalwire/+$1|sofia/gateway/telnyx/+$1"/>
     </condition>
    </extension>
```
## TimeOut
The maximum number of seconds to wait for an answer state from a remote endpoint.
```XML
 <extension name="Brige Call to a User">
  <condition field="destination_number" expression="^1000$">
    <action application="set" data="call_timeout=10"/>
    <action application="bridge" data="user/1000@company-a.omid.blog"/>
     <action application="hangup" data="NO_ANSWER"/>
  </condition>
 </extension>
```





