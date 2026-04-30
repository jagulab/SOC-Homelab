# Active Directory

<br>

<p align="center">
  <img src="../images/adlogo.png" width="400"/>
</p>

<br>

In order to manage Windows users, computers and policies, we will need Windows Active Directory. In this lab the AD-DC acts as the domain controller for my own domain (homelab.local), handling authentication and policies across all machines that joined the domain. Having a real Active Directory in the homelab is key because it is one of the preferred targets in real world attacks and allows a huge variety of scenarios for me to try, like brute force, lateral movement and privilege escalation.

<br>

## VM Specs

| OS | IP | RAM | Cores | Disk |
|-|-|-|-|-|
| Windows Server 2022 Standard Evaluation | 10.10.10.150 | 4GB | 2 | 60GB |

<br>

## Domain

<br>

We will need to activate the **Active Directory Domain Services** in the server roles window first. The chosen domain for the lab is **homelab.local**. All windows machines are linked to it, centralizing management.

<br>

<p align="center">
  <img src="../images/addomain.png" width="1000"/>
</p>

<br>

<p align="center">
  <img src="../images/adusersdomain.png" width="1000"/>
</p>


<br>

> **Note:** A domain user jagulab was created to simulate a regular employee account, used for future attack simulations.

<br>

## DNS

<br>

The AD-DC is also the main domain controller and DNS server for domain machines as they communicate through domain names, not IPs. That's why all Windows machines use 10.10.10.150 as their primary DNS instead of a public DNS like 8.8.8.8.

<br>

<p align="center">
  <img src="../images/addns.png" width="1200"/>
</p>

<br>

## GPO

Instead of configuring each machine individually, Group Policy Objects are a set of rules and configurations that Active Directory applies automatically. Each policy is defined once and it gets applied to all machines linked to it.

<br>

I created a GPO called NTP-Policy to synchronize the time of all Windows machines with pfSense as the NTP Server (mentioned in the [Firewall](firewall.md#ntp) doc), ensuring all logs have the same timestamp, which is critical for correlating events correctly in Kibana.

<br>

<p align="center">
  <img src="../images/adgpo.png" width="1200"/>
</p>




