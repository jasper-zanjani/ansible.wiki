[https://youtu.be/wZ_mh4-4HPY]: https://youtu.be/wZ_mh4-4HPY "Red Hat Ansible Tower Demo"
[https://4sysops.com/archives/ansible-tower-vs-ansible-awx-for-automation/]: https://4sysops.com/archives/ansible-tower-vs-ansible-awx-for-automation/ "Ansible Tower vs. Ansible AWX"
[https://opensource.com/article/19/9/must-know-ansible-modules]: https://opensource.com/article/19/9/must-know-ansible-modules "10 Ansible modules you need to know"
[https://www.linuxjournal.com/content/ansible-automation-framework-thinks-sysadmin]: https://www.linuxjournal.com/content/ansible-automation-framework-thinks-sysadmin "Ansible: the automation framework that thinks like a sysadmin"
[https://www.linuxjournal.com/content/ansible-making-things-happen]: https://www.linuxjournal.com/content/ansible-making-things-happen "Ansible: Making things happen"
[https://www.linuxjournal.com/content/ansible-part-iii-playbooks]: https://www.linuxjournal.com/content/ansible-part-iii-playbooks "Ansible, Part III: Playbooks"
[https://www.linuxjournal.com/content/ansible-part-iv-putting-it-all-together]: https://www.linuxjournal.com/content/ansible-part-iv-putting-it-all-together "Ansible, Part IV: Putting it all together"
[https://opensource.com/article/19/8/ops-tasks-ansible]: https://opensource.com/article/19/8/ops-tasks-ansible "5 ops tasks to do with Ansible"
[https://www.tecmint.com/understand-core-components-of-ansible/]: https://www.tecmint.com/understand-core-components-of-ansible/ '"Understand Core Components of Ansible - Part 1" _TecMint_'
[https://www.digitalocean.com/community/cheatsheets/how-to-use-ansible-cheat-sheet-guide]: https://www.digitalocean.com/community/cheatsheets/how-to-use-ansible-cheat-sheet-guide 'Erika Heidi". How to Use Ansible: A Reference Guide". Digital Ocean: 06/05/2019.'
[My playbook]: https://github.com/jasper-zanjani/ansible/tree/master/playbooks/packages.yaml "The packages I install"

[/etc/ansible/hosts]: #etcansiblehosts '/etc/ansible/hosts&#10;Ansible hosts file, defining the clients which are to be controlled by the server'

[pluralsight:Getting Started with Ansible]: https://app.pluralsight.com/library/courses/getting-started-ansible-windows/table-of-contents "Getting Started with Ansible"

[Ad Hoc]:                     # 'Ad Hoc&#10;Type of command run in realtime by an administrator working at the terminal'
[Ansible Galaxy]:             # 'Ansible Galaxy&#10;Online portal where a gallery of roles made by the Ansible community can be found&#10;"Ansible, Part IV: Putting it all together". _Linux Journal_: 2018/03/02.'
[Ansible Tower]:              # 'Ansible Tower&#10;Web-based RESTful API endpoint that provides the officially supported GUI frontend to Ansible configuration management. It is a commercial product that is available in two versions: **Standard** ($13,000/yr) and **Premium** ($17,500/yr)&#10;"Ansible Tower vs. Ansible AWX". 4sysops.com: 2019/08/13.&#10;---&#10;Presents a dashboard that depicts success and failure of Ansible playbook runs. Tower implements RBAC, supporting large teams.&#10;"Red Hat Ansible Tower Demo". YouTube: 2018/09/09.'
[Ansible Vault]:              # 'Ansible Vault&#10;Place to keep encrypted passwords&#10;"Ansible: the automation framework that thinks like a sysadmin" _Linux Journal_: 2018/01/05.'
[AWX]:                        # 'AWX&#10;Open-source project upon which Ansible Tower was built&#10;"Ansible Tower vs. Ansible AWX". 4sysops.com: 2019/08/13.'
[EPEL]:                       # 'Extra Packages For Enterprise Linux (EPEL)&#10;Red Hat repository that must be added before installing Ansible in Red Hat/CentOS using yum'
[Fact]: # 'Fact&#10;System property gathered by Ansible when it executes a playbook on a node&#10;"Understand Core Components of Ansible - Part 1" _TecMint_'
[Handler]:                    # 'Handler&#10;Tasks executed when notified by a task&#10;"Ansible, Part III: Playbooks". _Linux Journal_: 2018/02/19.'
[Inventory]:                  #inventory 'Inventory&#10;Text file containing a list of servers or nodes that you are managing and configuring&#10;"Understand Core Components of Ansible - Part 1" _TecMint_'
[Module]:                     # 'Module&#10;Standalone script that enables a particular task regardless of OS, service or application&#10;---&#10;Discrete unit of code used in playbooks for executing commands&#10;"Understand Core Components of Ansible - Part 1" _TecMint_'
[Module Library]:             # 'Module Library&#10;Where predefined modules can be found'
[Play]: # 'Play&#10;Script or instruction that defines the task to be carried out in a server&#10;"Understand Core Components of Ansible - Part 1" _TecMint_'
[Playbook]:                   # 'Playbook&#10;YAML document that represents a sequence of scripted actions which apply changes uniformly over a set of hosts'
[Role]:                       #roles 'Role&#10;Organize components of playbooks, allowing them to be reused'
[Task]:                       # 'Task&#10;A single scripted action in a playbook, equivalent to an ad hoc command'
[Vault]: # 'Vault&#10;Feature of Ansible that allows you to keep sensitive data such as passwords or keys protected at rest, rather than as plaintext in playbooks or roles&#10;Two types of vaulted content:&#10;  - Vaulted files, where the full file, which can contain Ansible variables or other content, is encrypted.&#10;  - Single encrypted variables, where only specific variables within a normal "variable file" are encrypted.&#10;"Using Vault in playbooks". Ansible documentation. '

Ansible is an automation tool used for configuration management using human-readable YAML templates. Ansible is distinguished for being **agentless**, meaning no special software is required on the nodes it manages.

Ansible **playbooks** represent a sequence of scripted actions which apply changes uniformly over a set of hosts.
**Modules** are standalone scripts that enable a particular task across many OSes, services, applications, etc. 
Predefined modules are available in the **module library**, and new ones can be defined via Python or JSON.

Ansible host management relies on a `.ini` file containing a list of IP addresses or hostnames organized in groups.

There are several areas where Ansible can be used in personal projects for learning purposes. [<sup>ref</sup>][https://opensource.com/article/19/8/ops-tasks-ansible]
1. Use the [`users`](#users) module to manage users, assign groups, and define custom aliases in the `profile` property.
2. Put a time limit on the availability of the `sudo` command
3. Use Ansible Tower to produce a GUI interface to restart certain services.
4. Use Ansible Tower to look for files larger than a particular size in a directory.
5. Debug a system performance problem. 

## Configs

## Syntax
Ansible can be used in one of two ways:
1. Running **ad hoc** commands, that is commands executed in realtime by an administrator working at the terminal, using the [ `ansible` ](#ansible) command.
2. Running **playbooks**, YAML documents containing **tasks** each of which are equivalent to a single ad hoc command, using the [ `ansible-playbook` ](#ansible-playbook) command. Any ad hoc command can be rewritten as a playbook, but some modules can only be used effectively as playbooks.

Playbooks, in turn, can be written in **two** styles:
1. Using "`k=v`" syntax, where keys and values are defined inline
```yaml
tasks:
  - name: Install htop
    dnf: name=htop state=latest
```
2. Using proper YAML syntax
```yaml
tasks:
  - name: Install htop
    dnf:
      name: htop
      state: latest
```

#### Variable substitution
Variable substitution is done by specifying the name of the placeholder variable and its value under `vars` as a sibling to `tasks` and `handlers` <sup>[linuxjournal.com][https://www.linuxjournal.com/content/ansible-part-iii-playbooks]</sup>
```yaml
---
- hosts: webservers
  become: yes
  vars:
    package_name: apache2
  tasks:
    - name: this installs a package
      apt: "name={{ package_name }} update_cache=yes state=latest"
      notify: enable apache

  handlers:
    - name: enable apache
      service: "name={{ package_name }} enabled=yes state=started" 
```
#### Conditional logic
Conditional logic is implemented with each task by defining a condition as the value for a property `when` <sup>[linuxjournal.com][https://www.linuxjournal.com/content/ansible-part-iii-playbooks]</sup>
```yaml
---
- hosts: webservers
  become: yes
  tasks:
    - name: install apache this way
      apt: name=apache2 update_cache=yes state=latest
      notify: start apache2
      when: ansible_os_family == "Debian"

    - name: install apache that way
      yum: name=httpd state=latest
      notify: start httpd
      when: ansible_os_family == "RedHat"

  handlers:
    - name: start apache2
      service: name=apache2 enabled=yes state=started

    - name: start httpd
      service: name=httpd enabled=yes state=started
```
