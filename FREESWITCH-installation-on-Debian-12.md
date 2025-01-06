## Step 1: Generate Personal Access Token in SignalWire  

![](https://github.com/Omid-Mohajerani/freeswitch/blob/main/screenshots/FreeSWITCH_DEBIAN12_01.png?raw=true)

![](https://github.com/Omid-Mohajerani/freeswitch/blob/main/screenshots/FreeSWITCH_DEBIAN12_02.png?raw=true)

![](https://github.com/Omid-Mohajerani/freeswitch/blob/main/screenshots/FreeSWITCH_DEBIAN12_03.png?raw=true)

![](https://github.com/Omid-Mohajerani/freeswitch/blob/main/screenshots/FreeSWITCH_DEBIAN12_04.png?raw=true)

## Step 2: Install FreeSWITCH from the package 
Change TOKEN with your token generated in Step1 

```shell
TOKEN=pat_2Cn6DSDiELEfkVvrzXswpCCv
apt-get update && apt-get install -y freeswitch-meta-all
echo "machine freeswitch.signalwire.com login signalwire password $TOKEN" > /etc/apt/auth.conf
chmod 600 /etc/apt/auth.conf
echo "deb [signed-by=/usr/share/keyrings/signalwire-freeswitch-repo.gpg] https://freeswitch.signalwire.com/repo/deb/debian-release/ `lsb_release -sc` main" > /etc/apt/sources.list.d/freeswitch.list
echo "deb-src [signed-by=/usr/share/keyrings/signalwire-freeswitch-repo.gpg] https://freeswitch.signalwire.com/repo/deb/debian-release/ `lsb_release -sc` main" >> /etc/apt/sources.list.d/freeswitch.list
apt-get update && apt-get install -y freeswitch-meta-all
```

Step3: Enable and Start the FreeSWITCH service
```shell
systemctl enable freeswitch
systemctl start freeswitch
```

## Install Some useful packages (optional)
```shell
apt -y install unbound
systemctl start unbound
systemctl enable unbound
apt -y install haveged
systemctl start haveged
systemctl enable haveged
apt -y install chrony   # installation
systemctl start chrony  # start
systemctl enable chrony # auto start
```
