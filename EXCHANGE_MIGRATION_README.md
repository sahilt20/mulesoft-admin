# MuleSoft CloudHub: Email Exchange Server Migration Guide

This document analyzes the impact of migrating a corporate Email Exchange Server infrastructure (e.g., to a new datacenter or Office 365) on existing MuleSoft applications deployed in CloudHub.

## 1. High-Level Impact Analysis

When the corporate Email Exchange Servers migrate, any MuleSoft application that sends, receives, or reads emails will be impacted. The primary changes will involve updating network routes (via VPN/Transit Gateway) and updating application connection properties (hostnames, IPs, and potentially authentication methods).

**Key Impacts:**
- **Connectivity Changes:** The target IP addresses or hostnames for SMTP/IMAP/POP3 or Exchange Web Services (EWS) will change.
- **Authentication/Security Changes:** If migrating to a newer Exchange server or Office 365, basic authentication may be deprecated in favor of OAuth 2.0. Certificates might also change, requiring updates to Mule trust stores.
- **Firewall/Network Rules:** The new Exchange servers must allow SMTP/IMAP traffic originating from the CloudHub VPC CIDR explicitly.

## 2. Architecture & Flow Diagram

```mermaid
graph TD
    subgraph CloudHub_Platform ["MuleSoft Anypoint Platform"]
        subgraph Runtime_Manager ["Runtime Manager"]
            App_Props["Application Properties / Secrets Manager"]
        end
        subgraph CloudHub_VPC ["CloudHub VPC"]
            MuleApp["Mule Application"]
            Email_Conn["Email Connectors (SMTP, IMAP, or HTTP/EWS)"]
        end
        
        MuleApp --> Email_Conn
        Runtime_Manager -.->|Injects Configs| MuleApp
    end

    subgraph Datacenter_Y ["New Datacenter / Exchange Environment"]
        Firewall_Y["Datacenter Firewall / Load Balancer"]
        New_Exchange["New Exchange Servers (New IP/Hostname)"]
    end

    subgraph Datacenter_X ["Old Datacenter (Decommissioning)"]
        Old_Exchange["Old Exchange Servers (Legacy IP)"]
    end

    Email_Conn -- "Old Connection (To be retired)" --- Old_Exchange
    Email_Conn -- "New Secure Connection" --- Firewall_Y
    Firewall_Y --- New_Exchange
```

## 3. Places to Change Configuration in CloudHub

To ensure your Mule applications continue to work flawlessly with the new Exchange Servers, you need to update configurations in specific locations, primarily driven by how your Mule applications externalize their properties.

### A. Anypoint Runtime Manager (Primary Location)
The preferred best practice in MuleSoft is to externalize connection details (Hosts, Ports, Credentials) into Property files injected via Runtime Manager.

1. **Navigate to:** Runtime Manager -> Applications -> Select your specific application -> **Settings** -> **Properties** tab.
2. **Properties to Update:** Look for keys typically named like:
   - `email.host` or `smtp.host` -> Update from old IP/Hostname to the new Exchange Hostname (e.g., `smtp.newdatacenter.company.com`).
   - `email.port` -> Ensure the port remains the same (e.g., `587` for secure SMTP) unless the new architecture dictates a change.
   - `email.username` / `email.password` -> Update if the service account credentials have changed.

### B. Mule Project Code (Anypoint Studio)
If properties are not externalized correctly in Runtime Manager, or if the migration involves changing the *authentication method* (e.g., moving from Basic Auth to OAuth 2.0 or upgrading the Email Connector version), you must make changes in the code.

1. **Global Elements Configuration (`global.xml` or similar):**
   - Locate the **Email Connector (SMTP/IMAP/POP3)** or **HTTP Request Configuration** (if using Exchange Web Services/REST APIs).
   - Ensure the `Connection` settings use property placeholders (e.g., `${email.host}`) rather than hardcoded IPs.
2. **Trust Stores / Certificates (TLS Context):**
   - If the new Exchange Server uses a new SSL/TLS certificate issued by an internal Root CA, you must obtain the new public certificate and add it to the Mule application's Trust Store (`truststore.jks` located in `src/main/resources`).
   - You must recompile and redeploy the application if truststores are updated.

### C. Network / VPC Level
Ensure that network connectivity between the new Exchange servers and your CloudHub VPC is established.
- Validate that the **Datacenter Y Firewall** allows TCP ports 25, 465, 587 (SMTP), 143, 993 (IMAP) from the CloudHub VPC CIDR block.

## 4. Execution Strategy for Exchange Migration

1. **Discovery:** Identify which specific Mule applications use the Email Connector or connect to Exchange APIs.
2. **Code Readiness:** Pull the code for those apps. Ensure TLS context and connection properties are externalized. 
3. **Pre-Prod Testing:** Deploy the apps to a lower environment (e.g., Sandbox/QA) and point the Runtime Manager properties to the *Test* instance of the new Exchange environment. Send test emails.
4. **Prod Cutover:** During the Exchange Cutover window, update the Runtime Manager properties in Production arrays, apply changes (which triggers a zero-downtime rolling restart of the application), and verify successful email transmission in logs.
