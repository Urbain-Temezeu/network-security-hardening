# Network Security Hardening

This project is the third part of my network portfolio.
It secures the network from [Project 2 – Multi-Site OSPF Network](https://github.com/Urbain-Temezeu/multi-site-ospf-network).

The goal is to protect the network like in a real company:
secure remote access, traffic filtering, Internet access with NAT,
and protection against common Layer 2 attacks.

## Topology

![Topology](screenshots/01-topology.png)

The topology is the same as in Project 2 (HQ, Branch 1, Branch 2 and ISP).
Changes in this project:
- The R3–ISP link now uses a public range: 203.0.113.0/30
- New VLAN 1000 (native VLAN) and VLAN 999 (blackhole VLAN)

## Security Features

| # | Feature | Devices | Protection |
|---|---------|---------|------------|
| 1 | SSH + local AAA | All routers and switches | Encrypted remote access with username |
| 2 | ACL on VTY lines | All routers and switches | Only the Admin VLAN can manage devices |
| 3 | Inter-VLAN ACL | R1 | Sellers cannot reach the Admin VLAN |
| 4 | NAT/PAT | R3 | Private networks can reach the Internet |
| 5 | Port security | S1, S2, S3, S4 | One device per port, shutdown on violation |
| 6 | Blackhole VLAN | S1, S2, S3, S4 | Unused ports are off and isolated |
| 7 | Dedicated native VLAN | S1, S2 | Protection against VLAN hopping |
| 8 | DHCP snooping | S1, S2 | Blocks rogue DHCP servers |

## ISP Link Address Change

In Project 2, the link between R3 and the ISP used 10.0.0.12/30.
But 10.0.0.0/8 is a private range (RFC 1918), and a real ISP link uses public IP addresses.
The link now uses 203.0.113.0/30. This range is reserved for documentation (RFC 5737), so it is safe to use in a lab.

## Configuration and Tests

### 1. SSH and local AAA
Telnet is replaced by SSH version 2 on all devices.
Users log in with a username and password checked by AAA (local database).
The console also uses AAA.

![SSH and Telnet test](screenshots/02-ssh-telnet-test.png)

Telnet is refused, SSH is accepted.

### 2. ACL on VTY lines
A standard ACL allows only the Admin VLAN (192.168.10.0/24) to connect to the devices.

![Admin allowed](screenshots/03-vty-acl-admin-allowed.png)
![Seller denied](screenshots/04-vty-acl-seller-denied.png)

### 3. Inter-VLAN ACL
An extended ACL on R1 (G0/1.20, inbound) blocks traffic from Sellers to the Admin VLAN.

An ACL is stateless: it checks each packet alone.
So the first version also blocked the replies from Sellers to Admins,
and Admins could not ping Sellers.
Solution: allow ICMP echo-reply from Sellers to Admins before the deny line.

| Test | Result |
|------|--------|
| Seller → Admin (ping) | Denied |
| Admin → Seller (ping) | Allowed |
| Seller → Server (DNS) | Allowed |

![Seller to Admin denied](screenshots/05-acl-seller-to-admin-denied.png)
![Admin to Seller allowed](screenshots/06-acl-admin-to-seller-allowed.png)
![Seller to Server allowed](screenshots/07-acl-seller-to-server-allowed.png)

### 4. NAT/PAT
R3 translates all private addresses to its public address (203.0.113.1).
Inside interfaces: G0/0, G0/1, G0/2. Outside interface: S0/0/0.

![Ping ISP](screenshots/08-nat-ping-isp.png)
![NAT translations](screenshots/09-nat-translations.png)

- Inside local: the private IP of the PC
- Inside global: the public IP of R3
- The numbers after ":" let many PCs share one public IP (PAT)

### 5. Port security
On the PC ports, only 1 MAC address is allowed. The MAC is learned with sticky
and saved in the configuration. If another device is connected, the port shuts down.

The switch learns the MAC address of PC-seller_1:

![Sticky MAC](screenshots/10-port-security-sticky.png)

An intruder PC is connected on Fa0/1:

![Intruder](screenshots/12-port-security-intruder.png)
![Violation log](screenshots/11-port-security-violation-log.png)
![Port shutdown](screenshots/13-port-security-shutdown.png)

The port is in "Secure-shutdown" and the violation count is 1.
To recover the port: remove the intruder, then `shutdown` and `no shutdown`.

### 6. Blackhole VLAN
All unused ports are shut down and moved to VLAN 999 (BLACKHOLE).
VLAN 1 has no ports.

![Blackhole VLAN](screenshots/14-blackhole-vlan.png)

### 7. Dedicated native VLAN
The native VLAN was VLAN 99 (Management). Untagged traffic on a trunk goes to the native VLAN,
so an attacker could reach the management network (VLAN hopping).
Now the native VLAN is VLAN 1000: it is empty, and VLAN 99 is tagged like the other VLANs.

![S1 trunks](screenshots/15-s1-native-vlan-trunks.png)
![S2 trunks](screenshots/16-s2-native-vlan-trunks.png)

Remote management still works (SSH from the Admin VLAN to S1):

![SSH after change](screenshots/17-ssh-management-after-native.png)

### 8. DHCP snooping
Only the ports toward the real DHCP server (R1) are trusted.
Option 82 is disabled, because R1 rejects DHCP requests with option 82.

![S1 DHCP snooping](screenshots/18-s1-dhcp-snooping.png)
![S2 DHCP snooping](screenshots/19-s2-dhcp-snooping.png)

**Test:** a rogue DHCP server is connected to S2 with a fake gateway (192.168.20.254).

![Rogue server](screenshots/20-rogue-dhcp-server.png)
![Rogue topology](screenshots/21-rogue-dhcp-topology.png)
![PC before](screenshots/22-pc-before-dhcp.png)
![DHCP from R1](screenshots/23-dhcp-from-r1-not-rogue.png)

The PC gets the gateway 192.168.20.1 (R1), not the fake one: the rogue server is blocked.
Note: the rogue server could only connect because the port was opened for the test.
Normally, the blackhole VLAN already blocks it (defense in depth).

## Skills Demonstrated

- SSH version 2 and RSA keys
- Local AAA authentication
- Standard and extended ACLs (placement and direction)
- ACL on VTY lines (`access-class`)
- NAT/PAT with public and private addresses
- Port security with sticky MAC addresses
- Unused port hardening (blackhole VLAN)
- Native VLAN security (VLAN hopping)
- DHCP snooping and rogue DHCP server test
- Defense in depth

## Future Improvements

- AAA with a RADIUS or TACACS+ server
- Dynamic ARP Inspection (DAI)
- OSPF authentication
- Syslog and NTP for logs with correct time
- Project 4: EtherChannel and HSRP for high availability

## Previous Projects

1. [Small Business Network](https://github.com/Urbain-Temezeu/small-business-network)
2. [Multi-Site OSPF Network](https://github.com/Urbain-Temezeu/multi-site-ospf-network)

## Author

**[Urbain Temezeu]**
Network Technician | Cisco NetAcad Network Technician Career Path | Preparing CCNA
[LinkedIn](https://linkedin.com/in/urbain-tegoumtsop-6a8352375)