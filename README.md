# Microsoft Entra ID → Dropbox Business | SCIM 2.0 Automated Identity Provisioning

## Project Overview

This project demonstrates the implementation of **automated identity provisioning between Microsoft Entra ID and Dropbox Business using System for Cross-domain Identity Management (SCIM) 2.0**.

The objective was to automate the management of user accounts, groups, group memberships, and account lifecycle changes within a SaaS application through a centralized identity platform.

The project includes enterprise application configuration, SCIM connectivity, attribute mapping, automated provisioning, lifecycle management, provisioning log analysis, controlled failure injection, troubleshooting, and final verification.

### Project Objectives

- Integrate Microsoft Entra ID with Dropbox Business using SCIM 2.0.
- Automate user account provisioning and attribute synchronization.
- Provision security groups and synchronize group memberships.
- Validate account deactivation and reactivation.
- Monitor provisioning operations and investigate synchronization issues.
- Introduce and remediate an intentional attribute-mapping misconfiguration.
- Verify identity data accuracy and the final provisioning configuration.

---

## Technologies Used

| Technology | Purpose |
|---|---|
| Microsoft Entra ID | Centralized identity source |
| Entra Enterprise Applications | Dropbox Business application integration |
| Microsoft Entra Provisioning Service | Automated identity synchronization |
| SCIM 2.0 | Standardized identity provisioning protocol |
| HTTPS | Secure communication with the target application |
| Dropbox Business | Target SaaS application |
| Entra Provisioning Logs | Provisioning monitoring and troubleshooting |
| Provision on Demand | Targeted synchronization testing |

---

## Architecture Diagram

The architecture illustrates how Microsoft Entra ID manages source identities, how the provisioning service processes assignments and attribute mappings, and how Dropbox Business receives identity lifecycle changes through SCIM 2.0.

```mermaid
flowchart LR
    subgraph SOURCE["MICROSOFT ENTRA ID"]
        direction TB
        A["Users and Groups"]
        B["Application Assignments"]
        C["Account Status"]
    end

    subgraph ENGINE["ENTRA PROVISIONING"]
        direction TB
        D["Dropbox Enterprise Application"]
        E["Provisioning Service"]
        F["Attribute Mappings"]
        D --> E
        E --> F
    end

    subgraph TARGET["DROPBOX BUSINESS"]
        direction TB
        G["User Accounts"]
        H["Groups and Memberships"]
        I["Active / Suspended Status"]
    end

    A --> D
    B --> D
    C --> D

    F -->|"SCIM 2.0 over HTTPS"| G
    F -->|"Group Synchronization"| H
    F -->|"Lifecycle Updates"| I

    E -.-> J["Provisioning Logs"]
    J -.-> K["Monitoring and Troubleshooting"]

    style SOURCE fill:#e8f1ff,stroke:#3273c5,color:#17365d
    style ENGINE fill:#f0eaff,stroke:#8055b5,color:#39235c
    style TARGET fill:#e5f6ee,stroke:#27936b,color:#174c38
    style J fill:#fff4d9,stroke:#c99b36,color:#604713
    style K fill:#fff4d9,stroke:#c99b36,color:#604713
```

### Architecture Components

**1. Microsoft Entra ID — Identity Source**

Microsoft Entra ID maintains the source identities, group memberships, application assignments, and account status used by the provisioning integration.

**2. Entra Enterprise Application**

The Dropbox Business enterprise application provides the configuration interface for application assignments, provisioning settings, and attribute mappings.

**3. Microsoft Entra Provisioning Service**

The provisioning service evaluates identities within the configured synchronization scope, processes attribute mappings, and performs provisioning operations against the target application.

**4. SCIM 2.0 over HTTPS**

SCIM provides the standardized interface used to synchronize identity information and lifecycle changes with Dropbox Business.

**5. Dropbox Business — Target Application**

Dropbox Business receives the provisioned users, groups, membership changes, and account-status updates.

**6. Monitoring and Troubleshooting**

Microsoft Entra provisioning logs and Provision on Demand provide visibility into synchronization activity, troubleshooting results, and verification.

---

## Implementation

### Phase 1 — Environment Setup

Established the Dropbox Business test environment and prepared Microsoft Entra ID for automated provisioning.

Key activities:

- Configured the Dropbox Business test environment.
- Prepared test users and groups.
- Reviewed the identity provisioning requirements.
- Identified the expected user and group lifecycle behaviors.

### Phase 2 — Enterprise Application Configuration

Configured the Dropbox Business enterprise application in Microsoft Entra ID.

Key activities:

- Added the Dropbox Business enterprise application.
- Reviewed application integration settings.
- Configured the provisioning integration.
- Prepared application assignments and synchronization scope.

### Phase 3 — SCIM Provisioning Connection

Established the provisioning connection between Microsoft Entra ID and Dropbox Business.

Key activities:

- Completed the required authorization process.
- Configured the provisioning connection.
- Verified connectivity between the provisioning service and Dropbox Business.
- Prepared the integration for automated synchronization.

### Phase 4 — User Attribute Mapping

Reviewed and configured the mappings used to synchronize user identity information.

| Dropbox Target Attribute | Microsoft Entra ID Source |
|---|---|
| `userName` | `mail` |
| `externalId` | `objectId` |
| `name.givenName` | `givenName` |
| `name.familyName` | `surname` |
| `active` | Expression using `IsSoftDeleted` |

**Why attribute mapping matters:** Incorrect mappings can create identity-data inconsistencies even when the provisioning service reports a successful operation.

### Phase 5 — Automated User Provisioning

Validated the creation and synchronization of two test identities:

- **Alex Carter**
- **Jordan Lee**

The test verified that user identity attributes from Microsoft Entra ID were synchronized into Dropbox Business.

Validation included confirming that provisioned identities appeared in the target application with the expected attributes.

### Phase 6 — Group Provisioning

Configured and validated group synchronization between Microsoft Entra ID and Dropbox Business.

| Dropbox Target Attribute | Microsoft Entra ID Source |
|---|---|
| `displayName` | `displayName` |
| `externalId` | `objectId` |
| `members` | `members` |

**Test group:** `SCIM-Dropbox-Test-Group`

Testing included:

- Synchronizing the test group.
- Verifying group membership in Dropbox Business.
- Removing Jordan Lee from the source group.
- Confirming the updated group membership in Dropbox Business.

**Final result:** Alex Carter remained the only member of the synchronized test group.

### Phase 7 — Identity Lifecycle Management

Tested account deactivation and reactivation using Microsoft Entra ID as the source of identity status.

#### Account Deactivation

1. Disabled Jordan Lee in Microsoft Entra ID.
2. Allowed the provisioning service to process the lifecycle change.
3. Verified that the corresponding Dropbox Business account became suspended.

#### Account Reactivation

1. Re-enabled Jordan Lee in Microsoft Entra ID.
2. Triggered and verified the corresponding provisioning update.
3. Confirmed that the Dropbox Business account returned to an active state.
4. Reviewed the provisioning logs.

**Result:** The reactivation was recorded as a successful `Update` operation.

This demonstrated the ability to manage SaaS account status through the centralized identity provisioning process.

### Phase 8 — Provisioning Logs and Monitoring

Used Microsoft Entra provisioning logs to review and validate synchronization activity.

Activities included:

- Reviewing provisioning operations and their statuses.
- Investigating user and group synchronization events.
- Using Provision on Demand for targeted testing.
- Comparing source attributes against target application values.
- Confirming the results of provisioning changes.

---

## Controlled Troubleshooting and Failure Injection

### Scenario: Incorrect User Attribute Mapping

A deliberate mapping error was introduced to demonstrate the importance of validating identity data in the target application rather than relying exclusively on successful provisioning logs.

### 1. Failure Injection

Automatic provisioning was temporarily paused.

The source attribute mapping for `name.familyName` was intentionally changed:

| Configuration | Source Attribute |
|---|---|
| Correct mapping | `surname` |
| Incorrect mapping | `givenName` |

Provision on Demand was then executed for Alex Carter.

### 2. Observed Behavior

The provisioning operation completed successfully.

However, Dropbox Business displayed the user's name incorrectly:

| Expected | Actual |
|---|---|
| Alex Carter | Alex Alex |

### 3. Root Cause

The `name.familyName` target attribute was incorrectly mapped to the Entra ID `givenName` source attribute.

The provisioning service transmitted the configured data successfully, but the mapping configuration caused an incorrect value to appear in Dropbox Business.

### 4. Remediation

The following corrective actions were performed:

1. Restored the `name.familyName` mapping to `surname`.
2. Executed Provision on Demand again.
3. Verified the corrected identity attributes in Dropbox Business.
4. Confirmed the user's name displayed as **Alex Carter**.
5. Resumed automatic provisioning.

### 5. Verification and Lessons Learned

The troubleshooting exercise demonstrated that:

- Successful provisioning does not automatically guarantee correct identity data.
- Attribute mappings must be validated against business requirements.
- Provisioning logs are essential for troubleshooting but should be supplemented with target-system verification.
- Controlled failure injection helps validate troubleshooting and recovery procedures.
- Root cause analysis and remediation are important IAM operational skills.

---

## Final Verification

The project concluded with a final review of the integration configuration and synchronized identities.

| Verification Item | Final Result |
|---|---|
| Automatic provisioning | Running |
| Initial synchronization | 100% complete |
| Provisioned test users | 2 |
| Provisioned test groups | 1 |
| User attribute mappings | Verified |
| Alex Carter account | Active |
| Jordan Lee account | Active |
| Test group membership | Alex Carter only |
| Incorrect attribute mapping | Corrected |
| Automatic provisioning after troubleshooting | Resumed |

The final configuration confirmed that the integration was functioning as intended following the lifecycle and troubleshooting tests.

---

## IAM Skills Demonstrated

This project demonstrates hands-on experience with:

- **Identity Lifecycle Management:** Provisioning, deactivation, reactivation, and membership changes.
- **SCIM 2.0:** Standardized SaaS identity provisioning.
- **Enterprise Application Integration:** Connecting Entra ID to a third-party SaaS application.
- **Attribute Mapping:** Translating identity attributes between source and target systems.
- **Group Provisioning:** Synchronizing groups and membership changes.
- **Provisioning Monitoring:** Reviewing synchronization operations and logs.
- **Troubleshooting:** Diagnosing configuration errors and identifying root causes.
- **Failure Injection:** Testing controlled misconfigurations and recovery procedures.
- **Verification:** Confirming technical operation and identity-data accuracy.
- **Identity Governance:** Supporting centralized administration and consistent identity lifecycle controls.

---

## Project Screenshots and Evidence

The repository includes implementation evidence organized by project phase.

```text
Screenshots/
├── 02-Dropbox-Environment-Setup/
├── 03-Entra-Enterprise-Application/
├── 04-SCIM-Connection/
├── 05-Attribute-Mapping/
├── 06-User-Provisioning/
├── 07-Group-Provisioning/
├── 08-Lifecycle-Management/
├── 09-Provisioning-Logs/
├── 10-Troubleshooting/
└── 11-Final-Verification/
```

Selected screenshots will be embedded directly within the relevant README sections after the evidence files are uploaded and reviewed.

**Security Considerations:** All publicly shared evidence should be reviewed to ensure that provisioning credentials, access tokens, tenant identifiers, private email addresses, and other sensitive information are appropriately redacted.

---

## Key Takeaways

This project provided practical experience implementing and troubleshooting automated SaaS identity provisioning using Microsoft Entra ID and SCIM 2.0.

The integration demonstrated how centralized identity management can support user onboarding, account-status changes, group synchronization, and ongoing provisioning operations.

The controlled troubleshooting scenario reinforced an important IAM principle:

**A successful provisioning operation does not necessarily mean that the synchronized identity data is correct.**

Effective IAM operations require accurate configuration, monitoring, root cause analysis, remediation, and independent verification of identity information in the target application.

---

**Project Type:** Identity and Access Management (IAM) | SCIM 2.0 | SaaS Provisioning | Identity Lifecycle Automation
