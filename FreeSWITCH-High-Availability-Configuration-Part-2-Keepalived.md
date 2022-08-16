# FreeSWITCH High Availability Configuration - Part 2 - Keepalived

OS: Debian 11 (bullseye)

FreeSWITCH installation method: debian packages

Node 1 IP : 10.10.10.151

Node 2 IP : 10.10.10.152

Virtual IP: 10.10.10.150

## Keepalived installation
```
sudo apt-get update
```
```
sudo apt-get install linux-headers-$(uname -r)
```
```
sudo apt-get install keepalived
```
## Keepalived Configuration
```
vim /etc/keepalived/keepalived.conf
```
