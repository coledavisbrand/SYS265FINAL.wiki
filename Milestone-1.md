Video link demonstrating:  
* Routing Works  
* Domain Users are created  
* Domain Joined wks1 & wks 2  
* Redundant ADDS  

## fw
### System Information
fw is a FreeBSD 12.2 machine running pfSense 2.4.5
### Configuration
Start by wiring fw with 2 network adapters, 1 for WAN and one for LAN. The pfSense homepage should look like this once the following steps are complete:
![image](https://user-images.githubusercontent.com/71033480/162773569-cf2925b3-c735-4dac-b211-e55812f9bb9b.png)  
**IP Addresses:**  
pfSense menu option 2 allows you to "Set interface IP address"  
* WAN: 10.0.17.206/24  
* LAN: 172.16.1.2/24  
  
**Web Configuration**  
* From either wks1 or wks2, log into the pfSense web client. Navigate via browser to the fw LAN IP.  
* Using the "Setup Wizard", set the domain to `sys.local`  
* Add DNS servers (these are WAN facing)  
Primary DNS: 8.8.8.8  
Secondary DNS: 1.1.1.1  
