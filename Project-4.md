# DB Redundancy

## GENERAL FLOW

1. Network DB servers, install mariadb, and configure galera
2. Load balance cluster with a virtual ip
3. Install web app on web boxes that will use is virtual cluster ip 

We must start by networking our new machines:

edit the /etc/netplan 00 file and adjust it like so:

![image](https://user-images.githubusercontent.com/65420134/229225409-39507440-6207-43b4-9a52-a74d41e99d08.png)

Do this for both machines with respective IPs.

Next we must begin our database and cluster creation:

https://www.howtoforge.com/how-to-setup-mariadb-galera-cluster-on-ubuntu-20-04/

First we must start with downloading mariadb and running a secure installation:

1. `sudo apt-get update`
2. `sudo apt-get install mariadb-server -y`
3. `sudo systemctl start mariadb`
4. `sudo systemctl status mariadb`
5. `sudo mysql_secure_installation`

Once this is installed and set up, we must set up galera clustering: 

## Galera

1. Stop all mariadb services
2. create a galera.cnf file in /etc/mysql/conf.d/
3. In that file, write:

![image](https://user-images.githubusercontent.com/65420134/229226341-f84eae82-db37-4eff-993a-f17b57b2bb62.png)

Do this on all database servers and reflect the wsrep_node_address to equal their respective IPs and node_name to their respective hostnames.
 
Once this is done on all machines, go to whichever one you want to start the cluster. It doesn't really matter which one since they're all essentially just rsynced masters in this deployment. Once there run these commands:

`sudo galera_new_cluster`
`mysql -u root -p -e "SHOW STATUS LIKE 'wsrep_cluster_size'"`

These commands essentially initiate the cluster using your newly made galera.cnf file. One thing to note here that got me for a little was that your permissions for this file cannot have it world readable or writable, the config will not be used and the deployment will fail. 

After running those commands on the first machine, go to the second one and simply start mariadb and run:

`mysql -u root -p -e "SHOW STATUS LIKE 'wsrep_cluster_size'"`

If the deployment is successful, you will see an output like this:

![image](https://user-images.githubusercontent.com/65420134/229225340-2518035e-cd7d-4a93-824c-31010e62e922.png)

## Keepalived

1. Install keepalived

`sudo apt-get install keepalived`

2. find /etc/keepalived/ and create a file named keepalived.conf and write to it:

![image](https://user-images.githubusercontent.com/65420134/229851103-c575336d-1f35-4e10-9225-6e7f3b5e63b0.png)

On other boxes, set state to Backup and change the priority to be lower

3. Start the service

`sudo systemctl start keepalived`




