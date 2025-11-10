# d3ep0ps Networking Cheatsheet: Subnetting & Commands

This cheatsheet provides a quick reference for CIDR to subnet mask conversions, the number of usable IPs per subnet for both IPv4 and IPv6, and essential networking commands for Linux and FreeBSD.

---

## 🌐 IPv4 Subnetting Reference

Learn to quickly translate CIDR notation to dotted decimal masks and understand the host capacity of each subnet.

| CIDR | Subnet Mask         | Total IPs (Hosts) | Usable IPs (Hosts) |
| :--- | :------------------ | :---------------- | :----------------- |
| `/16`| `255.255.0.0`       | 65,536            | 65,534             |
| `/22`| `255.255.252.0`     | 1,024             | 1,022              |
| `/24`| `255.255.255.0`     | 256               | 254                |
| `/25`| `255.255.255.128`   | 128               | 126                |
| `/26`| `255.255.255.192`   | 64                | 62                 |
| `/27`| `255.255.255.224`   | 32                | 30                 |
| `/28`| `255.255.255.240`   | 16                | 14                 |
| `/29`| `255.255.255.248`   | 8                 | 6                  |
| `/30`| `255.255.255.252`   | 4                 | 2                  |
| `/31`| `255.255.255.254`   | 2                 | 2 (Point-to-point) |
| `/32`| `255.255.255.255`   | 1                 | 1 (Single Host)    |

*Note: For IPv4, "Usable IPs" excludes the network address and broadcast address, except for /31 (point-to-point) and /32 (single host) where all IPs are usable as endpoints.*

---

## 🌐 IPv6 Subnetting Reference

IPv6 host counts are vastly larger. Subnetting primarily impacts the routing prefix length.

| CIDR | Total IPs (Hosts)         | Usable IPs (Hosts) |
| :--- | :------------------------ | :----------------- |
| `/64`| 18,446,744,073,709,551,616 | Same (no broadcast) |
| `/127`| 2                        | 2 (Point-to-point) |
| `/128`| 1                        | 1 (Single Host)    |

*Note: In IPv6, there is no traditional broadcast address, so typically all addresses within a subnet are usable. The `/64` is the standard subnet size for LANs. Other CIDRs like `/48` or `/56` are common for routing prefixes given to organizations, not for host allocation within a LAN segment.*

---

## 🔒 Private & Special Use IP Ranges

| Concept | Standard | CIDR Range | Common Use |
| :--- | :--- | :--- | :--- |
| **IPv4 Private** | RFC 1918 | `10.0.0.0/8` | Large enterprise networks |
| **IPv4 Private** | RFC 1918 | `172.16.0.0/12` | Datacenters, medium networks |
| **IPv4 Private** | RFC 1918 | `192.168.0.0/16` | Home networks, small businesses |
| **IPv4 Link-Local** | RFC 3927 | `169.254.0.0/16` | DHCP failure fallback (APIPA) |
| **IPv6 ULA** | RFC 4193 | `fd00::/8` | Private/Lab IPv6 networks (non-routable on global Internet) |
| **IPv6 Link-Local**| RFC 4291 | `fe80::/10` | Local neighbor discovery, essential for IPv6 operation |
| **IPv4 Loopback** | RFC 6890 | `127.0.0.0/8` | Localhost address |
| **IPv6 Loopback** | RFC 6890 | `::1/128` | Localhost address |

---

## 🐧 Linux (`iproute2`) Commands

Essential commands for managing network interfaces and routing on modern Linux systems.

| Task | Command | Description |
| :--- | :--- | :--- |
| **Show All Interfaces & IPs** | `ip a` (`ip addr show`) | Displays comprehensive information about all network interfaces, including IP addresses (IPv4 & IPv6), MAC addresses, and state. |
| **Show Routing Table** | `ip r` (`ip route show`) | Shows the kernel's IP routing table, including default routes and specific network routes. |
| **Add Temporary IPv4 Address** | `sudo ip addr add 10.0.2.10/24 dev eth0` | Adds `10.0.2.10` with a `/24` prefix to the `eth0` interface. Lost on reboot. |
| **Add Temporary IPv6 Address** | `sudo ip -6 addr add fd00:2::10/64 dev eth0` | Adds `fd00:2::10` with a `/64` prefix to the `eth0` interface. Lost on reboot. |
| **Add Temporary IPv4 Default Gateway** | `sudo ip route add default via 10.0.2.1` | Sets `10.0.2.1` as the default gateway for IPv4 traffic. Lost on reboot. |
| **Add Temporary IPv6 Default Gateway** | `sudo ip -6 route add default via fd00:2::1` | Sets `fd00:2::1` as the default gateway for IPv6 traffic. Lost on reboot. |
| **Bring Interface Up** | `sudo ip link set eth0 up` | Activates the `eth0` interface. |
| **Bring Interface Down** | `sudo ip link set eth0 down` | Deactivates the `eth0` interface. |
| **Show ARP Cache** | `ip n` (`ip neigh show`) | Displays the ARP cache (IPv4) and Neighbor Cache (IPv6). |
| **Ping Host** | `ping <IP_or_Hostname>` | Tests network connectivity to an IPv4 host. |
| **Ping6 Host** | `ping6 <IPv6_Address>` | Tests network connectivity to an IPv6 host. |
| **Resolve Hostname** | `dig <hostname>` | Queries DNS for host information. |

---

##  FreeBSD (`ifconfig` / `route`) Commands

The classic, stable BSD toolset for network configuration.

| Task | Command | Description |
| :--- | :--- | :--- |
| **Show All Interfaces & IPs** | `ifconfig` | Displays comprehensive information about all network interfaces, including IP addresses (IPv4 & IPv6), MAC addresses, and state. |
| **Show Routing Table** | `netstat -rn` | Shows the kernel's IP routing table, including default routes and specific network routes. |
| **Add Temporary IPv4 Address** | `sudo ifconfig em0 inet 10.0.2.11 netmask 255.255.255.0 up` | Assigns `10.0.2.11` with the given netmask to `em0` and brings it up. Lost on reboot. |
| **Add Temporary IPv6 Address** | `sudo ifconfig em0 inet6 fd00:2::11 prefixlen 64` | Assigns `fd00:2::11` with a `/64` prefix to `em0`. Lost on reboot. |
| **Add Temporary IPv4 Default Gateway** | `sudo route add default 10.0.2.1` | Sets `10.0.2.1` as the default gateway for IPv4 traffic. Lost on reboot. |
| **Add Temporary IPv6 Default Gateway** | `sudo route add -inet6 default fd00:2::1` | Sets `fd00:2::1` as the default gateway for IPv6 traffic. Lost on reboot. |
| **Bring Interface Up** | `sudo ifconfig em0 up` | Activates the `em0` interface. |
| **Bring Interface Down** | `sudo ifconfig em0 down` | Deactivates the `em0` interface. |
| **Show ARP Cache** | `arp -a` | Displays the ARP cache. |
| **Ping Host** | `ping <IP_or_Hostname>` | Tests network connectivity to an IPv4 host. |
| **Ping6 Host** | `ping6 <IPv6_Address>` | Tests network connectivity to an IPv6 host. |
| **Resolve Hostname** | `host <hostname>` or `dig <hostname>` | Queries DNS for host information. |

---

## ⚙️ Persistent Configuration Files

Where to make networking changes permanent on different systems.

| System | Primary File(s) | How to Apply |
| :--- | :--- | :--- |
| **FreeBSD** | `/etc/rc.conf` | `sudo service netif restart && sudo service routing restart` |
| **Ubuntu (Modern)**| `/etc/netplan/*.yaml` | `sudo netplan apply` |
| **RHEL / Fedora** | `nmcli` (commands) | `sudo nmcli con up <con-name>` (where `<con-name>` is your connection profile) |
| **Debian (Legacy)** | `/etc/network/interfaces` | `sudo systemctl restart networking` |