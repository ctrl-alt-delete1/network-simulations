# Network Simulations (Cisco Packet Tracer)

A small office LAN built and tested in Cisco Packet Tracer: a router, a switch, two PCs, a server and a printer, with static addressing, DHCP and DNS.

## Files

| File | Description |
|------|-------------|
| `office-network.pkt` | The Packet Tracer simulation (open with Cisco Packet Tracer) |
| `topology.png` | Screenshot of the network topology |
| `configs/router0.txt` | Router0 interface configuration |
| `configs/server_and_printer.txt` | Server0 static IP, DHCP and DNS services, Printer0 static IP, PC settings |

## Topology

A star layout, with every device connected to a single switch:

```
              Router0 (Cisco 1941)
                    |
PC0 ------------ Switch0 (2960-24TT) ------------ PC1
                  /          \
             Server0        Printer0
```

| Device | Model | Role |
|--------|-------|------|
| Router0 | Cisco 1941 | Default gateway for the LAN |
| Switch0 | Cisco 2960-24TT | Connects all devices |
| PC0, PC1 | PC-PT | Client computers |
| Server0 | Server-PT | Provides DHCP and DNS |
| Printer0 | Printer-PT | Network printer with a static IP |

## IP addressing

Network: `192.168.10.0/24`

| Device | Address | Method |
|--------|---------|--------|
| Router0 (g0/0) | 192.168.10.1 | Static (gateway) |
| Server0 | 192.168.10.10 | Static (DNS server) |
| Printer0 | 192.168.10.11 | Static |
| PC0, PC1 | Assigned by Server0 | DHCP |

## Skills practised
- Building and cabling a small LAN in Packet Tracer
- Cisco IOS CLI: interface addressing and saving the configuration
- Static IP configuration for servers and printers
- Configuring and testing DHCP and DNS services
- Verifying connectivity with ping

## How to use
1. Install [Cisco Packet Tracer](https://www.netacad.com/cisco-packet-tracer) (free with a Cisco Networking Academy account).
2. Open `office-network.pkt`.
3. To rebuild a device by hand, copy the matching file from `configs/` into the device's CLI or settings.

## Notes
- IP ranges are private addresses (RFC 1918) used for lab purposes only.
