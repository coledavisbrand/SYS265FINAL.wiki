### System Information
The Workstation machines are running Microsoft Windows 10 (64-bit). These are used mostly to test different parts of the Environment as they are pretty basic, empty boxes.

### Configuration
Config was easy as opening up **Network and Internet Settings** and navigate to the **IPv4 connection settings**.  
Then we filled out the following settings to alow a static IP that connects to both of the DC's through the DNS Servers.  
![image](https://user-images.githubusercontent.com/71229951/162784301-848cbc02-dd99-45ec-8dde-eab5f2d79dc3.png)  
We had also added this box to the **sys.local** domain. By going into **"About this PC"** and navigating to **System Info**, we can edit the domain to be sys.local and have it connect to the domain.  
![image](https://user-images.githubusercontent.com/71229951/162785141-db45612c-e39f-47e9-8acd-b2f13f6c0b7b.png)



**IP Addresses:**  

* 172.16.1.21/24 (wks1) 
* 172.16.1.22/24 (wks2) 
(Will eventually be set up using DHCP) 

