# ELK Stack

<br>

<p align="center">
  <img src="../images/elasticlogo.png" width="300"/>
</p>

<br>

Elastic ended up being the chosen log centralization technology over others like Splunk or Wazuh, mainly because I liked it more visually and had never worked with it before. I had previously used Splunk and Wazuh at a basic level but never at a more advanced level like in this lab. I really liked the complete integration that Elastic offers and how everything could be managed and scaled from a single place. Kibana provides flexible dashboards and a great log investigation and customization experience, while Fleet offers centralized agent management with less complexity.

## VM Specs

| OS | IP | RAM | Cores | Disk |
|-|-|-|-|-|
| Ubuntu Server 22.04 LTS | 10.10.10.100 | 8GB | 4 | 100GB |

<br>

## Stack Overview

| Component | Function | Port |
|-|-|-|
| Elasticsearch | Log storage and indexing | 9200 |
| Kibana | Visualization and analysis interface | 5601 |
| Fleet Server | Centralized agent management | 8220 |
| Elastic Agent | Log collection on each VM | - |

<br>

The Elastic Agent installed on each VM collects logs, metrics and security data and sends them to the Fleet Server, allowing all of the agents to be monitored and configured remotely and updated from Kibana.

<br>

## Fleet Policies

Fleet policies define which integrations and configurations are applied to each group of agents, instead of configuring each agent separately, you asign a policy with the desired integrations to a group of chosen agents. I used 3 policies for this lab.

| Policy | Agents | Integrations |
|-|-|-|
| Windows-Policy | AD-DC, Windows Client | Windows, Sysmon Operational |
| Linux-Policy | Ubuntu Agent, Mail Server, Web Server | System, Linux |
| Fleet Server Policy | ELK Server | Fleet Server |

<br>

### Agent Policies
<p align="center">
  <img src="../images/agentpolicies.png" width="1000"/>
</p>

<br>

### Healthy Agents
<p align="center">
  <img src="../images/agentshealthy.png" width="1000"/>
</p>

<br>

All agents were enrolled into their corresponding Fleet policy using the following commands. The enrollment process links each agent to the Fleet Server, which then applies the correct policy and integrations automatically:

- Linux:

```bash
sudo ./elastic-agent install --url=https://10.10.10.100:8220 --enrollment-token=TOKEN --insecure
```
- Windows:
```bash
.\elastic-agent.exe install --url=https://10.10.10.100:8220 --enrollment-token=TOKEN --insecure
```

> **Note:** The `--insecure` flag is required because the Fleet Server uses a self-signed certificate. In a production environment this would be replaced with a trusted certificate.

<br>

## Data Flow

All VMs run an Elastic Agent that sends logs to the Fleet Server, which forwards them to Elasticsearch for storage and indexing. Kibana then reads from Elasticsearch to visualize and analyze the data.

`VM → Elastic Agent → Fleet Server (8220) → Elasticsearch (9200) → Kibana (5601)`

<br>

<p align="center">
  <img src="../images/fleethost.png" width="500"/>
  <img src="../images/agentoutput.png" width="530"/>
</p>

<br>

The screenshot below shows the Fleet Server and Elasticsearch logs arriving in real time, confirming that they are correctly pointing to the right endpoints.

<br>

<p align="center">
  <img src="../images/kibanareading.png" width="1500"/>
</p>

<br>

# Sysmon

Sysmon is a Microsoft tool that records activity and monitors logs at a much deeper level than the default Windows logging. The Windows machines have been configured with the [SwiftOnSecurity](https://github.com/SwiftOnSecurity/sysmon-config) configuration, which is one of the most widely used in the community. Without it, many attack techniques would go completely undetected by default Windows logging.

<br>

<p align="center">
  <img src="../images/sysmonpolicyactive.png" width="1500"/>
</p>

<br>

Here we have Sysmon events arriving in real time to Kibana aswell, confirming the integration is working correctly.

<br>

<p align="center">
  <img src="../images/sysmonkibana.png" width="1500"/>
</p>

> **Note:** Agent IDs and ephemeral IDs are visible in the screenshots intentionally. This is a isolated homelab environment and these identifiers pose no security risk.
