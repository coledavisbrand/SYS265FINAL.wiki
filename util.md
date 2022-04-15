### System Information
util is a CentOS 7 machine  
IP: 172.16.1.15/24
### Configuration
First, we need to add _util_ to the domain. To do this we will be using realmd along with some other required packages.  
  
**Install Required Packages:** `sudo yum install realmd samba samba-common oddjob oddjob-mkhomedir sssd`  
**Join Domain:** `realm join --user=[YOUR DOMAIN ADMIN USER]@[YOURDOMAIN].local [YOURDOMAIN].local`  
  
*To check if _util _successfully joined the domain, run `realm list`!  
