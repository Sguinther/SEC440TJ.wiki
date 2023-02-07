Project 2 - Proxy and Web Redundancy

***PLAN***

Proxy servers:

HAproxy, two of these servers on Ubuntu machines, keepalived for redundancy between them.

Requirements: 
- networked ubuntu machines
    - HA1 10.0.6.11
    - HA2 10.0.6.12
- Vyos interfaces:
    - OPT network on eth2 is 10.0.6.0/24
    - eth2 on VYOS1 = 10.0.6.2
    - eth2 on VYOS2 = 10.0.6.3
    - vrrp OPT = 10.0.6.1

***PORT FORWARD, NAT TRANSLATION, VRRP, DNS FORWARDING ON BOTH VYOS MACHINES:***

- Port Forwarding
    - set nat destination rule 12 description http-> HAip -> web01
    - set nat destination rule 12 destination port 8080
    - set nat description rule 12 destination address 10.0.17.114(Vrrp address)
    - set nat destination rule 12 inbount-interface eth1 (WAN)
    - set nat description rule 12 protocol tcp
    - set nat destination rule 12 translation address x.x.x.x (HAip (-> Web01/02))
    - set nat destination rule 12 reanslation port 8080
    - commit
    - save
- nat translation/ dns forwarding
    - set nat source rule 20 description 'NAT FROM OPT TO WAN'
    - set nat source rule 20 outbound-interface "wan int" (eth1)
    - set nat source rule 20 source address 10.0.6.0/24 (the OPT network)
    - set nat source rule 20 translation address masquerade
    - set service dns forwarding listen-address 10.0.5.1 , 10.0.5.2 (these are dns servers) ***NEED TO CHECK THIS***
    - set service dns forwarding allow-from 10.0.6.0/24 (OPT network)
    - set service dns forwarding system
    - commit
    - save
- vrrp is needed for opt interfaces
    - set high availability vrrp group opt1 vrid 101
    - set high-availability vrrp group opt1 interface eth2
    - set high-availability vrrp group opt1 virtual-address 10.0.6.1/24
    - set high-availability vrrp group opt1 priority 101 (102 on vyos2)
- Keepalived


2. Redundant web:
- web01, web02 

***HA1***

![image](https://user-images.githubusercontent.com/65420134/217129460-6cbdc0da-8e73-4934-97ba-7ad3f14ffe93.png)

***HA2:***

![image](https://user-images.githubusercontent.com/65420134/217129081-192c3f90-f268-4a30-a3b5-319aef3235fc.png)
