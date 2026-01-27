## DHCP on firewall fw01 using wks01
Using wks01 access pfsense to configure fw01

<img width="463" height="90" alt="image" src="https://github.com/user-attachments/assets/f7e0d2e0-0cf9-4bde-93a9-4596a6de37e4" />

<img width="866" height="508" alt="image" src="https://github.com/user-attachments/assets/9fbdbbda-1409-40fa-a78d-889beaad5f00" />

<img width="226" height="64" alt="image" src="https://github.com/user-attachments/assets/98c693c3-a724-43dc-bb76-0da97beafb1b" />

<img width="1287" height="119" alt="image" src="https://github.com/user-attachments/assets/69c20cc9-3351-42fe-a642-95058c9d5e34" />

Settings > network and internet > ethernet > 

<img width="645" height="250" alt="image" src="https://github.com/user-attachments/assets/03f54aac-520c-477d-86f0-95fee48ebab2" />

## PowerShell script “dhcp_check.ps1”

PowerShell ISE
```
# Create variable for ipconfig /all
$ip = ipconfig /all

# Loop through each line of the ipconfig output
foreach ($line in $ip) {

    # Check if the line is something we want to see
    if ($line -match "Host Name|IPv4 Address|DHCP Server|Default Gateway|DNS Servers") {

        # Display the wanted lines
        Write-Host $line
    }
}
