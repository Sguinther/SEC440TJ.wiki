DOCUMENTATION:

***Xubuntu Wan:***

IP: 10.0.17.54/24
Gateway & DNS: 10.0.17.2

![image](https://user-images.githubusercontent.com/65420134/217112515-488697ae-ac37-40df-be4f-f56c87a86c4a.png)
![image](https://user-images.githubusercontent.com/65420134/217112599-36042871-e424-4d07-b6e0-0ef3bef528ad.png)



***xubuntu-lan:***


![image](https://user-images.githubusercontent.com/65420134/217112282-36319f17-d42b-4bac-9c52-fae72f126bc4.png)
![image](https://user-images.githubusercontent.com/65420134/217112786-188ff8e0-c2ed-4aea-b7a9-70c0d51a5dbd.png)



***Vyos1 & Vyos2:***

V1:

ESSENTIALLY:

* give router ips/upstreams, port forward port 80 on lan web server, port 22 as well, NAT from lan to wan to hide IPs, two routers set up same way, set up VRRP to make them redundant. also dns forwarding


***Not all of this was used, this is just for reference***

Setting hostname:
* Configure
* Set system host-name "vyos1-samg"
* Commit
* Save

Changing password:
* Configure
* set system login user [user] authentication plaintext-password [password]
* Commit
* Save

Firewalls:

Show:
* show firewall [name] 
* show interfaces

Set:
* Set firewall name

Zone:
* set zone-policy zone "zone name" interface "eth1"
* set zone-policy zone DMZ from LAN firewall name LAN-TO-DMZ
* set zone-policy zone LAN from DMZ firewall name DMZ-to-LAN

NAT and DNS forwarding:
* set nat source rule 10 description 'NAT FROM LAN TO WAN' 
* set nat source rule 10 outbound-interface "wan int" (eth1)
* set nat source rule 10 source address 10.0.5.0/24 (the lan network)
* set nat source rule 10 translation address masquerade
* set service dns forwarding listen-address 10.0.5.1 , 10.0.5.2 (these are dns servers)
* set service dns forwarding allow-from 10.0.5.0/24 (lan network)
* set service dns forwarding system
* commit
* save

Port Forwarding:
* set nat destination rule 10 description http->web01
* set nat destination rule 10 destination port 80
* set nat description rule 10 destination address 10.0.17.114(Vrrp address)
* set nat destination rule 10 inbount-interface eth1 (WAN)
* set nat description rule 10 protocol tcp
* set nat destination rule 10 translation address x.x.x.x (10.0.5.100 (Web01)
* set nat destination rule 10 reanslation port 80
* commit
* save

v1:
Assignments:
* eth0 - LAN: 10.0.5.2
* eth1 - WAN: 10.0.17.24
* eth3 - OPT: 10.0.6.0/24

* set interfaces ethernet eth0 description 'lan'
* set interfaces ethernet eth1 description 'wan'
* set interfaces ethernet eth0 address 10.0.5.2
* set interfaces ethernet eth1 address 10.0.17.24
* set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
* set system name-server 10.0.17.2
* commit
* save

v2:

same as v1 with slight differences:

* set interfaces ethernet eth0 description 'lan'
* set interfaces ethernet eth1 description 'wan'
* set interfaces ethernet eth1 address 10.0.17.84/24
* set interfaces ethernet eth0 address 10.0.5.3/24
* set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
* set system name-server 10.0.17.2
* commit
* save

***Web01:***

![image](https://user-images.githubusercontent.com/65420134/215821376-2a491f57-1d1d-4b94-8edc-e9d0eb5bc559.png)


***FIREWALL-CMD***
![image](https://user-images.githubusercontent.com/65420134/217113519-07b0d312-b39c-4354-95d8-8a10f74642a1.png)

![image](https://user-images.githubusercontent.com/65420134/215656651-3c2f349c-796e-4385-be8e-13f7bc800a6c.png)

![image](https://user-images.githubusercontent.com/65420134/215658292-81b3beab-9edb-4fb3-9c5d-a27c66755ae2.png)

tried this: https://www.digitalocean.com/community/tutorials/how-to-set-up-multi-factor-authentication-for-ssh-on-centos-7


***VRRP:***

* FHRP - first hop redundancy protocol - mechanisms that provide alternate default gateways in switched networks where two or more routers are connected to the same VLANS
* Needs: virtualized router is created with same IP and MAC address as original router, hosts use ARP to resolve the MAC address that is associated w the virtual router as well as original router. 
* Either router will pick up the slack using a Redundancy Protocol: VRRPv3

Docs: https://docs.vyos.io/en/equuleus/configuration/highavailability/index.html 

VRRP CONFIG vyos1:
![image](https://user-images.githubusercontent.com/65420134/217114742-7a3a6f38-b085-4aca-b468-fe0e7cd79163.png)

VRRP CONFIG vyos2:
![image](https://user-images.githubusercontent.com/65420134/217114960-a8b34ed4-cb05-4f87-85e4-b35db3e2ceb1.png)


VRRP Flow:
* Elects a main router
* Secondary router gets virtual ip and mac of the master switch 
Config:
* specify Vlan
* Specify IP
*Specify priority of protocol

* set high-availability vrrp group Foo vrid 164
* set high-availability vrrp group Foo interface eth1
* set high-availability vrrp group Foo virtual-address 10.0.17.114/24
* set high-availability vrrp group Foo priority 200

![image](https://user-images.githubusercontent.com/65420134/215659978-8a21ed8f-c1ac-49f0-bda3-ba53d6240b40.png)


***Break into centos7:***
* https://www.tecmint.com/reset-forgotten-root-password-in-centos-7-rhel-7/ 
