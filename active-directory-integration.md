# Project 1: Join a Linux Database Server to Active Directory

Build a small company network in which a Linux database server is a member of a Windows domain and domain users can sign in to it.

<img width="714" height="344" alt="Lab diagram" src="https://github.com/user-attachments/assets/cbbd3d5b-2c49-47e7-99e4-dbd91e7df76a" />

| | Windows Server | Linux server |
|---|---|---|
| Hostname | `WIN-DC01` | `linux-db01` |
| IP address | `192.168.1.10/24` | `192.168.1.20/24` |
| Roles | AD DS, DNS, DHCP | PostgreSQL or MySQL, SSSD |
| Domain | `Xpandcs.local` (NetBIOS `XPANDCS`) | Domain member |

You need virtualization software, a Windows Server 2019 or 2022 image, and an Ubuntu Server 22.04 or later image.

## Part 1: Windows Server

1. Set the static IP address and the computer name `WIN-DC01`.
2. Install the roles and create the forest:

```powershell
Install-WindowsFeature AD-Domain-Services, DNS, DHCP -IncludeManagementTools
Install-ADDSForest -DomainName "Xpandcs.local" -DomainNetbiosName "XPANDCS" -InstallDns
```

3. After the restart, authorize DHCP and create a scope:

```powershell
Add-DhcpServerInDC -DnsName "WIN-DC01.Xpandcs.local" -IPAddress 192.168.1.10
Add-DhcpServerv4Scope -Name "Clients" -StartRange 192.168.1.100 -EndRange 192.168.1.200 -SubnetMask 255.255.255.0
Set-DhcpServerv4OptionValue -ScopeId 192.168.1.0 -DnsServer 192.168.1.10 -DnsDomain "Xpandcs.local"
```

4. Create an organizational unit for Linux servers, and an account that may join computers to it.

## Part 2: Linux server

1. Set the static IP address, the hostname `linux-db01`, and `192.168.1.10` as the only DNS server.
2. Install PostgreSQL or MySQL and create a database named `companydb` with its own user.

## Part 3: Join the domain

```bash
sudo apt install -y realmd sssd sssd-tools libnss-sss libpam-sss adcli samba-common-bin krb5-user chrony
realm discover Xpandcs.local
sudo realm join --user=JOIN_ACCOUNT Xpandcs.local
sudo pam-auth-update --enable mkhomedir      # create home folders at first sign-in
```

Then allow only the group that needs access:

```bash
sudo realm deny --all
sudo realm permit -g "linux-admins@Xpandcs.local"
```

## Part 4: Scripts

Write one script in each language:

| Script | Must do |
|---|---|
| `DomainHealthCheck.ps1` | Report the state of the AD DS, DNS and DHCP services and list the joined computers |
| `ad-integration-check.sh` | Check DNS, Kerberos, time offset and join status, and return a non-zero exit code on failure |
| `db_ad_test.py` | Connect to `companydb`, insert a test row, read it back and delete it |

Do not put passwords in the scripts. Read them from environment variables or ask for them.

## Acceptance tests

| Test | Command | Expected |
|---|---|---|
| DNS | `host WIN-DC01.Xpandcs.local` | `192.168.1.10` |
| Join status | `realm list` | `configured: kerberos-member` |
| Domain user | `id USER@Xpandcs.local` | Shows the user and groups |
| Kerberos | `kinit USER@XPANDCS.LOCAL && klist` | A valid ticket |
| DHCP | `ipconfig /all` on a client | Address from the scope, DNS `192.168.1.10` |

## Common problems

| Symptom | Likely cause |
|---|---|
| `realm discover` finds nothing | Linux does not use the domain controller for DNS |
| `Clock skew too great` | More than 5 minutes of time difference. Synchronize with the domain controller |
| `id` works but sign-in fails | The user or group is not permitted. Check `realm list` |
| `.local` names fail on Linux | mDNS answers first. Check the `hosts` line in `/etc/nsswitch.conf` |
