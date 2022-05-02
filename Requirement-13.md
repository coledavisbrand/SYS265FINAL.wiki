# Requirement  
Use Ansible to add a new Linux local user can be an SSH user or one with a password.


# Test:
All we had to do was make a playbook and hash a password. To hash the password, we installed `sudo apt -y install python3 python3-bcrypt` and we ran a Python command that looked like this:

`python3 -c 'import crypt,getpass;pw=getpass.getpass();print(crypt.crypt(pw) if (pw==getpass.getpass("Confirm: ")) else exit())' > pass.txt`

This would save the output, the hash, to pass.txt. From there, I appended pass.txt to my playbook and copied and pasted it to the password section of the playbook. The finished playbook looks like this: