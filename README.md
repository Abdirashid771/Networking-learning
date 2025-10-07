# NGINX on EC2 with DuckDNS

This project demonstrates hosting an NGINX web server on an AWS EC2 instance and exposing it via a free DuckDNS domain.

## Steps

1. **EC2 Setup**
   - Launched Ubuntu 20.04 instance.
   - Configured security group to allow HTTP (port 80).
   - Connected via SSH using `.pem` key.

2. **NGINX Installation**
   ```bash
   sudo apt update
   sudo apt install nginx -y
   sudo systemctl start nginx
   sudo systemctl enable nginx
   sudo systemctl status nginx

DuckDNS Domain

Created free domain: nginx-learning.duckdns.org.

Pointed domain to EC2 public IP.

Testing

Verified http://nginx-learning.duckdns.org shows NGINX default page.

Outcome
Hosted NGINX successfully on EC2.

Mapped free domain via DuckDNS.

Practiced SSH, security groups, and basic networking.

![NGINX Screenshot](screenshots/nginx.jpg)

