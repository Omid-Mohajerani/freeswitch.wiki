install postgres & lib
```
apt-get install postgresql libpq-dev 
```
create core db user
```
/usr/sbin/useradd -d /home/freeswitchuser -m freeswitchuser
```
su to postgres
```
su - postgres
```
create user & db
```
$ createuser freeswitchuser
$ createdb -O freeswitchuser freeswitchcore
```
alter user pass
```
psql freeswitchcore
```
```
alter user freeswitchuser with password 'mysecurepass';
```
check 
```
su - freeswitchuser
```
exit postgersql db
```
\q
exit
```
User postgrersql as FreeSWITCH coredb
```
vim /etc/freeswitch/autoload_configs/db.conf.xml
```
```
<configuration name="db.conf" description="LIMIT DB Configuration">
  <settings>
    <!--<param name="odbc-dsn" value="dsn:user:pass"/>-->
    <param name="odbc-dsn" value="pgsql://hostaddr=127.0.0.1 dbname=freeswitchcore  user=freeswitchuser password='mysecurrepass'"/>
  </settings>
</configuration>
```
restart freeswitch
```
fs_cli
fs_cli> fsctl shutdown restart now
```
check if database is ceated
```
su - freeswitchuser
```
```
psql freeswitchcore
```

