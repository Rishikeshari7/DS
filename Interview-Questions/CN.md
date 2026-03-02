# 1. Define Network .
>> `A network is a collection of computers, servers, other devices, which enables data and resource sharing.`
>> `Its main goal is to enable communication & resource sharing`.

# 2. What are the types of Network?
>> `There are mainly 5 types of networks:`
[ `1. PAN (Personal Area Network)`: Connects devices within a small area, typically within a person's reach.(bluetooth, USB)`
[ `2. LAN (Local Area Network)` : Connects devices in a small geographical area like home, office.
[ `3. MAN (Metropolitan Area Network)`: Connects devices in a city or large campus.
[ `4. WAN (Wide Area Network)`  : Connects devices over large geographical areas, like the internet.
[ `5. GAN (Global  Area Network)`: Connects multiple LANs, MANs, and WANs across the world

# 3. What is an IPv4 & IPv6 Address?
>>  `An IPv4 address is a unique 32-bit number given to each device on a network so they can identify and communicate with each other.`
>> `An IPv6 address is a unique 128-bit number assigned to devices on a network`.

# 4. What is Node & Link & Bandwidth?
>> Node: `Any device connected to a network, such as computers, printers, or routers.`
`Node is the point of intersection in a network. It can send/receive data and information within a network.`
>> Link: `Physical or logical connection between two nodes in a network through which they can communicate.`
>> Bandwidth: `Maximum amount of data that can be transmitted over a network connection in a given time.`
[ Unit: Mbps (Megabits per second) or Gbps (Gigabits per second).`

# 5. What is Network Topology? And their types?
>> `Arrangement and layout of nodes(devices) and links(connection) in a computer network how they are connected to each other , and how data flows between them.` 
[1. Bus Topology :`All devices connected to a single cable (the bus).`
[2. Star Topology :`All devices connected to a central hub or switch.`
[3. Ring Topology :``All devices connected in a circular manner, where each device is connected to two neighbour devices.` 
[4. Mesh Topology : `Each device is connected to every other device in the network.`
[5. Tree Topology : `A combination of star and bus topologies, with groups of star networks connected to a main bus.`
[6. Hybrid Topology : `Mix of two or more topologies (like star + mesh).`


# 6. What is DHCP?
>> `DHCP (Dynamic Host Configuration Protocol) is a network protocol that automatically assigns IP addresses to devices when they connect to a network, which enables them to communicate over the network`.

# 7. What is DNS ? And How does it work?
>> `DNS (Domain Name System) is a system that translates domain names (like www.example.com) into IP addresses (like 192.168.1.1).`
[ 1. `Browser cache check — if it already knows the IP.`
[ 2. `If not found, it asks the local DNS resolver`
[ 3. `The resolver checks its cache; if not found, it queries root DNS servers.`
[ 4. `Root DNS server → gives location of the TLD (Top-Level Domain server) i server (.com, .org).`
[ 5. `TLD DNS server → gives location of the domain’s authoritative DNS server that know website's IP.`
[ 6. `Authoritative DNS server → gives the final IP address.`
[ 7. `Resolver sends the IP address back to the browser, which can then connect to the website.`


# 8. What is Router, Switch, Gateway, Hub? And Difference between them?
>> Router: `A router is a device that connects multiple networks and sends data between them by choosing the best path for transmission.`
[Connects different networks (like home network to the internet).
[Use IP addresses to forward data to the correct destination.
>> Switch: `A device that connects multiple devices within a same network and allow them to communicate.`
[Connects devices within the same network (like computers in an office).
[Use MAC addresses to forward data to the correct device.
>> Gateway: `A gateway is a device that connects two different networks, allowing them to communicate with each other.`
[Connects different networks which have different protocols.
>> Hub: `A hub is a networking device that connects multiple devices in a network and broadcasts data to all connected devices.`
[Connects devices within the same network.
[It receives data from one device and broadcasts it to all other connected devices

# 9. Explain TCP/IP Model and its layers?
>> TCP/IP (Transmission Control Protocol/Internet Protocol) :`It’s a set of rules that defines how data is sent, transmitted, and received over the Internet.`
[ TCP: Ensures reliable data transmission by breaking data into packets, sending them, and reassembling them at the destination.`
[ IP:  Decides where the data should go by handling addressing and routing, ensure packets should reach correct destination using IP addresses.`
>>`TCP ensure reliable delivery , IP ensure data reaches correct destination.`

`4 layers of TCP/IP model:`
[1. Application Layer : `Deals with user interaction (like web browsers, email , file transfer).`
[2. Transport Layer : `Manages end-to-end communication and data flow b/w devices using (TCP or UDP).`
[3. Internet Layer : `Handles addressing and routing of data packets b/w networks (IP).`
[4. Network Access Layer : `Deals with the physical transmission of data over the network (Ethernet, Wi-Fi).`

# 10. Explain OSI Model and its layers?
>> OSI (Open Systems Interconnection) Model : `Shows how the data travels from one device to another over a network.`
`7 layers of OSI model:`f
[7. Application Layer : `Directly interact with user (web browsers, email).`
[6. Presentation Layer : `Translates, encrypts, and compresses data for application layer (SSL/TLS encryption, data formatting)`
[5. Session Layer : `Manages sessions or connections between devices.`
[4. Transport Layer : `Ensures reliable data transfer between devices (TCP/UDP) `
    `(split data into smaller units if needed, pass these to the network layer, and ensure that all the pieces arrive correctly at the other end.).`
[3. Network Layer : `Manages addressing and routing of data packets (IP addresses),and decides the path for data to travel between networks (IP (Internet Protocol), routers)`
[2. Data Link Layer : `It takes raw bits from the physical layer and organizes them into frames, handles data transfer between devices on the same network, and detects or corrects errors using MAC addresses.`
[1. Physical Layer : `Deals with the physical connection between devices (cables, switches).`

# 11. What is Ping?
>>`Ping is a tool used to test whether a device or website is reachable`
>>`Also measure how long it takes for data to travel back and forth called latency.`

# 12. What is MAC Address?
>> MAC (Media Access Control) address `It a permanent unique identifier assigned to every network device (like a computer’s network card or Wi-Fi adapter.)`
[`It’s a 12-digit hexadecimal number (e.g., 00:1A:2B:3C:4D:5E).`

# 13. What is TCP and UDP Protocol?
>> TCP (Transmission Control Protocol) : `A connection-oriented protocol that ensures reliable data transmission between devices.`
[ It establishes a connection before data transfer, breaks data into packets, and ensures all packets arrive correctly.
[ It ensure data arrives in order and without loss and re-send packets if needed.
[ uses the three ways handshake model to establish the connection which makes it more reliable

>> UDP (User Datagram Protocol) : `A connectionless protocol that sends data without establishing a connection.`
[ It does not guarantee delivery, order, or error checking, making it faster but less reliable than TCP.


# 14. What is Subnet, Subnetting, Subnet Mask?
>> Subnet (Subnetwork) : `A smaller part of a larger network, created by dividing it into smaller sections..`
[ Improve network performance and security by reducing congestion and traffic.
>> Subnetting : `The process of dividing a larger network into smaller subnets.`
[ Improve performance, security, and IP management.
>> Subnet Mask : `A 32-bit number used to identify the network and host of an IP address`
[ Helps devices to determine which part of the IP address represents the network and which part represents the host (device).

```sql
For IP 192.168.1.10 with subnet mask 255.255.255.0:
Network part: 192.168.1
Host part: .10
```

# 15. What is ARP?
>> ARP (Address Resolution Protocol) : `A protocol used to map an IP address to a MAC address within a local network.`
[ When a device wants to communicate with another device on the same network, it uses ARP to find out the MAC address associated with the IP address.
[ If you know someone's IP address then ARP helps you to find their MAC address so you can send data to them.

# 16. Difference between Hub and Switch?
>>
| `Feature`         | `Hub`                                      | `Switch`                                             |
| ----------------- | ------------------------------------------ | -------------------------------------------------- |
| **Functionality** | Dumb device, forwards data to **everyone** | Intelligent, sends data **only where it’s needed** |
| **OSI Layer**     | Works at **Physical Layer (Layer 1)**      | Works at **Data Link Layer (Layer 2)**             |
| **Usage**         | Cheap but **outdated**                     | Modern & **widely used**                           |
| **Efficiency**    | Less efficient, causes network congestion  | More efficient, reduces unnecessary traffic        |


# 17. What is CDN?
>> CDN (Content Delivery Network) : `A system of distributed servers located at multiple geographical locations that work together to deliver web content (like images, videos, scripts, or web pages) to users faster and more reliably.`

[ It stores copies of content on multiple servers, so when a user requests it, the CDN delivers it from the server closest to them, reducing load times and improving performance.

# 18. What is SSL and TLS?
>> SSL (Secure Sockets Layer) and TLS (Transport Layer Security) : `Cryptographic (encryption) protocols that provide secure communication over a computer network.`
[ It ensures that sensitive information (like passwords, credit card numbers) remains private and protected from compromising or tampering. They encrypt data transmitted between a user and server.
[ TLS is the more secure and updated version of SSL.
[ Https (Hypertext Transfer Protocol Secure) uses SSL/TLS to secure data transmitted over the web.

# 19. What is a Latency and Throughput?
>> Latency : `Time taken for data to travel from the source to the destination.`
[ Lower latency means faster response times.
>> Throughput : `Amount of data transmitted over a network in a given time period.`
[ Higher throughput means more data can be sent/received quickly.