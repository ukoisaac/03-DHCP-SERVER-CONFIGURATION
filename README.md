
# Project 3 – DHCP Configuration

## Overview

This project demonstrates how to configure a router as a DHCP server to automatically assign IP addresses to devices in a network.

## Topology

Devices used:

* 1 Router
* 1 Switch
* 3 PCs

Network Layout:

PC1
PC2 —— Switch —— Router
PC3

## Network Information

Network: 192.168.1.0/24
Default Gateway: 192.168.1.1

## Router Configuration

enable
configure terminal

interface g0/0
ip address 192.168.1.1 255.255.255.0
no shutdown

exit

ip dhcp excluded-address 192.168.1.1 192.168.1.10

ip dhcp pool OFFICE-NETWORK
network 192.168.1.0 255.255.255.0
default-router 192.168.1.1
dns-server 8.8.8.8

end
write memory

## PC Configuration

Set all PCs to obtain IP address automatically using DHCP.

Desktop → IP Configuration → DHCP

## Verification

Run this command on the router:

show ip dhcp binding

Test connectivity:

ping 192.168.1.1

## Skills Demonstrated

* DHCP configuration
* Automatic IP addressing
* Router configuration
* Network connectivity testing

## Files Included

* project3.pkt
* topology.png
  <img width="582" height="601" alt="TOPOLOGY" src="https://github.com/user-attachments/assets/78fdf82a-5edd-4792-84d0-cfd6b3c1e1fd" />
* router-config.txt
  <img width="585" height="666" alt="ROUTERN CONFIG" src="https://github.com/user-attachments/assets/4b1c8815-10fc-4937-b748-41daa781ae0e" />
