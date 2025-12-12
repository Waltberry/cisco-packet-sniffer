# Packet Sniffer (C, AF_PACKET raw sockets)

A small Linux/WSL networking project to capture packets from an interface and decode headers:
- Ethernet (src/dst MAC, EtherType)
- IPv4 (src/dst IP, protocol)
- TCP/UDP (src/dst ports)

**Approach**

* **MVP**

  * Raw socket capture (Linux): `AF_PACKET` + `SOCK_RAW`
  * Print:

    * src/dst MAC
    * EtherType
* **Next**

  * If IPv4: parse IP header (src/dst IP, protocol)
  * If TCP/UDP: parse ports
* **Keep it safe + simple**

  * No injection, no spoofing—just capture + decode
* **Validation**

  * Compare your output with `tcpdump -nn -i <iface>` for the same interface