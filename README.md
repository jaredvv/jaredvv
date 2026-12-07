### Hi, I'm Jared 👋

**Network Development Engineer** · 5+ years in infrastructure, the last 3+ building network automation for multi-site production networks · [LinkedIn](https://www.linkedin.com/in/jared-vigneault)

I build automation that makes networks quieter to operate and harder to break: fewer, better tickets; failures traced to their root cause; designs whose guarantees are tested on every commit, not just written down.

#### What the code here does

| Outcome | How | Project |
|---|---|---|
| **37 tickets → 5** on a replayed synthetic incident stream (86% fewer) | Hold timers absorb blips and flaps, alerts downstream of a failure fold into its ticket, maintenance windows suppress planned work and preview what they'll cover | [alarm-to-ticket](https://github.com/jaredvv/alarm-to-ticket) |
| **7 alerts → 2 root causes** in one command | A failure model that understands redundancy: a dual-homed switch isn't down just because one uplink is | [blast-radius](https://github.com/jaredvv/blast-radius) |
| **No path between VPCs or to on-prem skips the firewall**, proven by tests on the synthesized templates, not by a diagram | Transit Gateway route-table segmentation with centralized Network Firewall inspection, plus Direct Connect as primary with VPN backup and the BGP policy for both ends, in CDK | [aws-cdk-hybrid-network](https://github.com/jaredvv/aws-cdk-hybrid-network) |
| **Alerts proven to fire**: CI builds the network, breaks a link, and checks the alerts reach Alertmanager | gNMI streaming telemetry → gnmic → Prometheus → Grafana / Alertmanager on a containerlab EVPN-VXLAN spine-leaf | [gnmi-telemetry-lab](https://github.com/jaredvv/gnmi-telemetry-lab) |
| **QoS mistakes that degrade voice caught before they ship**: 9 checks, CI-ready exit codes | Offline audit of IOS-XE configs and declarative compliance rules in YAML, plus a Nornir + NAPALM layer for live checks, backups with drift detection, and dry-run pushes | [netops-toolkit](https://github.com/jaredvv/netops-toolkit) |

The numbers come from lab topologies and synthetic alert streams in each repo, and each one can be reproduced with a single command. The alarm-to-ticket replay, the firewall routing guarantee, and the lab's alert check run in CI on every push.

#### How I make sure it works

- **Tests prove the design, not the resource count.** The firewall test checks routing, not just that a firewall exists.
- **Mutation testing.** In two of the repos, a script plants deliberate bugs one at a time and fails CI if the tests miss any. 38/38 are caught in alarm-to-ticket, 17/17 in blast-radius. Full mutmut runs back that up: every generated mutant is caught in both (about 390 in blast-radius, 2,500 in alarm-to-ticket).
- **Replay before rollout.** Changes to alert handling are replayed against a synthetic alert stream and compared with the old behaviour.
- **Fail closed.** Topology snapshots that drop too many nodes are rejected, not trusted.

They connect: the **lab** produces telemetry and alerts, **blast-radius** works out which failures explain them, **alarm-to-ticket** turns that into one owned ticket per problem, the **CDK network** is the cloud half of a hybrid design, and **netops-toolkit** stops config drift before it reaches a device.

---

**Shown in these repos:** AWS (Transit Gateway, Site-to-Site VPN, Direct Connect, Network Firewall, Route 53 Resolver, Lambda, EventBridge, DynamoDB) · CDK / CloudFormation · Python · gNMI, Prometheus, Grafana, Alertmanager · BGP, EVPN-VXLAN · Nornir, NAPALM · Cisco IOS-XE QoS

**Also from work (not public):** Direct Connect in production · Cisco SD-Access fabric, Catalyst Center, ISE · SNMPv3 · Palo Alto · 🎓 CCNP Core

Before engineering I ran my own business (a ballroom dance studio) for more than ten years, which is why I care about systems that are dependable, easy to understand, and easy to hand off.

[LinkedIn](https://www.linkedin.com/in/jared-vigneault) · Massachusetts, USA
