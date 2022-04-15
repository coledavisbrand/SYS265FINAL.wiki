# System Information  
  
MGMT2 is a virutal machine that runs Ubuntu Linux (64-bit). It is used as the second management box, and was mainly used for ansible commands.

# Configuration  

IP Addresses: 172.16.1.23/24 

Web Configuration  

Primary DNS: 172.16.1.12  
Secondary DNS: 172.16.1.13

## SETUP  
1. Navigate to `/etc/netplan` and enter the proper IP/domain settings (shown in picture)  
![image](https://user-images.githubusercontent.com/71229951/163494009-7eb2c9bc-776c-41e4-92d5-9d08f0a24541.png)
2. Check that it can communicate with the other boxes and connect to the internet as well.  

***

## Beginning Ansible

1. We begin the Ansible process by using pip to install the latest version of Ansible.
    a. (In the Ansible lab we did, we used `yum` instead and there were many issues due to the older version.)  
2. After the installation we make the `deployer` user (on all linux boxes) and elevate them to a Sudo user so that they are able to use ansible.  
3. The first step was to make the file `inventory.txt` which lists our environment's machines so that they can be utilized in ansible.   
![image](https://user-images.githubusercontent.com/71229951/163494498-bec8e7fa-57ec-4f88-82c8-8249f9f3811d.png)  
4. Next, we created the RSA keypair to allow passwordless login via SSH, and gave the `NOPASSWD` permission to `Deployer`  
5. 