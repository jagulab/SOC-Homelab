# Homelab SOC - a fully functional Security Operations Center
After testing some online SIEMs and security environments, I wanted to take a step forward and try to build **my own playground**. Building this lab wasn't just a challenge but a real experience to grow my skills and have no limits on what to test, to achieve this, the lab needed both an attack and a defense surface, all within a safe terrain. This is not a tutorial on how to build it step by step, but rather a general overview with my thoughts and decisions.

This homelab covers:

- **FIREWALL** — Network segmentation with pfSense
- **ACTIVE DIRECTORY** — Windows domain with DNS and GPO
- **ELK STACK** — Full log collection and analysis with Elastic Agents
- **VICTIM MACHINES** — Windows Client, Ubuntu Agent, Mail Server and Web Server
- **ATTACKER MACHINE** — Kali Linux simulating real attack scenarios
- **DMZ** — Vulnerable servers isolated from the main network

## Homelab Diagram


![Homelab Diagram](images/diagram.png)


## Network Architecture


The network is divided into three zones:

- **WAN (10.0.0.0/24)** — the external interface of pfSense connected to the internet via NAT.

- **LAN (10.10.10.0/24)** — the internal network hosting the systems: the ELK Server centralizing logs, the Active Directory with a domain, a Windows Client joined to the domain, an Ubuntu Agent as a Linux victim, and Kali Linux as the attacker machine.

- **DMZ (10.10.20.0/24)** — the demilitarized zone hosting the exposed servers: the Mail Server running Postfix, Dovecot and Roundcube, and the Web Server running Nginx and DVWA.

  
## Lab Components


| VM | OS | IP | Role |
|----|----|----|------|
| pfSense | pfSense 2.8.1 | 10.0.0.10 | Firewall / Router / NTP |
| ELK Server | Ubuntu Server 22.04 | 10.10.10.100 | Elasticsearch + Kibana + Fleet |
| AD-DC | Windows Server 2022 | 10.10.10.150 | Active Directory + DNS |
| Windows Client | Windows 11 Enterprise | 10.10.10.155 | Domain workstation |
| Ubuntu Agent | Ubuntu Server 22.04 | 10.10.10.160 | Linux victim |
| Kali Linux | Kali 2026.1 | 10.10.10.140 | Attacker machine |
| Mail Server | Ubuntu Server 22.04 | 10.10.20.110 | Postfix + Dovecot + Roundcube |
| Web Server | Ubuntu Server 22.04 | 10.10.20.120 | Nginx + DVWA |

## Documentation

- [**Firewall**](docs/firewall.md) — pfSense, network segmentation and firewall rules
- [**ELK Stack**](docs/elk.md) — Elasticsearch, Kibana and Fleet Server
- [**Active Directory**](docs/active-directory.md) — AD domain, DNS and GPO
- [**LAN Machines**](docs/lan-machines.md) — Windows Client, Ubuntu Agent and Kali Linux
- [**DMZ Servers**](docs/dmz-servers.md) — Mail Server and Web Server
- [**Monitoring & Detection**](docs/monitoring.md) — Custom Kibana dashboards, SIEM detection rules and alerting with real attack data
