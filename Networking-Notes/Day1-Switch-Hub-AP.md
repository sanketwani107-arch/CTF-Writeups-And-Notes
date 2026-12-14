# Today : CCNA

## Networking

**1) Switch :** Switch is a device which connects multiple laptops or PCs through a communication.

**2) Hub :** Hub is a dummy device which also connects through multiple devices, but Hub has no brain so the conversation is not private between two Hub-connected devices, it flows through all devices which are connected to Hub.

- **Switch :** But Switch has a brain called as 'CAM' (Content Addressable Memory).
  CAM addresses the device (port) which tries to communicate to a different specific port.
  So, CAM addresses both addresses and they communicate safely & privately.

**3) Access Point :** It is a wireless communication between devices, but it is also like a Hub, because it also sends the message to all devices instead of a single specific device.

---

**Q. Which of the following addresses will a switch use to populate the CAM table?**  
-> Source MAC Address (Media Access Control)

---

### 3 Layers Switch Model :

**1) Layer 1 : (Physical Layer)**  
The connection between Switch to devices using Ethernet cable & electrical signals.

**2) Layer 2 : (Data Link Layer) :**  
This layer is for Switch, which uses MAC address to decide which port is that for forwarding the info.

**3) Layer 3 : (Network Layer) :**  
This layer is for IP address. When multiple devices communicate with the help of IP address they use Layer 3 of Switch.

---

**Q.2) Which of the following addresses will a switch use to make forward decisions?**  
-> Destination MAC addresses

# Day - 2 CCNA

## Switch vs Router

**1) Switch :** Switch is only Local Area Network (LAN) which only understands Layer 2 (MAC addresses).  
∴ When two or more switches connect, it creates a big Local Area Network.

**2) Router :** Router helps to connect different Local Area Networks (LANs).  
It uses Layer 3 (IP) device to which 'routes' the traffic on good destination.

---

### - DNS (Domain Name Service)
When we search a website on Google, computer needs IP address to access it.  
The DNS is used to convert the name into IP address to access the specific website.

---

### - Internet Routing :
Means, the internet is not only one router, it is the connection between all routers in the world called network.

---

### - Command Line (CLI) :

**1. `show ip route` :**  
This command is used to show 'map' (routing table) in connected networks.

**2. `show bgp ipv4 unicast` :**  
This command is used to communicate between whole routers in the world using BGP (Border Gateway Protocol) to check the destination of all routers in world.
