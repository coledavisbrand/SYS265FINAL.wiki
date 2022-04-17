## System Information  
  
**dchp1 & dhcp2** are both CentOS 7 (64-bit) boxes that are going to be utilized as the Redundant DHCP server. 

### Configuration  

IP Addresses: 172.16.1.10, 172.16.1.11 

**DNS Servers**  
Primary DNS: 172.16.1.12  
Secondary DNS: 172.16.1.13

### Setup
1. Use `nmtui` to config the network settings (IP, DNS, etc.) on both boxes and add it to the domain.
2. Check that it can communicate with other boxes (via IP and hostname) and connect to the internet as well.  

***

### General DHCP Setup (For Both Boxes)

1. Use `yum install dhcp` to be able to use DHCP services and run properly  
 
2. Use `firewall-cmd --add-port=[PORT]/[PROTOCOL] --permanent --zone=public` to allow the following ports for DHCP to open. Don't forget to reload the firewall before running the `firewall-cmd --list-all`.   
![image](https://user-images.githubusercontent.com/71033480/163728933-a898f4fc-55da-407b-9826-f60e91e2507a.png)  
3. Use the `date` command to make sure the boxes are synced as this will cause issues late if not  

4. Navigate to `/etc/dhcp/dhcpd.conf` and edit the configurations to suit your needs. This is where the primary and secondary boxes will be chosen. We chose dhcp1 as the primary, and dhcp2 as the secondary.   

### Redundant DHCP Setup

1. Edit the `dhcpd.conf` file and make sure that it is specific to the **primary server**  
![image](https://user-images.githubusercontent.com/71229951/163728587-49e7bf3c-12d8-4aef-99bb-b345cefefa61.png)

 
2. Edit the `dhcpd.conf` file and make sure that it is specific to the **secondary server**  
![image](https://user-images.githubusercontent.com/71229951/163728635-3fb55788-ac11-4282-b810-735c72fb48bc.png)  


3. Use `systemctl enable dhcp` followed by `systemctl restart dhcp` **on the primary box FIRST** and then run the commands on the **secondary** box. Now  check the status of the DHCP server on both boxes, `systemctl status dhcp`.  Make sure the status of the primary box returns "active" before trying to restart the secondary box, it will not succeed unless the primary is running.  
![image](https://user-images.githubusercontent.com/71229951/163728559-41433751-5b32-49be-85e2-85e6c4524a47.png)  
![image](https://user-images.githubusercontent.com/71229951/163728610-3327a45a-805a-4904-827a-295b0855c2a8.png)  


### DHCP Application

1. Navigate to the **wks1 and wks2** and open the network configurations. Change the settings so that it obtains an IP address automatically.  
![image](https://user-images.githubusercontent.com/71229951/163728736-2c0b3510-6593-4e1f-8a51-e481c85ec641.png)  

2. Then open `cmd` and type in the command `ipconfig /release` and `ipconfig /renew` on both boxes. so that it contacts the DHCP servers for a lease.       
![image](https://user-images.githubusercontent.com/71229951/163728785-77a73655-11d1-4dfb-b44b-f31aeb63a425.png)  

3. Do this for both **wks1 and wks2**


