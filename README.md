# k3s Cluster Setup on VM (Vagrant + VirtualBox)

This guide demonstrates how to:
- Create a personal Linux VM using Vagrant
- Install k3s (Lightweight Kubernetes)
- Deploy and test a sample application

This setup is ideal for:
- Kubernetes learning
- Local lab environment
- Kong sandbox testing
- Cloud-native practice

---

## Architecture Overview
```
Host Machine
   │
   ├── VirtualBox
   │       └── Ubuntu 24.04 VM (via Vagrant)
   │               └── k3s Cluster (Single Node)
   │                       └── Test Application (nginx)
```
---

## Prerequisites

### 0.1: Install Vagrant

Install Vagrant by following the official documentation:

Link: https://developer.hashicorp.com/vagrant/install#windows

Verify installation:
```bash
vagrant --version
```

---

### 0.2: Install VirtualBox

Download and install VirtualBox:

Link: https://www.virtualbox.org/wiki/Downloads

Verify installation:
```bash
VBoxManage --version
```

---

### Step 1: Setup Personal Linux Server VM
Step 1.1: Initialize Vagrant Project
Create a new project folder:
```bash
mkdir k3s-lab
cd k3s-lab
```

Initialize Vagrant with Ubuntu 24.04:
```bash
vagrant init hashicorp-education/ubuntu-24-04 --box-version 0.1.0
```

Step 1.2: Configure Vagrantfile

Edit **Vagrantfile** and configure:
- Base box
- VM name
- Network settings
- Resources (CPU, Memory)
(Details to be added)

Step 1.3: Start Virtual Machine
```bash
vagrant up
```

Step 1.4: Access VM via SSH
```bash
vagrant ssh
```
---
Step 1.5: Can Check Key SSH (Optional)
```bash
vagrant ssh-config
```
Useful for:
- VSCode remote SSH
- Manual SSH access
---

### Step 2: Prepare Ubuntu Environment
#### Inside the VM:
Step 2.1: Update System
```bash
sudo apt update && sudo apt upgrade -y
```

### Step 3: Install k3s
k3s is a lightweight Kubernetes distribution developed by Rancher Labs.

Official documentation:
👉 https://docs.k3s.io/quick-start

Step 3.1: Install k3s (Single Node)
```bash
curl -sfL https://get.k3s.io | sh -
```
This will:
- Install k3s
- Start systemd service
- Install kubectl
- Configure kubeconfig

### Step 4: Verify Cluster
Step 4.1: Check Node Status
```bash
sudo kubectl get nodes
```

Step 4.2: Check System Pods
```bash
sudo kubectl get pods -A
```
You should see:
- coredns
- local-path-provisioner
- metrics-server (optional)
- traefik (default ingress)

### Step 5: Deploy Test Application
Step 5.1: Create Deployment
```bash
sudo kubectl create deployment nginx --image=nginx
```

Step 5.2: Expose as NodePort
```bash
sudo kubectl expose deployment nginx --type=NodePort --port=80
```

### Step 6: Access Application from Host
Step 6.1: Find VM IP

Inside VM:
```bash
ip a
```
Look for: 192.168.XXX.XXX (Or whatever IP you configured in Vagrantfile)

Step 6.2: Find NodePort
```bash
sudo kubectl get svc
```
Example output:
```bash
nginx   NodePort   10.43.123.45   <none>   80:31567/TCP
```
Here:
```
31567 = NodePort
```

Step 6.3: Open in Browser
From your host machine:
```bash
http://192.168.XXX.XXX:31567
```

### Step 7: AStop or Destroy VM
Step 7.1: Stop VM
```bash
vagrant halt
```
Step 7.2: Destroy VM completely:
```bash
vagrant destroy -f
```