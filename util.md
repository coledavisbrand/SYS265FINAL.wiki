### System Information
util is a CentOS 7 machine  
IP: 172.16.1.15/24
### Configuration
First, we need to add _util_ to the domain. To do this we will be using realmd along with some other required packages.  
  
**Install Required Packages:** `sudo yum install realmd samba samba-common oddjob oddjob-mkhomedir sssd`  
**Join Domain:** `realm join --user=[YOUR_DOMAIN_ADMIN_USER]@[YOURDOMAIN].local [YOUR_DOMAIN].local`  
**Test:** Log into _util_ using a domain account by entering [YOUR_DOMAIN_USER]@[YOUR_DOMAIN].local  
![image](https://user-images.githubusercontent.com/71033480/163498630-016c34b7-f4de-431d-b6b2-4271662e8c94.png)  
  
*To check if _util_ successfully joined the domain, run `realm list`!  

Next, we must setup the _deployer_ account for future ansible use.  
**Create User:** `adduser deployer`  
**Give Password:** `sudo passwd deployer`   
**Give Permissions:** `sudo usermod -aG wheel deployer`  
**Edit /etc/sudoers File:** `sudo vim /etc/sudoers`  

![image](https://user-images.githubusercontent.com/71033480/163500942-8ab4227b-ad41-4d27-ad74-a63a5cb347d6.png)   
This allows the _deployer_ account to elevate to superuser without a password.


