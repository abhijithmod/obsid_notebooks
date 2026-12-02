---
{"dg-publish":true,"permalink":"/cns/network-layer/","tags":["CNS","NETWORKLAYER"],"dg-note-properties":{"professor":"preetham","date":"05-11-2026","subjet":"CNS","tags":["CNS","NETWORKLAYER"]}}
---

# network layer

## Logical addressing

- ##### IPv4 ADDRESSES
	- An IPv4 address is a 32-bit address that uniquely and universally defines the connection of a device to the Internet.
	- ![Pasted image 20261105230354.png](/img/user/Pasted%20image%2020261105230354.png)
	- The address space of IPv4 is 2^32 or 4,294,967,296.


#### allocating and organising ipv4 addresses

| classful addressing                                          | classless addressing |
| ------------------------------------------------------------ | -------------------- |
| divides IPv4 addresses into five classes: A, B, C, D, and E. |                      |
| Each class has a fixed default subnet mask.                  |                      |
|                                                              |                      |
|                                                              |                      |
|                                                              |                      |

#### classful addressing :

![Pasted image 20261116211836.png](/img/user/Pasted%20image%2020261116211836.png)

![Pasted image 20261117232309.png](/img/user/Pasted%20image%2020261117232309.png)


- **limitations** :
	  - The PDF explains that a large number of addresses were wasted.
	  - For example, suppose an organization needs 500 addresses.
	    - Class C provides 256 addresses, which is insufficient.
	    - Class B provides 65,536 addresses, which is much larger than required.
	
The organization would receive far more addresses than it actually needs.
This wastage motivated the development of classless addressing.
### classless addressing (CIDR (Classless Inter-Domain Routing.))

- Classless addressing replaced traditional classful addressing because it allows more flexible allocation of IP addresses.
- For example: `192.168.1.0/24`
	  -  `192.168.1.0` = IP address.
	  -  `/24` = Prefix length.
	  -  24 bits represent the network portion.
	  -  Remaining 8 bits represent the host portion.


#### Finding the first address in a block

set all the rightmost \(32-n\) bits to zero.
		 `205.16.37.39/28`
		 
**Step 1: Find the host bits.**

32-28=4 (There are 4 host bits.)

**Step 2: Convert the last octet into binary.**

39 in binary:

`00100111`

**Step 3: Set the last 4 bits to zero.**

Original:

`00100111`

After changing the last 4 bits:

`00100000`

**Step 4: Convert back to decimal.**

`00100000 = 32`

**Final answer**

# 205.16.37.32

First address / Network address

#### Finding the last address in a block

**Step 2: Convert the last octet into binary.**

`39 = 00100111`

**Step 3: Change the last 4 bits to 1.**

`00101111`

**Final answer**

# 205.16.37.47

Last address

| requirement         | operation                |
| ------------------- | ------------------------ |
| first address       | IP AND subnet mask       |
| last address        | IP OR complement of mask |
| number of addresses | complement of mask + 1   |


### Subnetting and three-level hierarchy

there are three levels:

1. Network.
    
2. Subnet.
    
3. Host.

![Pasted image 20261119001214.png](/img/user/Pasted%20image%2020261119001214.png)




### **PRIVATE IP ADDRESSES AND NAT**

#### **Three private IPv4 address ranges**

These are the three ranges given by the private addressing standard.

|Class|Private IP range|CIDR|
|---|---|---|
|A|10.0.0.0 – 10.255.255.255|/8|
|B|172.16.0.0 – 172.31.255.255|/12|
|C|192.168.0.0 – 192.168.255.255|/16|

### **Public vs private IP addresses**

|Private IP|Public IP|
|---|---|
|Used within private networks|Used for Internet communication|
|Not directly routable on the public Internet|Globally routable|
|Can be reused in different private networks|Must be globally coordinated and unique|
|Usually assigned by a local router or network administrator|Usually assigned through an ISP|

#### **Network Address Translation (NAT)** : 
It is a technique used by routers to translate private IP addresses into public IP addresses and vice versa.

When Computer A sends a request to a website:

1. Computer A sends a packet with source IP `192.168.1.10`.
    
2. The router receives the packet.
    
3. NAT replaces the private source IP with the router's public IP.
    
4. The router records the translation.
    
5. The packet travels to the Internet.
    
6. The website sends a response to the public IP.
    
7. The router checks its translation table.
    
8. The response is forwarded to Computer A.

A typical NAT/PAT translation table contains:

|Protocol|Inside local|Inside global|Outside local|Outside global|
|---|---|---|---|---|
|TCP|192.168.1.10:5000|203.0.113.5:40001|93.184.216.34:80|93.184.216.34:80|
|TCP|192.168.1.11:5001|203.0.113.5:40002|93.184.216.34:80|93.184.216.34:80|


### **IPv4 vs IPv6**

|Feature|IPv4|IPv6|
|---|---|---|
|Address length|32 bits|128 bits|
|Address notation|Decimal|Hexadecimal|
|Separator|Dot (.)|Colon (:)|
|Address space|\(2^{32}\)|\(2^{128}\)|
|Example|192.168.1.10|2001:db8::1|
## **Structure of an IPv6 address**

An IPv6 address contains 128 bits.

It is divided into eight groups.

Each group contains 16 bits.

![Pasted image 20261119005515.png](/img/user/Pasted%20image%2020261119005515.png)

## **Types of IPv6 addresses**

The PDF introduces different IPv6 address types and their prefixes.

The main categories are:

1. Unicast : 
	 A unicast address identifies a single network interface.

	When a packet is sent to a unicast address, it is delivered to the identified interface.

	There are different forms of unicast addressing.

	**Global unicast:** Used for globally routable communication.

	**Link-local:** Used for communication within the same local network link.

	**Unique local:** Used for private communication within an organization or local network.
    
2. Multicast :
    A multicast address identifies a group of interfaces.

	When a packet is sent to a multicast address, it is delivered to the members of that group.

	For example, multicast can be useful when sending the same information to multiple devices.
    
3. Anycast :
	An anycast address is assigned to multiple interfaces.

	A packet sent to an anycast address is delivered to one of the interfaces, typically the nearest according to routing distance.

### **Comparing the three types**

| Type      | Communication                    |
| --------- | -------------------------------- |
| Unicast   | One to one                       |
| Multicast | One to many                      |
| Anycast   | One to nearest member of a group |
![Pasted image 20261119010327.png](/img/user/Pasted%20image%2020261119010327.png)


