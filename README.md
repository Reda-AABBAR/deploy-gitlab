# 🚀 GitLab Self-Hosted Deployment Guide

This repository provides a complete setup to **deploy a self-hosted GitLab instance** using **Docker Compose** and **Nginx** as a reverse proxy with **SSL termination**.

---

## 📋 Prerequisites

Before starting, ensure you have:

- **Server Requirements**
  - Ubuntu 18.04+ or CentOS 7+
  - At least **4 GB RAM** (8 GB recommended)
  - **10 GB+ free disk space**
  - **Docker** and **Docker Compose** installed
- **Network Requirements**
  - Open ports: **80**, **443**, and **22**
- **Domain Name**
  - Example: `gitlab.yourdomain.com`
  - Must point to your server’s **public IP**

---

## 🛠️ 1. Clone this Repository

```bash
git clone https://github.com/Reda-AABBAR/deploy-gitlab.git
cd deploy-gitlab
```

---

## 🐳 2. Install Docker and Docker Compose

### On Ubuntu:
```bash
sudo apt update && sudo apt upgrade -y
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
sudo usermod -aG docker $USER

sudo curl -L "https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose
```

### On CentOS:
```bash
sudo yum install -y yum-utils
sudo yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
sudo yum install docker-ce docker-ce-cli containerd.io -y

sudo systemctl start docker
sudo systemctl enable docker
sudo usermod -aG docker $USER

sudo curl -L "https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose
```

---

## 🌐 3. Configure Your Domain Name

Replace `<your-domain-name>` with your actual domain everywhere it appears.

In **`docker-compose/docker-compose.yml`**:
```yaml
hostname: gitlab.<your-domain-name>
external_url: "https://gitlab.<your-domain-name>"
```

In **`nginx/gitlab.conf`**:
```nginx
server_name gitlab.<your-domain-name>;
ssl_certificate /etc/letsencrypt/live/gitlab.<your-domain-name>/fullchain.pem;
ssl_certificate_key /etc/letsencrypt/live/gitlab.<your-domain-name>/privkey.pem;
```

---

## 🔐 4. Obtain SSL Certificates

Install **Certbot** and generate certificates:

### On Ubuntu:
```bash
sudo apt install certbot -y
```

### On CentOS:
```bash
sudo yum install certbot -y
```

### Generate SSL Certificate:
```bash
sudo certbot certonly --standalone -d gitlab.<your-domain-name>
```

Certificates will be stored in:
```
/etc/letsencrypt/live/gitlab.<your-domain-name>/
```

---

## 📁 5. Create GitLab Data Directories

```bash
sudo mkdir -p /srv/gitlab/{config,logs,data}
sudo chmod -R 755 /srv/gitlab
```

---

## 🧱 6. Deploy GitLab with Docker Compose

Navigate to the `docker-compose` directory and start GitLab:

```bash
cd docker-compose
docker-compose up -d
```

Verify that the containers are running:
```bash
docker-compose ps
```

---

## 🌍 7. Configure Nginx Reverse Proxy

### Install Nginx
```bash
# Ubuntu
sudo apt install nginx -y

# CentOS
sudo yum install nginx -y
```

### Copy Configuration
```bash
sudo cp nginx/gitlab.conf /etc/nginx/sites-available/gitlab.<your-domain-name>
sudo ln -s /etc/nginx/sites-available/gitlab.<your-domain-name> /etc/nginx/sites-enabled/
```

### Test and Restart Nginx
```bash
sudo nginx -t
sudo systemctl restart nginx
sudo systemctl enable nginx
```

---

## ✅ 8. Access GitLab

Once deployment is complete, visit:

🔗 **https://gitlab.<your-domain-name>**

The initial root password can be found using:
```bash
sudo docker exec -it gitlab grep 'Password:' /etc/gitlab/initial_root_password
```

---

✨ **Maintained by [Reda Aabbar](https://github.com/Reda-AABBAR)**  
🛠️ *GitLab deployment made simple with Docker & Nginx*
