# MuleSoft CloudHub: Email Exchange Server Migration Guide

## Exchange Server Migration Impact on CloudHub Applications

This document provides a comprehensive guide for adapting MuleSoft CloudHub applications when the corporate Email Exchange Servers migrate to a new datacenter, a new Exchange Server version, or to Microsoft 365 / Exchange Online.

---

## Table of Contents

1. [Theory: How Mule Applications Interact with Exchange](#1-theory-how-mule-applications-interact-with-exchange)
2. [Architecture Diagrams](#2-architecture-diagrams)
3. [Complete Change Register](#3-complete-change-register)
4. [Risk Register](#4-risk-register)
5. [Detailed Migration Steps](#5-detailed-migration-steps)
6. [Rollback Plan](#6-rollback-plan)
7. [Post-Migration Checklist](#7-post-migration-checklist)

---

## 1. Theory: How Mule Applications Interact with Exchange

### 1.1 MuleSoft Email Connector

The **MuleSoft Email Connector** supports three standard email protocols:

| Protocol | Port (Plain) | Port (TLS/SSL)                  | Direction | Use Case                                      |
| -------- | ------------ | ------------------------------- | --------- | --------------------------------------------- |
| **SMTP** | 25           | 465 (implicit) / 587 (STARTTLS) | Outbound  | Sending emails (e.g., notifications, reports) |
| **IMAP** | 143          | 993                             | Inbound   | Reading/polling emails from mailboxes         |
| **POP3** | 110          | 995                             | Inbound   | Downloading emails from mailboxes             |

These connectors establish a TCP connection from the CloudHub worker (inside the VPC) through the VPN tunnel to the on-premises Exchange Server. When Exchange migrates, the **target IP/hostname** changes and the connection breaks unless updated.

### 1.2 Exchange Web Services (EWS)

Some Mule applications use the **HTTP Request Connector** to call the **Exchange Web Services (EWS)** SOAP or REST API directly (e.g., `https://mail.company.com/ews/Exchange.asmx`). These connections are made over HTTPS (port 443) and are equally impacted when the Exchange hostname or IP changes.

### 1.3 Authentication Methods

| Method                             | Exchange On-Prem    | Exchange Online / O365  | Impact During Migration                                                            |
| ---------------------------------- | ------------------- | ----------------------- | ---------------------------------------------------------------------------------- |
| **Basic Auth** (username/password) | ✅ Supported         | ❌ Deprecated (Oct 2022) | If migrating to O365, you **must** switch to OAuth 2.0. This is a **code change**. |
| **NTLM**                           | ✅ Supported         | ❌ Not supported         | Must switch to OAuth 2.0 or Modern Auth                                            |
| **OAuth 2.0** (Client Credentials) | ✅ Supported (2016+) | ✅ Required              | No change needed if already using OAuth 2.0                                        |

> ⚠️ **Critical:** If you are migrating from on-premises Exchange to Office 365, **Basic Authentication will not work**. Applications must be refactored to use OAuth 2.0 with Azure AD App Registration. This is the single highest-risk change in an Exchange migration.

### 1.4 TLS Certificates & Trust Stores

MuleSoft applications use a **TLS Context** with a **Trust Store** (`truststore.jks`) to validate the SSL certificate presented by the Exchange Server. When Exchange migrates:

- **Same Certificate Authority (CA):** No change needed if the new Exchange uses a certificate signed by the same CA already trusted.
- **New Internal CA:** You must export the new Root CA certificate and import it into the Mule app's `truststore.jks`.
- **Public CA (e.g., DigiCert, Let's Encrypt):** No change needed — these are trusted by default in the JVM's cacerts.

### 1.5 DNS Resolution Flow

```mermaid
graph LR
    MuleApp["Mule App"] -->|1. Resolves hostname| VPC_DNS["VPC DNS Server"]
    VPC_DNS -->|2. Forwards query| Corp_DNS["Corporate DNS (via VPN)"]
    Corp_DNS -->|3. Returns IP| VPC_DNS
    VPC_DNS -->|4. Returns IP| MuleApp
    MuleApp -->|5. Connects to IP| Exchange["Exchange Server"]
```

If your VPC DNS settings point to the old datacenter's DNS servers, and those servers are also migrating, you must update the **VPC DNS configuration** in Anypoint Platform.

---

## 2. Architecture Diagrams

### 2.1 Current State (Before Exchange Migration)

```mermaid
graph TD
    subgraph CloudHub_VPC ["CloudHub VPC"]
        MuleApp["Mule Application"]
        EmailConn["Email / HTTP Connector"]
    end

    subgraph DC_X ["Datacenter X (Current)"]
        FW_X["Firewall"]
        Exchange_X["Exchange Server (mail.company.com = 10.1.1.50)"]
    end

    MuleApp --> EmailConn
    EmailConn -- "SMTP/IMAP/EWS over VPN" --- FW_X
    FW_X --- Exchange_X
```

### 2.2 During Migration (Parallel Testing)

```mermaid
graph TD
    subgraph CloudHub_VPC ["CloudHub VPC"]
        MuleApp_Prod["Mule App (Production)"]
        MuleApp_Test["Mule App (Sandbox/QA)"]
        EmailConn_Prod["Email Connector"]
        EmailConn_Test["Email Connector"]
    end

    subgraph DC_X ["Datacenter X (Current)"]
        Exchange_X["Old Exchange (10.1.1.50)"]
    end

    subgraph DC_Y ["Datacenter Y (New)"]
        FW_Y["New Firewall"]
        Exchange_Y["New Exchange (10.2.1.50)"]
    end

    MuleApp_Prod --> EmailConn_Prod
    EmailConn_Prod -- "Production Traffic" --- Exchange_X
    MuleApp_Test --> EmailConn_Test
    EmailConn_Test -- "Test Traffic" --- FW_Y --- Exchange_Y
```

### 2.3 Final State (Post Exchange Migration)

```mermaid
graph TD
    subgraph CloudHub_VPC ["CloudHub VPC"]
        MuleApp["Mule Application"]
        EmailConn["Email / HTTP Connector"]
    end

    subgraph DC_Y ["Datacenter Y (New)"]
        FW_Y["New Firewall"]
        Exchange_Y["New Exchange (mail.company.com = 10.2.1.50)"]
    end

    MuleApp --> EmailConn
    EmailConn -- "SMTP/IMAP/EWS over VPN" --- FW_Y
    FW_Y --- Exchange_Y
```

---

## 3. Complete Change Register

### 3.1 Anypoint Platform Changes

| #   | Location                                          | What to Change                           | Details                                                                                        | Who            |
| --- | ------------------------------------------------- | ---------------------------------------- | ---------------------------------------------------------------------------------------------- | -------------- |
| 1   | **Runtime Manager → App → Settings → Properties** | `email.host` / `smtp.host` / `imap.host` | Update from old hostname/IP to new Exchange hostname/IP                                        | App Dev Team   |
| 2   | **Runtime Manager → App → Settings → Properties** | `email.port`                             | Update if port mapping has changed (e.g., 25 → 587)                                            | App Dev Team   |
| 3   | **Runtime Manager → App → Settings → Properties** | `email.username` / `email.password`      | Update if service account credentials have changed or been recreated in the new Exchange       | App Dev Team   |
| 4   | **Runtime Manager → App → Settings → Properties** | `ews.url` / `exchange.endpoint`          | Update EWS endpoint URL if applications use HTTP connector to call Exchange APIs               | App Dev Team   |
| 5   | **Runtime Manager → VPCs → DNS Settings**         | VPC internal DNS server IPs              | Update if the corporate DNS servers have also migrated to Datacenter Y                         | MuleSoft Admin |
| 6   | **Runtime Manager → VPCs → Firewall Rules**       | VPC internal firewall                    | Add rules allowing outbound traffic to the new Exchange subnet on ports 25/465/587/143/993/443 | MuleSoft Admin |

### 3.2 Mule Application Code Changes

| #   | Location                           | What to Change                       | Details                                                                                                                                         | Who          |
| --- | ---------------------------------- | ------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------- | ------------ |
| 7   | **`global.xml`** (Global Elements) | Email Connector Configuration        | Ensure `host`, `port`, `user`, `password` all use property placeholders (`${smtp.host}`) rather than hardcoded values                           | App Dev Team |
| 8   | **`global.xml`** (Global Elements) | HTTP Request Configuration (for EWS) | Ensure the `basePath` or `url` uses a property placeholder                                                                                      | App Dev Team |
| 9   | **`global.xml`** (TLS Context)     | Trust Store path and password        | If the new Exchange uses a new certificate from an internal CA, replace `truststore.jks` in `src/main/resources/`                               | App Dev Team |
| 10  | **`global.xml`** (TLS Context)     | TLS Protocol Version                 | If the new Exchange enforces TLS 1.2+ only, ensure the connector's TLS context is configured for TLS 1.2                                        | App Dev Team |
| 11  | **`pom.xml`**                      | Email Connector version              | If migrating to O365 with OAuth 2.0, you may need to upgrade to the latest Email Connector that supports OAuth                                  | App Dev Team |
| 12  | **OAuth 2.0 Config** (new)         | Client ID, Client Secret, Token URL  | Required **only** if migrating from Basic Auth to OAuth 2.0 (e.g., for O365). Register an Azure AD App and configure `client_credentials` grant | App Dev Team |

### 3.3 Network / Infrastructure Changes

| #   | Location                   | What to Change      | Details                                                                                                                                 | Who            |
| --- | -------------------------- | ------------------- | --------------------------------------------------------------------------------------------------------------------------------------- | -------------- |
| 13  | **Datacenter Y Firewall**  | Inbound rules       | Allow TCP 25, 465, 587, 143, 993, 443 from CloudHub VPC CIDR block                                                                      | Network Team   |
| 14  | **Corporate DNS**          | A/CNAME records     | Update `mail.company.com` (or equivalent) to resolve to the new Exchange IP in Datacenter Y                                             | DNS Team       |
| 15  | **Exchange Server Config** | Receive Connectors  | Ensure the new Exchange allows SMTP relay from the CloudHub VPC CIDR IP range                                                           | Exchange Admin |
| 16  | **Exchange Server Config** | Mailbox permissions | Ensure service accounts used by Mule apps are provisioned in the new Exchange with the correct permissions (Send As, Full Access, etc.) | Exchange Admin |
| 17  | **Load Balancer / VIP**    | Virtual IP mapping  | If Exchange is behind a load balancer, ensure the VIP is configured on the new infrastructure                                           | Network Team   |

---

## 4. Risk Register

| #   | Risk                                                                                                    | Likelihood               | Impact     | Mitigation                                                                                                        |
| --- | ------------------------------------------------------------------------------------------------------- | ------------------------ | ---------- | ----------------------------------------------------------------------------------------------------------------- |
| R1  | **Authentication Failure** — Basic Auth no longer supported on new Exchange or O365                     | High (if moving to O365) | 🔴 Critical | Pre-audit all Mule apps for auth method. Implement OAuth 2.0 well before cutover.                                 |
| R2  | **Certificate Rejection** — Mule app rejects new Exchange TLS certificate (`PKIX path building failed`) | Medium                   | 🔴 Critical | Obtain and import the new Exchange certificate into `truststore.jks`. Test in Sandbox first.                      |
| R3  | **DNS Stale Cache** — Mule app resolves old IP from cached DNS                                          | Medium                   | 🟡 High     | Lower DNS TTL to 60s at least 48 hours before cutover. Restart Mule apps after DNS update to clear JVM DNS cache. |
| R4  | **Firewall Blocks Email Traffic** — New datacenter firewall missing rules for CloudHub CIDR             | Medium                   | 🔴 Critical | Pre-validate rules in Datacenter Y with test Mule app before production cutover.                                  |
| R5  | **Service Account Not Provisioned** — Account doesn't exist on new Exchange                             | Medium                   | 🟡 High     | Exchange admin must recreate or migrate service accounts with identical permissions.                              |
| R6  | **SMTP Relay Denied** — New Exchange doesn't allow relay from CloudHub IPs                              | Medium                   | 🔴 Critical | Pre-configure the Exchange Receive Connector to allow relay from CloudHub VPC CIDR.                               |
| R7  | **Port Mismatch** — New Exchange uses different port (e.g., enforces 587 instead of 25)                 | Low                      | 🟡 Medium   | Verify port requirements with Exchange admin. Update `email.port` property accordingly.                           |
| R8  | **Email Duplication or Loss** — IMAP polling reads same emails twice or misses during cutover           | Low                      | 🟡 Medium   | Use IMAP `SEEN` flag or watermarking strategies. Coordinate IMAP cutover with mailbox migration schedule.         |
| R9  | **TLS Version Incompatibility** — New Exchange requires TLS 1.2+ but Mule app sends TLS 1.0             | Low                      | 🟡 High     | Configure TLS Context in the Mule app to use TLS 1.2 minimum.                                                     |
| R10 | **Timeout from Network Latency** — New datacenter has higher latency                                    | Low                      | 🟡 Medium   | Increase connector timeout values in Runtime Manager properties if necessary.                                     |

---

## 5. Detailed Migration Steps

### Phase 0: Discovery & Audit (T-14 days)

1. **Identify Impacted Applications:**
   - In Anypoint Platform → Runtime Manager → Applications, search for apps that use:
     - `email:smtp-config` (SMTP connector)
     - `email:imap-config` (IMAP connector)
     - `email:pop3-config` (POP3 connector)
     - HTTP Request configs pointing to Exchange EWS endpoints
   - Use `grep` across your Mule project repositories for keywords: `smtp`, `imap`, `pop3`, `ews`, `Exchange.asmx`, `mail.company.com`.

2. **For Each Application, Document:**

   | Field                 | Example Value                          |
   | --------------------- | -------------------------------------- |
   | Application Name      | `notification-service`                 |
   | Environment           | Production                             |
   | Connector Type        | SMTP (Email Connector)                 |
   | Current Host Property | `smtp.host=mail.company.com`           |
   | Current Port Property | `smtp.port=587`                        |
   | Auth Method           | Basic Auth (username/password)         |
   | Externalized?         | ✅ Yes (Runtime Manager Properties)     |
   | Trust Store?          | `truststore.jks` with internal CA cert |

3. **Verify Property Externalization:**
   - For each app, check that connection properties are **not hardcoded** in `global.xml` or Mule flow XML files.
   - If hardcoded → file a code change to externalize them using `${property.name}` placeholders.

### Phase 1: Code Preparation (T-10 days)

1. **Update Trust Stores (if required):**
   - Obtain the new Exchange Server's SSL certificate (or the Root CA certificate) from the Exchange admin.
   - Import it into the application trust store:
     ```bash
     keytool -importcert -alias new-exchange-cert \
       -file new-exchange-ca.cer \
       -keystore src/main/resources/truststore.jks \
       -storepass changeit
     ```
   - Commit the updated `truststore.jks` to your Git repository.

2. **OAuth 2.0 Migration (if migrating to O365):**
   - Register an application in **Azure Active Directory**:
     - Application type: Web
     - API Permissions: `Mail.Send`, `Mail.Read`, `Mail.ReadWrite` (Application permissions)
     - Grant admin consent
   - Note the **Client ID**, **Client Secret**, and **Tenant ID**.
   - Update the Mule app's Email Connector configuration to use OAuth 2.0:
     ```xml
     <email:smtp-config name="SMTP_Config">
       <email:smtps-connection host="smtp.office365.com" port="587">
         <email:security>
           <email:oauth2-authorization-code
             clientId="${oauth.clientId}"
             clientSecret="${oauth.clientSecret}"
             tokenUrl="https://login.microsoftonline.com/${oauth.tenantId}/oauth2/v2.0/token"
             scopes="https://outlook.office365.com/.default" />
         </email:security>
       </email:smtps-connection>
     </email:smtp-config>
     ```
   - Add the new OAuth properties to Runtime Manager.

3. **Build and Deploy to Sandbox:**
   - Build the updated application: `mvn clean package -DskipTests`
   - Deploy to the **Sandbox** environment in CloudHub.

### Phase 2: Pre-Production Testing (T-5 days)

1. **Update Sandbox Properties:**
   - In Runtime Manager → Sandbox App → Settings → Properties:
     - `smtp.host` = new Exchange test hostname
     - `smtp.port` = 587 (or as specified)
     - `smtp.username` = test service account
     - `smtp.password` = test password
2. **Send Test Emails:**
   - Trigger the Mule flow that sends emails.
   - Verify emails are received at the destination mailbox.
3. **Test IMAP Polling (if applicable):**
   - Send a test email to the monitored mailbox.
   - Verify the Mule app picks it up via IMAP.
4. **Review Logs:**
   - Check Runtime Manager logs for any `javax.mail`, `PKIX`, or `Connection refused` errors.

### Phase 3: Production Cutover (T-Day, Maintenance Window)

**Duration:** 15-30 minutes per application

1. **Update Production Properties:**
   - In Runtime Manager → Production App → Settings → Properties:
     - Update `smtp.host`, `imap.host`, `ews.url`, `email.port`, credentials as needed.
2. **Apply Changes:**
   - Click "Apply Changes" → this triggers a **zero-downtime rolling restart** of the Mule application.
   - Both the old and new workers run briefly; the new worker picks up the updated properties.
3. **Verify:**
   - Trigger a test transaction (or wait for the next scheduled trigger).
   - Check logs for successful email send/receive.
   - Confirm no `Connection refused`, `Authentication failed`, or TLS errors.
4. **Repeat** for each impacted application.

### Phase 4: Post-Cutover Monitoring (T+1 to T+7 days)

1. Monitor application logs daily for any intermittent email failures.
2. Check email delivery reports in the new Exchange admin center.
3. Validate that IMAP polling applications continue to process emails correctly.
4. Confirm with business users that notification emails are being received.

---

## 6. Rollback Plan

If email connectivity fails after cutover:

| Step | Action                                                                                                        | Time    |
| ---- | ------------------------------------------------------------------------------------------------------------- | ------- |
| 1    | In Runtime Manager → Production App → Properties, revert `smtp.host` / `imap.host` to the old Exchange values | 1 min   |
| 2    | Click "Apply Changes" to restart the app with old properties                                                  | 2-3 min |
| 3    | Verify emails are flowing again via the old Exchange Server                                                   | 5 min   |
| 4    | Investigate root cause (firewall, auth, cert, DNS) before retry                                               | —       |

> ⚠️ **Note:** Rollback is only possible while the old Exchange Server is still operational. Coordinate with the Exchange team to keep the old server running during the observation period.

---

## 7. Post-Migration Checklist

- [ ] All impacted Mule applications identified and documented
- [ ] Trust stores updated with new Exchange certificates (if applicable)
- [ ] OAuth 2.0 implemented (if migrating to O365)
- [ ] Sandbox testing completed successfully (send + receive)
- [ ] Production properties updated and applied
- [ ] Production email send/receive verified in logs
- [ ] IMAP polling verified (if applicable)
- [ ] No `PKIX`, `Connection refused`, or `Authentication failed` errors in logs
- [ ] DNS resolving to new Exchange IPs confirmed
- [ ] Exchange Receive Connector allows relay from CloudHub VPC CIDR
- [ ] Business users confirm receipt of notification emails
- [ ] Old Exchange Server decommissioned (after observation period)
- [ ] Documentation updated

---

*Last Updated: February 2026*
