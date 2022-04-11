# mgmt1

## System Information
The Workstation machines are running Microsoft Windows Server 2016 or later (64-bit). This machine is responsible for acting as an interface and GUI for the DC systems.

## Configuration

The Workstation machines are running Microsoft Windows Server 2016 or later (64-bit). These are used as ADDS Servers for the environment, managed by mgmt1.
Getting this up and running was simple, all that we had to do was join the domain, join the network, and set up remote administrative tools. Getting the machine online was easy enough, I simply set a static IP and DNS servers manually, and they look like this:
![image](https://user-images.githubusercontent.com/71420491/162792021-4af9d986-3767-4c35-adeb-2daa94dde514.png)
After setting up the internet connection, I then joined the machine to the domain by going to this window and setting up the domain information with a domain admin account:
![image](https://user-images.githubusercontent.com/71420491/162792190-bf9120bc-0cf0-48a4-a540-3f0bce918db3.png)
Now that the domain is set up and joined, we simply ensured that the remote management tools were installed. These can be installed by going to the Server Manager > Manage > Add Roles and Features. Under the Features section of the wizard, we installed Remote Server Administration Tools for DNS, DHCP, File Services, and AD DS and AD LDS Tools. 
![image](https://user-images.githubusercontent.com/71420491/162792563-88ff4812-efdb-4445-8951-c834435b784c.png)

IP Address:

    172.16.1.14/24

