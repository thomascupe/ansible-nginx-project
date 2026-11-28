# AWS EC2 Nginx Deployment Using Ansible

## Project Overview

This project demonstrates the use of Ansible to automate the deployment and configuration of an Nginx web server on an Amazon EC2 Linux instance.

The project includes EC2 infrastructure setup, SSH key-based authentication, Ansible inventory configuration, package installation, service management and custom HTML deployment.

## Technologies Used

- AWS EC2
- Amazon Linux 2023
- Ansible
- Nginx
- SSH
- Git
- GitHub
- Ubuntu / WSL

## Infrastructure Setup

1. Provisioned an Amazon Linux 2023 EC2 instance.
2. Configured an AWS Security Group to allow SSH on Port 22 and HTTP on Port 80.
3. Created an SSH key pair for secure authentication.
4. Configured Ansible inventory with the EC2 public IP address.
5. Developed an Ansible playbook to update packages, install Nginx, start and enable the Nginx service, and deploy a custom HTML file.
6. Executed the playbook against the EC2 instance.
7. Verified the webpage using the EC2 public IP address in a browser.

## Project Structure

```text
ansible-nginx-project/
├── inventory.ini
├── playbook.yml
├── README.md
├── .gitignore
├── files/
│   └── index.html
└── screenshots/
    └── nginx-deployment-success.png
```

## Deployment

Run the following commands to verify connectivity and deploy the web server:

```bash
ansible webservers -i inventory.ini -m ping
```

```bash
ansible-playbook -i inventory.ini playbook.yml --syntax-check
```

```bash
ansible-playbook -i inventory.ini playbook.yml
```

## Verification

The deployment was verified by accessing the EC2 instance's public IP address using a web browser over HTTP.

The custom HTML webpage was successfully displayed.

## Troubleshooting

- Verified that the EC2 instance was running.
- Checked the inbound Security Group rules for SSH and HTTP.
- Verified SSH key permissions using chmod 400.
- Tested Ansible connectivity using the ping module.
- Checked the Nginx service status using systemctl.
- Verified HTTP responses using curl.

## Security

- SSH access was restricted to my IP address.
- HTTP traffic was permitted through Port 80.
- Private SSH keys were excluded from the Git repository.

## Screenshot Evidence

See the screenshots folder for the browser screenshot showing the successfully deployed webpage.
