# System Information  
  
**dfs1 & dfs2** are the file share servers that we are using in the environment. They are running Windows Server 2019.  

# Configuration  

IP Addresses:   
dfs1: 172.16.1.24
dfs2: 172.16.1.25 
# Setup 
## Creating a Shared folder on DFS1 and DFS2
* Open computer management  
* Click _Action_ then _Connect to another computer_  
* Type dfs1  
* Add a _New Share_  
* Computer name is DFS1 and the folder path is C:\dfs1
* For DFS2, repeat the above steps replacing _DFS1_ with _DFS2_  
## Install tools and create DFS
* Add the _DFS Management Tools_ feature and _DFS Namespace_ and _DFS Replication_ roles to MGMT1
* Add the _DFS Replication_ server role to both DFS1 and DFS2
* In DFS Management, create a new namespace and name it dfsshare
* Local path should be C:\dfsroots\dfsshare
* Make sure that all users have read and write permissions
## Make a folder that will replicate
* In the new namespace, add a new folder by clicking _New Folder_
* Add both new shares to the folder
* Create a replication group named [DOMAIN].local\dfsshare\\[FOLDER NAME]
* Make sure that both DFS1 and DFS2 are in the replication group, and set the primary to be DFS1


## Making the O.U. (Organizational Unit)

1. We started with making the OU as it is a simple process. 

2. Open Active Directory on **mgmt1** and create a new OU  
    a. Click Actions-> New -> Org. Unit  

3. Moved **wks1 & wks2** to the new OU by going to the Computers option and selecting _move_  
![image](https://cdn.discordapp.com/attachments/958752693441150978/969385921067757598/unknown.png)


***

# GPO Requirements  

## Requirement Eight: Create a Domain Group Policy that allows W1 + W2 to remote desktop between one another.

**Making the GPO (Group Policy Objects)**    

1. Opened up Group Policy Management Editor on **mgmt1**  

2. Created a new GPO and right-clicked it, then selected "Create a GPO in this domain", and named it 'wks policy'

3. Edited the settings of the GPO to allow RDP between **wks1&wks2**  
![image](https://cdn.discordapp.com/attachments/958752693441150978/969389296291291206/unknown.png)  

4. Opened cmd on **wks1&wks2** and run `gpudate /force` and rebooted both machines    
![image](https://cdn.discordapp.com/attachments/958752693441150978/969389548008259614/unknown.png)  
5. Configure the firewall to allow RDP  
On both wks1 and wks2:  
`netsh advfirewall firewall add rule name="Inbound Rule for RDP Port 3389" dir=in action=allow protocol=TCP localport==3389`

  

## Requirement Nine: Create a Domain Group Policy that applies corporate wallpaper to W1 + W2 + MGMT1.  

1. Downloaded an Image and saved it as 'wallpaper.jpeg' and put it in the file share   
![](https://cdn.discordapp.com/attachments/958752693441150978/969393423536750662/unknown.png)

2. Create a new OU and added the boxes that need the wallpaper to the OU (**wks1 & wks2 & mgmt1**)  
![](https://cdn.discordapp.com/attachments/958752693441150978/969394067383410708/unknown.png)

3. Created a new GPO  that forces a desktop wallpaper and used the image saved earlier. 
![](https://cdn.discordapp.com/attachments/958752693441150978/969396926313279538/unknown.png)

4. Hit apply and reboot
![image](https://user-images.githubusercontent.com/71229951/165868885-86bc2ab0-d753-4981-8866-b46acaba43bd.png) 

## Requirement Ten: Create a Domain group policy that moves W1 and W2 user profiles and home directories to a DFS share.  

1. Open Group Management and edit the GPO 'wks policy' and edit settings  

2. Edit the user profiles edit the home folder and change it to \dfs1\dfs1  
![](https://cdn.discordapp.com/attachments/958752693441150978/969398415098282004/unknown.png)

