#### Centos docker repo
```ini
[dockerrepo]
name=Docker Repository
baseurl=https://yum.dockerproject.org/repo/main/centos/7/
enabled=1
gpgcheck=1
gpgkey=https://yum.dockerproject.org/gpg
```

#### Ansible restart rervice
```yaml
- name: restart sshd service
  service:
     name: sshd
     enabled: yes
     state: restarted
  when: sshdconfig.changed
  tags: always
```
