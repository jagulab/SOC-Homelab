# Firewall

<br>

<p align="center">
  <img src="../images/pfsenselogo.png" width="300"/>
</p>

<br>

Choosing a firewall wasn't a difficult decision, a couple of searches consistently pointed to pfSense as one of the most popular and recommended options for homelabs. It is used in both personal projects and professional environments, it's open source and has a very complete web interface with a huge amount of resources and documentation available online.


Before configuring pfSense itself, the virtual network infrastructure needed to be set up in VMware. Three VMnets were created, each one representing a different network zone.

- **VMNet8, NAT , 10.0.0.0/24:** For WAN interface, allows pfSense to reach the internet through the host machine.
- **VMNet2, Host-only, 10.10.10.0/24:** For LAN interface, this is the network where all the homelab systems live.
- **VMNet3, Host-only, 10.10.20.0/24**: For the DMZ, an isolated network for the exposed servers.

On all three, VMWare's built-in **DHCP is disabled** because I want all static IPs and pfSense to be the only managing the network, if left enabled, VMware could asign different and unintended IPs, therefore breaking the lab. Also, the **host adapter is disabled**, preventing the host machine from directly accessing the VMs and forcing all traffic through pfSense.

<br>

## Interfaces

Three configured interfaces:

- WAN (em0) - VMnet8 - IP: 10.0.0.10/24 - Gateway: 10.0.0.2
- LAN (em1) - VMnet2 - IP: 10.10.10.1/24 - Gateway: pfSense
- DMZ (em2) - VMnet3 - IP: 10.10.20.1/24 - Gateway: pfSense

<br>

<p align="left">
  <img src="../images/interfacespfs.png" width="600"/>
</p>

<br>

pfSense sits between all three zones controlling what traffic can pass between them which leads us to...

<br>

## Firewall Rules

LAN

<p align="left">
  <img src="../images/lanrule.png" width="900"/>
</p>

- LAN to any: ENABLED (includes internet and DMZ)

<br>

DMZ

<p align="left">
  <img src="../images/dmzrule.png" width="900"/>
</p>

<br>

- DMZ to Fleet Server (10.10.10.100:8220): ENABLED
- DMZ to LAN: BLOCKED
- DMZ to Internet: ENABLED

<br>

> **Note:** The DMZ to Fleet Server rule is not completely restrictive, it allows all DMZ subnets to reach the ELK Server on port 8220. In a real production environment this rule would be tightened to only allow the specific IPs of each server instead of the entire DMZ subnet. I'm aware of this limitation of the current setup and a potential improvement for future iterations of the lab.

<br>

## NTP

Time synchronization is critical in a SOC environment. If the VMs have different times, logs arrive out of order and correlating events becomes impossible. pfSense acts as the NTP server for the entire network, and all VMs are configured to sync with it. Windows VMs do so through a GPO and Linux machines through their individual NTP configuration. NTP is enabled on both LAN and DMZ interfaces in pfSense.

<br>

<p align="left">
  <img src="../images/ntpfirewall.png" width="900"/>
</p>






