Install htop on local computer
```sh
ansible localhost -m package 'name=htop state=present' -b
```
Simple ad-hoc installation to `all` group defined in local inventory file
```sh
ansible all -i inventory -m apt -a 'name=htop state=present' -b -u ansible
```

