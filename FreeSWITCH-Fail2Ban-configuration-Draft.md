vim /usr/local/freeswitch/conf/sip_profiles/internal.xml

vim /usr/local/freeswitch/conf/sip_profiles/external.xml

```
<param name="log-auth-failures" value="true"/>

```
fs_cli -x "reload mod_sofia"


