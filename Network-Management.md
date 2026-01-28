In this lab, we are going to configure SNMP services on fw01, web01 and ad01.  We are going to configure a network monitoring system called nmon01, where we will query our systems for SNMP properties.

## Web01
* set up web01 using nmtui with the ip address 10.0.5.200/24, default gateway, dns server, search domain carter.local, hostname is web01-carter, disable and enable connection to save
* AD should be fully set up with forward and reverse lookup zones, dns names should resolve

## Ad01 DNS Manager
Create A records in Forward Lookup Zones → carter.local:

* fw01-carter → 10.0.5.2
* web01-carter → 10.0.5.200
* nmon01-carter → 10.0.5.11
* ...

Check "Create associated pointer (PTR) record"

Verify Reverse Lookup zones

## Quick Troubleshoot

DHCP DNS Configuration
Windows machines getting wrong DNS server from DHCP.

Need to Configure pfSense DHCP:

Log into pfSense https://10.0.5.2
Navigate: Services → DHCP Server → LAN tab
Set DNS Server 1: 10.0.5.5 (AD01)
Click Save

flush and renew
```
ipconfig /release
ipconfig /renew
ipconfig /flushdns
ipconfig /all 
```

## Nmon01
* 10.0.5.11/24, DNS’s IP, add domain to the search suffix in network, hostnamed, nmon01-yourname, records, sudo named user, disable root SSH, and manage with your sudo account via PuTTY or Powershell/SSH from mgmt01 

**NMTUI**

IPv4 CONFIGURATION: <Manual>

Addresses: 10.0.5.11/24

Gateway: 10.0.5.1

DNS servers: 10.0.5.5

Search domains: carter.local This is important for hostname resolution

Disable root SSH:
```
sudo vi /etc/ssh/sshd_config

# Find and change:
PermitRootLogin no
# :wq (save + quit)

sudo systemctl restart sshd

# Install SNMP utilities
sudo dnf install net-snmp-utils bind-utils -y
```
## Web01
* Install and configure SNMP

```
sudo dnf install net-snmp net-snmp-utils -y
sudo cp /etc/snmp/snmpd.conf /etc/snmp/snmpd.conf.backup
sudo vi /etc/snmp/snmpd.conf

# Add these four lines:
com2sec myNetwork 10.0.5.0/24 SYS265
group myROGroup v2c myNetwork
view all included .1 80
access myROGroup "" any noauth exact all none none

# Start SNMP
sudo systemctl enable snmpd
sudo systemctl start snmpd

# Configure firewall
sudo firewall-cmd --permanent --add-service=snmp
sudo firewall-cmd --reload
sudo firewall-cmd --list-all

```

## Fw01 pfSense Firewall
* Log into pfSense web interface: https://10.0.5.2
* Services → SNMP

**Configure:**

* Enable SNMP Daemon
* SNMP Modules: Check required modules
* Bind Interface: Select LAN
* Community String: SYS265
* System Location: SYS265 Lab
* System Contact: Your Name <your.email@example.com>

Click Save and red restart arrow

## Ad01 SNMP Service

* On mgmt01, open Server Manager
* Manage → Add Roles and Features
* Installation Type: Role-based or feature-based
* Server Selection: Select ad01-carter 
* Skip Server Roles → Next
* Features: SNMP Service
* Install

## Mgmt01
* Server Manager
* Click Manage → Add Roles and Features
* Select Role-based or feature-based installation → Next
* Select mgmt01 → Next

* On Features page:
* Expand Remote Server Administration Tools
* Expand Feature Administration Tools
* Check SNMP Tools
* Click Next → Install


**Enable Remote Management on AD01**

Remote Computer Management does not work immediately for our remote AD01 Server due to firewall restrictions as seen in the error message.

You will need to fix this by invoking a remote PowerShell session with AD01 from mgmt01.  

Change the firewall rules by enabling the "Remote Event Log Management" Firewall group.

Try your Remote Computer Management session again and the error should go away.

## Ad01 SNMP Service Security Properties

Adjust the SNMP service properties on AD01 to add the SYS265 community string and limit queries to those from nmon01.
 
Restart the SNMP Service on ad01

## Query Ad01 from nmon01

From nmon01, find out how much snmp information is available.  In this case, 11843 lines were returned from the SNMP query to ad01.

<img width="781" height="143" alt="image" src="https://github.com/user-attachments/assets/7b252122-554c-4cc4-bd46-8a93e32bad3c" />

## Capturing snmp packets nmon01->web01
On web01, run tcpdump listening to your primary interface, port 161 (udp/tcp), capturing 10 packets and dumping the packets in ASCII format.

On nmon01, run your previous system query against web01.
