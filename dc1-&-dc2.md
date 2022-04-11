# dc1 & dc2

### System Information
The Workstation machines are running Microsoft Windows Server 2016 or later (64-bit). These are used as ADDS Servers for the environment, managed by mgmt1.

### Configuration
Firstly, it was necessary to create a new domain via powershell and add a domain admin user. To begin, we must install the AD-Domain-Services with the following command: `Install-WindowsFeature AD-Domain-Services -IncludeManagementTools`

This installs the necessary components to use AD on this DC. After that is done and the machine restarts, we ran the command: `Install-ADDSForest -DomainName sys.local`
This was to actually create the new domain named sys.local.

Command for adding domain user: `New-ADUser -Name "[username]" -Accountpassword (Read-Host -AsSecureString "AccountPassword") -Enabled $true`  
Command for adding Domain Admin: `Add-ADGroupMember -Identity "Domain Admins" -Members [username]` 
 

Network config was done through the use of the `sconfig` command and navigating to the **Network Settings**.  
![image](https://user-images.githubusercontent.com/71229951/162787226-68b06c52-fa3f-43ad-89e7-94a4c102fe1f.png)  
![image](https://user-images.githubusercontent.com/71229951/162787511-525bd80a-2d39-44a2-a052-70a91bad9ac6.png)  
  
This is the same for both boxes as they are redundant and point at eachother. 

## Setting up the Redundancy
This was a very simple process. After configuring the DCs, we opened up MGMT and added **dc1** as the original DNS server, and just used default settings for it. We then had to add in the forward and reverse lookup zones. After this, DC1 was set up and configured. Then, from **mgmt1** we added **dc2** and set it up in a similar way, but set it to copy **dc1** so that it is a redundant setup.  
![image](https://user-images.githubusercontent.com/71229951/162789572-547662b1-c823-45c9-9dc8-a0cbd666436d.png)
  
After this, all that was necessary was to update the other boxes so that their secondary dns is set to the IP of **dc2**






**IP Addresses:**  

* 172.16.1.21/24 (wks1) 
* 172.16.1.22/24 (wks2) 
(Will eventually be set up using DHCP) 






