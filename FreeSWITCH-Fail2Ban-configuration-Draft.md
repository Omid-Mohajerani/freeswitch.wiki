vim /usr/local/freeswitch/conf/sip_profiles/internal.xml

vim /usr/local/freeswitch/conf/sip_profiles/external.xml

```
<param name="log-auth-failures" value="true"/>

```
fs_cli -x "reload mod_sofia"

vim /usr/local/freeswitch/conf/vars.xml

```
<X-PRE-PROCESS cmd="set" data="console_loglevel=WARNING"/>

```

fs_cli -x "reloadxml"

Verify if failed registration attempts are in log 

tail -F /usr/local/freeswitch/log/freeswitch.log

And try to register an account with wrong password





