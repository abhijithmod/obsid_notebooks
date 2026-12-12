---
{"dg-publish":true,"permalink":"/cns/internet-protocol-ip/","tags":["CNS","NETWORKLAYER"],"dg-note-properties":{"professor":"preetham","date":"19-11-2026","subjet":"CNS","tags":["CNS","NETWORKLAYER"]}}
---

### INTERNETWORKING

Internetworking is the process of connecting multiple independent networks to form an internetwork, allowing communication between devices across different networks.

The **Network Layer** is responsible for:

1. Host-to-host delivery.
    
2. Logical addressing (IP addresses).
    
3. Routing packets between different networks.
    
4. Forwarding packets through routers.

**Important distinction:**

| Data Link Layer                          | Network Layer                  |
| ---------------------------------------- | ------------------------------ |
| Hop-to-hop delivery                      | Host-to-host delivery          |
| Works between directly connected devices | Works across multiple networks |
| Uses MAC addresses                       | Uses IP addresses              |

# IPv4

- **IPv4 (Internet Protocol version 4)** is the delivery mechanism used by TCP/IP protocols.
- When data is sent using IPv4, it is carried inside a unit called an **IP datagram**.

##### **Internet as a Datagram Network**

**datagram :** A datagram is an independent packet of data that contains the information needed for its delivery, including source and destination addressing information.
![Pasted image 20261120002007.png](/img/user/Pasted%20image%2020261120002007.png)

In a datagram network:

- Every packet is treated independently.
    
- Each packet contains destination information.
    
- Different packets may travel through different routes.
    
- Packets may arrive out of order.

**A datagram network is a packet-switching network in which each packet is treated independently and may follow a different route to reach its destination.**


| Field                  | Size     | Purpose                                             |
| ---------------------- | -------- | --------------------------------------------------- |
| Version                | 4 bits   | Identifies IP version (IPv4 = 4)                    |
| HLEN                   | 4 bits   | Specifies header length                             |
| Service                | 8 bits   | Indicates the type of service required              |
| Total Length           | 16 bits  | Total size of datagram, including header            |
| Identification         | 16 bits  | Identifies fragments belonging to the same datagram |
| Flags                  | 3 bits   | Controls fragmentation                              |
| Fragment Offset        | 13 bits  | Indicates a fragment's position                     |
| Time to Live (TTL)     | 8 bits   | Limits how long a packet can travel                 |
| Protocol               | 8 bits   | Identifies the upper-layer protocol<br>             |
| Header Checksum        | 16 bits  | Checks for errors in the header                     |
| Source IP Address      | 32 bits  | Sender's IP address                                 |
| Destination IP Address | 32 bits  | Receiver's IP address                               |
| Options                | Variable | Additional information                              |


**service type :** ![Pasted image 20261211133939.png](/img/user/Pasted%20image%2020261211133939.png)


| TOS bits | description          |
| -------- | -------------------- |
| 0000     | normal               |
| 0001     | minimize cost        |
| 0010     | maximize reliability |
| 0100     | maximize throughput  |
| 1000     | minimize delay       |


**protocol** : Identifies which upper-layer protocol is carried inside the IP datagram.

|Value|Protocol|
|---|---|
|1|ICMP|
|2|IGMP|
|6|TCP|
|17|UDP|
|89|OSPF|

#### **IPv4 Fragmentation**

**fragmentation** : Fragmentation is the process of dividing a large IP datagram into smaller pieces (fragments) so that they can travel through a network.

**MTU – Maximum Transfer Unit** : *MTU is the maximum size of an IP datagram that can be carried in a frame over a particular network.

|Network|MTU (bytes)|
|---|---|
|Hyperchannel|65,535|
|Token Ring (16 Mbps)|17,914|
|Token Ring (4 Mbps)|4,464|
|FDDI|4,352|
|Ethernet|1,500|
|X.25|576|
|PPP|296|
**Three important fragmentation fields** :
- **Identification – 16 bits** : It helps the destination identify which fragments belong together.
- **Flags – 3 bits** : 
	- **D – Do not fragment**
	- **M – More fragments**
	