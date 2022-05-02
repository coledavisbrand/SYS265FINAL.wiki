## System Information
docker is an Ubuntu 20.04 machine  
IP: 172.16.1.5/24
## Configuration
The docker box must be configured with docker and docker-compose to function properly.  
* set the hostname and edit the _cloud.cfg_ file:  
`sudo hostnamectl set-hostname [HOSTNAME]`  
`sudo vi /etc/cloud/cloud.cfg` ->  `preserve hostname : true:` (by default this value is set to false)  

