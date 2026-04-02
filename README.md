# Ansible Static Website Deployment

## Project Overview
This project demonstrates how to automate the deployment of a static website using **Ansible** on multiple **AWS EC2 instances**. The playbook installs and configures the **Nginx web server** and deploys a static HTML webpage automatically.

The objective of this project is to showcase **DevOps automation skills** such as configuration management, infrastructure automation, and remote server management.

---

## Technologies Used
- Linux (Ubuntu)
- AWS EC2
- Ansible
- Nginx
- SSH
- HTML

---

## Project Architecture

Control Node (Ansible)
        |
        | SSH
        |
-----------------------------
|            |              |
Server1     Server2     Server3
(Nginx)     (Nginx)     (Nginx)

Static website deployed on all servers.

---

## Project Structure

```
ansible-static-website/
│
├── inventory
├── static_website.yml
├── index.html
└── README.md
```

---

## Inventory File

```
[servers]
server1 ansible_host=IP_ADDRESS
server2 ansible_host=IP_ADDRESS

[servers:vars]
ansible_user=ubuntu
ansible_ssh_private_key_file=ansible.pem
```

---

## Ansible Playbook

The playbook performs the following tasks:

1. Install Nginx
2. Start and enable Nginx service
3. Copy static HTML file to web server directory

Example command to run the playbook:

```
ansible-playbook -i inventory static_website.yml
```

---

## Website Deployment Location

```
/var/www/html/index.html
```

Once deployed, access the website using the EC2 public IP:

```
http://<EC2_PUBLIC_IP>
```

---

## Key Features

- Automated server configuration using Ansible
- Multi-server deployment
- Infrastructure automation
- Simple and scalable setup
- Demonstrates DevOps best practices

---

## Future Improvements

- Deploy using Docker containers
- Add CI/CD pipeline using Jenkins
- Infrastructure provisioning using Terraform
- Load balancing using AWS ELB

---

## Author

Pankaj Sharma  
DevOps Enthusiast | Linux | AWS | Automation
