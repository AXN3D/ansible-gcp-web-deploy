# Ansible GCP Web Deploy (RHEL Control + CentOS Managed Nodes)

This project automates the deployment of an Nginx web server on CentOS virtual machines hosted on Google Cloud Platform (GCP) using Ansible. 

## Project Structure
ansible-gcp-web-deploy/
├── ansible.cfg
├── hosts                # Inventory file (in main directory)
├── playbooks/
│   ├── site.yml         # Main playbook for deployment
│   └── verify.yml       # Verification playbook
└── roles/
    └── webserver/
        ├── tasks/
        ├── templates/
        ├── vars/
        └── handlers/

## How to Run
1. Add your GCP instance IPs to the `hosts` file:
   ```ini
   [web]
   <IP> ansible_user=ansible
   <IP> ansible_user=ansible
2. Deploy the web servers:

ansible-playbook -i hosts playbooks/site.yml

3. Verify the setup:

ansible-playbook -i hosts playbooks/verify.yml
Then open your browser and visit http://<VM_IP> — you should see the deployed Nginx welcome page.

Tech Overview
Control Node: RHEL 9
Managed Nodes: CentOS Stream (GCP)
Services: Nginx, Firewalld (HTTP allowed)
Concepts: Roles, Handlers, Templates, Variables, Idempotence

Learning Focus
RHCE: Ansible roles, service management, firewall automation

GCP ACE: VM provisioning, SSH configuration, networking fundamentals

Author
Project by Ahmed Ghare — built as part of RHCE + GCP ACE preparation.
