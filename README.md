# Proxmox Samba Active Directory & DHCP Homelab

A self-hosted infrastructure lab built on **Proxmox VE**, **pfSense**,
**Ubuntu Server 24.04 LTS**, **Samba Active Directory**, and **Kea
DHCP**.

> **Project status:** Samba Active Directory, DNS, and Kea DHCP are
> operational. The Windows 10 VM has successfully joined the `lab.local`
> domain. RSAT-based graphical administration and further hardening are
> planned.

## Recommended repository name

`proxmox-samba-ad-dhcp-homelab`

## Project objectives

-   Build a virtualized infrastructure environment using Proxmox VE.
-   Deploy pfSense as the LAN gateway and firewall.
-   Configure Ubuntu Server as a Samba Active Directory Domain
    Controller.
-   Provide DNS for Active Directory using Samba DNS.
-   Configure Kea DHCP to assign client network settings.
-   Join a Windows 10 virtual machine to the Active Directory domain.
-   Validate DNS records, domain-controller discovery, DHCP leases, and
    client connectivity.
-   Document the architecture, configuration, tests, and lessons
    learned.

## Architecture

``` text
                         Internet
                            |
                     ISP modem/router
                            |
                       pfSense WAN
                      10.0.0.195
                            |
                       pfSense LAN
                      192.168.22.1
                            |
                     Proxmox virtual
                       network
                        vmbr2
                            |
             +--------------+--------------+
             |                             |
       Ubuntu Server VM              Windows 10 VM
       VM ID: 105                    VM ID: 100
       addc01.lab.local              Domain client
       192.168.22.10                 192.168.22.100
             |
       +-----+------+
       |            |
   Samba AD       Kea DHCP
   + DNS           IPv4
```

The Ubuntu and Windows 10 VMs are connected to Proxmox bridge `vmbr2`.
pfSense provides the LAN gateway. Kea provides DHCP for this subnet; the
pfSense DHCP server is disabled on the LAN to avoid competing DHCP
services.

## Environment and network configuration

  Component                      Configuration
  ------------------------------ --------------------------------------
  Hypervisor                     Proxmox VE
  Firewall/router                pfSense 2.7.0-RELEASE
  pfSense WAN                    `10.0.0.195/24` (DHCP)
  pfSense LAN                    `192.168.22.1/24`
  Proxmox bridge for these VMs   `vmbr2`
  Ubuntu server                  Ubuntu Server 24.04 LTS
  Ubuntu VM ID                   `105`
  Ubuntu hostname                `addc01`
  Ubuntu static IPv4             `192.168.22.10/24`
  Active Directory DNS domain    `lab.local`
  NetBIOS domain                 `LAB`
  Domain controller FQDN         `addc01.lab.local`
  DHCP service                   Kea DHCPv4
  DHCP subnet                    `192.168.22.0/24`
  DHCP address pool              `192.168.22.100` -- `192.168.22.200`
  DHCP router option             `192.168.22.1`
  DHCP DNS option                `192.168.22.10`
  DHCP domain option             `lab.local`
  Windows client VM ID           `100`
  Windows client observed IPv4   `192.168.22.100`

The Windows client received `lab.local` as its DNS suffix and
`192.168.22.10` as its DNS server.

## Services and roles

### Samba Active Directory Domain Controller

The Ubuntu server is configured as the domain controller for the
`lab.local` forest.

-   Hostname: `addc01`
-   FQDN: `addc01.lab.local`
-   Domain: `lab.local`
-   NetBIOS name: `LAB`
-   DNS: Samba internal DNS
-   Directory and authentication: Samba AD (LDAP and Kerberos)

Samba reports Windows Server 2008 R2 domain and forest functional
levels.

### DNS

Samba DNS provides the records required for domain discovery and
authentication. The following queries succeeded:

``` bash
dig @192.168.22.10 lab.local SOA
dig @192.168.22.10 _ldap._tcp.lab.local SRV
dig @192.168.22.10 _kerberos._udp.lab.local SRV
dig @192.168.22.10 addc01.lab.local A
```

The records identify `addc01.lab.local` at `192.168.22.10`, including
LDAP on port `389` and Kerberos on port `88`.

### Kea DHCP

Kea DHCPv4 is configured for `192.168.22.0/24`.

-   Address pool: `192.168.22.100–192.168.22.200`
-   Default gateway: `192.168.22.1`
-   DNS server: `192.168.22.10`
-   DNS domain: `lab.local`

The Kea DHCPv4 service was verified as active. The Windows 10 client
successfully obtained `192.168.22.100` with the expected gateway and DNS
server.

## Validation performed

  Test                                                         Result
  ------------------------------------------------------------ --------
  Ubuntu server static address `192.168.22.10/24`              Passed
  Samba domain information reports forest/domain `lab.local`   Passed
  Samba reports `addc01.lab.local` as domain controller        Passed
  DNS SOA lookup for `lab.local`                               Passed
  DNS A lookup for `addc01.lab.local`                          Passed
  LDAP SRV lookup for `_ldap._tcp.lab.local`                   Passed
  Kerberos SRV lookup for `_kerberos._udp.lab.local`           Passed
  Kea DHCPv4 service active                                    Passed
  Windows client receives DHCP address and options             Passed
  `nltest /dsgetdc:lab.local` locates `\\addc01.lab.local`     Passed
  Windows System Properties shows domain `lab.local`           Passed

Useful Windows validation commands:

``` cmd
ipconfig /all
nslookup addc01.lab.local
nslookup -type=SRV _ldap._tcp.lab.local
nslookup -type=SRV _kerberos._udp.lab.local
nltest /dsgetdc:lab.local
```

## Planned work

-   Install and configure RSAT on the Windows 10 administration
    workstation.
-   Validate Active Directory Users and Computers, DNS Manager, and
    Group Policy Management against Samba AD.
-   Create test users, groups, and organizational units.
-   Test domain sign-in using a domain user account.
-   Create and test Group Policy objects, documenting Samba
    compatibility considerations.
-   Configure reverse DNS and review DNS forwarder behaviour.
-   Add DHCP reservations for infrastructure devices where appropriate.
-   Document firewall rules, backup/restore procedures, and recovery
    testing.
-   Add sanitized configuration examples and architecture screenshots.

## Suggested repository structure

``` text
proxmox-samba-ad-dhcp-homelab/
├── README.md
├── docs/
│   ├── architecture.md
│   ├── network-design.md
│   ├── samba-active-directory.md
│   ├── dns-configuration.md
│   ├── kea-dhcp-configuration.md
│   ├── windows-domain-join.md
│   └── validation-and-troubleshooting.md
├── configs/
│   ├── samba/
│   └── kea/
├── scripts/
├── screenshots/
└── .gitignore
```

Only add configuration files after removing passwords, secrets, private
keys, tokens, and other sensitive information.

## Security and publishing notes

-   This is a learning homelab, not a production deployment blueprint.
-   `lab.local` is used for this internal lab. For a new production
    environment, use an appropriate subdomain of a domain your
    organization owns.
-   Do not commit passwords, Kerberos keytabs, private keys, VPN
    profiles containing secrets, recovery codes, or unredacted
    configuration backups.
-   Review screenshots for public IP addresses, usernames, email
    addresses, serial numbers, and other information you do not intend
    to publish.
-   Keep management interfaces such as Proxmox, pfSense administration,
    RDP, and SSH protected. Do not expose them directly to the public
    internet.

## Learning outcomes demonstrated

-   Proxmox VM and virtual network administration.
-   pfSense LAN gateway configuration.
-   Linux server administration.
-   Samba Active Directory Domain Services.
-   DNS records and Active Directory service discovery.
-   Kea DHCPv4 configuration and lease assignment.
-   Windows domain membership and troubleshooting.
-   Infrastructure testing and technical documentation.

## License

Choose a license before making this repository public. If you are
unsure, you can leave the repository without a license initially; that
means others do not automatically receive permission to reuse the code
or documentation.
