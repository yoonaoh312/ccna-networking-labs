# Lab 01 – Switching and Routing

**Date:** December 9, 2026  
**Tool:** Cisco Packet Tracer

## Objective

Understand the basic concepts of switching, routing, IP addresses, MAC addresses, and subnet masks.

## Network Topology

![Network Topology](./topology.png)

I created a basic network topology using:

- 2 routers
- 2 switches
- 4 PCs

## What I Learned

- Switches forward frames based on MAC addresses.
- Routers forward packets between different networks based on IP addresses.
- A subnet mask separates the network portion from the host portion of an IP address.
- Devices with different IP addresses can belong to the same network depending on their subnet mask.
- When communicating with a different network, a device sends the frame to its default gateway's MAC address.

## Key Takeaway

Initially, I thought switches used IP addresses to forward data. I now understand the different roles of IP and MAC addresses.

- **IP Address:** Where is the final destination?
- **MAC Address:** Who is the next recipient?

The MAC addresses in Ethernet frames change as data passes through routers, not switches.

## Lab Status

- [x] Created a basic network topology.
- [ ] Configure routing and verify connectivity.