## Ansible setup
## Ansible commands
List hosts for all host groups defined in the inventory file
```
ansible all --list-hosts -i hosts.yaml
```
List hosts for a specific group (ubuntu) defined in the inventory file
```
ansible ubuntu --list-hosts -i hosts.yaml
```
Ping hosts from a specified group
```
ansible ubuntu -m ping -i hosts.yaml
```