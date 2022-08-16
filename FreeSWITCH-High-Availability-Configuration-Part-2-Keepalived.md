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
## Node1 
```
global_defs {
    notification_email {
        your_email_address
    }
    smtp_server smtp_server_ip_or_hostname
    smtp_connect_timeout 30
    router_id FREESW
}
 
vrrp_script chk_fs {
    script "/local/freeswitch/ka-status.pl"
    interval 10
}
 
vrrp_script chk_fs_port {
    script "</dev/tcp/127.0.0.1/8080"
    interval 1
}
 
vrrp_instance VI_FREESW {
    state MASTER
    interface eth0
    virtual_router_id 51
    # higher is preferred for master
    # disable to have failover be sticky
    #priority 100
    advert_int 1
    authentication {
        auth_type PASS
        auth_pass xxxxxxxxxxxxxxxx
    }
    notify "/local/freeswitch/ka-notify.pl"
    virtual_ipaddress {
        10.0.0.10 dev eth0
        10.1.0.10 dev eth1
    }
    track_script {
        chk_fs
        chk_fs_port
    }
    smtp_alert
} 
```
