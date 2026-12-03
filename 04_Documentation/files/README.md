# BranchLink - Multi-Branch Office Network

A simulated enterprise network for a fictional company, **BranchLink Technologies Pvt. Ltd.**, built in **Cisco Packet Tracer**. It connects a headquarters in Bengaluru with branch offices in Hyderabad and Chennai.

## What this project shows

- 10 department VLANs and subnets across three offices
- Router-on-a-stick inter-VLAN routing with 802.1Q trunks
- Hub-and-spoke WAN with OSPF (area 0)
- Central DHCP with DHCP relay (`ip helper-address`) for the branches
- DNS and an intranet web server at HQ
- Extended ACLs that protect the HR and Finance networks
- Testing, troubleshooting and documentation

## Topology

![Final topology](02_Screenshots/10_Final_Topology.png)

| Office | Departments (VLAN) | Router | Switch |
|---|---|---|---|
| Bengaluru HQ | HR (10), Finance (20), IT (30), Management (40), Servers (50) | R1-HQ | SW1-HQ |
| Hyderabad | Sales (110), Support (120), Branch IT (130) | R2-HYD | SW2-HYD |
| Chennai | Operations (210), Administration (220), Branch IT (230) | R3-CHE | SW3-CHE |

Devices: 3 Cisco 2911 routers, 3 Cisco 2960 switches, 20 PCs, 2 servers.

## Addressing

- Department networks: `192.168.<VLAN>.0/24`, gateway `.1`
- WAN: `10.0.0.0/30` (HQ to Hyderabad) and `10.0.0.4/30` (HQ to Chennai)
- Servers: SRV-DHCP-DNS `192.168.50.10`, SRV-INTRANET `192.168.50.11`
- PCs get addresses by DHCP (`.100` onward in each VLAN)

Full tables: [IP_Addressing_Table.xlsx](04_Documentation/IP_Addressing_Table.xlsx)

## Security policy (ACLs on R1-HQ)

| Network | Who can reach it |
|---|---|
| HR (VLAN 10) | IT, Management, Servers |
| Finance (VLAN 20) | IT, Management, Servers |
| Everything else | Open |

Users from other departments and from both branches are blocked from HR and Finance.

## Results

| Check | Evidence |
|---|---|
| VLANs and trunks | [SW1-HQ](02_Screenshots/04_VLANs_SW1-HQ.png), [SW2-HYD](02_Screenshots/04_VLANs_SW2-HYD.png), [SW3-CHE](02_Screenshots/04_VLANs_SW3-CHE.png) |
| Router interfaces | [R1](02_Screenshots/05_IP_Interfaces_R1.png), [R2](02_Screenshots/05_IP_Interfaces_R2.png), [R3](02_Screenshots/05_IP_Interfaces_R3.png) |
| WAN links | [WAN ping](02_Screenshots/05_WAN_Ping.png) |
| OSPF | [Neighbors](02_Screenshots/06_OSPF_Neighbors.png), [Routes](02_Screenshots/06_OSPF_Routes.png), [Branch to branch ping](02_Screenshots/06_OSPF_Ping.png) |
| DHCP and DNS | [DHCP pools](02_Screenshots/07_DHCP_Server.png), [Branch PC](02_Screenshots/07_DHCP_Branch.png), [DNS](02_Screenshots/07_DNS_Server.png) |
| Intranet | [From HQ](02_Screenshots/07_Intranet_Web_HQ.png), [From a branch](02_Screenshots/07_Intranet_Web_Branch.png) |
| ACLs | [Rules](02_Screenshots/08_ACL.png), [Hit counts](02_Screenshots/08_ACL_Hits.png) |
| Allowed traffic | [IT to HR](02_Screenshots/09_Allowed_Pings_IT_to_HR.png), [Management to Finance](02_Screenshots/09_Allowed_Pings_Management_to_Finance.png), [HR to server](02_Screenshots/09_Allowed_Pings_HRpc1_to_Server.png), [Sales to server](02_Screenshots/09_Allowed_Pings_Sales-PC1_to_Server.png) |
| Blocked traffic | [Sales to HR](02_Screenshots/09_Blocked_Pings_Sales-PC1_to_HR.png), [OPS to Finance](02_Screenshots/09_Blocked_Pings_OPS-PC1_to_Finance.png), [HR to Finance](02_Screenshots/09_Blocked_Pings_HR-PC1_to_Finance.png) |

## Repository layout

```
BranchLink/
|-- README.md
|-- 01_PacketTracer/       BranchLink.pkt
|-- 02_Screenshots/        Evidence screenshots
|-- 03_Configurations/     R1-HQ.txt, R2-HYD.txt, R3-CHE.txt, SW1-HQ.txt, SW2-HYD.txt, SW3-CHE.txt, Server_Services.txt
`-- 04_Documentation/      BranchLink_Network_Report.pdf, IP_Addressing_Table.xlsx
```

## How to open the project

1. Install Cisco Packet Tracer (free from Cisco Networking Academy).
2. Open `01_PacketTracer/BranchLink.pkt`.
3. Click a router or switch, open the **CLI** tab, and run `show running-config`.
4. Open a PC, go to **Desktop**, and try the **Command Prompt** or **Web Browser** (`http://intranet.branchlink.local`).

## Problems solved

- Router uplinks were wired to access ports instead of the trunk port (found with `show mac address-table` and `show interfaces trunk`).
- A server port was in the wrong VLAN.
- DHCP pool gateway typos.
- DNS record added on the wrong server.

Details are in the [report](04_Documentation/BranchLink_Network_Report.pdf).

## Possible improvements

SSH and secure passwords, port security, DHCP snooping, a redundant WAN link, HSRP, NAT to a simulated internet, a guest VLAN, and a layer 3 switch at HQ.

## Author

Sumanth, Bengaluru, India
