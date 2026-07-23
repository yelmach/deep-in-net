# Deep in Net

## Introduction

Deep in Net is a practical introduction to computer networking built with Cisco Packet Tracer. The project progresses from direct communication between two computers to switched networks, network services, subnetting, routers, static routes, and communication across three remote LANs.

The eight exercises develop the ability to:

- recognize common network devices and choose the correct connection;
- assign IPv4 addresses and subnet masks without relying on a subnet calculator;
- configure DHCP, DNS, HTTPS, and FTP services;
- understand the OSI model and the roles of TCP, UDP, and ports;
- connect separate IP networks with routers and static routes;
- verify and troubleshoot a topology from the command line.

## Project files

| Exercise | Packet Tracer file | Main topic |
|---|---|---|
| 1 | [`ex01.pkt`](ex01.pkt) | Direct links, RJ-45 cables, and IPv4 subnetting |
| 2 | [`ex02.pkt`](ex02.pkt) | Hubs and switches |
| 3 | [`ex03.pkt`](ex03.pkt) | DHCP, DNS, HTTPS, FTP, TCP/UDP, and ports |
| 4 | [`ex04.pkt`](ex04.pkt) | Basic routing and default gateways |
| 5 | [`ex05.pkt`](ex05.pkt) | Routing between two switched subnets |
| 6 | [`ex06.pkt`](ex06.pkt) | Router-to-router links and routing tables |
| 7 | [`ex07.pkt`](ex07.pkt) | Complete two-LAN routed architecture |
| 8 | [`ex08.pkt`](ex08.pkt) | Static routing across three LANs |

## Networking foundations

### IPv4 addresses and subnet masks

An IPv4 address is a 32-bit identifier written as four decimal octets, for example `192.168.1.2`. A subnet mask separates its network bits from its host bits. CIDR notation expresses the number of network bits: `/24` is equivalent to `255.255.255.0`.

For a subnet with prefix `/n`:

```text
Total addresses = 2^(32 - n)
Usable hosts    = 2^(32 - n) - 2
```

The first address identifies the network and the last is the broadcast address, so neither is normally assigned to a host. When the prefix is in the last octet, the block size can be found with `256 - mask_octet`.

| Prefix | Mask | Addresses | Usable hosts | Block size |
|---|---|---:|---:|---:|
| `/24` | `255.255.255.0` | 256 | 254 | 256 |
| `/26` | `255.255.255.192` | 64 | 62 | 64 |
| `/27` | `255.255.255.224` | 32 | 30 | 32 |
| `/28` | `255.255.255.240` | 16 | 14 | 16 |
| `/29` | `255.255.255.248` | 8 | 6 | 8 |
| `/30` | `255.255.255.252` | 4 | 2 | 4 |

For example, `192.168.13.82/29` belongs to `192.168.13.80/29`: the network address is `.80`, usable hosts are `.81` through `.86`, and the broadcast address is `.87`.

### The OSI model

The OSI model divides network communication into seven layers. Encapsulation adds information as data moves down the layers on the sender; decapsulation removes it on the receiver.

| Layer | Name | Main responsibility | Examples |
|---:|---|---|---|
| 7 | Application | Services used by applications | HTTP, HTTPS, DNS, DHCP, FTP |
| 6 | Presentation | Data representation, encoding, encryption | TLS encoding/encryption |
| 5 | Session | Establishing and managing sessions | Session control |
| 4 | Transport | End-to-end delivery and ports | TCP, UDP |
| 3 | Network | Logical addressing and routing | IPv4, ICMP, routers |
| 2 | Data Link | Frames, MAC addresses, local delivery | Ethernet, switches |
| 1 | Physical | Bits, signals, cables, and connectors | Hubs, copper cable, RJ-45 |

Real devices can have features at several layers, but a traditional hub is considered a Layer 1 device, a traditional Ethernet switch a Layer 2 device, and a router a Layer 3 device.

### Components used in the project

| Component | Role in these architectures |
|---|---|
| PC/laptop | End host that generates traffic and consumes services |
| Server | End host dedicated to DHCP, DNS, HTTPS, or FTP |
| Hub | Repeats received bits to every other port |
| Switch | Connects hosts in one LAN and forwards frames using learned MAC addresses |
| Router | connects IP subnets and forwards packets according to its routing table |
| Copper straight-through cable | connects unlike Ethernet devices, such as a host or router to a switch |
| Copper crossover cable | directly connects similar Ethernet interface types in the introductory topologies |
| Serial link | provides the point-to-point WAN connection between routers |

## Exercise 1 — Direct computer connections

### Objective

Three pairs of PCs are connected directly. The two computers in each pair must have different usable addresses in the same subnet and use the correct cable.

### Addressing plan

| Pair | Device | Address | Network | Usable range | Broadcast |
|---|---|---|---|---|---|
| 1 | PC0 | `192.168.1.3/24` | `192.168.1.0` | `192.168.1.1–192.168.1.254` | `192.168.1.255` |
| 1 | PC1 | `192.168.1.4/24` | `192.168.1.0` | `192.168.1.1–192.168.1.254` | `192.168.1.255` |
| 2 | PC2 | `192.168.13.81/29` | `192.168.13.80` | `192.168.13.81–192.168.13.86` | `192.168.13.87` |
| 2 | PC3 | `192.168.13.82/29` | `192.168.13.80` | `192.168.13.81–192.168.13.86` | `192.168.13.87` |
| 3 | PC4 | `192.168.13.254/29` | `192.168.13.248` | `192.168.13.249–192.168.13.254` | `192.168.13.255` |
| 3 | PC5 | `192.168.13.253/29` | `192.168.13.248` | `192.168.13.249–192.168.13.254` | `192.168.13.255` |

### Construction steps

1. Add six PCs and organize them into three pairs.
2. Connect each pair using a copper crossover cable.
3. Open each PC's **Desktop > IP Configuration** and assign its address and mask.
4. Leave the default gateway empty because no router is needed within these directly connected subnets.
5. From each first PC, ping its partner: `PC0 → PC1`, `PC2 → PC3`, and `PC4 → PC5`.

### Concepts learned

An RJ-45 connector is the common eight-position modular connector used on twisted-pair Ethernet cables. A straight-through cable uses the same wiring standard at both ends and traditionally connects different device types, such as a PC to a switch. A crossover cable swaps the transmit and receive pairs and traditionally connects similar interfaces, such as PC to PC or switch to switch. Modern Auto-MDI/MDIX interfaces often correct the wiring automatically, but understanding the distinction remains important.

A host decides whether a destination is local by applying its subnet mask to both addresses. If the resulting network addresses match, it sends directly after resolving the destination MAC address with ARP. Otherwise, it sends the packet to a default gateway.

## Exercise 2 — Hub and switch networks

### Objective

Build two independent LANs: five PCs connected to a switch and five PCs connected to a hub. Every PC must communicate with the other PCs on the same LAN.

### Addressing plan

| LAN | Devices | Address allocation | Network | Broadcast |
|---|---|---|---|---|
| Switched LAN | S-PC1 to S-PC5 | `192.168.1.1–192.168.1.5/29` | `192.168.1.0/29` | `192.168.1.7` |
| Hub LAN | H-PC1 to H-PC5 | `192.168.1.193–192.168.1.197/27` | `192.168.1.192/27` | `192.168.1.223` |

### Construction steps

1. Add one switch, one hub, and ten PCs.
2. Connect five PCs to the switch and five to the hub with straight-through cables.
3. Assign unique addresses from the corresponding subnet to every PC.
4. Use `ping` between several hosts in each LAN.
5. In Simulation mode, observe that a hub repeats traffic while a switch learns where devices are located.

### Concepts learned

A **hub** is a Layer 1 multiport repeater. It copies an incoming signal to every other port. All connected devices share bandwidth and one collision domain, and a hub does not learn addresses or make forwarding decisions.

A **switch** mainly operates at Layer 2. It learns source MAC addresses and their incoming ports in a MAC/CAM table. For a known unicast destination, it forwards the Ethernet frame only through the appropriate port. It floods broadcasts and unknown unicasts. Each switch port is a separate collision domain, which improves bandwidth and reduces unnecessary traffic. Devices in the same VLAN still share a broadcast domain.

## Exercise 3 — Network services

### Objective

Create one switched `/24` LAN containing six DHCP clients and four dedicated servers. Each server must use a static address and expose only its designated service.

### Addressing plan

| Role | Addressing | Purpose |
|---|---|---|
| LAN | `192.168.1.0/24` | Common local network |
| HTTPS server | `192.168.1.99/24` | Secure website; HTTP disabled |
| FTP server | `192.168.1.100/24` | File transfer |
| DNS server | `192.168.1.101/24` | Name resolution |
| DHCP server | Static address outside the client pool, for example `192.168.1.102/24` | Dynamic client configuration |
| PC0–PC5 | DHCP leases, for example `192.168.1.2–192.168.1.7/24` | Client hosts |

The DHCP pool must exclude all statically assigned server addresses. Because the topology has no router, a gateway is not needed for local communication. Each lease should advertise `192.168.1.101` as the DNS server.

### Configuration steps

1. Connect the switch, four servers, and six PCs with straight-through cables.
2. Give every server a static `/24` address.
3. Disable unrelated services on each server so that it performs only its assigned role.
4. On the DHCP server, create a pool for `192.168.1.0/24`, choose a safe starting address, set the maximum number of clients, and set the DNS address to `192.168.1.101`.
5. Set every PC to DHCP and confirm that it receives a unique address, the `/24` mask, and the DNS server address.
6. On the HTTPS server, disable HTTP, enable HTTPS, and edit the page so that it displays a hello message.
7. On the FTP server, create the user `deepinnet` and grant `RWDNL` permissions: read, write, delete, rename, and list.
8. On the DNS server, add these records:

   | Type | Name | Value |
   |---|---|---|
   | A | `deep-in-net.local` | `192.168.1.99` |
   | CNAME | `deep-in-net.com` | `deep-in-net.local` |

9. Verify the services from client PCs:

   ```text
   ipconfig
   ping 192.168.1.99
   ftp 192.168.1.100
   https://deep-in-net.com
   ```

### Servers and client-server communication

A server is a computer or program that listens for requests and provides a resource or service to clients. A single physical server can technically run several services, but separating roles reduces the attack surface, makes failures easier to isolate, and simplifies administration.

### DHCP

The Dynamic Host Configuration Protocol automatically provides IP configuration. A new client normally completes the **DORA** process:

1. **Discover:** the client broadcasts to find DHCP servers.
2. **Offer:** a server offers an available address and configuration.
3. **Request:** the client requests the offered lease.
4. **Acknowledge:** the server confirms the lease.

DHCP is an Application-layer protocol using UDP: server port `67` and client port `68`. UDP is suitable because the client initially has no usable IP configuration and relies on broadcasts.

### DNS and record types

The Domain Name System translates human-readable names into information such as IP addresses. The client queries its configured resolver, which returns the requested record or continues resolution through the DNS hierarchy. DNS normally uses UDP port `53`; TCP port `53` is used when required, including zone transfers and responses that need a reliable stream.

Common DNS records include:

| Record | Purpose |
|---|---|
| `A` | Maps a hostname to an IPv4 address |
| `AAAA` | Maps a hostname to an IPv6 address |
| `CNAME` | Makes one hostname an alias of another canonical name |
| `MX` | Identifies mail servers for a domain |
| `NS` | Identifies authoritative name servers |
| `PTR` | Performs reverse lookup from an address to a name |
| `TXT` | Stores text, commonly used for verification and email policy |
| `SOA` | Describes the authoritative zone and its administrative data |
| `SRV` | Locates a service by host and port |

In this exercise, the A record resolves `deep-in-net.local` to the HTTPS server, while the CNAME makes `deep-in-net.com` an alias of that name.

### HTTP and HTTPS

HTTP transfers web resources using a request-response model and normally uses TCP port `80`. Its data is not encrypted. HTTPS is HTTP protected by TLS, normally on TCP port `443`. TLS provides encryption, integrity, and server authentication when certificates are properly validated. Disabling HTTP ensures that the site is reached only through the secure service.

### FTP

FTP transfers files and provides directory and file operations. It uses TCP port `21` for its control connection. In traditional active mode, server port `20` is used for data; passive mode opens a server-selected data port. FTP itself does not encrypt credentials or content, so secure real-world alternatives include SFTP and FTPS.

### TCP, UDP, and ports

TCP and UDP operate at OSI Layer 4, the Transport layer. TCP is connection-oriented and provides ordered, reliable delivery using acknowledgements, sequence numbers, retransmission, and flow control. UDP is connectionless and has lower overhead but does not guarantee delivery or ordering.

A port is a 16-bit logical number that directs transport-layer traffic to the correct application or process on a host. An IP address identifies the host; the transport protocol and port identify the service on it.

| Protocol | Application layer | Transport | Default port(s) |
|---|---:|---|---|
| DHCP | 7 | UDP | `67`, `68` |
| DNS | 7 | UDP and TCP | `53` |
| HTTP | 7 | TCP | `80` |
| HTTPS | 7 | TCP | `443` |
| FTP | 7 | TCP | `21` control, `20` active-mode data |
| ICMP/ping | 3 | Not TCP or UDP | No port |

## Exercise 4 — A router between two PCs

### Objective

Connect two different `/30` networks to one router so that their PCs can communicate.

### Addressing plan

| Network | Router interface | PC | PC default gateway |
|---|---|---|---|
| `192.168.1.0/30` | `192.168.1.1/30` | PC0: `192.168.1.2/30` | `192.168.1.1` |
| `192.168.2.0/30` | `192.168.2.1/30` | PC1: `192.168.2.2/30` | `192.168.2.1` |

Each `/30` supplies exactly two usable addresses, making it appropriate for a link with two interfaces.

### Construction steps

1. Connect each PC to a different Ethernet interface on the router.
2. Configure the router interfaces with the `.1` addresses and enable them with `no shutdown`.
3. Configure each PC with its `.2` address and the router interface in its own subnet as the default gateway.
4. Ping both router interfaces, then ping from PC0 to PC1 and back.

A representative IOS configuration is:

```cisco
enable
configure terminal
interface fastEthernet 0/0
 ip address 192.168.1.1 255.255.255.252
 no shutdown
exit
interface fastEthernet 0/1
 ip address 192.168.2.1 255.255.255.252
 no shutdown
end
show ip interface brief
show ip route
```

Interface names may differ with the selected router model.

### Concepts learned

A router connects different IP networks and chooses a next hop using its routing table. It primarily operates at OSI Layer 3. Unlike a switch, which forwards frames inside a LAN using MAC addresses, a router forwards packets between networks using IP addresses and separates broadcast domains.

A default gateway is the router interface to which a host sends packets for destinations outside its local subnet. The gateway must be reachable in the host's own subnet. A host does not need a gateway to contact another host on the same subnet.

## Exercise 5 — One router and two switched LANs

### Objective

Connect two multi-host LANs through one router. Hosts must communicate both inside their own LAN and across the two subnets.

### Addressing plan

| Subnet | Network details | Router/gateway | End devices |
|---|---|---|---|
| Subnet 1 | `192.168.1.0/29`, hosts `.1–.6`, broadcast `.7` | `192.168.1.1` | PC1–PC5: `192.168.1.2–192.168.1.6` |
| Subnet 2 | `192.168.1.192/27`, hosts `.193–.222`, broadcast `.223` | `192.168.1.193` | PC6–PC10: `192.168.1.194–192.168.1.198` |

### Construction steps

1. Connect five PCs to each switch.
2. Connect each switch to a different router interface.
3. Configure the router with one usable address from each subnet and enable both interfaces.
4. Give each host a unique address and configure its local router interface as the default gateway.
5. Verify same-switch communication and then cross-subnet communication in both directions.

No static route is needed: both networks appear in the router's routing table as directly connected routes. The main lesson is that correct host masks and default gateways are as important as the router configuration.

## Exercise 6 — Two routers and static routes

### Objective

Join two `/24` LANs through a `/30` point-to-point router link. Each router initially knows only its directly connected networks, so it needs a route to the remote LAN.

### Addressing plan

| Segment | Interface/device | Address |
|---|---|---|
| Subnet 1 | Router1 LAN | `192.168.1.1/24` |
| Subnet 1 | PC1 | `192.168.1.2/24`, gateway `192.168.1.1` |
| Transit network | Router1 | `10.10.0.1/30` |
| Transit network | Router2 | `10.10.0.2/30` |
| Subnet 2 | Router2 LAN | `192.168.2.1/24` |
| Subnet 2 | PC2 | `192.168.2.2/24`, gateway `192.168.2.1` |

The transit network is `10.10.0.0/30`, with broadcast address `10.10.0.3`.

### Static routes

```cisco
! Router1: reach subnet 2 through Router2
ip route 192.168.2.0 255.255.255.0 10.10.0.2

! Router2: reach subnet 1 through Router1
ip route 192.168.1.0 255.255.255.0 10.10.0.1
```

After addressing and enabling all interfaces, verify with:

```cisco
show ip interface brief
show ip route
ping 10.10.0.2
```

Then test PC1-to-PC2 communication in both directions.

On a serial connection, the DCE end supplies timing. If Packet Tracer does not provide it automatically, configure a clock rate on that interface before enabling it:

```cisco
interface serial 0/0/0
 clock rate 64000
 no shutdown
```

Only the DCE end accepts `clock rate`, and actual interface names depend on the installed router module.

### Routing tables

A routing table lists known destination networks and how to reach them. An entry normally contains a destination prefix, next hop or exit interface, route source, and metric. Routers learn **connected routes** automatically from active configured interfaces. An administrator adds **static routes** manually, while dynamic routing protocols can exchange routes automatically.

For each packet, a router selects the most specific matching prefix, known as **longest-prefix match**. If no route matches and there is no default route, the packet is dropped. Return routes are essential: successful two-way communication requires a valid path in both directions.

## Exercise 7 — Two complete routed LANs

### Objective

Extend Exercise 6 by placing switches and multiple end devices on both LANs. This combines local Layer 2 switching with Layer 3 routing across the transit network.

### Addressing plan

| Segment | Gateway/router | End devices |
|---|---|---|
| Subnet 1: `192.168.1.0/24` | Router1: `192.168.1.1` | PC1–PC5: `192.168.1.2–192.168.1.6` |
| Transit: `10.10.0.0/30` | Router1: `10.10.0.1`; Router2: `10.10.0.2` | No end hosts |
| Subnet 2: `192.168.2.0/24` | Router2: `192.168.2.1` | Laptop0 and PC6–PC8: addresses from `192.168.2.2` upward |

### Construction steps

1. Build both switched LANs and verify local communication first.
2. Configure each router's LAN interface and the hosts' default gateways.
3. Configure and enable the `10.10.0.0/30` inter-router connection.
4. Add the same two static routes used in Exercise 6.
5. Inspect both routing tables and test communication between several host pairs in both directions.

This exercise reinforces a useful troubleshooting order: verify the physical link, local addressing, gateway reachability, transit link, routes, and return path before testing the complete end-to-end connection.

## Exercise 8 — Three routed LANs

### Objective

Connect three differently sized LANs through three routers. Every device must reach every other subnet, which requires correct VLSM boundaries and complete routes in both directions.

### Addressing plan

| Segment | Network and range | Router/gateway | End devices |
|---|---|---|---|
| Subnet 1 | `192.168.1.192/26`; hosts `.193–.254`; broadcast `.255` | Router1: `192.168.1.193` | PC1–PC5: `192.168.1.194–192.168.1.198` |
| R1–R2 transit | `10.10.0.0/30`; hosts `.1–.2`; broadcast `.3` | R1: `10.10.0.1`; R2: `10.10.0.2` | — |
| Subnet 2 | `192.168.2.0/24`; hosts `.1–.254`; broadcast `.255` | Router2: `192.168.2.1` | Laptop1 and PC6–PC8: addresses from `192.168.2.2` upward |
| R2–R3 transit | `10.10.1.0/30`; hosts `.1–.2`; broadcast `.3` | R2: `10.10.1.1`; R3: `10.10.1.2` | — |
| Subnet 3 | `192.168.3.160/28`; hosts `.161–.174`; broadcast `.175` | Router3: `192.168.3.161` | PC9–PC11: `192.168.3.162–192.168.3.164` |

### Static route plan

```cisco
! Router1
ip route 192.168.2.0 255.255.255.0 10.10.0.2
ip route 192.168.3.160 255.255.255.240 10.10.0.2

! Router2
ip route 192.168.1.192 255.255.255.192 10.10.0.1
ip route 192.168.3.160 255.255.255.240 10.10.1.2

! Router3
ip route 192.168.1.192 255.255.255.192 10.10.1.1
ip route 192.168.2.0 255.255.255.0 10.10.1.1
```

### Construction and verification

1. Build and test each LAN independently.
2. Configure every LAN gateway and every end device's address and mask.
3. Configure both `/30` transit links and enable all router interfaces.
4. Add routes for every non-directly-connected LAN.
5. Use `show ip route` on every router. The routing table should contain connected routes for local networks and static routes for remote networks.
6. Test same-LAN communication, communication between adjacent LANs, and communication from Subnet 1 to Subnet 3 in both directions.
7. Use `traceroute` or `tracert` to confirm that traffic between the outer LANs passes through Router2.

This architecture demonstrates VLSM: `/26`, `/24`, `/28`, and `/30` networks coexist, each sized for a different requirement. It also demonstrates multi-hop routing, because Router1 and Router3 reach one another's LAN through Router2.

## Packet forwarding from end to end

When a host sends data to a remote subnet:

1. The host compares the destination with its own network using the subnet mask.
2. It recognizes that the destination is remote and uses ARP to learn the default gateway's MAC address.
3. It sends an Ethernet frame to the gateway. The frame contains the gateway's destination MAC, while the IP packet retains the final destination IP.
4. The router removes the incoming Layer 2 frame, decreases the IP TTL, consults its routing table, and creates a new frame for the next link.
5. Every router repeats this process until the packet reaches the destination LAN.
6. The reply follows its own routing decision, so a correct return path is required.

MAC addresses change at each routed hop; the source and destination IP addresses normally remain end-to-end.

## Verification and troubleshooting

A systematic approach makes faults easier to isolate:

1. Check that cables and interface indicators are up.
2. Confirm every address, mask, and default gateway.
3. Make sure no host address is a network or broadcast address and that addresses are not duplicated.
4. Ping the local host address, another local host, and then the default gateway.
5. Test the router-to-router link.
6. Inspect routing tables and verify a route in both directions.
7. Test DNS separately from IP connectivity: ping the server address before testing its hostname.
8. Verify that the expected service is enabled and listening on the expected port.
9. Use Packet Tracer Simulation mode to identify where ARP, ICMP, DNS, TCP, or service traffic stops.

Useful Cisco IOS commands include:

```cisco
show ip interface brief
show interfaces
show ip route
show arp
show mac address-table
ping <destination>
traceroute <destination>
show running-config
```

Useful Linux commands for the same ideas include:

```bash
ip address                 # Show interface addresses
ip link                    # Show link state
ip route                   # Show the routing table and default route
ip neigh                   # Show the ARP/neighbor table
ping <host>                # Test IP reachability and latency
traceroute <host>          # Display the routed path
ss -tulpen                 # Show listening TCP/UDP sockets
dig <name>                 # Query DNS records
curl -I https://<host>     # Test an HTTP(S) endpoint
```

## Main lessons

The project shows that successful communication depends on every layer working together. A cable provides the physical path; Ethernet and switches deliver frames locally; IPv4 addresses, masks, gateways, and routers connect separate networks; TCP or UDP delivers data to the correct port; and application protocols provide services useful to users.

The most important practical habits are to calculate subnet boundaries carefully, use unique valid host addresses, configure the correct gateway, enable router interfaces, provide routes in both directions, restrict servers to their intended services, and test one layer at a time.
