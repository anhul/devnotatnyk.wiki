## General
Default Ansible inventory file is placed in `/etc/ansible/hosts`
## Roles creation
Generate role file/folder structure
```
ansible-galaxy init java
```
## Ansible commands
List hosts for all host groups defined in the inventory file
```
ansible all --list-hosts -i hosts.yaml
```
List hosts for a specific group (ubuntu) defined in the inventory file
```
ansible ubuntu --list-hosts -i hosts.yaml
```
Ping hosts from the specified group
```
ansible ubuntu -m ping -i hosts.yaml
```
Ping hosts from the specified group, use private key file for authentication
```
ansible ubuntu -m ping -i hosts.yaml -e ansible_ssh_private_key_file=<key_path>
```
Ping hosts from the specified group, set the password as an extra parameter
```
ansible ubuntu -m ping -i hosts.yaml -e ansible_password=*****
```
Gather facts about host or group of hosts (localhost in this example):
```
ansible localhost -m gather_facts
```
## Running playbooks
Playbook syntax check
```
ansible-playbook --syntax-check Jenkins_agents.yaml -i inventories/local/
```
Run playbook and ask for ssh connection password (-k, --ask-pass) and become/sudo password (-K, --ask-become-pass)
```
ansible-playbook Jenkins_agents.yaml -i inventories/local/ -kK
```
Run playbook in check mode
```
ansible-playbook Jenkins_agents.yaml -i inventories/aws --check
```