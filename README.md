# Packet Sniffer (C, AF_PACKET raw sockets)

A small Linux/WSL networking project to capture packets from an interface and decode headers:
- Ethernet (src/dst MAC, EtherType)
- IPv4 (src/dst IP, protocol)
- TCP/UDP (src/dst ports)