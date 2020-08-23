The Shell module uses /bin/sh in the remote user's environment (cf. [`raw`](#raw-module) module). 
<sup>[linuxjournal.com][https://www.linuxjournal.com/content/ansible-automation-framework-thinks-sysadmin]</sup>

Test authentication by displaying results of [`uptime`](lx/commands.md#uptime) command for each host in the `webservers` group.
<sup>[linuxjournal.com][https://www.linuxjournal.com/content/ansible-automation-framework-thinks-sysadmin]</sup>
```sh
ansible -m shell -a 'uptime' webservers
```
#### `setup`
Display [facts][Fact.] Usable almost exclusively in playbooks, although some ad hocs are available.

Display all available information about the system 
<sup>[linuxjournal.com][https://www.linuxjournal.com/content/ansible-making-things-happen]</sup>
```sh
ansible $CLIENT -b -m setup
```
Filter results to `ansible_os_family`, which indicates if the OS is Debian or Red Hat [<sup>ref</sup>][https://www.linuxjournal.com/content/ansible-making-things-happen] 
<sup>[tecmint.com][https://www.tecmint.com/understand-core-components-of-ansible/]</sup>

```sh
ansible $CLIENT -b -m setup -a "filter=*family*"
```
#### `snap`
Install VS Code [<sup>ref</sup>][My playbook]
```yaml
- name: Install VS Code
  snap:
    name: code
    state: present
    classic: yes   
```
