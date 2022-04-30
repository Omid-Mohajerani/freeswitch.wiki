## Get a token from signal wire

```
TOKEN=pat_7ktLy6Yymytokenhere23232


apt-get update && apt-get install -yq gnupg2 wget lsb-release
wget --http-user=signalwire --http-password=$TOKEN -O /usr/share/keyrings/signalwire-freeswitch-repo.gpg https://freeswitch.signalwire.com/repo/deb/debian-release/signalwire-freeswitch-repo.gpg
echo "machine freeswitch.signalwire.com login signalwire password $TOKEN" > /etc/apt/auth.conf
echo "deb [signed-by=/usr/share/keyrings/signalwire-freeswitch-repo.gpg] https://freeswitch.signalwire.com/repo/deb/debian-release/ `lsb_release -sc` main" > /etc/apt/sources.list.d/freeswitch.list
echo "deb-src [signed-by=/usr/share/keyrings/signalwire-freeswitch-repo.gpg] https://freeswitch.signalwire.com/repo/deb/debian-release/ `lsb_release -sc` main" >> /etc/apt/sources.list.d/freeswitch.list
apt-get update
apt-get build-dep freeswitch
cd /usr/src
git clone https://github.com/signalwire/freeswitch.git -bv1.10 freeswitch
cd freeswitch
git config pull.rebase true
./bootstrap.sh -j
./configure
make
make install
```

## Post installation 

### # set permission 
```
cd /usr/local
groupadd freeswitch
adduser --quiet --system --home /usr/local/freeswitch --gecos "FreeSWITCH open source softswitch" --ingroup freeswitch freeswitch --disabled-password
chown -R freeswitch:freeswitch /usr/local/freeswitch/
chmod -R ug=rwX,o= /usr/local/freeswitch/
chmod -R u=rwx,g=rx /usr/local/freeswitch/bin/*
```

### configure systemd 

vim /etc/systemd/system/freeswitch.service

```
[Service]
; service
Type=forking
PIDFile=/usr/local/freeswitch/run/freeswitch.pid
PermissionsStartOnly=true
ExecStartPre=/bin/mkdir -p /usr/local/freeswitch/run
ExecStartPre=/bin/chown freeswitch:daemon /usr/local/freeswitch/run
ExecStart=/usr/local/freeswitch/bin/freeswitch -ncwait -nonat
TimeoutSec=45s
Restart=always
; exec
WorkingDirectory=/usr/local/freeswitch/run
User=freeswitch
Group=daemon
LimitCORE=infinity
LimitNOFILE=100000
LimitNPROC=60000
;LimitSTACK=240
LimitRTPRIO=infinity
LimitRTTIME=7000000
IOSchedulingClass=realtime
IOSchedulingPriority=2
CPUSchedulingPolicy=rr
CPUSchedulingPriority=89
UMask=0007

[Install]
WantedBy=multi-user.target
```
enable and start freeswitch service
```
systemctl daemon-reload
systemctl start freeswitch
systemctl enable freeswitch
```

check if it is running
```
ps aux | grep freeswitch
```

### Set fs_cli bash profile 

vim ~/.bash_profile
```
PATH=$PATH:$HOME/bin
PATH=$PATH:/usr/local/freeswitch/bin
export PATH
unset USername
```

### DNS cashing 
```
apt -y install unbound
systemctl start unbound
systemctl enable unbound
```

### Proper entropy source
```
apt -y install haveged
systemctl start haveged
systemctl enable haveged
```

### Automatic time synchronization
```
apt -y install chrony   # installation
systemctl start chrony  # start
systemctl enable chrony # auto start
```

**References:** 

* [Freeswitch installation from source ](https://freeswitch.org/confluence/display/FREESWITCH/Debian#Debian-buildfromsource)
* [Freeswitch debian post-installation ](https://freeswitch.org/confluence/display/FREESWITCH/Debian+Post-Install+Tasks)
* [Freeswitch systemd configuration on debian 11 ](https://github.com/traviscross/freeswitch/blob/master/debian/freeswitch-systemd.freeswitch.service)






