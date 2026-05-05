\# DHCP Network Lab



\## 📌 Overview

This project demonstrates dynamic IP address assignment using DHCP in a multi-network environment.



\## 🧱 Topology

!\[Topology](topology2.png)



\## 🌐 IP Addressing



\### LAN 1 (R1)

\- Network: 192.168.1.0/24

\- Gateway: 192.168.1.1

\- DHCP Range: 192.168.1.10 – 192.168.1.100



\### LAN 2 (R2)

\- Network: 192.168.2.0/24

\- Gateway: 192.168.2.1

\- DHCP Range: 192.168.2.10 – 192.168.2.100



\### Router Link

\- R1: 10.0.0.1

\- R2: 10.0.0.2



\## ⚙️ Configuration

Router configurations are stored in:

\- configs/R1.txt

\- configs/R2.txt



\## 🚀 Features

\- DHCP configured on both routers

\- Automatic IP assignment to all PCs

\- Static routing between networks



\## 🧪 Testing

\- PCs receive IP automatically via DHCP

\- Successful ping between all devices



\## 🔧 Technologies Used

\- Cisco Packet Tracer

\- DHCP

\- Static Routing

\- IP Addressing



\## 🎯 Result

All devices dynamically receive IP addresses and communicate across networks successfully.

