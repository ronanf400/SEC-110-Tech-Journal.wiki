# Network Topologies:
* Bus: Devices are connected via a single cable, Simple and cost effective, but insecure and may have performance issues
* Ring: Devices are connected on a loop where data travels one direction, Simple, but not scalable, Reduced data collisions, but still prone to performance issues
* Star: Devices all connect to a central hub, Scalable, simple troubleshooting, Central device is a point of failure
* Mesh: Devices each connect to multiple other devices, creating a web or “mesh”, Expensive + complex setup, not scalable, Very reliable, fault tolerant, good bandwidth
<img width="720" height="425" alt="image" src="https://github.com/user-attachments/assets/4b5b1f65-3071-43eb-9127-347bea21121d" />

# Devices:
* Servers: provide resources, data, programs, or services to other devices
* Hubs: a simple network device that sends incoming data to all attached devices
* Switches: connects multiple devices and direct packets to their destination device
* Routers: connect networks to each other and direct packets to their destination network
* Bridges: connect network segments to make them act as a singular network
* Access Points: allow wireless devices to connect to a wired network

# Types of Networks:
* LAN (Local Area Network): covers a small area such as a home or school
* WLAN (Wireless Local Area Network): LAN that uses WiFi instead of cables
* WAN (Wide Area Network): covers large geographical areas such as cities or countries, connecting multiple LANs
* MAN (Metropolitan Area Network): covers a city or small campus (in-between LAN and WAN)
* PAN (Personal Area Network): a very small network consisting of connections between one person’s devices
<img width="538" height="317" alt="image" src="https://github.com/user-attachments/assets/3ba4212e-b409-4259-9796-98a63f579ca0" />

# How do Networks Work:
The simple story and the postal mail analogy:

## Letter:
1. Look up Recipient Address
2. Put Letter in Addressed Envelope, Write recipient and return addresses
3. Put Letter in Mailbox 
4. Mail Carrier Picks up Letter, Letter is taken to post office
5. Post Office sorts and sends to next facility
6. How does the post office know where to send the letter next? Postal service has “routing lists.” 
7. Ends at local post office of recipient
8. Mail carrier delivers to recipient

## Packet:
1. Look up Recipient Address: Domain Name System (DNS), Convert hostname to IP address
2. Add headers to data: Put bits to header with recipient/sender IP address
3. Send packet to Network Interface Controller (NIC)
4. Transmits onto network, Sent to local router (aka default gateway)
5. Router sends packet to next router
6. How does the router know where to send the packet next? Routing table of IP networks
7. Ends at local router of recipient
8. Router and switches send to recipient 
9. Uses Host part of IP address and Mac Address
<img width="548" height="231" alt="image" src="https://github.com/user-attachments/assets/32ff5442-6b67-4328-8f05-0a9b7419add4" />
<img width="564" height="360" alt="image" src="https://github.com/user-attachments/assets/571f2715-6bba-4660-bccd-1de66309cdba" />

# Network Addressing:
There are 3 components to a computer's network address
1. Network ID: Zip code
2. Host ID (Node ID): Street address
3. MAC Address: Unique to every network adapter, Like a street address
<img width="320" height="279" alt="image" src="https://github.com/user-attachments/assets/d2a50b84-8901-4cf9-94a7-91bc26a32778" />
<img width="500" height="300" alt="image" src="https://github.com/user-attachments/assets/8c916060-f15c-45a0-befd-dc7a96544f0d" />

## IP address
An IP address is a 32-bit long binary number divided into four octets (8 bits each):
* Net ID: Beginning of address, Anywhere from 8 to 30 bits
* Host ID: Whatever is left over from Net ID
* Subnet Mask: Defines how many bits are in the Net ID

* Binary IP address: 10000001101010100001001011011100
* Translated to dotted decimal: 129.170.18.220
* Subnet Mask is /24: First 24 bits are Network ID 
* Net ID: 129.170.18 
* Host ID: 220
<img width="723" height="311" alt="image" src="https://github.com/user-attachments/assets/453dabab-4f9d-4915-bd88-d74d1311a4ff" />

## Domain Name System (DNS):
A hierarchical, distributed system that translates website names into IP addresses, like a phonebook for the internet.
<img width="1112" height="519" alt="image" src="https://github.com/user-attachments/assets/49e7adba-c102-4016-9faf-b24dd53afac0" />

# Open Systems Interconnection (OSI) Model:
* Network protocol framework that uses 7 layers 
* The layers define the different stages that data goes through to travel from one device to another over a network

1. Physical Layer: Wires and signals, carries data
2. Data Link Layer: Getting data across the wires, MAC addresses
3. Network Layer: Finding the best route, IP addresses and routers
4. Transport Layer: Keeping data in order, TCP and UDP
5. Session Layer: Managing connections, Keeping you connected
6. Presentation Layer: Translation Data, convert data into a format your device understands
7. Application Layer: What you see and use
<img width="510" height="392" alt="image" src="https://github.com/user-attachments/assets/b62715d0-05f9-447e-bd5b-2146e6c38360" />

# Wireshark:
A popular tool for “capturing” network traffic. (also called sniffing)
* Captures all traffic to and from local host 
* Will parse packet “headers” and display the info in an organized way 
* Can filter results to show specific sessions, protocols, hosts, etc.