# Day 01 – Computer Networking Fundamentals

**Date:** 28 December 2026
**Learning Area:** Networking Fundamentals

## 1. What is a Computer Network?

A computer network is a group of two or more devices connected to share information and resources.

Networks exist to make communication and resource sharing easier. They allow computers to exchange files, access the internet, share printers and communicate with other devices.

## 2. How Do Two Computers Communicate?

Two computers communicate by sending and receiving data over a network.

For communication to happen:

1. Both computers must have a network connection.
2. Each computer needs a valid IP configuration.
3. The sending computer prepares data and sends it through the network.
4. Network devices help deliver the data to the destination.
5. The receiving computer processes the data and sends a response when required.

For example, two computers connected to the same switch can communicate using their IP addresses.

## 3. Difference Between LAN and WAN

**LAN (Local Area Network):** Connects devices within a small geographical area, such as a home, office or school.

**WAN (Wide Area Network):** Connects networks over large geographical areas, such as different cities or countries.

| LAN                                 | WAN                                                                 |
| ----------------------------------- | ------------------------------------------------------------------- |
| Covers a small area                 | Covers a large area                                                 |
| Usually managed by one organisation | May involve multiple organisations and service providers            |
| Commonly uses Ethernet and Wi-Fi    | Uses technologies such as fibre, leased lines and cellular networks |
| Example: School computer laboratory | Example: The internet                                               |

## 4. How Does a Switch Forward Ethernet Frames?

A switch connects devices within a local area network.

It uses MAC addresses to forward Ethernet frames.

The process:

1. A switch receives an Ethernet frame.
2. It checks the source MAC address and learns which port that device is connected to.
3. It checks the destination MAC address.
4. It looks for the destination address in its MAC address table.
5. If the address is known, it forwards the frame through the correct port.
6. If the address is unknown, it floods the frame through the other ports in the same VLAN.

## 5. How Does a Router Forward Packets Between Networks?

A router connects different IP networks.

It uses IP addresses and a routing table to determine where packets should go.

The process:

1. The router receives an IP packet.
2. It checks the destination IP address.
3. It examines its routing table.
4. It selects the best available route.
5. It forwards the packet through the appropriate interface towards the destination.

For example, a home router forwards traffic between a local network and the internet.

## 6. Purpose of a Network Interface Card (NIC)

A Network Interface Card (NIC) allows a computer to connect to a network.

It can be wired or wireless.

- Ethernet NIC: Uses a network cable.
- Wireless NIC: Connects through Wi-Fi.

A NIC sends and receives network data. It also has a MAC address associated with its network interface.

## 7. Types of Network Cables

**Twisted-Pair Cable**

Contains pairs of copper wires twisted together. It is commonly used in Ethernet networks.

Examples:

- Cat5e
- Cat6
- Cat6a

**Coaxial Cable**

Contains a central copper conductor surrounded by insulation and shielding. It is used in some broadband and telecommunications systems.

**Fibre-Optic Cable**

Uses light to transmit data. It supports high speeds and long-distance communication.

## 8. Difference Between an Access Point and a Router

**Router:** Connects different networks and forwards packets between them.

**Access Point (AP):** Allows wireless devices to connect to a network through Wi-Fi.

| Router                               | Access Point                            |
| ------------------------------------ | --------------------------------------- |
| Connects different networks          | Provides wireless network access        |
| Uses IP addresses to forward packets | Bridges wireless devices to a network   |
| Can provide DHCP and NAT services    | Usually does not perform routing itself |
| Connects the LAN to other networks   | Connects Wi-Fi devices to the LAN       |

## 9. What Does a Server Do?

A server is a computer or software system that provides services or resources to other devices called clients.

Examples include:

- **File server:** Stores and shares files.
- **Web server:** Hosts websites.
- **Database server:** Stores and manages data.
- **Mail server:** Handles email communication.
- **Print server:** Manages shared printers.

## 10. Basic Network Topology

A star topology is a common arrangement in which computers connect to a central switch.

The switch allows the connected computers to communicate.

```text
           Computer 1
               |
               |
Computer 2 — Switch — Computer 3
               |
               |
           Computer 4
```

In this topology, the switch is the central connection point.

If one computer's cable fails, the other computers can continue communicating. However, if the central switch fails, communication between the connected devices is disrupted.

