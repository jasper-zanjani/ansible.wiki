#### Commands
[ansible-doc]: ansible-doc '```&#10;$ ansible-doc&#10;```&#10;Display information on modules installed in Ansible libraries.'

- [`ansible`](ansible) 
- [`ansible-doc`][ansible-doc]
- [`ansible-galaxy`](ansible-galaxy) 
- `ansible-inventory`
- [`ansible-playbook`](ansible-playbook)

-----

#### Modules
[ansible:apt]: https://docs.ansible.com/ansible/latest/modules/apt_module.html "apt documentation"
[ansible:archive]: https://docs.ansible.com/ansible/latest/modules/archive_module.html "archive documentation"
[ansible:cli_config]: https://docs.ansible.com/ansible/latest/modules/cli_config_module.html "cli_config documentation"
[ansible:command]: https://docs.ansible.com/ansible/latest/modules/command_module.html "command documentation"
[ansible:copy]: https://docs.ansible.com/ansible/latest/modules/copy_module.html "copy documentation"
[ansible:debug]: https://docs.ansible.com/ansible/latest/modules/debug_module.html "debug documentation"
[ansible:dnf]: https://docs.ansible.com/ansible/latest/modules/dnf_module.html "dnf documentation"
[ansible:file]: https://docs.ansible.com/ansible/latest/modules/file_module.html "file documentation"
[ansible:git]: https://docs.ansible.com/ansible/latest/modules/git_module.html "git documentation"
[ansible:lineinfile]: https://docs.ansible.com/ansible/latest/modules/lineinfile_module.html "lineinfile documentation"
[ansible:package]: https://docs.ansible.com/ansible/latest/modules/package_module.html "package documentation"
[ansible:ping]: https://docs.ansible.com/ansible/latest/modules/ping_module.html "ping documentation"
[ansible:raw]: https://docs.ansible.com/ansible/latest/modules/raw_module.html "raw documentation"
[ansible:service]: https://docs.ansible.com/ansible/latest/modules/service_module.html "service documentation"
[ansible:setup]: https://docs.ansible.com/ansible/latest/modules/setup_module.html "setup documentation"
[ansible:shell]: https://docs.ansible.com/ansible/latest/modules/shell_module.html "shell documentation"
[ansible:template]: https://docs.ansible.com/ansible/latest/modules/template_module.html "template documentation"

- [apt](package) [?][ansible:apt]
- [archive](archive) [?][ansible:archive]
- [cli_config](cli_config) [?][ansible:cli_config]
- [command](command) [?][ansible:command]
- [copy](copy) [?][ansible:copy]
- [debug](debug) [?][ansible:debug]
- [dnf](package) [?][ansible:dnf]
- [file](file) [?][ansible:file]
- [git](git) [?][ansible:git]
- [lineinfile](lineinfile) [?][ansible:lineinfile]
- [package](package) [?][ansible:package]
- [ping](ping) [?][ansible:ping]
- [raw](raw) [?][ansible:raw]
- [service](service) [?][ansible:service]
- [setup](#setup) [?][ansible:setup]
- [shell](shell) [?][ansible:shell]
- [template](template)[?][ansible:template]

-----
#### Concepts
[Ad Hoc]: # 'Ad Hoc&#10;Type of command run in realtime by an administrator working at the terminal'
[Ansible Galaxy]: # 'Ansible Galaxy&#10;Online portal where a gallery of roles made by the Ansible community can be found&#10;"Ansible, Part IV: Putting it all together". _Linux Journal_: 2018/03/02.'
[Ansible Tower]: # 'Ansible Tower&#10;Web-based RESTful API endpoint that provides the officially supported GUI frontend to Ansible configuration management. It is a commercial product that is available in two versions: **Standard** ($13,000/yr) and **Premium** ($17,500/yr)&#10;"Ansible Tower vs. Ansible AWX". 4sysops.com: 2019/08/13.&#10;---&#10;Presents a dashboard that depicts success and failure of Ansible playbook runs. Tower implements RBAC, supporting large teams.&#10;"Red Hat Ansible Tower Demo". YouTube: 2018/09/09.'
[Ansible Vault]: # 'Ansible Vault&#10;Place to keep encrypted passwords&#10;"Ansible: the automation framework that thinks like a sysadmin" _Linux Journal_: 2018/01/05.'
[AWX]: # 'AWX&#10;Open-source project upon which Ansible Tower was built&#10;"Ansible Tower vs. Ansible AWX". 4sysops.com: 2019/08/13.'
[EPEL]: # 'Extra Packages For Enterprise Linux (EPEL)&#10;Red Hat repository that must be added before installing Ansible in Red Hat/CentOS using yum'
[Fact]: # 'Fact&#10;System property gathered by Ansible when it executes a playbook on a node&#10;"Understand Core Components of Ansible - Part 1" _TecMint_'
[Handler]: Handler 'Handler&#10;Tasks executed when notified by a task&#10;"Ansible, Part III: Playbooks". _Linux Journal_: 2018/02/19.'
[Inventory]: Config#inventory 'Inventory&#10;Text file containing a list of servers or nodes that you are managing and configuring&#10;"Understand Core Components of Ansible - Part 1" _TecMint_'
[Module]: # 'Module&#10;Standalone script that enables a particular task regardless of OS, service or application&#10;---&#10;Discrete unit of code used in playbooks for executing commands&#10;"Understand Core Components of Ansible - Part 1" _TecMint_'
[Module Library]: # 'Module Library&#10;Where predefined modules can be found'
[Play]: # 'Play&#10;Script or instruction that defines the task to be carried out in a server&#10;"Understand Core Components of Ansible - Part 1" _TecMint_'
[Playbook]: Playbook 'Playbook&#10;YAML document that represents a sequence of scripted actions which apply changes uniformly over a set of hosts'
[Role]: Roles 'Role&#10;Organize components of playbooks, allowing them to be reused'
[Task]: # 'Task&#10;A single scripted action in a playbook, equivalent to an ad hoc command'
[Vault]: # 'Vault&#10;Feature of Ansible that allows you to keep sensitive data such as passwords or keys protected at rest, rather than as plaintext in playbooks or roles&#10;Two types of vaulted content:&#10;  - Vaulted files, where the full file, which can contain Ansible variables or other content, is encrypted.&#10;  - Single encrypted variables, where only specific variables within a normal "variable file" are encrypted.&#10;"Using Vault in playbooks". Ansible documentation. '
- [Ad hoc command][Ad Hoc] 
- [Ansible Galaxy][Ansible Galaxy] 
- [Ansible Tower][Ansible Tower] 
- [Ansible Vault][Ansible Vault] 
- [AWX][AWX] 
- [Configuration files](Config)
- [EPEL][EPEL] 
- [Fact][Fact] 
- [Handler][Handler] 
- [Inventory][Inventory]
- [Module][Module] 
- [Module Library][Module Library] 
- [Play][Play] 
- [Playbook][Playbook] 
- [Role][Role] 
- [Task][Task]
- [Vault][Vault]

-----

- [Tasks](Tasks)
