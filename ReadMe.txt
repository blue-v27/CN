## Network Topology
The setup consists of three virtual machines:

- *R1* – Router (dual-stack IPv4/IPv6)
- *PC1* – Client in LAN 1
- *PC2* – Client in LAN 2

R1 connects both LANs and provides IPv4 routing with NAT and IPv6 routing using SLAAC.
All virtual machines are connected using the same VirtualBox NAT Network.

---

## Migration Strategy
The migration strategy used is *dual stack*.

In this approach:
- IPv4 and IPv6 are enabled at the same time
- Existing IPv4 communication is functional
- IPv6 connectivity is gradually introduced

This method allows a smooth transition from IPv4 to IPv6 without service interruption.

---

## IPv4 Configuration
- IPv4 addresses are configured statically
- IPv4 forwarding is enabled on the router
- NAT is configured on R1 to allow LAN clients to access external networks

IPv4 is maintained to ensure compatibility with IPv4-only systems.

---

## IPv6 Configuration
- IPv6 is enabled on all router interfaces
- IPv6 forwarding is enabled on R1
- Clients receive IPv6 addresses automatically using *SLAAC*
- Router Advertisements are provided using dnsmasq