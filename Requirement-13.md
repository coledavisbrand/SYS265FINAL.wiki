# Requirement  
Use Ansible to add a new Linux local user can be an SSH user or one with a password.


# Test:
All we had to do was make a playbook and hash a password. To hash the password, we installed `sudo apt -y install python3 python3-bcrypt` and we ran a Python command that looked like this:

`python3 -c 'import crypt,getpass;pw=getpass.getpass();print(crypt.crypt(pw) if (pw==getpass.getpass("Confirm: ")) else exit())' > pass.txt`

This would save the output, the hash, to pass.txt. From there, I appended pass.txt to my playbook and copied and pasted it to the password section (under vars) of the playbook. The finished playbook looks like this:
![image](https://user-images.githubusercontent.com/71420491/166171244-3244c128-db92-42a3-b6e9-d0f62d0d5281.png)

Running the playbook ends with this result:
![image](https://user-images.githubusercontent.com/71420491/166171275-08432852-9a9c-4e5e-a120-e965075fac8f.png)

