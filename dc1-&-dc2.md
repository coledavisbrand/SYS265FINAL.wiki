# dc1 & dc2

(Zach can do setting up DC1, if someone can explain how you guys did replication, please add it here)

Setting up DC1 was quite easy. All that was necessary was creating a domain and joining the machine itself to the network, along with adding a domain admin to allow other machines to join the domain.

Command for adding domain user: “`New-ADUser -Name "[username]" -Accountpassword (Read-Host -AsSecureString "AccountPassword") -Enabled $true`”  
Command for adding Domain Admin: “Add-ADGroupMember -Identity "Domain Admins" -Members [username]”  


