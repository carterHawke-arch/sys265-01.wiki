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

## Deliverable 10 – win_ping to mgmt01

### Inventory Setup

Add a `[windows]` group and its variables to `~/ansible/inventory.txt`:

```ini
ansible1-yourname

[webmin]
ansible2-yourname

[windows]
mgmt01-yourname

[windows:vars]
ansible_shell_type=powershell
```

### Run win_ping

```bash
ansible windows -i inventory.txt -m win_ping \
  -u yourname.yourlastname-adm@yourdomain.local --ask-pass
```

**Expected output:**

```
mgmt01-yourname | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
```

> **Note:** Ansible uses SSH (not WinRM) to connect to Windows hosts. Make sure OpenSSH Server is running and PowerShell is set as the default SSH shell on mgmt01.

---

## Deliverable 11 – win_ping to wks1 and mgmt01

### Add wks1 to Inventory

```ini
[windows]
mgmt01-yourname
wks1-yourname
```

### Handle Host Key Checking Error

If you receive an error like:
> *"Using a SSH password instead of a key is not possible because Host Key checking is enabled..."*

Create `~/ansible/ansible.cfg` to disable host key checking:

```ini
[defaults]
host_key_checking = false
```

Alternatively, SSH into wks1 manually first to accept the host key:

```bash
ssh yourname-adm@wks1-yourname
```

### Rerun win_ping

```bash
ansible windows -i inventory.txt -m win_ping \
  -u yourname.yourlastname-adm@yourdomain.local --ask-pass
```

**Expected output:**

```
mgmt01-yourname | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
wks1-yourname | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
```

---

## Deliverable 12 – Software Deployment with win_chocolatey (Firefox & 7-Zip)

### Create the Playbook

Create `~/ansible/roles/windows_software.yml`:

```yaml
---
- name: install windows applications
  hosts: windows
  tasks:
    - name: Install Firefox and 7zip
      win_chocolatey:
        name:
          - firefox
          - 7zip
        state: present
```

### Run the Playbook

```bash
ansible-playbook -i inventory.txt roles/windows_software.yml \
  -u yourname.yourlastname-adm@yourdomain.local --ask-pass
```

**Expected output:**

```
PLAY [install windows applications] ******************************************

TASK [Gathering Facts] *******************************************************
ok: [mgmt1-yourname]
ok: [wks1-yourname]

TASK [Install Firefox and 7zip] **********************************************
[WARNING]: Chocolatey was missing from this system, so it was installed during this task run.
changed: [wks1-yourname]
changed: [mgmt1-yourname]

PLAY RECAP *******************************************************************
mgmt1-yourname  : ok=2  changed=1  unreachable=0  failed=0
wks1-yourname   : ok=2  changed=1  unreachable=0  failed=0
```

> **Warning:** The public Chocolatey servers rate-limit connections. If you get a failure, wait before retrying.

---

## Deliverable 13 – Add Notepad++ and Verify Installation

### Update the Playbook

Edit `~/ansible/roles/windows_software.yml` to add `notepadplusplus`:

```yaml
---
- name: install windows applications
  hosts: windows
  tasks:
    - name: Install Firefox, 7zip, and Notepad++
      win_chocolatey:
        name:
          - firefox
          - 7zip
          - notepadplusplus
        state: present
```

### Rerun the Playbook

```bash
ansible-playbook -i inventory.txt roles/windows_software.yml \
  -u yourname.yourlastname-adm@yourdomain.local --ask-pass
```

### Verify Installed Packages on mgmt01

SSH into mgmt01 and list Chocolatey packages:

```powershell
C:\ProgramData\chocolatey\bin\choco.exe list --local-only
```

**Expected output (packages installed):**

```
7zip 19.0
chocolatey 0.10.15
Firefox 86.0
notepadplusplus 7.9.3
7 packages installed.
```

---


