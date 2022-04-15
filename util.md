### System Information
util is a CentOS 7 machine  
IP: 172.16.1.15/24
### Configuration
**Install Required Packages:** `sudo yum install realmd samba samba-common oddjob oddjob-mkhomedir sssd`  
**Join Domain:** `realm join --user=[YOUR DOMAIN ADMIN USER]@[YOURDOMAIN].local [YOURDOMAIN].local`  
