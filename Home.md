1. 在VMware中为CentOS配置静态ip并可访问网络
* vim /etc/sysconfig/network-scripts/ifcfg-eth0  
```
  DEVICE=eth0        
  BOOTPROTO=static   
  TYPE=Ethernet       
  BROADCAST=192.168.116.255   
  IPADDR=192.168.116.23 
  NETMASK=255.255.255.0  
  GATEWAR=192.168.116.2       
  ONBOOT=yes        
```