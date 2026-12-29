# Multi-Branch Company Network (Cisco Packet Tracer)

A 4-branch company network built in Cisco Packet Tracer for an Intro to Networks course (CE231).

## Topology

![4-branch Packet Tracer topology](screenshots/topology.png)

Four Cisco 2911 routers connect the branches over `/30` point-to-point links, using OSPF (area 0) for dynamic routing:

```text
                       [Cairo 2911] ──(10.0.3.0/30)── [Aswan 2911]
                      /  Finance                        Marketing
           (10.0.1.0/30) (Class B)                      (Class C)
                    /
[Alexandria 2911]
   IT (Web + DNS)
                    \
           (10.0.2.0/30)
                      \
                       [PortSaid 2911]
                          HR
```

Each branch has:
- Two Cisco 2960 switches chained off the router's `Gig0/0` interface
- A dedicated DHCP server
- Wired PCs pulling addresses over DHCP
- An open Wi-Fi access point (`AP-PT`) with a connected smartphone (`Smartphone-PT`)

Alexandria also hosts the central DNS server (`192.168.1.3`) and HTTP web server (`192.168.1.4`).

## Addressing

| Network | Subnet / Mask | Router Interface | Static Servers | DHCP Pool Start |
| --- | --- | --- | --- | --- |
| Alexandria (IT) | `192.168.1.0/24` | `Gig0/0`: `192.168.1.1` | DHCP `.2`, DNS `.3`, Web `.4` | `192.168.1.10` |
| Cairo (Finance, up to 300 hosts) | `172.16.0.0/16` | `Gig0/0`: `172.16.0.1` | DHCP `172.16.0.2` | `172.16.0.10` |
| Aswan (Marketing, up to 20 hosts) | `192.168.3.0/24` | `Gig0/0`: `192.168.3.1` | DHCP `192.168.3.2` | `192.168.3.10` |
| Port Said (HR) | `192.168.4.0/24` | `Gig0/0`: `192.168.4.1` | DHCP `192.168.4.2` | `192.168.4.10` |
| Alex ↔ Cairo | `10.0.1.0/30` | Alex `Gig0/1`: `.1`, Cairo `Gig0/1`: `.2` | — | — |
| Alex ↔ Port Said | `10.0.2.0/30` | Alex `Gig0/2`: `.1`, PortSaid `Gig0/1`: `.2` | — | — |
| Cairo ↔ Aswan | `10.0.3.0/30` | Cairo `Gig0/2`: `.1`, Aswan `Gig0/1`: `.2` | — | — |

All four DHCP servers hand out `192.168.1.3` as the DNS server so hosts in every branch resolve `www.company.com` to `192.168.1.4`.

## Opening and verifying

1. Open `Project-Networks-final.pkt` in Cisco Packet Tracer.
2. Wait a few seconds (or hit Fast Forward Time) for switch ports and OSPF adjacencies to converge.
3. Verify routing on any router CLI with `show ip route` (remote subnets appear as `O` routes).
4. From any PC or smartphone (for example, in Aswan):
   - Ping `192.168.1.4` (Web Server) or a host in Port Said.
   - Open the Web Browser and load `www.company.com`.

### OSPF routing table (Aswan router)

![Aswan router OSPF routing table](screenshots/ospf-routes.png)
