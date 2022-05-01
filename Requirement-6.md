# Requirement  
Create an AD security group called linux-admins. Members of this group should be able to sudo to root on one of your Linux systems (this has some implied sub-requirements).


# Test:  
1. First we opened **mgmt1** and navigated to the users and computers management  

2. Then we created a new security group called "linux-admins" and a new user named "linuxadmin"  
![image](https://user-images.githubusercontent.com/71229951/166156585-94451de1-3d0b-40e5-9853-72f0b6628be0.png)  

3. Then we added the user "linuxadmin" to the new "linux-admins" group  
![image](https://user-images.githubusercontent.com/71229951/166156602-0744fb7e-bf6f-443d-a91a-55063157a741.png)

4. We logged in witht the admin account on **wks1** in order to see if it had worked properly (it did).  
![image](https://user-images.githubusercontent.com/71229951/166156815-b62bbcd3-6f4a-4a4f-b9ee-7d8d3ad459aa.png)  

5. Then, we had to edit the /etc/sudoers file on util, so that it would grant sudo access to any of the users in the group  
![image](https://user-images.githubusercontent.com/71229951/166157827-3c1d830b-fb2a-443e-bcc9-936563a22e07.png)

6. To test it, we ssh'ed into the util box as the linuxadmin and tried to access root privilege in order to see if the group worked properly (it did).  
![image](https://user-images.githubusercontent.com/71229951/166157508-f5b921ea-16d8-4a99-81c0-9ffafbccb29c.png)

