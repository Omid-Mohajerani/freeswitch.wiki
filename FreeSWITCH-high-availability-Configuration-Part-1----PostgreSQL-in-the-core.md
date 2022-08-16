install postgres & lib
```
apt-get install postgresql libpq-dev postgresql-contrib
```
create core db user
```
/usr/sbin/useradd -d /home/freeswitchuser -m freeswitchuser
```
su to postgres
```
su - posgres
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

