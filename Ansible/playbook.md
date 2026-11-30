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

## Executing an existing shell script on the remote server, If the script does not exist on the remote server
**Better and recommended way:**
Your local control node has: `files/cfile.sh` containing:
```
#!/bin/bash
touch /tmp/example1
```
And you playbook:
```
---
- name: Execute local script on remote hosts
  hosts: all
  become: true

  tasks:
    - name: Run script
      script: files/cfile.sh
```
When you run: `ansible-playbook -i inventory.ini playbook.yml`

Ansible will:
Copy files/cfile.sh from the control node to a temporary location on each remote host. Execute the script on the remote host.
Remove the temporary copy.
Create: /tmp/example1 on the target server

**Option2**
```
---
- name: Copy and execute shell script
  hosts: all
  become: true

  tasks:

    - name: Copy script to remote server
      copy:
        src: files/cfile.sh
        dest: /tmp/cfile.sh
        mode: '0755'

    - name: Execute script
      shell: /tmp/cfile.sh
```

If the script already exists on the target server, I use the shell module to execute it. If the script is on the Ansible control node, I either use the copy module followed by shell, or more commonly the script module, which automatically copies and executes the script on the remote hosts.

## creates a cron job on all target hosts to Every Thursday at 10:00 AM
```
---
- name: Create a cron job
  hosts: all

  tasks:
    - name: Schedule cron
      cron:
        name: This job is scheduled by Ansible
        minute: "0"
        hour: "10"
        day: "*"
        month: "*"
        weekday: "4"
        user: root
        job: "/home/iafzal/cfile.sh"
```

**Q. How do you remove a cron job?**  
- cron:
  name: This job is scheduled by Ansible
  state: absent

**Every 5 min**  
minute: "*/5"
