# 🏗️ Alpine Linux Node Initial Setup Guide

This guide covers the essential steps to prepare Alpine Linux nodes for network configuration, SSH access, sudo privileges, and basic package setup.

---

## 🌐 1. Configure Network Interface with Static IP

Use the interactive Alpine tool to configure your network interface:

```sh
setup-interfaces
````

* Select your primary network interface (e.g., `eth0`).
* Choose `static` for a fixed IP address.
    - `k8s-master` - `192.168.0.95/24`
    - `k8s-worker-1` - `192.168.0.96/24`
    - `k8s-worker-2` - `192.168.0.97/24`
* Enter your desired IP address.
* Gateway was set to 192.168.0.1
* The tool updates `/etc/network/interfaces` accordingly.

Restart networking to apply changes:

```sh
rc-service networking restart
```

Verify the configuration:

```sh
ip a show eth0
ping -c 3 8.8.8.8
ping -c 3 google.com
```

---

## 🧭 2. Configure DNS Resolver

Ensure DNS is set correctly by adding Google DNS:

```sh
echo "nameserver 8.8.8.8" > /etc/resolv.conf
```

---

## 📦 3. Configure Alpine Package Repositories

Edit `/etc/apk/repositories` to include official Alpine repositories:

```sh
# Backup existing repos file (optional)
cp /etc/apk/repositories /etc/apk/repositories.bak

# Edit the repositories file
vi /etc/apk/repositories
```

Add these lines:

```
http://dl-cdn.alpinelinux.org/alpine/latest-stable/main
http://dl-cdn.alpinelinux.org/alpine/latest-stable/community
```

Save and exit the editor.

Update the package index:

```sh
apk update
```

---

## 🛠️ 4. Install Essential Packages

Install `sudo` and the OpenSSH server:

```sh
apk add sudo openssh
```

---

## 👤 5. Create and Configure User

Create a user (e.g., `devops`):

```sh
adduser devops
```

Set a password:

```sh
passwd devops
```

Add the user to the `wheel` group for sudo privileges:

```sh
adduser devops wheel
```

Configure sudo permissions:

```sh
visudo
```

Uncomment the following line:

```
%wheel ALL=(ALL) ALL
```

Save and exit.

---

## 🔐 6. Enable and Start SSH Server

Start and enable SSH:

```sh
rc-service sshd start
rc-update add sshd
```

---

## ✅ 7. Verify Setup

* Confirm SSH access:

```sh
ssh devops@your_node_ip
```