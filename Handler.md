**Handlers** are tasks that are executed when notified by a task. They are only run once, and only if the notifying task has made a change to the system. 
<sup>[linuxjournal.com][https://www.linuxjournal.com/content/ansible-part-iii-playbooks]</sup>

Here, `enable apache` will be called if `this installs a package` makes a change. If apache2 is already installed, the handler is not called. 
<sup>[linuxjournal.com][https://www.linuxjournal.com/content/ansible-part-iii-playbooks]</sup>
```yaml
---
- hosts: webservers
  become: yes
  tasks:
    - name: this installs a package
      apt: name=apache2 update_cache=yes state=latest
      notify: enable apache

  handlers:
    - name: enable apache
      service: name=apache2 enabled=yes state=started
```

