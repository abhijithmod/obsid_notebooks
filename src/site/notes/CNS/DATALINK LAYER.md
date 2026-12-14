---
{"dg-publish":true,"permalink":"/cns/datalink-layer/","tags":["CNS","DATALINKLAYER"],"dg-note-properties":{"professor":"preetham","date":"12-12-2026","subjet":"CNS","tags":["CNS","DATALINKLAYER"]}}
---

- The Data Link Layer is the **second layer of the OSI model**.
- Its main responsibility is to transfer data between two directly connected devices over a communication link.

## **2. Encapsulation**

- **Encapsulation means wrapping data with additional information before sending it.**
- **Encapsulation:** Adding the Data Link Layer information to the datagram. 
- **Decapsulation:** Removing that information at the receiving device to recover the original datagram.

**3. Framing**
- A packet at the data-link layer is called a frame.
- When the Network Layer passes a datagram to the Data Link Layer, the Data Link Layer encapsulates it into a frame.
- ![Pasted image 20261212214635.png](/img/user/Pasted%20image%2020261212214635.png)

|Network Layer|Data Link Layer|
|---|---|
|Packet / Datagram|Frame|
|Uses IP addresses|Uses MAC addresses|
|Handles logical addressing|Handles link-layer addressing|

**5. Flow Control**
- If the rate of produced frames is higher than the rate of consumed frames, frames at the receiving end need to be buffered while waiting to be consumed
- Flow Control ensures that a sender does not send frames faster than the receiver can process them.
- **Two common Flow Control techniques**
	- **Stop-and-Wait:** The sender sends one frame and waits for an acknowledgement before sending another.
	- **Sliding Window:** The sender can transmit multiple frames before needing acknowledgements, within an allowed window.


## **6. Error Control**

**Two important operations**

**1. Error Detection**

- Determines whether the received data contains errors.
- Common techniques include:
	- Parity Check
	- Checksum
	- Cyclic Redundancy Check (CRC)

**2. Error Correction**

Identifies and corrects certain errors in the received data.
For example, Hamming Code can be used for error correction.


## **7. Congestion Control**

Congestion occurs when too much data is being sent through a network, exceeding the available network capacity.

**Difference between Flow Control and Congestion Control**

| Flow Control                             | Congestion Control                     |
| ---------------------------------------- | -------------------------------------- |
| Protects the receiver                    | Protects the network                   |
| Prevents receiver overload               | Prevents network overload              |
| Concerned with sender and receiver rates | Concerned with overall network traffic |

## **8. Two Sublayers of the Data Link Layer**

![Pasted image 20261212221503.png](/img/user/Pasted%20image%2020261212221503.png)

**Data Link Control (DLC)** : 
- Deals with all issues common to both point-to-point and broadcast links
- Examples include:
	- Framing
	- Flow Control    
	- Error Control

**Media Access Control (MAC)** :
- MAC handles issues specific to broadcast links

|DLC|MAC|
|---|---|
|Data Link Control|Media Access Control|
|Common link-control issues|Broadcast-link access issues|
|Framing, flow and error control|Access to shared medium|


## **Link Layer Addressing and MAC Addresses**

- A MAC (Media Access Control) address is an address used to identify a device's network interface at the Data Link Layer.

|IP address|MAC address|
|---|---|
|Network Layer (Layer 3)|Data Link Layer (Layer 2)|
|Identifies a device's network location|Identifies a network interface on a local link|
|Used for routing between networks|Used for delivery over a local link|
- **IP address:** Helps determine where the data needs to go across networks.
- **MAC address:** Helps deliver the frame to the correct interface on the current link.

## **Address Resolution Protocol (ARP)**

- Its purpose is to find the MAC address associated with a known IPv4 address on the local network.
- ARP converts a known IP address into the corresponding MAC address.
- ARP uses two messages:
1. **Step 1:** ARP Request
	-  This request is sent using the **broadcast MAC address**: FF:FF:FF:FF:FF:FF
	- If the IP address doesn't belong to that device, it ignores the request.
	- If the IP address matches, that device responds.
	
2. **Step 2:** ARP Reply
	- Computer B sends a reply to Computer A:
	- Unlike the request, the reply is sent using **unicast**

3. **Step 3:** computer stores the result
	- It can store this IP-to-MAC mapping in its ARP cache and use it to create the frame.

![Pasted image 20261212234907.png](/img/user/Pasted%20image%2020261212234907.png)

|Field|Meaning|
|---|---|
|Hardware Type|Identifies the link-layer protocol. Ethernet = `1`|
|Protocol Type|Identifies the network-layer protocol. IPv4 = `0800` (hexadecimal)|
|Hardware Length|Length of the hardware address|
|Protocol Length|Length of the protocol address|
|Operation|Identifies whether it is a request or reply|
|Source Hardware Address|Sender's MAC address|
|Source Protocol Address|Sender's IP address|
|Destination Hardware Address|Target's MAC address|
|Destination Protocol Address|Target's IP address|

**Cache table** : 
- a short term memory of all ip addresses and physical addresses
- it ensures that the device dosent have to repeat arp requests for devices it has already communicated with
- arp -a (window) (command to display the cache table)
- ip neigh (linux)

#### **ARP Poisoning**

- No Authentication – ARP provides no way to verify that the responding device is really who it says it is
- Attacks
	- Hacker can easily associate an operationally significant IP address to a false MAC address
	- Intercept network traffic between two devices in your network (Man in the Middle)

**prevention**
- As an administrator, check for multiple Physical addresses responding to a given IP address
- For Small Network – Static Arp Cache table
- For Large Network – Arpwatch



## data link control(DLC)

**Data Link Control is responsible for the procedures used for communication between two adjacent nodes.**

**Framing** : Framing is the process of dividing a continuous stream of data into smaller units called **frames**.

**Frame Size** : 
- Fixed
	- no need for defining the boundaries of the frames – size itself can be used as a delimiter

- Variable
	- **Character-oriented framing** :
		- Character-oriented framing treats data as a sequence of characters, with each character represented using 8 bits (1 byte)
		- Special 8-bit characters called **flags** are placed at the beginning and end of a frame. The flag acts as a boundary marker.
		- ![Pasted image 20261213103231.png](/img/user/Pasted%20image%2020261213103231.png)
		
		- **Byte Stuffing (Character Stuffing)** : Whenever the data contains a character with the same pattern as the FLAG, the sender inserts a special byte called an **ESC (Escape) character** before it.
	- **Bit-Oriented Framing** :
		- bit-oriented framing treats the data as a continuous sequence of bits.
		- **The FLAG pattern** : 01111110
		- **Bit Stuffing** : Bit stuffing solves the FLAG problem by inserting an extra `0` bit into the data.
			- **Whenever five consecutive 1s are encountered, the sender inserts an additional 0 immediately after them.**
			- prevents the data from accidentally forming the FLAG pattern `01111110`

|Character / Byte Stuffing|Bit Stuffing|
|---|---|
|Used in character-oriented framing|Used in bit-oriented framing|
|Works with bytes or characters|Works with individual bits|
|Uses ESC character|Inserts an extra `0`|
|ESC is removed by receiver|Stuffed `0` is removed by receiver|
|Protects special character flags|Protects the flag bit pattern|

### flow control

**Definition:** Flow control is a technique that regulates the rate of data transmission so that the sender does not overwhelm the receiver.

- The receiver sends feedback to the sender, asking it to slow down or temporarily stop sending frames.

**Buffers** : 
	- A buffer is a temporary memory area that stores packets or frames while they wait to be processed.
	- When the buffer of the receiving data-link layer is full, it informs the sending data-link layer to stop pushing frames


### Error control

- Error control ensures that corrupted or lost frames are handled appropriately during transmission.
- **Method 1 – Without acknowledgement**
	1. Sender transmits a frame.
	2. Receiver checks it using CRC.
    3. If corrupted, the receiver silently discards it.
    4. If correct, the packet is delivered to the Network Layer.
    
- **Method 2 – With acknowledgement**
	1. Sender transmits a frame.
    2. Receiver checks it using CRC.
    3. If corrupted, it is discarded.
    4. If correct, the receiver sends an acknowledgement (ACK) to the sender.

**Combining Flow Control and Error Control**
- In a simple situation, the acknowledgment that is sent for flow control can also be used for error control to tell the sender the packet has arrived uncorrupted


## DATALINK LAYER PROTOCOLS

1. Simple Protocol
	![Pasted image 20261213112817.png](/img/user/Pasted%20image%2020261213112817.png)

	- No flow control.
	- No error control.
	- Receiver can immediately handle every frame.
	- Frames are assumed to arrive correctly.
	
2. Stop-and-Wait
	- The sender sends one frame and waits for an acknowledgement before sending the next frame.
	- Every time the sender sends a frame, it starts a timer
		- If an acknowledgment arrives before the timer expires, the timer is stopped and the sender sends the next frame (if it has one to send)
		- If the timer expires, the sender resends the previous frame, assuming that the frame was either lost or corrupted
		- This means that the sender needs to keep a copy of the frame until its acknowledgment arrives
		- ![Pasted image 20261213113505.png](/img/user/Pasted%20image%2020261213113505.png)

	- **Sequence number:** Identifies a data frame.
    
	- **Acknowledgement number:** Identifies the frame being acknowledged.
		
3. Go-Back-N (marked not used in your slides)
    
4. Selective-Repeat (marked not used in your slides)


**Piggybacking** : 
- Piggybacking is used when communication happens in both directions.
- Instead of sending a separate ACK frame, a device attaches the acknowledgement to a data frame that it is already sending in the opposite direction.