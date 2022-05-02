# Virtual Machines
| Box  | IP | Description  |
| ------------- | ------------- | ------------- |
| [dc1](https://github.com/coledavisbrand/SYS265FINAL/wiki/dc1-&-dc2)  | 17.16.1.12  |  DNS 1  |
| [dc2](https://github.com/coledavisbrand/SYS265FINAL/wiki/dc1-&-dc2)  | 17.16.1.13  |  DNS 2 (Redundancy)  |
| [dfs1](https://github.com/coledavisbrand/SYS265FINAL/wiki/dfs1-&-dfs2)| 17.16.1.24  |  DFS 1  |
| [dfs2](https://github.com/coledavisbrand/SYS265FINAL/wiki/dfs1-&-dfs2)  | 17.16.1.25  |  DFS 2 (Redundancy)  |
| [GPO](https://github.com/coledavisbrand/SYS265FINAL/wiki/GPO)  |  |  Group Policy|
| [dhcp1](https://github.com/coledavisbrand/SYS265FINAL/wiki/dhcp1-&-dhcp2)  | 17.16.1.10  |  DHCP1  |
| [dhcp2](https://github.com/coledavisbrand/SYS265FINAL/wiki/dhcp1-&-dhcp2)  | 17.16.1.11  |  DHCP2 (Redundancy)  |
| [docker](https://github.com/coledavisbrand/SYS265FINAL/wiki/docker)  | 17.16.1.5  |  Docker Application Box  |
| [fw](https://github.com/coledavisbrand/SYS265FINAL/wiki/fw)  | 17.16.1.2  |  Firewall Box  |
| [mgmt1](https://github.com/coledavisbrand/SYS265FINAL/wiki/mgmt1)  | 17.16.1.14  |  Domain Management  |
| [mgmt2](https://github.com/coledavisbrand/SYS265FINAL/wiki/mgmt2)  | 17.16.1.23  |  Ansible Management  |
| [util](https://github.com/coledavisbrand/SYS265FINAL/wiki/util)  | 17.16.1.15  |  Util  |
| [wks1](https://github.com/coledavisbrand/SYS265FINAL/wiki/wks1-&-wks2)  | 17.16.1.21  |  Workstation  |
| [wks2](https://github.com/coledavisbrand/SYS265FINAL/wiki/wks1-&-wks2)  | 17.16.1.22  |  Workstation  |
| [Milestone 1](https://github.com/coledavisbrand/SYS265FINAL/wiki/Milestone-1)  |  |  Milestone Deliverables|
| [Milestone 2](https://github.com/coledavisbrand/SYS265FINAL/wiki/Milestone-2)  |  |  Milestone Deliverables|
| [Milestone 3](https://github.com/coledavisbrand/SYS265FINAL/wiki/Milestone-3)  |  |  Milestone Deliverables|



***


# Requirements
| Requirement | Description  |
| ------------- | ------------- |
| [Req1](https://github.com/coledavisbrand/SYS265FINAL/wiki/Requirement-1)  | Redundant AD infrastructure using DC1 + DC2. One should be able to turn off DC1 or DC2, and still be able to manage AD and login via W1 + W2 + MGMT1.  |
| [Req2](https://github.com/coledavisbrand/SYS265FINAL/wiki/Requirement-2)  | DHCP1 and DHCP2 should provide DHCP services to your LAN. They should also be redundant. Turn off DHCP1 or 2 and ipconfig/release and /renew from W1.  |
| [Req3](https://github.com/coledavisbrand/SYS265FINAL/wiki/Requirement-3)  | MGMT2 will be an Ansible controller system that can control your entire domain, with the exception of Windows workstations and the firewall. You should be able to run interactive commands against all these systems.  |
| [Req4](https://github.com/coledavisbrand/SYS265FINAL/wiki/Requirement-4)  | Util will be a system that you can provision with a new application via MGMT2 and Ansible.  It can also be used to assist in meeting other requirements.  Deploy an application that has not been covered in class to util, using an Ansible playbook.  |
| [Req5](https://github.com/coledavisbrand/SYS265FINAL/wiki/Requirement-5)  | MGMT1, DC1, DC2, DFS1, DFS2 and your workstations represent your Active Directory Infrastructure.  Your domain should be your groupname.local.  Join all Windows systems to the domain and at least one of your Linux systems. |
| [Req6](https://github.com/coledavisbrand/SYS265FINAL/wiki/Requirement-6)  | Create an AD security group called linux-admins.  Members of this group should be able to sudo to root on one of your Linux systems (this has some implied sub-requirements).  |
| [Req7](https://github.com/coledavisbrand/SYS265FINAL/wiki/Requirement-7)  | Install docker and a wiki/application of your choice on docker. (NOT WORDPRESS!)  |
| [Req8](https://github.com/coledavisbrand/SYS265FINAL/wiki/Requirement-8)  |  Create a Domain Group Policy that allows W1 + W2 to remote desktop between one another.  |
| [Req9](https://github.com/coledavisbrand/SYS265FINAL/wiki/Requirement-9)  |  Create a Domain Group Policy that applies corporate wallpaper to W1 + W2 + MGMT1.  |
| [Req10](https://github.com/coledavisbrand/SYS265FINAL/wiki/Requirement-10)  |  Create a Domain group policy that moves W1 and W2 user profiles and home directories to a DFS share.  |
| [Req11](https://github.com/coledavisbrand/SYS265FINAL/wiki/Requirement-11)  |   Use Ansible to install an apt-package.  |
| [Req12](https://github.com/coledavisbrand/SYS265FINAL/wiki/Requirement-12)  |   Use Ansible to install a yum package.  |
| [Req13](https://github.com/coledavisbrand/SYS265FINAL/wiki/Requirement-13)  |   Use Ansible to add a new Linux local user can be an SSH user or one with a password.  |
| [Req14](https://github.com/coledavisbrand/SYS265FINAL/wiki/Requirement-14)  |  Use Ansible to add a new Windows domain user.  |

