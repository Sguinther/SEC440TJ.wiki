![image](https://user-images.githubusercontent.com/65420134/232344352-6d289546-9148-45b9-9cd8-49f117715867.png)

TASKS:

1. Create EC2 Ubuntu LTS instance (free tier HVM) and assign it proper subnet security group and key pair. 
2. Download and configure Wireguard on Xubuntu-lan and and EC2 to hide connections made between these two machines.

`sudo apt-get install wireguard`

## Wireguard key pairs for peer connections:

https://www.digitalocean.com/community/tutorials/how-to-set-up-wireguard-on-ubuntu-20-04

### Both machines:
On both machines, we are going to have to CD into the newly existing and generate a public key and private key. NEED TO MAKE BOTH ON BOTH MACHINES.

As Root:
- `cd /etc/wireguard`
- `wg genkey | sudo tee /etc/wireguard/private.key`
- `sudo cat ./private.key | wg pubkey | sudo tee ./public.key`

These commands will create a public and private key on each system that will be used for Wireguard's peer connection functionality.

![image](https://user-images.githubusercontent.com/65420134/232345689-b3291514-0d50-4a5e-ad66-2dbd9332df9b.png)

## Wireguard networking:

https://www.wireguard.com/quickstart/

With wireguard, there is some networking to be done before connections between systems can be made. The general steps are:

1. Create Wireguard network interface
- `ip link add dev wg0 type wireguard`
2. Assign ip address to this new interface
- `ip address add dev wg0 x.x.x.x/24`
3. Assign a private key to the int
- `wg set wg0 private-key <private key path>`
4. Assign listen port to the int
- `wg set wg0 listen-port 51900`

Once these commands are run, you can connect to the interface with:
- `ip link set wg0 up`

To check the config you can simply type:
- `wg`

### Xubuntu:

![image](https://user-images.githubusercontent.com/65420134/232345858-726ad8c0-8ab5-4164-a452-99db02ce10d2.png)

### AWS:
![image](https://user-images.githubusercontent.com/65420134/232345644-6aa68653-0cf3-4313-9e3f-97fab2e7b31f.png)

### Setting Peers:

Once the previous steps are done, you can set up the peer connections on this wg0 interface. This step essentially is just adding the host you want to tunnel to into your wg0 config. Here are the steps:

1. Add peer to config:
- `wg set wg0 peer <key> allowed-ips x.x.x.x/x endpoint x.x.x.x:51900`
(its good to use hostname/dns name for AWS peer on xubuntu's config as the ip address can change)

![image](https://user-images.githubusercontent.com/65420134/232346282-acb1dd94-53a7-4421-8cc0-f631899b0aba.png)

### Security group:

You must also make sure that your security group reflects the connections that will be made to your peer. Add the proper rules like so:

![image](https://user-images.githubusercontent.com/65420134/232346341-7ffaa4bf-c45c-4c8a-9d10-008daa4da8bf.png)

### Saving configs:

To save your configurations for faster and easier future use, run this command:
- `wg showconf wg0 | sudo tee ./wg0.conf` 

For some reason the address doesn't save in the conf so you have to go in and manually enter it again. This caught me lacking:

Add this line below you private key line in the config file wg0.conf:
-`Address = x.x.x.x`

On your xubuntu machine it is good to add the `PersistentKeepAlive = 25` line below the endpoint line in order to ensure connection stays active. 

![image](https://user-images.githubusercontent.com/65420134/232346474-365d0754-f601-4230-8be3-6f1cab9f4690.png)

### wg0 Configs:
![image](https://user-images.githubusercontent.com/65420134/232346452-e93198a0-0c41-4208-b5c4-5b4e11f7432e.png)

### Test Connectivity:
![image](https://user-images.githubusercontent.com/65420134/232347231-8c5c4c97-acd1-4e59-a90d-817952046130.png)

## Apache

We will also configure apache to see how web traffic can be tunneled for secure web conections.

- `sudo apt-get install apache2`

Change the port to 8080:
- `sudo nano /etc/apache2/ports.conf`

Restart apache and both wireguard configs:
- `sudo systemctl restart apache2`
- `wg-quick down wg0`
- `wg-quick up wg0`

Now if you curl the web server from xubuntu it should work. 

### Apache ports.conf on AWS:
![image](https://user-images.githubusercontent.com/65420134/232347399-2a86fe4b-dc2f-47ff-b4d4-9668818121ea.png)

### Test:
![image](https://user-images.githubusercontent.com/65420134/232347812-98b5b415-1ba8-48e2-af58-f8fb253af4be.png)

## Forwarding

If you want to forward connections on networks to access other resources through your vpn connection you can do  the following:

1. Add ip of forwarded network to your config file
- Add new ip  to AllowedIPs line like `AllowedIPs = x.x.x.x/x, x.x.x.x/x`
2. Add forwarding rules to config files in the interfaces section:
- AWS: `PostUp = iptables -A FORWARD -i %i -j ACCEPT; iptables -A FORWARD -o %i -j ACCEPT; iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE 
PostDown = iptables -D FORWARD -i %i -j ACCEPT; iptables -D FORWARD -o %i -j ACCEPT; iptables -t nat -D POSTROUTING -o eth0 -j MASQUERADE` 
- Xubuntu: `PostUp = iptables -A FORWARD -i %i -j ACCEPT; iptables -A FORWARD -o %i -j ACCEPT; iptables -t nat -A POSTROUTING -o ens160 -j MASQUERADE 
PostDown = iptables -D FORWARD -i %i -j ACCEPT; iptables -D FORWARD -o %i -j ACCEPT; iptables -t nat -D POSTROUTING -o ens160 -j MASQUERADE `

These lines allow forwarding and you  should be able to access your 10.0.5.0/24 network from AWS.

### Test:
![image](https://user-images.githubusercontent.com/65420134/232348517-47ad79e3-c610-4abe-8065-19e7fa131426.png)

### Final Config:
![image](https://user-images.githubusercontent.com/65420134/232348581-96f7d606-af89-4944-9229-4a5d260bddc4.png)







