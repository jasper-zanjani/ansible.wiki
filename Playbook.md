```yaml
---
- hosts: webservers
  become: yes
  tasks:
  - name: this installs a package
    apt: name=apache2 update_cache=yes state=latest

  - name: this restarts the apache service
    service: name=apache2 enabled=yes state=restarted
```

