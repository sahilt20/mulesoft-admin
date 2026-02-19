# MuleSoft CloudHub VPN Migration Guide

This repository/document contains the migration plan and reference materials for migrating a MuleSoft CloudHub Anypoint VPN tunnel from one datacenter/gateway (Datacenter X) to a new datacenter/gateway (Datacenter Y).

## Overview

The migration strategy employs a **make-before-break** approach. Because CloudHub allows up to 10 VPN connections per VPC, we can establish a new VPN connection to the new datacenter alongside the existing connection. By leveraging BGP routing (preferred) or static routing, we can smoothly transition traffic from the old gateway to the new gateway without interrupting service.

## Architecture

```mermaid
graph TD
    subgraph CloudHub_VPC ["CloudHub VPC"]
        MuleApps["Mule Applications"]
        CH_VPN_GW["CloudHub VPN Gateway"]
    end

    subgraph Datacenter_X ["Datacenter X (Legacy)"]
        CGW_X["Legacy Customer Gateway (Old IP)"]
        Backend_X["Backend Systems / Corporate Network"]
    end

    subgraph Datacenter_Y ["Datacenter Y (New)"]
        CGW_Y["New Customer Gateway (New IP)"]
        Backend_Y["Backend Systems / Corporate Network"]
    end

    CH_VPN_GW <-->|Old IPsec Tunnel (Active)| CGW_X
    CH_VPN_GW <-->|New IPsec Tunnel (Active/Testing)| CGW_Y
    
    CGW_X --- Backend_X
    CGW_Y --- Backend_Y
    MuleApps --- CH_VPN_GW
```

## Migration Steps Summary

The full migration is broken down into five distinct phases:

1. **Pre-Migration Preparations**: Reviewing IP overlap, determining BGP vs Static routing, updating DNS, and applying perimeter firewall configurations in the new datacenter.
2. **CloudHub Configuration (Phase 1)**: Creating the new Anypoint VPN connection using the Runtime Manager and downloading the configuration file.
3. **Network Configurations (Phase 2)**: The network team configures their gateway in Datacenter Y (Cisco, Palo Alto, etc.) using the MuleSoft VPN configurations downloaded.
4. **Testing & Validation (Phase 3)**: Utilizing Mule applications or CloudHub network tools to verify ping, traceroute, and API connectivity through the new tunnels.
5. **Traffic Cutover (Phase 4)**: 
   - *BGP*: Modify AS Path priorities to instantly route traffic through the new tunnel.
   - *Static*: Add static routes to the new VPN in Runtime Manager while removing them from the old VPN.
6. **Decommission (Phase 5)**: Monitoring stability and subsequently deleting the old VPN configuration in CloudHub and retiring the old Datacenter X gateway.

## Important Considerations

- Always verify that the CloudHub VPC CIDR block does not overlap with any internal destination subnets.
- UDP Port 500/4500 and IP Protocol 50 must be allowed on the new Datacenter Y perimeter firewall.
- Coordinate the Cutover phase (Phase 4) with application teams to monitor for any timeouts or transient connectivity drops, ideally during a maintenance window.

---
*Generated for the purpose of ensuring a zero-downtime MuleSoft network infrastructure migration.*
