# LAN Machines

In order to have a wide attack surface to work on, we will need different kinds of operating systems to understand how each one works internally. The LAN segment hosts a Windows Client and an Ubuntu Agent as victim machines, covering both Windows and Linux attack scenarios. Kali Linux is also part of the LAN, acting as the attacker machine from which all simulations are launched.

# 1. Windows Client

<br>

<p align="center">
  <img src="../images/windows11logo.png" width="400"/>
</p>

<br>

The OS chosen is **Windows 11 Enterprise**. This approach simulates an employee workstation within a corporation, behaving like a real endpoint generating event logs.

<br>

## VM Specs

<br>

| OS | IP | RAM | Cores | Disk |
|-|-|-|-|-|
| Windows 11 Enterprise Evaluation | 10.10.10.155 | 4GB | 2 | 60GB |

## Domain

<br>

The Windows Client is joined to the homelab.local domain, managed centrally through Active Directory.

<br>

<p align="center">
  <img src="../images/welcomedomain.png" width="400"/>
</p>

<br>

<p align="center">
  <img src="../images/windowsagentdomain.png" width="400"/>
</p>

<br>

## Sysmon

<br>

Sysmon is installed on this machine with the SwiftOnSecurity configuration, providing deep visibility into system activity.

<br>

<p align="center">
  <img src="../images/sysmonrunning.png" width="900"/>
</p>

<br>

<p align="center">
  <img src="../images/sysmoneventviewer.png" width="900"/>
</p>

<br>

## Elastic Agent

<br>

Elastic Agent is installed and enrolled into the Windows-Policy, forwarding all Windows event logs and Sysmon telemetry to the Fleet Server.

<br>

<p align="center">
  <img src="../images/windowshealthyfleet.png" width="1200"/>
</p>

<br>

# 2. Ubuntu Agent 

<br>

<p align="center">
  <img src="../images/ubuntuserverlogo.png" width="400"/>
</p>

<br>

For this one I chose Ubuntu Server 22.04 LTS. It represents a Linux endpoint covering a completely different attack surface and providing a different kind of information through telemetry, making it a key addition to understand how both operating systems respond to the same threats.

<br>

## VM Specs

<br>

| OS | IP | RAM | Cores | Disk |
|-|-|-|-|-|
| Ubuntu Server 22.04 LTS | 10.10.10.160 | 2GB | 2 | 40GB |

<br>

## Elastic Agent

<br>

Elastic Agent is installed and enrolled into the Linux-Policy, forwarding system logs to the Fleet Server. Unlike Windows, Linux does not use Sysmon, so its visibility relies fully on collected logs.

<br>

<p align="center">
  <img src="../images/ubuntuhealthyfleet.png" width="1200"/>
</p>

<br>

# Kali

<br>

<p align="center">
  <img src="../images/kalilinuxlogo.png" width="500"/>
</p>

<br>

The kali Linux machine acts as the insider threat in the lab, this Debian-based distribution is entirely designed for pentesting and offensive security, making it a perfect fit for the lab. It comes with a variety of tools ready to generate real attack traffic and put our detection capabilities to the test.

<br>

## VM Specs

<br>

| OS | IP | RAM | Cores | Disk |
|-|-|-|-|-|
| Kali Linux 2026.1 | 10.10.10.140 | 4GB | 2 | 60GB |

<br>

> **Note:** Kali is intentionally placed within the LAN segment to simulate an insider threat or a compromised internal machine.
