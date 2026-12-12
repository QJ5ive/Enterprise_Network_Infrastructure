# Enterprise Network Infrastructure — Magnolia Ridge Services

**Status:** Existing GNS3 topology; progressive lab validation planned.

## Overview

This portfolio simulates the responsibilities of a network engineer maintaining a fictional enterprise. It extends an existing Cisco GNS3 network rather than rebuilding it. The objectives are reliable connectivity, segmentation, redundancy, secure management, monitoring and systematic incident resolution.

## Environment

- GNS3 with Cisco routers and switches (record actual image versions).
- Existing VLANs/trunks, inter-VLAN routing, OSPF, ACLs, DHCP, NAT, STP, EtherChannel, HSRP, Syslog/SNMP and DMZ/guest segmentation, as reported by the lab owner.
- Ubuntu Server and Python automation portfolios are complementary management environments; integration is planned, not assumed complete.
- Use isolated virtual networks, fictional data and authorized lab devices only.

## Roadmap

| Phase | Assignment | Acceptance criteria | Status |
|---|---|---|---|
| 01 | Infrastructure baseline audit | Inventory, topology, addressing and connectivity evidence | Planned |
| 02 | VLAN segmentation | Allowed inter-VLAN flows succeed; prohibited flows fail | Planned |
| 03 | Layer 2 redundancy | STP roles and EtherChannel membership verified; redundant link failure tested | Planned |
| 04 | Gateway redundancy | HSRP active/standby roles and gateway recovery verified | Planned |
| 05 | Advanced OSPF | Neighbor states, routes and area design validated; summarization only where appropriate | Planned |
| 06 | Routing redundancy | Floating static route activates when primary path fails and withdraws on recovery | Planned |
| 07 | Network security | ACLs, port security and DHCP snooping tested on supported devices | Planned |
| 08 | Network services | DHCP relay, NAT and NTP verified | Planned |
| 09 | Monitoring | SNMPv3 polling and Syslog event receipt verified | Planned |
| 10 | WAN connectivity | GRE/IPsec tunnel and protected traffic validated where supported | Planned |
| 11 | Incident response | Diagnose controlled outages and document root cause and recovery | Planned |
| 12 | Enterprise capstone | Audit services, segmentation, failover, monitoring and recovery end to end | Planned |

## Phase 01 — Infrastructure baseline audit

### Business scenario

Magnolia Ridge Services needs a reliable record of its current network before approving further changes. As the network engineer, collect a baseline and identify gaps without modifying forwarding or security policy.

### Implementation

1. Save a GNS3 project backup and export device configurations securely. Keep backups private; redact credentials and sensitive values before publishing.
2. Record device names, roles, software versions, interface connections, IP addresses, VLANs, gateways, routing areas and management endpoints. Use actual lab values rather than inventing addresses.
3. Export a topology screenshot and annotate links, VLANs and trust boundaries.
4. Run the following read-only commands on appropriate Cisco IOS/IOS XE devices. Some commands are platform-specific; record unsupported commands as such.

```text
show version
show ip interface brief
show interfaces description
show cdp neighbors detail
show vlan brief
show interfaces trunk
show spanning-tree
show etherchannel summary
show standby brief
show ip route
show ip ospf neighbor
show ip protocols
show access-lists
show ip dhcp binding
show ip nat translations
show logging
show snmp
```

5. Record the intended policy for each department, guest network and DMZ. Test from representative endpoints, not only from routers.
6. Compare observed results against the intended topology and policy. Record discrepancies as tickets for later phases.

### Inventory template

| Device | Role | Image/version | Management IP | Interfaces/links | Evidence |
|---|---|---|---|---|---|
| TBD | TBD | TBD | TBD | TBD | Pending |

### Validation matrix

| Test | Expected result | Actual result |
|---|---|---|
| Endpoint to its gateway | Reachable if ICMP allowed | Pending |
| Authorized inter-VLAN application | Connection succeeds | Pending |
| Guest to restricted internal service | Connection denied | Pending |
| OSPF adjacency | Intended neighbors reach appropriate states (FULL where adjacency is expected) | Pending |
| HSRP | One active and one standby per configured group | Pending |
| EtherChannel | Intended member links bundled | Pending |
| DHCP client | Correct subnet, gateway and DNS lease | Pending |
| NAT | Translation observed for eligible outbound traffic | Pending |
| Monitoring | Configured collector receives authorized polling/logs | Pending |

Use `ping`, `traceroute` and application-specific connection tests where appropriate. A failed ping alone does not prove an ACL is working.

### Troubleshooting ticket — endpoint cannot reach its gateway

In an isolated lab endpoint, record its correct IP settings, then temporarily configure an incorrect default gateway. Test a permitted off-subnet destination, inspect endpoint IP settings, verify the VLAN and gateway interface, and compare against the addressing plan. Restore the original gateway and repeat the test. Local same-subnet communication may still work during this fault. Capture actual before/after results. Do not alter production devices.

### Exit criteria

- [ ] Topology diagram and inventory recorded.
- [ ] Baseline outputs collected and sanitized.
- [ ] Connectivity and policy matrix tested.
- [ ] Troubleshooting ticket resolved and recovery verified.
- [ ] Outstanding discrepancies documented.

## Repository layout

```text
Enterprise-Network-Infrastructure/
├── README.md
├── topology/
├── labs/
│   ├── 01-baseline-audit/
│   ├── 02-vlan-segmentation/
│   ├── 03-layer2-redundancy/
│   ├── 04-hsrp/
│   ├── 05-ospf/
│   ├── 06-routing-redundancy/
│   ├── 07-security/
│   ├── 08-network-services/
│   ├── 09-monitoring/
│   ├── 10-wan/
│   ├── 11-incident-response/
│   └── 12-capstone/
├── configurations/   # sanitized examples only
├── screenshots/
└── troubleshooting/
```

## Weekly documentation template

For each phase record the business requirement, prerequisites, affected devices, baseline, implementation commands, expected results, actual validation evidence, troubleshooting symptom/root cause/fix, rollback procedure, lessons learned and completion status. Include two or three useful screenshots and short text outputs. Keep full private backups outside Git; never publish passwords, keys, SNMP secrets or sensitive configuration data.

Before each change, save the current state and define a platform-appropriate rollback. Make one controlled change at a time, verify connectivity and restore the baseline if acceptance criteria fail.

## Integration with companion portfolios

- Python Network Automation: use the inventory for SSH-based discovery, backups, compliance and protocol validation.
- Enterprise Linux Administration: eventually host authorized management scripts, Syslog collection and monitoring services on Ubuntu.
- Capstone: demonstrate manual configuration, automated verification and centralized operational evidence across the same simulated enterprise.

## Interview preparation

Explain the difference between an access port and trunk, how STP prevents loops, how HSRP differs from OSPF, how to verify an ACL using positive and negative tests, and how you would isolate a routing failure without changing unrelated settings.

## Resume bullet (use only after completing and validating the work)

- Audited and maintained a simulated Cisco enterprise network in GNS3, documenting topology, routing, switching, segmentation and redundancy; validated connectivity and resolved controlled infrastructure incidents.

## Progress

Update each phase only after completing its validation tests. All commands and expected outcomes above are lab instructions, not evidence of completed execution. Future weekly labs will provide detailed implementation steps for phases 02–12.
