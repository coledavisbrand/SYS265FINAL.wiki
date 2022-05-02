# System Information  
  
**dfs1 & dfs2** are the file share servers that we are using in the environment. They are running Windows Server 2019.  

# Configuration  

IP Addresses:   
dfs1: 172.16.1.24
dfs2: 172.16.1.25 

Web Configuration  

Primary DNS: 172.16.1.12  
Secondary DNS: 172.16.1.13

## SETUP  
1. 

***

## Making A File Share Server

1.  

***

## Making the O.U. (Organizational Unit)

1. We started with making the OU as it is a simple process. 

2. Open Active Directory on **mgmt1** and create a new OU  
    a. Click Actions-> New -> Org. Unit  

3. Moved **wks1 & wks2** to the new OU by going to the Computers option and selecting _move_  
![image](https://cdn.discordapp.com/attachments/958752693441150978/969385921067757598/unknown.png)


***

### GPO Requirements  

## Requirement Eight: Create a Domain Group Policy that allows W1 + W2 to remote desktop between one another.

# Making the GPO (Group Policy Objects)    

1. Opened up Group Policy Management Editor on **mgmt1**  

2. Created a new GPO and right-clicked it, then selected "Create a GPO in this domain", and named it 'wks policy'

3. Edited the settings of the GPO to allow RDP between **wks1&wks2**  
![image](https://cdn.discordapp.com/attachments/958752693441150978/969389296291291206/unknown.png)  

4. Opened cmd on **wks1&wks2** and run `gpudate /force` and rebooted both machines    
![image](https://cdn.discordapp.com/attachments/958752693441150978/969389548008259614/unknown.png) 
  

## Requirement Nine: Create a Domain Group Policy that applies corporate wallpaper to W1 + W2 + MGMT1.  

