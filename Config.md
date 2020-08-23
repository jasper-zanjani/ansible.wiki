`/etc/ansible/ansible.cfg` is the default, system-wide config which takes lower precedence than, and is overridden by, more specific configs.
The user specific `~/.ansible.cfg` or project-specific `ansible.cfg` take precedence.

[`/etc/ansible/hosts`][/etc/ansible/hosts] 
[`/etc/ansible/roles`](#roles)

#### /etc/sudoers.d/user
Privilege escalation needs a sudo configuration, and a suitable sudoers file for the ansible user on Ansible-managed hosts could look like the following
```
user ALL=(ALL) NOPASSWD: ALL
```
#### Inventory
There are several **inventory files**, where administrators can group hosts by any arbitrary criteria, such as [`/etc/ansible/hosts`][/etc/ansible/hosts]. <sup>[PluralSight][pluralsight:Ansible Windows]</sup>
```ini
[webservers]
globo-web01
globo-web02

[databases]
globo-db01
globo-db02

[windows_servers:children]
webservers
databases
```
Variables can be declared once and assigned to a group of hosts. This method would be used to store plaintext passwords.
```ini
[web:vars]
ansible_username=<user>
ansible_password=<password>
```
Overriding variables can be specified inline, such as nonstandard ports
```ini
[web]
globo-web01
globo-web02 ansible_port=5987
```
```ini
[webservers]
blogserver ansible_host=192.168.1.5
wikiserver ansible_host=192.168.1.10

[dbservers]
mysql_1 ansible_host=192.168.1.22
pgsql_1 ansible_host=192.168.1.23
```
Inventories can also be defined in YAML
```yaml
all:
  children:
    web:
      hosts:
        globo-web01
        globo-web02
      vars:
        ansible_user=
        ansible_password=
        ansible_connection=
        ansible_winrm_transport=
```
