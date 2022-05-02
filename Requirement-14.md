# Requirement  

[Here](https://docs.ansible.com/ansible/latest/collections/community/windows/win_domain_user_module.html)
 is the Ansible module for creating a Windows domain user

I joined the Ansible mgmt2 box to the sys.local domain through the following commands:
`apt-get install realmd`

`apt-get install sssd-tools sssd libnss-sss libpam-sss adcli samba-common-bin`

`sudo realm join sys.local -U 'sys265'`

To then test if mgmt2 joined successfully, I checked mgmt1 and found it in Users & Computers.

I then edited sssd.conf in order to grant domain users their own home directory on mgmt2.
![image](https://user-images.githubusercontent.com/71420491/165657939-ca2581b6-7963-4dbe-b3a4-136daf420ab9.png)

I had to install OpenSSH on our DC1 box in order to get Ansible to cooperate with it. This was done with the following commands:

`Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0`


`Start-Service sshd`

`Set-Service -Name sshd -StartupType 'Automatic'`

![image](https://user-images.githubusercontent.com/71420491/166203010-85826c56-d994-4e2c-bd4c-e17053fdfd11.png)
![image](https://user-images.githubusercontent.com/71420491/166203052-7eaefe05-b808-4f56-9812-d546b595921b.png)
![image](https://user-images.githubusercontent.com/71420491/166203077-b5191bcd-038a-49e7-ae0f-2e25716381ce.png)



# Test:

After setting all that up, it was as easy as writing the playbook, without any of the weird password hashing requirements. 
![image](https://user-images.githubusercontent.com/71420491/166203269-92c22b6b-02a4-4cd4-ad9b-9116672c8845.png)
![image](https://user-images.githubusercontent.com/71420491/166203369-630549f8-26c3-409d-ac52-fcc23aa21514.png)
![image](https://user-images.githubusercontent.com/71420491/166204350-a901a958-91af-4ca2-8d53-61cc85fbb7cc.png)



