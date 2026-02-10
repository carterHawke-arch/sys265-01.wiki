## docker01
You will need to figure out how to use:
- netplan to configure a static IP address using /etc/neplan/00-installer-config.yaml
- update cloud.cfg to save the new hostname
- update hostname, host file

Network system, DNS records, hostname, domain suffix, named sudo user, & disable remote root SSH … just via Ubuntu and not CentOS. 

Note: Ubuntu has a different group for admins than RockyOS. (Hint: use the id command as champuser to figure out what groups your named admin should be in).

```
sudo adduser carter
sudo usermod -aG sudo carter
```
sudo vi etc/netplan/50-cloud-init.yaml

```
# This file is generated from information provided by the datasource. Changes
# to it will not persist across an instance reboot. To disable cloud-init's
# network configuration capabilities, write a file
# /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg with the following:
# network: {config: disabled}
network:
  ethernets:
    ens18:
      addresses:
        - 10.0.5.12/24
      routes:
        - to: default
          via: 10.0.5.2
      nameservers:
        addresses:
          - 10.0.5.5
        search:
          - carter.local
  version: 2
```
sudo netplan apply

sudo vi /etc/cloud/cloud.cfg
```
preserve_hostname: true
```
sudo hostnamectl set-hostname docker01-carter

Update /etc/hosts file:
```
sudo vi /etc/hosts

# add this
10.0.5.12 docker01-carter.carter.local docker01-carter
```
DNS

<img width="418" height="433" alt="image" src="https://github.com/user-attachments/assets/31f0bd86-f172-4a66-8857-6c1befa9a2c9" />

## Docker installation steps

```
sudo apt update
sudo apt install apt-transport-https ca-certificates curl software-properties-common
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
```
add repository
```
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```
update and install
```
sudo apt update
sudo apt install docker-ce
sudo systemctl status docker
```
## Docker-Compose
```
sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose
docker-compose --version
```

## Hello SYS-265
```
docker run --rm archlinux:latest /bin/echo "HELLO SYS265 SNOWY DAYS"
docker images
```

## Docker Web Application

<img width="644" height="554" alt="image" src="https://github.com/user-attachments/assets/a02c2260-f0dd-4343-9c79-8fc44a6bff53" />


## Docker Networking

<img width="363" height="301" alt="image" src="https://github.com/user-attachments/assets/543c3535-10ca-4393-b5ab-3f0113a7119c" />

<img width="960" height="157" alt="image" src="https://github.com/user-attachments/assets/2866530e-e673-490b-ae4e-996189198386" />

PortX: 32768

## Dockerized Wordpress

[Quickstart: Compose and WordPress](https://github.com/docker/awesome-compose/tree/master/wordpress-mysql)
```
mkdir ~/wordpress-docker
cd ~/wordpress-docker
vi docker-compose.yml
```
Paste the compose.yaml file content into the docker-compose.yml, write and quit (:wq)

Start the containers
```
docker-compose up -d
```
From mgmt01 navigate to http://docker01-carter:80

complete wordpress installation and setup.


