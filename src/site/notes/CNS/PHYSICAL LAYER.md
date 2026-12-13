---
{"dg-publish":true,"permalink":"/cns/physical-layer/","tags":["CNS","PHYSICALLAYER"],"dg-note-properties":{"professor":"preetham","date":"12-12-2026","subjet":"CNS","tags":["CNS","PHYSICALLAYER"]}}
---

# **1. Physical Layer**

- The Physical Layer is the **first layer of the OSI model**.
- Its main responsibility is to transmit raw bits (0s and 1s) from one device to another through a physical transmission medium.

## Transport media


## 2. Network Performance

Your lecture notes introduce network performance through two important concepts:

1. Bandwidth : Bandwidth is the amount of data that a network can transmit per second.
    
2. Latency (Delay) : 
	1. - Latency = propagation time + transmission time + queuing time + processing delay
	2. Latency is the time taken for data to travel from the source to the destination.
3. Propagation time : 
	1. Measures the time required for a bit to travel from the source to the destination
	2. Distance / Propagation Speed
4. Transmission time : 
	1. Transmission time is the time required to push all the bits of a message onto the transmission medium.
	2. Tt = message size / bandwidth
5. Queuing time : 
	1. The time needed for each intermediate or end device to hold the message before it can be processed
6. Processing Delay :
	1. Processing delay is the time a network device takes to examine and process a packet.
	2. For example, a router may need to:

		1. Examine the packet header.
    
		2. Check the destination IP address.
    
		3. Determine the next hop.
    
		4. Prepare the packet for forwarding.



