# 02 Room: Intro to LAN
**Path:** Pre Security | **Platform:** TryHackMe

## TL;DR (Key Takeaways)
* LAN topologies (Star, Bus, Ring) decide how devices connect, affecting reliability, cost, bottleneck, and troubleshooting.
* Subnetting breaks one big network into small logical sub-networks using a Subnet Mask (Network part + Host part), while Default Gateway connects to a different network.
* ARP maps IP addresses to MAC addresses using ARP Request/Reply and saves results in ARP Cache.
* DHCP auto-assigns IP addresses to new devices using the 4-step DORA process (Discover, Offer, Request, ACK).

## Useful Commands / Key Terms

| Term | Purpose / Role |
| :--- | :--- |
| **Star Topology** | Connects all devices through a central Switch/Hub; reliable and scalable but expensive. |
| **Bus Topology** | Single backbone cable connects all devices; less costly but faces bottlenecks. |
| **Ring Topology** | Devices connected in a loop with one-direction data flow; easier troubleshooting. |
| **Subnetting** | Breaking one big network into small logical sub-networks using a subnet mask. |
| **Subnet Mask** | Divides IP address into two parts: Network part and Host part. |
| **Default Gateway** | Path to go on a different network (e.g., router IP). |
| **ARP** | Address Resolution Protocol — maps IP address to MAC address (physical hardware address). |
| **ARP Cache** | Stores MAC addresses to reduce multiple ARP requests. |
| **DHCP** | Dynamic Host Configuration Protocol — auto-assigns IP address to a new device. |
| **DORA Process** | 4-step DHCP process: Discover, Offer, Request, and ACK. |

<details>
<summary><b>Click to expand: Full Detailed Notes</b></summary>

### 1. LAN Topologies & Devices

1. **Star Topology:** In this topology, all devices are connected through a central Switch/Hub. It is very reliable & scalable, but it is very expensive & if any one central device fails then other devices also fail.
2. **Bus Topology:** This topology is less costly than Star & it has one single backbone cable which connects through all devices, but when high traffic is on the single cable it has a bottleneck (jammed) & if the cable is broken the whole network is downed.
3. **Ring Topology:** In this topology, all devices are connected in a loop & data flows in one direction. Because of this, Ring has less bottleneck & is easier to troubleshoot (root cause finding & solving), but when any one link of Ring breaks, then the whole network is down.

### 2. Subnetting

* **Subnetting:** One big network which is broken into small logical sub-networks using a Subnet Mask.
* **Subnet Mask:** Used to divide IP address into two parts:
  1. **Network part:** (e.g., colony or office network)
  2. **Host part:** (e.g., PC or phone)
* **Default Gateway:** It is the path to go on a different network (e.g., router IP).

### 3. ARP (Address Resolution Protocol)

Which maps IP address to MAC address (physical hardware address).

* **The process of ARP:**
  * **ARP Request:** Asks all devices which are connected to the device network ("What's the MAC of this IP?").
  * **ARP Reply:** The specific device of the IP sends the MAC address.
* For reducing the process of multiple times asking ARP request, the devices store MAC address in **ARP Cache**.

### 4. DHCP (Dynamic Host Configuration Protocol)

DHCP is used to auto-assign IP address to a new device.

* **DORA process (4 steps):**
  1. **DHCP Discover:** New device broadcasts (sends request to all devices) to find DHCP server.
  2. **DHCP Offer:** Server offers available IP address to device.
  3. **DHCP Request:** The new device confirms, accepts or rejects the new IP.
  4. **DHCP ACK:** Server provides a final approval & device starts the usage of new IP.

</details>

------------------------------------------------------

# 03 Room: OSI Model
**Path:** Pre Security | **Platform:** TryHackMe

## TL;DR (Key Takeaways)
* OSI Model (Open Systems Interconnection) is a 7-layer networking rulebook that dictates how networked devices send, receive, and interpret data.
* Encapsulation is the process of adding information to data at each layer as it travels through the OSI model.
* Layers 1–4 handle physical signals, MAC/IP addressing, routing (OSPF, RIP), and data delivery via TCP (reliable) or UDP (faster).
* Layers 5–7 manage sessions with checkpoints, data translation/encryption (like HTTPS), and user-facing apps/GUIs (web browsers, emails).

## Useful Commands / Key Terms

| Term | Purpose / Role |
| :--- | :--- |
| **OSI Model** | Open Systems Interconnection — 7-layer networking framework (rulebook). |
| **Encapsulation** | Adding a piece of information to data at each layer of the OSI model. |
| **NIC** | Network Interface Card — comes with a unique MAC address to identify exact receiver device. |
| **OSPF / RIP** | Routing protocols that pick the shortest, most reliable, and fastest path. |
| **TCP** | Transmission Control Protocol — reliable, uses synchronization and error checking (slower). |
| **UDP** | User Datagram Protocol — faster, no guarantee/error checking (e.g., video streaming). |
| **Checkpoints** | Used in Session layer to resume paused/interrupted data from the last checkpoint. |
| **GUI** | Graphical User Interface — used by apps at the Application layer to interact with network data. |

<details>
<summary><b>Click to expand: Full Detailed Notes</b></summary>

### OSI Model (Open Systems Interconnection)

It is a networking framework (rulebook) which dictates how all networked devices will send, receive & interpret data.

* **Encapsulation:** When data travels through each layer of the OSI model, the piece of information is added to this data; the process is called encapsulation.

### 7 Layers of OSI Model

```mermaid
flowchart TD
    L7["7. Application (Web browsers, Emails, GUIs)"]
    L6["6. Presentation (Translation, Encryption - HTTPS)"]
    L5["5. Session (Connections & Checkpoints)"]
    L4["4. Transport (TCP - Reliable / UDP - Fast)"]
    L3["3. Network (IP Addresses, Routers, OSPF/RIP)"]
    L2["2. Data Link (MAC Address, NIC)"]
    L1["1. Physical (Ethernet Cables, 0s & 1s)"]

    L7 --> L6 --> L5 --> L4 --> L3 --> L2 --> L1
```

1. **Physical:** This layer refers to physical components (e.g., Ethernet cables) that transmit data as electrical signals in binary form (0's and 1's).
2. **Data Link:** This layer receives a packet from the network layer (including IP) & adds the physical MAC address of the receiver device using NIC (Network Interface Card), which comes with a unique MAC address to identify the exact receiver device.
3. **Network:** This layer determines the optimal (best) path (routing) to deliver packets (data) across networks using IP addresses & routers.
   * Protocols like **OSPF** (Open Shortest Path First) & **RIP** (Routing Information Protocol) pick the shortest, most reliable, & fastest path (e.g., fiber is faster than copper).
4. **Transport:** Handles data delivery using:
   * **TCP (Transmission Control Protocol):** It is reliable, uses synchronization (between transmitter & receiver), error checking, & is slower (e.g., emails, downloads).
   * **UDP (User Datagram Protocol):** It is faster, no guarantee/error checking (e.g., video streaming).
5. **Session:** This layer creates, maintains & closes unique connections (sessions) between computers, & uses checkpoints so only lost/newest data needs to be resent (e.g., resuming a paused/interrupted download from the last checkpoint instead of 0%).
6. **Presentation:** This layer acts as a translator & handles data standardization so different apps can understand the same data. It also handles encryption (like HTTPS) (e.g., an email sent from Outlook displays properly in Gmail, & HTTPS encrypts data on secure websites).
7. **Application:** This layer is the application like GUI (Graphical User Interface) (mobile apps) & protocols to interact with network data (e.g., web browsers, emails).

</details>

---------

# Room 4: Packets & Frames
**Path:** Pre Security | **Platform:** TryHackMe

## TL;DR (Key Takeaways)
* Packets (Layer 3, IP headers) and Frames (Layer 2, MAC addresses) are small pieces of data that combine to form a larger message.
* IP Packet Headers include TTL (sets a timer so lost packets expire), Checksum (checks if data is damaged/changed), and Source/Destination IP.
* TCP is reliable and uses a Three-Way Handshake (`SYN → SYN/ACK → ACK`, closes with `FIN`/`RST`), while UDP is fast with no handshake—best for live video streaming and voice calls.
* Ports (`0–65535`) act as virtual doors routing data to the right app (`0–1024` are common ones like FTP `21`, SSH `22`, HTTP `80`, HTTPS `443`, SMB `445`, RDP `3389`).

## Useful Commands / Key Terms

| Term / Port | Purpose / Role |
| :--- | :--- |
| **Packet** | Small piece of data from Layer 3 (Network layer) containing IP header. |
| **Frame** | Used at Layer 2 (Data Link); encapsulates packet and adds MAC address. |
| **TTL (Time to Live)** | Sets a timer so lost packets expire. |
| **Checksum** | Mathematical calculation to check if data is damaged or changed. |
| **TCP** | Reliable; connects via Three-Way Handshake (`SYN → SYN/ACK → ACK`), closes with `FIN` or `RST`. |
| **UDP** | Fast; sends data quickly without handshake (live video streaming, voice calls). |
| **Ports (`0–65535`)** | Virtual doors sending data to the right app (`0–1024` are standard/common). |
| **Common Ports** | FTP (`21`), SSH (`22`), HTTP (`80`), HTTPS (`443`), SMB (`445`), RDP (`3389`). |
| **Non-standard Ports** | Add a colon (`:`) followed by the port number (e.g., `:8080`) to connect. |

<details>
<summary><b>Click to expand: Full Detailed Notes</b></summary>

### 1. Packets & Frames

Are small pieces of data that, when forming together, make a large piece of information/message.

* **Packet:** Is a piece of data from Layer 3 (Network layer) of OSI model containing info such as IP header.
* **Frames:** Is used at Layer 2 (Data Link) which encapsulates packet & adds additional info such as MAC address.

### 2. IP Packet Headers

* **TTL (Time to Live):** Sets a timer so lost packets expire.
* **Checksum:** Is a mathematical calculation which checks the recommended output. It checks if the data is damaged or changed.
* **Source / Destination IP:** Shows who sent data & where it is going.

### 3. TCP (Transmission Control Protocol)

```text
+-----------------------------------+-----------------------------------+
|       TCP/IP Model (4 Layers)     |        OSI Model (7 Layers)       |
+-----------------------------------+-----------------------------------+
|                                   |  7. Application                   |
|   Application Layer               |  6. Presentation                  |
|   (3 OSI layers combined)         |  5. Session                       |
+-----------------------------------+-----------------------------------+
|   Transport Layer                 |  4. Transport                     |
|   (1 OSI layer - Same)            |     (TCP / UDP)                   |
+-----------------------------------+-----------------------------------+
|   Internet Layer                  |  3. Network                       |
|   (1 OSI layer - Renamed)         |     (IP Address & Routing)        |
+-----------------------------------+-----------------------------------+
|   Network Interface Layer         |  2. Data Link (MAC / Frames)      |
|   (2 OSI layers combined)         |  1. Physical (Cables / Wi-Fi)     |
+-----------------------------------+-----------------------------------+
```
Is reliable. TCP connects first using a Three-Way Handshake (`SYN → SYN/ACK → ACK`) to make sure all data arrives safely and in order, then closes with `FIN` or `RST`.

### 4. UDP (User Datagram Protocol)

Is fast — sends data quickly without a handshake or checking if it arrived. Best for live video streaming & voice calls.

### 5. Ports (0–65535)

Virtual doors on a device that send data to the right app. Ports `0–1024` are the standard/common ones.

### 6. Common Ports

* **FTP (`21`):** File Transfer Protocol — for files.
* **SSH (`22`):** Secure Shell — for secure login.
* **HTTP (`80`):** For websites.
* **HTTPS (`443`):** For secure websites.
* **SMB (`445`):** Server Message Block — for file/printer sharing.
* **RDP (`3389`):** Remote Desktop Protocol — for remote desktop.

### 7. Non-standard Ports

If a service runs on a different port than its default (like a website on port `8080`), must add a colon (`:`) followed by the port to connect.

</details>

---------

# Room 5: Extending Your Network
**Path:** Pre Security | **Platform:** TryHackMe

## TL;DR (Key Takeaways)
* Port Forwarding connects internal applications and services to the internet (e.g., via a router).
* Firewalls (Layers 3 & 4) control network traffic—either Stateful (smart, checks whole connection) or Stateless (fast, checks one packet using fixed rules)—and come in Hardware or Software forms.
* VPNs safely connect devices across private networks over the internet via an encrypted tunnel (using PPP, PPTP, or IPSec) for privacy, anonymity, and remote access.
* Routers (Layer 3) connect different networks via routing, Switches connect multiple devices (Layer 2 via MAC, Layer 3 via IP), and VLANs virtually split a physical switch to improve security through network segregation.

## Useful Commands / Key Terms

| Term | Purpose / Role |
| :--- | :--- |
| **Port Forwarding** | Connects internal applications & services to the internet (e.g., router). |
| **Stateful Firewall** | Checks the whole connection; blocks entire device if something goes wrong (uses more memory/CPU). |
| **Stateless Firewall** | Checks one packet at a time using fixed rules; good for big attacks like DDoS. |
| **VPN** | Virtual Private Network — connects private networks safely over the internet using a tunnel. |
| **PPP / PPTP / IPSec** | VPN technologies handling authentication, tunneling, and encryption. |
| **Router** | Connects different networks worldwide and forwards data using routing (Layer 3). |
| **Layer 2 Switch** | Forwards frames (encapsulated IP packets) using MAC address (Data Link layer). |
| **Layer 3 Switch** | Forwards frames via MAC address and routes IP packets using IP protocol. |
| **VLAN** | Virtual Local Area Network — splits devices on the same switch into separate networks for security. |

<details>
<summary><b>Click to expand: Full Detailed Notes</b></summary>

### 1. Port Forwarding

It is an essential component used to connect applications & services to the internet (e.g., router).

* Without port forwarding, other devices & users are unable to access this website or application & the server is only accessible to their internal network.

### 2. Firewall

Is a device within a network responsible for determining what traffic is allowed to enter and exit.

* **Firewalls are in two types:**
  1. **Stateful:** It checks the whole connection & it is smart and blocks the entire device if something goes wrong, but it uses more memory/CPU.
  2. **Stateless:** It checks one packet at a time using fixed rules. It uses less memory/CPU (good for big attacks like DDoS), but it cannot handle anything outside its rules.
* **Forms of Firewalls:**
  1. **Hardware:** A physical box for big networks or our home WiFi router.
  2. **Software:** A program that runs on an OS (like Snort, Windows Defender, or Ubuntu's UFW).
* Firewalls work on **Layer 3 (Network)** & **Layer 4 (Transport)**.

### 3. VPN (Virtual Private Network)

Connects devices on different private networks safely over the internet using a private path called a tunnel.

* **Benefits:**
  1. **Connects from different locations:** Links offices in different geographical areas so employees can access shared resources like servers.
  2. **Privacy:** It encrypts our data so only senders & receivers have access to read the data; it protects you from sniffing — especially on public WiFi.
  3. **Anonymity:** Hides your traffic (search history/data) from ISP & intermediaries (data breaches). This works only when VPN doesn't log our data/history.
* **VPN Technologies:**
  1. **PPP (Point-to-Point Protocol):** Handles authentication & encryption using private key & public certificate (similar to SSH). Cannot leave a network on its own (non-routable).
  2. **PPTP (Point-to-Point Tunneling Protocol):** Allows PPP to travel outside a network. Easy to setup & widely supported, but uses weak encryption.
  3. **IPSec:** Encrypts data using the existing IP framework. Harder to setup, but offers strong encryption.

### 4. Router

Is used to connect different networks worldwide & forwards data between them using routing.

* **Routing:** The process of selecting a best path across networks based on shortest distance, reliability & faster medium (e.g., fiber vs copper).
* It operates at **Layer 3 (Network layer)** of OSI model.
* It provides a web interface or console for admins to configure rules like port forwarding & firewalling.

### 5. Switch

It is a dedicated device that connects multiple devices (8 to 64) within a network using Ethernet cables.

* **Layer 2 Switch (Data Link layer):** Forwards frames (containing encapsulated IP packets) to the specific device using its MAC address. It cannot operate at Layer 3.
* **Layer 3 Switch (Network layer + Data Link layer):** It is more advanced than Layer 2 — forwards frames using MAC address & also routes IP packets between devices/networks using IP protocol.

### 6. VLAN (Virtual Local Area Network)

Virtually splits devices connected to the same physical switch into separate networks (e.g., Sales: `192.168.1.1` & Accounting: `192.168.2.1`).

* It improves security through network segregation — both groups can access the internet, but cannot communicate with each other unless specific admin rules allow it.

</details>
