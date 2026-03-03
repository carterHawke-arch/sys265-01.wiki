# Active Directory OU Management via PowerShell

---

## Creating an OU

```powershell
New-ADOrganizationalUnit -Name "Software Deploy" -Path "DC=carter,DC=local" -ProtectedFromAccidentalDeletion $false
```

Set `-ProtectedFromAccidentalDeletion $false` or you will need to remove protection before you can delete it later.

Verify it was created:

```powershell
Get-ADOrganizationalUnit -Filter * | Select-Object Name, DistinguishedName
```

---

## Deleting an OU

First remove deletion protection, then delete.

```powershell
Set-ADOrganizationalUnit -Identity "OU=Test,DC=carter,DC=local" -ProtectedFromAccidentalDeletion $false

Remove-ADOrganizationalUnit -Identity "OU=Test,DC=carter,DC=local" -Confirm:$false
```

Verify it is gone:

```powershell
Get-ADOrganizationalUnit -Filter * | Select-Object Name, DistinguishedName
```

### Common Issues

**Access is Denied** - The account you are using does not have Domain Admin rights. Re-run as `CARTER\administrator`.

**Directory object not found** - The Distinguished Name is wrong. Look it up first:

```powershell
Get-ADOrganizationalUnit -Filter {Name -eq "Test"} | Select-Object DistinguishedName
```

**OU is not empty** - Move objects out first, or force delete everything inside with `-Recursive`:

```powershell
Remove-ADOrganizationalUnit -Identity "OU=Test,DC=carter,DC=local" -Recursive -Confirm:$false
```

---

## Moving Objects into an OU

Always look up the exact Distinguished Name before moving.

```powershell
Get-ADComputer -Identity "WKS01-CARTER" | Select-Object DistinguishedName

Get-ADUser -Filter {Name -eq "carter hawke"} | Select-Object DistinguishedName
```

Then move using the DN returned above.

```powershell
Move-ADObject -Identity "CN=WKS01-CARTER,CN=Computers,DC=carter,DC=local" -TargetPath "OU=Software Deploy,DC=carter,DC=local"

Move-ADObject -Identity "CN=carter hawke,CN=Users,DC=carter,DC=local" -TargetPath "OU=Software Deploy,DC=carter,DC=local"
```

Verify the move:

```powershell
Get-ADObject -Filter * -SearchBase "OU=Software Deploy,DC=carter,DC=local" | Select-Object Name, ObjectClass
```

### Common Issues

**Directory object not found** - The CN must match the display name exactly, not the logon name. A space vs a dot in the name will cause this. Use `Get-ADUser` to find the exact name first.

### Moving via GUI

Open `dsa.msc`, browse to the object, right-click it, select Move, then choose the destination OU.

---

## Searching the Event Log

Basic search by source:

```powershell
Get-EventLog -LogName System -Source "Application Management Group Policy" | Select-Object TimeGenerated, Message
```

Filter by how far back to look:

```powershell
Get-EventLog -LogName System -After (Get-Date).AddDays(-1) | Select-Object TimeGenerated, EntryType, Source, Message
```

Filter by Event ID:

```powershell
Get-EventLog -LogName System -InstanceId 1022 | Select-Object TimeGenerated, Message
```

To confirm a GPO software install succeeded:

```powershell
Get-EventLog -LogName System -Source "Application Management Group Policy" | Select-Object TimeGenerated, Message
```

The result should show something like: `The install of application PuTTY release 0.83 (64-bit) from policy Deploy SW succeeded.`
