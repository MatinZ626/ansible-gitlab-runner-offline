# 🚀 Ansible GitLab Runner Airgap Installer

This repository provides an **Ansible-based offline installer** for deploying GitLab Runner on Linux systems without internet access.

It is designed for environments where machines have **no direct connectivity to the internet** and all binaries must be transferred manually or via a control node.

---

## 📌 Features

- ✔ Offline / air-gapped installation support  
- ✔ No dependency on package managers (apt/yum)  
- ✔ Downloads binary on control node and transfers to target  
- ✔ Idempotent deployment steps  
- ✔ Systemd-based service management  
- ✔ Creates dedicated `gitlab-runner` user  
- ✔ Works in restricted enterprise environments  

---

## 🧱 Architecture

Control Node (with internet)
    │
    │  download binary
    ▼
Ansible Control (/tmp)
    │
    │  transfer binary
    ▼
Target Node (no internet)
    │
    ├── install binary
    ├── create user
    └── systemd service

---

## ⚙️ Requirements

### Control Node
- Ansible 2.10+
- Internet access (only for downloading binary)

### Target Node
- Linux (Debian / Ubuntu / CentOS compatible)
- SSH access
- root or sudo privileges
- No internet required

---
