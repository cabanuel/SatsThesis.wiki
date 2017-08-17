# Current Version Information

This page provides information on the current release of NERD Protocol and notes on previous releases.
  
## Current Version 0.1.1 Notes:
* This version currently supports retransmission of all data packets and ACK packets.
* Retransmission and timeout of SYN, FIN, and MIS packets is still under development
* State of health is still under development
* Bug fixed thanks to Devon Ellis where loss of ACK packet would not result in retransmission of ACK packet
* Bug fixed thanks to Alexis Rogers where any packet missing with packetID# higher than 64 would not get retransmitted
