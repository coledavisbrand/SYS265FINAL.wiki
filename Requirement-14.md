# Requirement  

Here is the Ansible module for creating a Windows domain user:
[https://docs.ansible.com/ansible/latest/collections/community/windows/win_domain_user_module.html](https://docs.ansible.com/ansible/latest/collections/community/windows/win_domain_user_module.html)

I joined the Ansible mgmt2 box to the sys.local domain through the following commands:
`apt-get install realmd`

`apt-get install sssd-tools sssd libnss-sss libpam-sss adcli samba-common-bin`

`sudo realm join sys.local -U 'sys265'`

To then test if mgmt2 joined successfully, I checked mgmt1 and found it in Users & Computers.

# Test: