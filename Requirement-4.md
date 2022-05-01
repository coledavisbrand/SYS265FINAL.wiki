# Requirement   
Util will be a system that you can provision with a new application via MGMT2 and Ansible. It can also be used to assist in meeting other requirements. Deploy an application that has not been covered in class to util, using an Ansible playbook.


# Test:
Firstly, we created a playbook to upgrade existing applications and then install a new application (net-tools and yum-utils) to the util (CentOS 7) machine. The playbook looks like this:
![image](https://user-images.githubusercontent.com/71420491/166165274-8c2401ce-abfe-4e1c-b3ac-c1c391247c4a.png)

Then we tested it out, and it installed these applications using ansible:
![image](https://user-images.githubusercontent.com/71420491/166165242-5674ef5a-6a74-453f-a7c5-cb001c7ce13e.png)
