## System Information
docker is an Ubuntu 20.04 machine  
IP: 172.16.1.5/24
## Configuration
The docker box must be configured with docker and docker-compose to function properly.  
* set the hostname and edit the _cloud.cfg_ file:  
`sudo hostnamectl set-hostname [HOSTNAME]`  
`sudo vi /etc/cloud/cloud.cfg` ->  `preserve hostname : true:` (by default this value is set to false)  
* install docker, docker-compose and dependencies
`sudo apt install apt-transport-https ca-certificates curl software-properties-common`  
add the keys:  
`curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -`  
add the repository:  
`sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"`  
install docker:  
`sudo apt update`  
`apt-cache polocy docker-ce`  
`sudo apt install docker-ce`  
install docker-compose:  
`sudo curl -L "https://github.com/docker/compose/releases/download/v2.5.0/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose`  
set permissions:  
`sudo chmod +x /usr/local/bin/docker-compose`   
* Check for successful install of docker and docker-compose
docker:  
`docker --version` (should return a version and build number)  
docker-compose:  
`docker-compose --version` (should return a version)  
## Installing a Python Web Application
Run these commands to install the simple python web app and then check for successful execution:  
`docker run -d -P training/webapp python app.py`  
`docker images`  
`docker ps`  
If successful, the output should look like this:  
![image](https://user-images.githubusercontent.com/71033480/166170265-46c19e78-fea9-4206-a383-5592c768381a.png)
