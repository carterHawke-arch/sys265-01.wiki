### Ansible Automation Lab

---

## 1. Network Configuration

### Ubuntu Controller (controller-carter)

Configured static IP using Netplan on Ubuntu. The configuration file is located at `/etc/netplan/` with the following settings:

```
IP Address: 10.0.5.90/24
Gateway:    10.0.5.2
DNS:        10.0.5.5
Search:     carter.local
```

Example netplan YAML:
```yaml
network:
  version: 2
  ethernets:
    ens18:
      addresses:
        - 10.0.5.90/24
      routes:
        - to: default
          via: 10.0.5.2
      nameservers:
        addresses:
          - 10.0.5.5
        search:
          - carter.local
```

Apply with:
```bash
sudo netplan apply
```

### Rocky Linux Nodes (ansible01, ansible02)

Configured static IP using NetworkManager (`nmtui`) on Rocky 9.5:

```
ansible01-carter: 10.0.5.91/24
ansible02-carter: 10.0.5.92/24
Gateway: 10.0.5.2 | DNS: 10.0.5.5 | Search: carter.local
```

---

## 2. Hostname Configuration

Set hostnames permanently on all nodes:

```bash
sudo hostnamectl set-hostname <hostname>
```

Updated `/etc/hosts` on each machine to match the new hostname.

---

## 3. Sudoers Configuration

Created `/etc/sudoers.d/sys265` on all Linux systems to allow the deployer user passwordless sudo:

```
deployer    ALL=(ALL)    NOPASSWD: ALL
```

---

## 4. SSH Key Pair Setup

As the deployer user on controller, generated an RSA keypair with a passphrase and copied the public key to both ansible nodes:

```bash
ssh-keygen -t rsa
ssh-copy-id deployer@ansible01-carter
ssh-copy-id deployer@ansible02-carter
```

Started ssh-agent with a 4-hour key lifetime:

```bash
eval $(ssh-agent)
ssh-add -t 14400
```

---

## 5. Ansible First Run

Created the ansible directory structure and inventory file on controller:

```bash
mkdir -p ~/ansible/roles
cd ~/ansible
echo ansible01-carter >> inventory.txt
echo ansible02-carter >> inventory.txt
```

Ran the Ansible ping module to verify connectivity:

```bash
ansible all -m ping -i inventory.txt
```

Both nodes returned `SUCCESS` with `"ping": "pong"`, confirming SSH connectivity via Ansible.

---

## 6. Inventory Groups

Updated `inventory.txt` to categorize ansible02 under the `[webmin]` group:

```
ansible01-carter

[webmin]
ansible02-carter
```

Tested pinging just the webmin group:

```bash
ansible webmin -m ping -i inventory.txt
```

Only ansible02-carter responded, confirming group-targeted commands work correctly.

---

## 7. Webmin Playbook Installation

Since the `semuadmin.webmin` Galaxy role was deprecated, created a custom playbook to install Webmin on ansible02 (Rocky Linux). The playbook:

- Added the Webmin yum repository
- Installed the webmin package via dnf
- Started and enabled the webmin service
- Opened firewall port 10000/tcp

```bash
ansible-playbook -i inventory.txt roles/webmin.yml
```

Verified by accessing `https://10.0.5.92:10000` in a browser and logging in with deployer credentials.

---

## 8. Nginx Playbook (ansible01)

Deployed nginx to ansible01 using a custom playbook. The playbook:

- Installed nginx via dnf
- Started and enabled the nginx service
- Opened firewall port 80/tcp

```bash
ansible-playbook -i inventory.txt nginx.yml
```

Verified by accessing `http://10.0.5.91` in a browser and seeing the nginx default welcome page.

---

## 9. Windows SSH Setup (mgmt01)

Configured OpenSSH Server on mgmt01-carter (Windows Server) to allow SSH access from controller. Steps taken:

1. Enabled Windows Update service and set to Automatic **before** installing OpenSSH
2. Installed OpenSSH Server via Windows Capability:
```powershell
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Start-Service sshd
Set-Service -Name sshd -StartupType Automatic
```
3. Installed OpenSSH v10 MSI from GitHub to replace the buggy built-in version
4. Configured PowerShell as default shell via registry:
```powershell
New-Item -Path "HKLM:\SOFTWARE\OpenSSH" -Force
New-ItemProperty -Path "HKLM:\SOFTWARE\OpenSSH" -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force
```
5. Added `ForceCommand` to sshd_config to ensure PowerShell launches on SSH connection
6. Opened firewall port 22 for all profiles

Successfully SSH'd from controller into mgmt01 landing at a PowerShell prompt:

```bash
ssh carter.hawke-adm@carter.local@mgmt01-carter
```
