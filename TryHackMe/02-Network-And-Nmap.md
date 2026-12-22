# Room: Intro to LAN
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
```[cite: 7, 8, 9, 10]
