# ☁️ Azure Virtual Machine (VM) – Complete Beginner Documentation (AZ-104 Ready)

---

## 1️⃣ What is an Azure VM?

An **Azure Virtual Machine (VM)** is an Infrastructure as a Service (IaaS) offering in **Microsoft Azure** that allows you to run Linux or Windows servers in the cloud.

It provides:

* Compute (CPU)
* Memory (RAM)
* Storage (SSD/HDD)
* Networking (Public IP, NSG)

---

## 2️⃣ Azure VM Architecture Overview

![Image](https://learn.microsoft.com/en-us/azure/architecture/virtual-machines/media/baseline-certificates.png)

![Image](https://learn.microsoft.com/en-us/azure/architecture/reference-architectures/n-tier/images/single-vm-diagram.svg)

![Image](https://learn.microsoft.com/en-us/azure/bastion/media/bastion-nsg/figure-1.png)

![Image](https://learn.microsoft.com/en-us/azure/virtual-network/media/network-security-group-how-it-works/network-security-group-interaction.png)

### Core Components:

* **VM Name**
* **Operating System (Linux / Windows)**
* **Size (CPU + RAM)**
* **Public IP**
* **NSG (Firewall Rules)**
* **Disk Type (SSD / HDD)**

---

# 3️⃣ OS Selection

| OS Type                      | Usage                           |
| ---------------------------- | ------------------------------- |
| Linux (Ubuntu, CentOS, RHEL) | Web servers, DevOps, Containers |
| Windows Server               | .NET Apps, RDP access           |

---

# 4️⃣ Connect to Azure VM

### 🔐 Linux VM

* Protocol: **SSH**
* Port: **22**
* Command:

```bash
ssh username@public-ip
```

### 🖥 Windows VM

* Protocol: **RDP (Remote Desktop)**
* Port: **3389**

---

# 5️⃣ Authentication Methods

| Method              | Used For           |
| ------------------- | ------------------ |
| Username & Password | Simple login       |
| SSH Keypair         | Secure Linux login |

---

# 6️⃣ NSG – Network Security Group

Azure Firewall at VM level.

### Rules:

* **Inbound** → Incoming traffic (SSH 22, RDP 3389, HTTP 80)
* **Outbound** → Outgoing traffic

---

# 7️⃣ Storage Types

| Disk Type | Performance | Cost   |
| --------- | ----------- | ------ |
| SSD       | High        | Higher |
| HDD       | Standard    | Lower  |

---

# 8️⃣ Basic Linux Commands (Ubuntu)

```bash
uname
sudo apt update -y
sudo apt upgrade -y
clear
history
```

### Directory Commands

```bash
cd
ls
pwd
man man
man pwd
```

---

# 9️⃣ Root Concepts

| Term            | Meaning     |
| --------------- | ----------- |
| root user       | Super admin |
| root directory  | /           |
| root privileges | Full access |
| root path       | /           |

---

# 🔟 File & Directory Commands

```bash
mkdir
touch
rm
cat
mv
cp
```

---

# 1️⃣1️⃣ Python Installation (Ubuntu)

```bash
python --version
python3 --version

sudo apt install python3 -y
sudo apt remove python3 -y
python3 --version

sudo apt install python -y
sudo apt install python-is-python3 -y
python --version
```

---

# 🌐 1️⃣2️⃣ Create Website & Host Inside Azure VM (Ubuntu – Apache)

## Install Apache

```bash
sudo apt install apache2 -y
apache2 --version
```

## Start & Enable Apache

```bash
sudo systemctl start apache2
sudo systemctl enable apache2
sudo systemctl status apache2
```

## Go to Web Directory

```bash
cd /var/www/html
sudo chmod 755 /var/www/html
```

## Create index.html

```bash
sudo rm index.html
sudo touch index.html
sudo nano index.html
```

### Sample HTML Code

```html
<!DOCTYPE html>
<title> webserver </title>
<head>
<h1>Welcome </h1>
<h2>to Azure Training</h2>
<h3>by Atul</h3>
</head>
<body>
<p>AZ-104</p>
</body>
```

Now access:

```
http://<Public-IP>
```

---

# 🐧 1️⃣3️⃣ Apache on RHEL / CentOS (yum)

If using RedHat-based Linux:

```bash
sudo yum install httpd -y
httpd --version

sudo systemctl start httpd
sudo systemctl enable httpd
sudo systemctl status httpd

cd /var/www/html
sudo chmod 755 /var/www/html
sudo nano index.html
```

---

# 🌍 Apache Web Server Architecture

![Image](https://miro.medium.com/0%2ASrU13cSsCo-cLyWW.png)

![Image](https://www.researchgate.net/publication/277816114/figure/fig4/AS%3A614391594627079%401523493779218/Workflow-of-apache-web-server.png)

![Image](https://learn.microsoft.com/en-us/azure/virtual-network/ip-services/media/create-public-ip-portal/public-ip-example-resources.png)

![Image](https://learn.microsoft.com/en-us/troubleshoot/azure/cloud-services/classic/deploy/media/instance-level-public-ip-address-configuration/public-ip-virtual-ip-relationship.svg)

---

# 🎯 AZ-104 Exam Points to Remember

✅ Azure VM is IaaS
✅ SSH = 22
✅ RDP = 3389
✅ NSG controls traffic
✅ /var/www/html = Default Apache directory
✅ systemctl = service manager
✅ root = superuser

---

# 🚀 Real-World Use Case

* Host static website
* Deploy application server
* Install Jenkins
* Run Docker containers
* Practice DevOps tools

---
