## FW01
Firewall is a pfSense router + firewall + gateway that you will need to configure in order to route traffic between your private network and your public network. As in SYS-255, FW has two network interfaces.  
Unique public IP address assigned in canvas.

**OS Configuration**

Configure pfSense similarly as you did during SYS255.  If you run into trouble, here's the link to the SYS255 Lab that covers pfSense.  A couple pointers:
It will take a minute or so for a timeout to occur when configuring interfaces.  It is waiting for a dhcp server that just does not exist.
We are not using VLANs

VMX0/em0 and VMX1/em1 are WAN and LAN respectively
Your WAN interface will be set to your assigned IP, while the LAN IP will be set to 10.0.5.2/24

Your WAN upstream gateway address is 10.0.17.2

We are not using IPv6 on WAN nor LAN

We are not using the firewall for DHCP on the LAN

When done, your console should look similar to this:
<img width="780" height="192" alt="image" src="https://github.com/user-attachments/assets/e7c1bd7e-a739-4eea-af47-2554bc14b934" />

You should be able to enter a shell and ping google.

## WKS-01

**OS Configuration**

The Windows 11 desktop system (wks01) will display the champuser username, which is our deployer account. You will need to set up your Local Named Administrator account, which you will use for the rest of the term.

Go through the normal configuration steps:

During 1st boot, the setup asks to “Connect Now to Save Time Later” > Select No

Username: yourname (you may need to add a new local administrative user)

Adjust your privacy settings by turning everything off when prompted

Give wks01 a static IP address of 10.0.5.100, netmask of 255.255.255.0 and a gateway and DNS of 10.0.5.2 (your fw01 LAN interface).  

Give your system a hostname of wks01-yourname.

Navigate to https://10.0.5.2 and login using admin/pfsense


Follow the FW wizard and make the following changes:

- hostname:fw01-yourfirstname
- Domain: yourfirstname.local
- Primary DNS Server 8.8.8.8
- Uncheck block RFC1918 Private Networks (Step 4)

WKS01 should be able to ping your LAN's default gateway 10.0.5.2 and resolve and ping google.com

## AD01 - Server Core

Make sure AD01 is on your SYS265-LAN network instead of the WAN network

Change and record the new administrator password for the Server Core machine.
Using sconfig, configure the following:
- Network Settings
	- IP:  10.0.5.5
	- Netmask: 255.255.255.0
	- Gateway: 10.0.5.2
	- Preferred DNS: 10.0.5.2
- Computer Name:  ad01-yourname
- Manual Windows Update

### Installing AD on Server Core

- On AD01, invoke Powershell and use the CLI to install Active Directory and create a new Forest with a Domain Name of yourfirstname.local (not hermione.local…)

Install-WindowsFeature AD-Domain-Services -IncludeManagementTools

- Install the Forest with the following command:

Install-ADDSForest -DomainName carter.local

Read through the install prompts, and it will take some moments & of course an auto reboot.

When complete, you should be able to show that you are the Domain Admin account of carter.local, and NOT the Local Admin Pre-AD account (this Local Admin account is suppressed on Domain Controllers, but not on Member Servers or Clients)

## Configure MGMT01

MGMT01 is a Server 2022 with GUI.  Its job will be to remotely manage any server core systems.  It should be configured with Network Adapter 1 on SYS265-LAN-your.name just like the other LAN based VMs.

Skip activation key

- Using sconfig from command prompt, make updates manual
- MGMT01 should have the IP address of 10.0.5.10
- gateway of 10.0.5.2
- DNS should be set to the IP of the new DNS server
- Hostname should be mgmt01-firstname
- Join it to your domain

After rebooting mgmt01, make sure you login to the domain, and not the local host.

Server Manager > Manage > add features tools 
<img width="490" height="356" alt="image" src="https://github.com/user-attachments/assets/20b07bbe-02d6-4430-93a9-2408a1bfd072" />

Using Server Manager on mgmt01, add ad01 to the list of managed servers.

### Domain Users

Using Active Directory Users and Computers, create the following domain named users:
- carter.hawke (domain named user)
- carter.hawke-adm (domain named admin)

Add your -adm account to the Domain Admins group

### DNS

Create a Reverse Lookup Zone for the 10.0.5 network

Create an A record and PTR record for fw01-yourname

Manually add the PTR records for ad01 and mgmt01.

On MGMT01, logout and then re-login as your -adm@yourdomain account.

## Joining WKS01 to the Domain

Control Panel > System and Security > System > Change Settings > Change > Domain > carter.local
- carter\Administrator
- Password

Change DNS to 10.0.5.5