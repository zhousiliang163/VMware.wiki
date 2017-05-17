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

* 在终端中输入“service network restart”重启网络服务，然后在终端中“ping www.linuxidc.com”查看返回如下信息即表示成功