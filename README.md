# Wireshark Packet Analysis (to be continued)

Two parts so far, captured on different days and networks: ARP, then IPv4 headers.

## Part 1: ARP
I captured live Wi-Fi traffic and filtered it with `arp` to see how devices match IP addresses to MAC addresses.

| Device | IP | MAC |
|---|---|---|
| My PC | 192.168.0.27 | a4:42:3b:86:9f:11 |
| Gateway | 192.168.0.1 | 1c:ef:03:54:b2:60 |
| Another device | 192.168.0.28 | 4e:54:5e:b5:25:22 |

### 1. Apply the filter
![ARP filter](01-arp-filter.png)

### 2. The gateway asks for my PC
The gateway asks "Who has 192.168.0.27?" about every 22 to 24 seconds, and my PC replies with its MAC address.

![Gateway ARP](02-gateway-arp.png)

### 3. Broadcast and unicast requests
My PC broadcasts requests for 192.168.0.2 about once a second, with no reply shown. It also broadcasts for 192.168.0.28, which replies.

![More ARP traffic](03-more-arp-traffic.png)

### 4. Inside an ARP request
Opcode 1 means request. This one was sent directly to my PC (unicast). The target MAC field is all zeros.

![Frame details](04-arp-frame-details.png)

### What I learned
- ARP requests are often broadcast, but can also be unicast. Replies go back to the sender.
- The 802.1Q tag has VLAN ID 0, which means it carries priority only, not a VLAN.

## Part 2: IP headers
### 1. My network settings
PC: 192.168.1.54/24, gateway: 192.168.1.1

![ipconfig](05-ipconfig.png)

### 2. IPv4 header (ping to the gateway)
![IPv4 header](06-ipv4-header.png)

| Field | Value |
|---|---|
| Version | 4 |
| Header length | 20 bytes |
| Total length | 60 bytes |
| Flags / fragment offset | 0 / 0 (not fragmented) |
| TTL | 128 |
| Protocol | 1 (ICMP) |
| Source | 192.168.1.54 |
| Destination | 192.168.1.1 |

### What I learned
- The 74-byte frame is a 14-byte Ethernet header plus the 60-byte IP packet.
- The checksum shows 0x0000, most likely because the network card fills it in after capture (checksum offload).

## To be continued
- IPv6 ping capture
- IPv6 header compared with IPv4
