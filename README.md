# ⚙️ Homelab Kubernetes Cluster with Proxmox and Alpine

This project sets up a lightweight Kubernetes cluster using **Proxmox** as the hypervisor and **Alpine Linux** for all nodes.

---

## 🖥️ Host Server Specs

This project runs on a repurposed desktop computer:

- **CPU**: AMD FX-6300 (6 cores)
- **Memory**: 16 GB RAM
- **Storage**:
  - 120 GB SSD (for Proxmox and VMs)
  - 500 GB HDD (for backups, logs, long-term data)
- **OS**: Proxmox VE (Virtual Environment)

---

## 🧱 VM Architecture

The cluster uses **three Alpine Linux virtual machines**, configured as:

| Role         | Hostname       | vCPUs | RAM  | Purpose                  |
|--------------|----------------|-------|------|--------------------------|
| Master Node  | `k8s-master`    | 2     | 4 GB | Kubernetes control plane |
| Worker Node  | `k8s-worker-1`  | 1     | 3 GB | Application workloads    |
| Worker Node  | `k8s-worker-2`  | 1     | 3 GB | Application workloads    |

---

## 🧩 Tools & Technologies

- **Proxmox VE** — Virtualization platform
- **Alpine Linux** — Lightweight and minimal OS for cluster nodes
- **Kubernetes** — Container orchestration
- **Docker** — Container runtime
- **OpenSSH** — For remote management
- **Sudo** — Privileged access for the `devops` user

---

## 🛠️ Node Initialization Steps

Each Alpine Linux VM follows the same initialization steps:

1. Set static IP and DNS (`setup-interfaces`, resolv.conf)
2. Add Alpine package repositories
3. Install required packages: `sudo`, `openssh`, `docker`
4. Create and configure a non-root user `devops`
5. Enable SSH access and sudo privileges
6. Enable `sshd` service and test login remotely

📄 [See full setup instructions here →](./alpine-node-initial-setup.md)

---

## 🔐 SSH Access Configuration

The same user (`devops`) is configured on each node. SSH access is simplified via a local SSH config file:

```sshconfig
Host k8s-master
    HostName 192.168.0.95
    User devops

Host k8s-worker-1
    HostName 192.168.0.96
    User devops

Host k8s-worker-2
    HostName 192.168.0.97
    User devops
