### Hi, I'm Jared 👋

**Network Development Engineer** working where networks meet code: hybrid AWS + campus fabric designs, streaming telemetry, and automation that turns network operations into software.

- 🛰️ Hybrid cloud networking: AWS Transit Gateway, Direct Connect / VPN, Network Firewall, Route 53 Resolver, with Cisco SD-Access and VXLAN on-prem
- 📈 Observability: gNMI streaming telemetry, SNMPv3, Prometheus, Grafana, and alerting that tells someone who owns the problem
- 🧰 Automation: Python, AWS CDK / CloudFormation, serverless (Lambda, EventBridge, DynamoDB), CI/CD for infrastructure
- 🎓 Cisco CCNP Core certified

I came to engineering after more than ten years running my own business (a ballroom dance studio), so I care about systems that are dependable, easy to understand, and easy to hand off.

---

#### Projects

| Project | What it shows |
|---|---|
| [**gnmi-telemetry-lab**](https://github.com/jaredvv/gnmi-telemetry-lab) | Spine-leaf lab (containerlab + SR Linux) with gNMI → gnmic → Prometheus → Grafana/Alertmanager. CI deploys the lab, smoke-tests it end to end, and breaks a link to prove the alerts fire. |
| [**aws-cdk-hybrid-network**](https://github.com/jaredvv/aws-cdk-hybrid-network) | Hub-and-spoke AWS network in CDK (Python): Transit Gateway route-table segmentation, centralized inspection with Network Firewall, BGP VPN to on-prem, hybrid DNS. Tests prove no route bypasses the firewall. |
| [**alarm-to-ticket**](https://github.com/jaredvv/alarm-to-ticket) | Serverless pipeline that turns alerts into one ticket per real problem: hold timers absorb blips and flaps, child alerts fold into the upstream failure's ticket (via blast-radius), and maintenance windows have a dry-run preview. A replay of a recorded incident stream goes from 37 tickets to 5. Includes a dead man's switch for when monitoring itself goes quiet. |
| [**netops-toolkit**](https://github.com/jaredvv/netops-toolkit) | CLI that audits IOS-XE configs for QoS mistakes that degrade voice (EF misclassification, unbounded priority queues, unapplied policies) and for compliance against YAML rules. Built for CI. |
| [**blast-radius**](https://github.com/jaredvv/blast-radius) | Redundancy-aware failure model: what breaks if X fails, which failures explain an alert storm, single points of failure, N-2 pairs, and a fail-closed snapshot guard. Property-based tests plus a mutation check in CI. |

They fit together: the **lab** generates telemetry and alerts, **blast-radius** works out which failures explain them, **alarm-to-ticket** uses that to turn alerts into owned work, the **CDK network** is the cloud side of a hybrid design, and **netops-toolkit** stops config drift before it ships.

---

[LinkedIn](https://www.linkedin.com/in/jared-vigneault) · Massachusetts, USA
