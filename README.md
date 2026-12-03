# Purdue Model OT Network Architecture
Reference OT networking aligned with the Purdue Model guidance. Includes segmentation, DMZ design, secure remote access, tiered administration, and Layer 2/3 design patterns to support secure, highly available industrial control system environments.

The objective is to demonstrate:
- Secure OT/IT segmentation
- Industrial DMZ (Level 3.5) implementation
- VLAN and VRF separation
- Controlled access enforcement between levels
- Least privilege communication flows
- OT focused network hardening practices
- High availability design considerations

This project reflects industrial and manufacturing OT networks utilizing the Purdue Model.

## OT Summary
| Level | Function                       | VLAN | Subnet        | Usable IPs |
|-------|--------------------------------|------|---------------|------------|
| 5     | Internet / External Networks   | N/A  | N/A           | N/A        |
| 4     | Enterprise IT                  | 10   | 10.10.10.0/24 | 254        |
| 3.5   | Industrial DMZ                 | 35   | 10.10.35.0/26 | 62         | (Firewall boundary)
| 3     | Site Operations                | 20   | 10.10.20.0/24 | 254        |
| 2     | HMI / Supervisory Control      | 40   | 10.10.40.0/27 | 30         |
| 1     | PLC / Basic Control            | 50   | 10.10.50.0/27 | 30         |
| 0     | Physical Process /sensors      | N/A  | N/A           | N/A        |

- Each production area receives its own VLAN and subnet
- Segmentation aligns with Purdue Model layering
- Subnet sizing follows device density requirements per level
- Default gateway resides at the routed boundary (Layer 3 SVI / firewall)
- Inter zone traffic is controlled via ACLs/firewall policy
- No direct IT to OT routing without defined security policy

## ISA/IEC 62443 Zones and Conduits

This reference architecture incorporates the ISA/IEC 62443-3-2
zone and conduit model alongside the extended Purdue Model.

Assets are grouped into security zones based on their function,
criticality, and shared security requirements. Inter-zone
communications are restricted to explicitly authorized conduits,
with a default-deny security policy.


### Conduits

| Conduit | Path | Permitted Traffic | Security Controls | Example SL-T |
|---|---|---|---|---|
| C1 | Z1 → Z3 | HTTPS to authorized remote access gateway | Firewall, MFA, session logging | SL 3 |
| C2 | Z3 → Z2 | RDP/SSH to authorized systems | Firewall, jump hosts, tiered administration | SL 3 |
| C3 | Z2 → Z4 | Authorized engineering and supervisory communications | Firewall, ACLs, least privilege | SL 2 |
| C4 | Z4 → Z5 | Approved industrial protocols, such as Modbus/TCP (502) | Industrial firewall, ACLs, protocol inspection | SL 3 |
| C5 | Z4 → Z2 | Required OT authentication, DNS, NTP and logging | Restricted to authorized OT servers | SL 2 |
| C6 | Z5 → Z6 | Process control and field communications | Physical isolation or protocol-specific controls | Risk-based |
| C7 | Z2 → Z3 | Approved historian or data replication | Data brokering, firewall, restricted endpoints | SL 3 |

Conduit permissions must be restricted by source, destination,
protocol, port, direction, and operational requirement.

### Prohibited Communication Paths

- Direct Internet access to OT systems.
- Direct Enterprise IT access to Levels 0–3.
- Direct Industrial DMZ access to Levels 0–2 in this design.
- Direct PLC or controller communication with the Internet.
- Unauthorized communication between security zones.
- Enterprise-to-OT communication bypassing the Industrial DMZ.
- Unrestricted remote administration.
- Any inter-zone communication not explicitly authorized.

---

## Supporting Documentation

➡️ [MITRE D3FEND OT](docs/D3FEND-OT.md) — OT Environments Defensive Techniques

➡️ [OT Protocol Troubleshooting](docs/OT-Protocol-Troubleshooting.md) — Industrial protocol diagnostics/validation checks  

➡️ [OSI Layer Troubleshooting](docs/OSI-Troubleshooting.md) — OSI Network Troubleshooting Methodology  


---

## Cisco IOS Security Baseline

This architecture is hardened Cisco IOS configuration baseline designed specifically for Operational Technology environments.

➡️ [Cisco IOS Secure Baseline – OT Focused](https://github.com/pwnren/Cisco-IOS-Secure-Baseline-Hardening)

The baseline includes:

- Management plane protection
- TACACS+ AAA enforcement
- SSHv2 & SNMPv3 hardening
- Layer 2 protection controls (BPDU Guard, Root Guard, UDLD)
- VRF segmentation support
- Defense in depth configuration standards

---


## Security Design Principles
- Default-deny between Enterprise IT and OT zones
- No direct Level 1 to Level 5 communication
- All IT to OT administrative access traverses Level 3.5 (Industrial DMZ)
- East to West traffic minimized within OT zones
- Segmentation enforced using VLANs, VRFs, ACLs, and firewall policies
- Tiered administration via designated jump hosts
- Management plane isolation from control traffic

## Layer 2 & 3 Design 
- Rapid PVST for loop prevention
- BPDU Guard, Root Guard, and Loop Guard enforcement
- LACP based EtherChannel for uplink resiliency
- VRF separation between BUSINESS, OPERATIONS, IDMZ, and OT domains
- Static routing or firewall mediated inter-zone routing
- IP SLA tracking for failover validation (future enhancement)

##  Key Controls Implemented
- VLAN based segmentation aligned to Purdue levels
- VRF separation for domain isolation
- Inter-VLAN ACL enforcement
- Port security on access layer
- BPDU Guard enabled on edge ports
- Disabled unused services (CDP, HTTP server)
- SNMPv3 recommended for production
- Logging and monitoring hooks for SIEM integration

## Example Traffic Flow Policy

| Source | Destination | Allowed | Notes |
|--------|------------|---------|-------|
| IT | PLC | ❌ | Blocked |
| IT | IDMZ Jump Host | ✅ | HTTPS only |
| IDMZ | HMI | ✅ | RDP only |
| HMI | PLC | ✅ | Modbus/TCP (502) |
| PLC | Internet | ❌ | Blocked |
| OT | Domain Controller | ⚠ | Controlled authentication only |




## Standards and References

This independent project references concepts from:

- ISA/IEC 62443-3-2 — Security risk assessment for system design
- ISA/IEC 62443-3-3 — System security requirements and security levels

The architectures, security mappings, configurations, and
implementation examples are independently developed for
educational and reference purposes.

This project does not reproduce the official standards and
does not constitute ISA/IEC 62443 certification or a formal
compliance assessment.

This project is not affiliated with or endorsed by ISA or IEC.

Official standards:
https://www.isa.org/standards-and-publications/isa-standards/isa-iec-62443-series-of-standards
