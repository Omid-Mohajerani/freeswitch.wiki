Regular Expressions are "formulas" used to describe a string of text. Regular expressions (regex, regexes) are at the heart of dialplan, and are used in many other parts of FreeSWITCH configuration. You can describe patterns of extensions, DIDs, users, callers, callees, gateways, etc with regular expressions in FreeSWITCH.

In dialplan regexes are used to define the "expression" criterion of the "condition" tag.
```xml
  <extension name="Talking Clock Time" ><!--e.g. 10:56pm-->
    <condition field="destination_number" expression="^9170$">
      <action application="answer"/>
      <action application="sleep" data="1000"/>
      <action application="say" data="en CURRENT_TIME pronounced
                                      ${strepoch()}"/>
      <action application="hangup"/>
    </condition>
  </extension>
```