
This GitHub wiki has the updated build documentation in order to meet the below requirements.  

Video [link](https://drive.google.com/file/d/1-Zo2-6O8DAJcj_QVNRrJA9gzQX5Do6t_/view?usp=sharing) demonstrating:  
 
##  Redundant Linux DHCP works  
![image](https://user-images.githubusercontent.com/71229951/163729595-d4703e4d-263f-4311-93aa-e52e6e02b20c.png)  
![image](https://user-images.githubusercontent.com/71229951/163729607-b9cbe978-3ebb-4e0d-88f9-e2517c8058f5.png)  

_This test shows that even after turning off **dhcp1**, the DHCP server is working and can provide an IP for the **wks1**_

## MGMT02 configured & Ansible Controller and nodes are configured  
![image](https://user-images.githubusercontent.com/71229951/163729713-c91c06cf-6893-4cff-a872-6843dc0e269d.png)  
![image](https://user-images.githubusercontent.com/71229951/163729799-b79c946a-6ab2-46d2-96be-de2f242ce929.png)  
![image](https://user-images.githubusercontent.com/71229951/163729828-86185f2c-5afc-41ab-8ef2-de99d601df7b.png)  

_These are screenshots showing (1) the ip setup of **mgmt2** to show that it is domain joined, (2) the hosts that are listed within the `inventory.txt` file, and (3) showing the ansible folder to show that it was installed and configured in a way that allows it to work properly._ 

## Util is domain joined  

[Here](https://github.com/coledavisbrand/SYS265FINAL/wiki/util) is the build documentation for **util**.  

This screenshot below shows `realm list`, which returns the domain, _sys.local_ is successfully joined.  
![image](https://user-images.githubusercontent.com/71033480/163729694-ce49a75a-e7f2-4d8c-8879-0ae7660dbe7a.png)


##  Network Diagram  
![Milestone 2 NetDiag](https://user-images.githubusercontent.com/71033480/163733145-384f85bc-2ca6-4d3b-8205-2beae06b24b7.png)  




