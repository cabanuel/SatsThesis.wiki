# Welcome to the Nanosatellite Encrypted Reliable Datagram (NERD) Protocol wiki!

The NERD Protocol reduces the data overhead to in reliable data transmission between small sattelites, nanosatellites, and CubeSats with limited bandwidth. 

The protocol support encryption through a One-Time-Pad, packet retransmission, and can be modified to support symmetric key encryption.

NERDP is currently run in python as a proof of concept using an IP header and raw IP packets. Packet structure supports up to 16 ports for source and destination and is 4 Bytes in the following structure:

![](https://github.com/cabanuel/SatsThesis/blob/master/writing/NERDP.PNG)

## NERDP currently has the following packet structures:
Some of these packets have information about the data transfer in the payload
* ACK - Acknowledgement packet of object request or upload request. Payload contains metadata of file
* REQ - Request packet requesting an object by name
* UPL - Upload packet used to signal Satellite there is an object incoming
* SYN - Synchronization between frames of 255 packets to check if there are packets missing
* MIS - Missing Packets packet responding with bitmask of the 255 packets signaling which packets are missing
* CON - Continue Packet requesting next frame of 1-255 packets
* DAT - Data Packet, packet sent to requested port with payload data
* SRQ - State of health request 
* SRP - State of health response

Reserved Ports:
* 0 : ACK, REQ, UPL, MIS, SYN, FIN, CON this is the control port
* 1 : State of Health port
* 2 : Upload port
