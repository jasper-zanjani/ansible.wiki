[ansible -&#97;]:  #ansible  '```&#10;$ ansible -&#97;&#10;```&#10;Specify arguments to module'
[ansible -&#98;]:  #ansible  '```&#10;$ ansible -&#98;&#10;```&#10;Elevate privileges by becoming the root user'
[ansible -&#109;]: #ansible '```&#10;$ ansible -&#109; $MODULE&#10;```&#10;Specify module to be executed'
[ansible -&#105;]: #ansible '```&#10;$ ansible -&#105;&#10;$ ansible --inventory&#10;```&#10;Specify inventory host path or comma separated host list'
[ansible -&#75;]:  #ansible '```&#10;$ ansible -K&#10;$ ansible --ask-become-pass&#10;```&#10;Ask for privilege escalation password.&#10;"Understanding privilege escalation: become". Ansible documentation.'
[ansible --list-hosts]: #ansible '```&#10;$ ansible --list-hosts&#10;```&#10;Display a list of matching hosts'
[ansible -&#117;]: #ansible '```&#10;$ ansible -&#117;&#10;$ ansible --user&#10;```&#10;Specify a remote user'
[ansible -&#111;]: #ansible '```&#10;$ ansible -&#111;&#10;$ ansible --one-line&#10;```&#10;Condense output'

<code>&nbsp;</code>   [`a`][ansible -&#97;] [`b`][ansible -&#98;] <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> [`i`][ansible -&#105;] <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> [`m`][ansible -&#109;] <code>&nbsp;</code> [`o`][ansible -&#111;] <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> [`u`][ansible -&#117;] <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code>  <br><code>&nbsp;</code>&nbsp;<code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> [`K`][ansible -&#75;] <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <code>&nbsp;</code> <br> [`list-hosts`][ansible --list-hosts]

The `ansible` command is only used for running **ad hoc** commands,  Modules are called as arguments passed to the `-m` option. 
```sh
ansible $CLIENT [-b] -m $MODULE -a $ARGUMENTS
```
Test network connectivity using the [`ping`](#ping-module) module 
<sup>[linuxjournal.com][https://www.linuxjournal.com/content/ansible-automation-framework-thinks-sysadmin]</sup>
```sh
ansible all -m ping 
```
Install `htop` on the localhost
```sh
ansible localhost -b -m package -a "name=htop"
```
Use `--ask-become-pass` to interactively prompt for `sudo` password 
<sup>[digitalocean.com][https://www.digitalocean.com/community/cheatsheets/how-to-use-ansible-cheat-sheet-guide]</sup>
```sh
ansible localhosst -b -m dnf -a "name=vim-enhanced state=latest' --ask-become-pass
```
List hosts in project-local inventory file
```sh
ansible all -i inventory --list-hosts
```

