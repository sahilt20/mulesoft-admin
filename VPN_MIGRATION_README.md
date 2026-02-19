# MuleSoft CloudHub VPN Migration Guide

## Datacenter X → Datacenter Y

This document provides a comprehensive guide for migrating a MuleSoft Anypoint VPN tunnel when the underlying network infrastructure moves from one datacenter (Datacenter X) to another (Datacenter Y). It covers the theory behind how CloudHub VPNs work, every location where changes are required, a risk register, and detailed step-by-step procedures.

---

## Table of Contents

1. [Theory: How CloudHub VPN Works](#1-theory-how-cloudhub-vpn-works)
2. [Architecture Diagram](#2-architecture-diagram)
3. [Complete Change Register](#3-complete-change-register)
4. [Risk Register](#4-risk-register)
5. [Detailed Migration Steps](#5-detailed-migration-steps)
6. [Rollback Plan](#6-rollback-plan)
7. [Post-Migration Checklist](#7-post-migration-checklist)

---

## 1. Theory: How CloudHub VPN Works

### 1.1 What is an Anypoint VPN?

An **Anypoint VPN** creates a secure, encrypted **IPsec tunnel** between your MuleSoft CloudHub Virtual Private Cloud (VPC) and your on-premises or co-located datacenter. Under the hood, CloudHub provisions an **AWS Virtual Private Gateway (VGW)** attached to your VPC, and your datacenter provides a **Customer Gateway (CGW)** — typically a Cisco, Palo Alto, Juniper, or Fortinet device.

Each Anypoint VPN connection creates **two redundant IPsec tunnels** (Tunnel 1 and Tunnel 2) for high availability. Both should be configured on the customer side, but traffic flows over the active tunnel.

### 1.2 Routing: BGP vs Static

| Feature                   | BGP (Dynamic Routing)                                 | Static Routing                                      |
| ------------------------- | ----------------------------------------------------- | --------------------------------------------------- |
| **Route Advertisement**   | Routes are dynamically exchanged via BGP sessions     | Routes are manually configured in Anypoint Platform |
| **Failover**              | Automatic — BGP converges within seconds              | Manual — requires admin to update routes            |
| **Migration Flexibility** | High — use AS Path prepending to control traffic flow | Low — requires manual route swap during cutover     |
| **Recommendation**        | ✅ **Strongly recommended** for migrations             | ⚠️ Requires careful coordination                     |

### 1.3 Why "Make-Before-Break"?

CloudHub supports **up to 10 VPN connections per VPC**. This means you can create the new VPN (to Datacenter Y) **in parallel** with the existing VPN (to Datacenter X). The old tunnel remains fully operational while you build, test, and validate the new tunnel. Traffic is only switched once confidence is established. This eliminates downtime risk.

### 1.4 Key Protocols & Ports

| Protocol | Port           | Direction     | Purpose                      |
| -------- | -------------- | ------------- | ---------------------------- |
| IKE      | UDP 500        | Bidirectional | IPsec key exchange (Phase 1) |
| NAT-T    | UDP 4500       | Bidirectional | IPsec over NAT               |
| ESP      | IP Protocol 50 | Bidirectional | Encrypted data payload       |

---

## 2. Architecture Diagram

### 2.1 Current State (Before Migration)

```mermaid
graph LR
    subgraph CloudHub_VPC ["CloudHub VPC (e.g., 10.0.0.0/16)"]
        MuleApps["Mule Applications"]
        VGW["VPN Gateway (AWS VGW)"]
    end

    subgraph DC_X ["Datacenter X (Current)"]
        CGW_X["Customer Gateway (Old IP: x.x.x.x)"]
        FW_X["Firewall"]
        Backend["Backend Systems"]
    end

    MuleApps --> VGW
    VGW -- "IPsec Tunnel 1" --- CGW_X
    VGW -- "IPsec Tunnel 2 (Standby)" --- CGW_X
    CGW_X --- FW_X --- Backend
```

### 2.2 During Migration (Both Active)

```mermaid
graph LR
    subgraph CloudHub_VPC ["CloudHub VPC (e.g., 10.0.0.0/16)"]
        MuleApps["Mule Applications"]
        VGW["VPN Gateway"]
    end

    subgraph DC_X ["Datacenter X (Old - Draining)"]
        CGW_X["Old Customer GW (x.x.x.x)"]
        FW_X["Old Firewall"]
        Backend_X["Backend Systems"]
    end

    subgraph DC_Y ["Datacenter Y (New - Active)"]
        CGW_Y["New Customer GW (y.y.y.y)"]
        FW_Y["New Firewall"]
        Backend_Y["Backend Systems"]
    end

    MuleApps --> VGW
    VGW -- "Old Tunnel (Deprioritized)" --- CGW_X
    VGW -- "New Tunnel (Preferred)" --- CGW_Y
    CGW_X --- FW_X --- Backend_X
    CGW_Y --- FW_Y --- Backend_Y
```

### 2.3 Final State (Post Migration)

```mermaid
graph LR
    subgraph CloudHub_VPC ["CloudHub VPC (e.g., 10.0.0.0/16)"]
        MuleApps["Mule Applications"]
        VGW["VPN Gateway"]
    end

    subgraph DC_Y ["Datacenter Y (New)"]
        CGW_Y["New Customer GW (y.y.y.y)"]
        FW_Y["New Firewall"]
        Backend_Y["Backend Systems"]
    end

    MuleApps --> VGW
    VGW -- "IPsec Tunnel 1" --- CGW_Y
    VGW -- "IPsec Tunnel 2 (Standby)" --- CGW_Y
    CGW_Y --- FW_Y --- Backend_Y
```

---

## 3. Complete Change Register

This section lists **every location** where a change may be required.

### 3.1 Anypoint Platform Changes

| #   | Location                                                      | What to Change                                                                                                  | Who            |
| --- | ------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- | -------------- |
| 1   | **Runtime Manager → VPCs → VPNs**                             | Create a new VPN connection with the new Customer Gateway IP (`y.y.y.y`)                                        | MuleSoft Admin |
| 2   | **Runtime Manager → VPCs → VPNs → Static Routes** (if static) | Add new static routes pointing to the new VPN; remove old static routes from old VPN                            | MuleSoft Admin |
| 3   | **Runtime Manager → VPCs → Firewall Rules**                   | Review and update VPC internal firewall rules if the destination subnet ranges have changed in Datacenter Y     | MuleSoft Admin |
| 4   | **Runtime Manager → Applications → Properties**               | Update any application-level properties that contain hardcoded IPs of backend systems if those IPs have changed | App Dev Team   |
| 5   | **Runtime Manager → VPCs → DNS Settings**                     | Update internal DNS server IPs if the DNS infrastructure has also migrated to Datacenter Y                      | MuleSoft Admin |
| 6   | **Anypoint Platform → Access Management → Environments**      | No change required unless environments are being restructured                                                   | —              |

### 3.2 Network / Infrastructure Changes

| #   | Location                                       | What to Change                                                                                                                           | Who              |
| --- | ---------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- | ---------------- |
| 7   | **New Customer Gateway Device (Datacenter Y)** | Configure IPsec tunnels using PSK and CloudHub external IPs from the downloaded VPN config file                                          | Network Team     |
| 8   | **Datacenter Y Perimeter Firewall**            | Allow UDP 500, UDP 4500, IP Protocol 50 from CloudHub external IPs; allow application traffic from CloudHub VPC CIDR to internal subnets | Network Team     |
| 9   | **BGP Configuration (Datacenter Y)**           | Advertise on-prem routes to CloudHub with correct ASN; initially use AS Path prepending to deprioritize                                  | Network Team     |
| 10  | **BGP Configuration (Datacenter X)**           | During cutover, prepend AS Path to make Datacenter X routes less preferred                                                               | Network Team     |
| 11  | **Internal DNS Servers**                       | Update DNS records if backend system hostnames resolve to new IPs in Datacenter Y                                                        | Network/DNS Team |
| 12  | **Load Balancers**                             | If a Global Server Load Balancer (GSLB) sits in front of backend services, update its pool to point to Datacenter Y servers              | Network Team     |

### 3.3 Application-Level Changes

| #   | Location                                                                    | What to Change                                                                                                                              | Who               |
| --- | --------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- | ----------------- |
| 13  | **Mule App Property Files** (`src/main/resources/*.properties` or `*.yaml`) | Update any hardcoded backend IPs/hostnames if they have changed                                                                             | App Dev Team      |
| 14  | **Mule App Trust Stores** (`src/main/resources/truststore.jks`)             | Import new SSL certificates if backend systems in Datacenter Y present different TLS certificates                                           | App Dev Team      |
| 15  | **API Manager Policies**                                                    | Review any IP-whitelisting policies that reference old Datacenter X IPs                                                                     | API Manager Admin |
| 16  | **Connected Apps / External Consumers**                                     | If external systems call MuleSoft APIs over the VPN, notify them of any IP changes on the MuleSoft side (CloudHub DLB IPs remain unchanged) | Integration Team  |

---

## 4. Risk Register

| #   | Risk                                                                                       | Likelihood | Impact     | Mitigation                                                                                                                              |
| --- | ------------------------------------------------------------------------------------------ | ---------- | ---------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| R1  | **IP Subnet Overlap** — CloudHub VPC CIDR overlaps with Datacenter Y subnets               | Medium     | 🔴 Critical | Perform a CIDR overlap check before creating the VPN. If overlap exists, a **new VPC** must be provisioned with a non-overlapping CIDR. |
| R2  | **Tunnel Fails to Establish** — IKE Phase 1 or Phase 2 negotiation failure                 | Medium     | 🟡 High     | Validate that encryption algorithms, DH groups, and PSK match on both sides. Use the VPN diagnostic logs in Runtime Manager.            |
| R3  | **Asymmetric Routing** — Traffic goes out one tunnel and returns via another               | Medium     | 🟡 High     | Ensure both tunnels of the new VPN are configured. Use BGP to control routing symmetry.                                                 |
| R4  | **Application Timeouts During Cutover** — Brief connectivity drop during route convergence | Low        | 🟡 High     | Schedule cutover during a maintenance window. BGP convergence is typically < 30 seconds.                                                |
| R5  | **DNS Resolution Failure** — Applications resolve old IPs after migration                  | Medium     | 🟡 High     | Pre-update DNS records with a low TTL (e.g., 60s) days before cutover. Verify VPC DNS settings in Anypoint Platform.                    |
| R6  | **Firewall Blocks Traffic** — New datacenter firewall not configured                       | Medium     | 🔴 Critical | Pre-validate firewall rules with test traffic before the cutover window.                                                                |
| R7  | **Certificate Mismatch** — Backend systems in Datacenter Y present new TLS certificates    | Low        | 🟡 High     | Obtain and import new certificates into application trust stores before cutover.                                                        |
| R8  | **MTU / Fragmentation Issues** — Packet size exceeds tunnel MTU (typically 1436 bytes)     | Low        | 🟡 Medium   | Set TCP MSS clamping on the Customer Gateway to 1379 bytes.                                                                             |
| R9  | **Loss of Old Tunnel Before New is Validated** — Premature decommission                    | Low        | 🔴 Critical | Never delete the old VPN until the new tunnel has been stable for at least 48 hours.                                                    |
| R10 | **Hardcoded IPs in Mule Applications** — Apps bypass DNS                                   | Medium     | 🟡 High     | Audit all Mule applications for hardcoded IPs before migration. Replace with hostnames or externalized properties.                      |

---

## 5. Detailed Migration Steps

### Phase 0: Discovery & Pre-Migration (T-14 days)

1. **Inventory all Mule Applications** that use the VPN to communicate with on-premises systems. For each application, document:
   - Application name
   - Backend systems it connects to (hostname and IP)
   - Connector type (HTTP, Database, SFTP, Email, etc.)
   - Whether connection properties are externalized or hardcoded
2. **Confirm Datacenter Y Network Details** with the network team:
   - New Customer Gateway public IP address (`y.y.y.y`)
   - BGP ASN for the new gateway (if using BGP)
   - Internal subnet ranges that CloudHub needs to reach
   - Required IKE/IPsec parameters (encryption, hashing, DH group, lifetime)
3. **Validate CIDR Compatibility:**
   - CloudHub VPC CIDR (e.g., `10.0.0.0/16`) must **not** overlap with any Datacenter Y internal subnets.
4. **Pre-configure DNS:**
   - Lower the TTL on DNS records for backend systems to 60 seconds (if applicable).
5. **Notify Stakeholders:**
   - Send a communication to all application teams about the upcoming migration window.

### Phase 1: Create New VPN in Anypoint Platform (T-7 days)

1. Log in to **Anypoint Platform** → **Runtime Manager** → **VPCs**.
2. Select your VPC → go to the **VPNs** tab.
3. Click **Create VPN** and fill in:
   - **Name:** `vpn-datacenter-y`
   - **Remote IP Address:** `y.y.y.y` (the new Customer Gateway IP)
   - **Routing:** `BGP` (preferred) — enter the remote BGP ASN
   - **Tunnel Configuration:** Auto-generate or manually specify PSK and inside tunnel IPs
4. Click **Create VPN**.
5. **Download the VPN Configuration File** — this contains:
   - CloudHub external tunnel IPs
   - Pre-Shared Keys for Tunnel 1 and Tunnel 2
   - Inside tunnel IP addresses
   - BGP peer IPs (if BGP)
6. Share this configuration file securely with the network team.

### Phase 2: Network Team Configures Datacenter Y (T-5 days)

1. Network team configures the Customer Gateway device using the MuleSoft VPN config file.
2. Network team configures **both** Tunnel 1 and Tunnel 2 for redundancy.
3. Network team verifies that the **perimeter firewall** allows:
   - UDP 500 & 4500, IP Protocol 50 (for IPsec)
   - Application traffic from CloudHub VPC CIDR to required internal subnets
4. **BGP Setup:** Advertise on-prem routes to CloudHub but with **higher AS Path** (deprioritized) so traffic still flows over the old Datacenter X tunnel.
5. Verify tunnel status:
   - In Anypoint Platform → VPNs → the new VPN should show Tunnel 1 and/or Tunnel 2 as **UP**.

### Phase 3: Testing & Validation (T-3 days)

1. **Network Connectivity Test:**
   - Deploy a test Mule application (or MuleSoft Network Tools) in the VPC.
   - Test `ping`, `telnet`, `traceroute` to backend IPs in Datacenter Y through the new VPN tunnel.
   - Verify that responses come back via the new tunnel (check traceroute hops).
2. **Application-Level Test:**
   - If you have a Sandbox/QA environment in CloudHub, temporarily point a non-production Mule application to a Datacenter Y backend endpoint and run test transactions.
3. **DNS Verification:**
   - From the test Mule app, resolve hostnames and confirm they point to the expected Datacenter Y IPs.
4. **TLS/Certificate Test:**
   - If backends in Datacenter Y use new TLS certificates, test that the Mule application's truststore accepts them without `PKIX path building failed` errors.

### Phase 4: Traffic Cutover (T-Day, Maintenance Window)

**Duration:** 15-30 minutes (BGP), 30-60 minutes (Static)

#### For BGP Routing:
1. Network team **removes AS Path prepending** on Datacenter Y → it becomes the preferred route.
2. Network team **adds AS Path prepending** on Datacenter X → it becomes the backup route.
3. BGP reconverges within **10-30 seconds**.
4. Monitor application logs in Runtime Manager for errors or timeouts.
5. Run end-to-end health checks on all critical Mule applications.

#### For Static Routing:
1. In Anypoint Platform → VPNs → New VPN → Add the required **static routes** (e.g., `192.168.0.0/16`).
2. In Anypoint Platform → VPNs → Old VPN → **Remove the static routes**.
3. Wait 1-2 minutes for route propagation.
4. Monitor application logs and run health checks.

### Phase 5: Observation & Decommission (T+1 to T+7 days)

1. Keep both VPN connections active for at least **48-72 hours**.
2. Monitor application logs daily for any intermittent connectivity issues.
3. Verify that **zero traffic** flows through the old Datacenter X tunnel (check tunnel metrics in Runtime Manager or ask the network team to check their gateway counters).
4. Once confirmed stable:
   - Delete the old VPN connection (`vpn-datacenter-x`) in Anypoint Platform.
   - Network team decommissions the old Customer Gateway and removes firewall rules for CloudHub in Datacenter X.

---

## 6. Rollback Plan

If the cutover fails and applications cannot reach backends through the new tunnel:

| Step | Action                                                                                                | Time    |
| ---- | ----------------------------------------------------------------------------------------------------- | ------- |
| 1    | **BGP:** Network team re-prepends AS Path on Datacenter Y and removes prepending on Datacenter X      | < 1 min |
| 2    | **Static:** Re-add static routes to the old VPN and remove them from the new VPN in Anypoint Platform | 2-3 min |
| 3    | Verify applications resume normal operation via the old tunnel                                        | 5 min   |
| 4    | Investigate root cause before reattempting cutover                                                    | —       |

> ⚠️ **Critical:** Never delete the old VPN connection until the new tunnel is fully validated and stable.

---

## 7. Post-Migration Checklist

- [ ] All VPN tunnels (Tunnel 1 & 2) for the new VPN show as **UP** in Runtime Manager
- [ ] All Mule applications are processing requests without errors
- [ ] DNS resolves to the correct Datacenter Y IPs
- [ ] No traffic flowing through the old Datacenter X VPN (verified via tunnel metrics)
- [ ] Old VPN connection deleted from Anypoint Platform
- [ ] Old firewall rules for CloudHub removed from Datacenter X
- [ ] All stakeholders notified of successful migration
- [ ] Documentation updated (this README, runbooks, network diagrams)

---

*Last Updated: February 2026*
