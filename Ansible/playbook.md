### Install and configure Apache web server.
```
- name: Setup httpd and open firewall port
  hosts: all

  tasks:

  - name: Install apache packages
    yum:
      name: httpd
      state: present

  - name: Start httpd
    service:
      name: httpd
      state: started
      enabled: true

  - name: Open port 80 for http access
    firewalld:
      service: http
      permanent: true    --> Saves the rule across reboots
      state: enabled
      immediate: true    --> Applies the rule to the live runtime configuration immediately without requiring a service reload (true or false).

  - name: Restart firewalld service to load firewall changes
    service:
      name: firewalld
      state: reloaded
```
