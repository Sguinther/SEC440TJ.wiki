DOCUMENTATION:

Xubuntu Wan:

IP: 10.0.17.54/24
Gateway & DNS: 10.0.17.2

Vyos1 & Vyos2:

V1:

* eth0 - LAN: 10.0.5.2
* eth1 - WAN: 10.0.17.24
* eth3 - OPT: 10.0.6.0/24

* set interfaces ethernet eth0 description 'idk
* set interfaces ethernet eth0 address IP/MASK'
* set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
* set system name-server 10.0.17.2
* commit
* save

NAT:

* set nat source rule 10 description 'NAT FROM LAN TO WAN' 
* set nat source rule 10 outbound-interface "wan int" (eth1)
* set nat source rule 10 source address 10.0.5.0/24 (the lan network)
* set nat source rule 10 translation address masquerade
* commit
* save

VRRP:

* FHRP - first hop redundancy protocol - mechanisms that provide alternate default gateways in switched networks where two or more routers are connected to the same VLANS
* Needs: virtualized router is created with same IP and MAC address as original router, hosts use ARP to resolve the MAC address that is associated w the virtual router as well as original router. 
* Either router will pick up the slack using a Redundancy Protocol: VRRPv3
