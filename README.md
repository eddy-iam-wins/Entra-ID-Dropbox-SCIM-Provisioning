# Microsoft Entra ID → Dropbox Business | SCIM 2.0 Automated Identity Provisioning

## Project Overview

This project demonstrates the implementation of **automated identity provisioning between Microsoft Entra ID and Dropbox Business using System for Cross-domain Identity Management (SCIM) 2.0**.

The objective was to automate the management of user accounts, groups, group memberships, and account lifecycle changes within a SaaS application through a centralized identity platform.

The project includes enterprise application configuration, SCIM connectivity, attribute mapping, automated provisioning, lifecycle management, provisioning log analysis, controlled failure injection, troubleshooting, and final verification.



> **\* DISCLAIMER: Alex Carter and Jordan Lee are fictional identities created exclusively for testing and demonstration purposes in this IAM lab. Both accounts are test users and do not represent real employees or individuals.**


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

The following architecture diagram illustrates how Microsoft Entra ID manages source identities, how the Microsoft Entra provisioning service processes application assignments and attribute mappings, and how Dropbox Business receives automated identity lifecycle changes through SCIM 2.0 over HTTPS.

![Microsoft Entra ID to Dropbox Business SCIM 2.0 Architecture](Diagrams/Entra-ID-Dropbox-SCIM-Architecture.png)

The architecture demonstrates the end-to-end identity provisioning process, including user account creation, attribute synchronization, group provisioning, membership updates, account suspension, reactivation, and provisioning monitoring.


### Architecture Components

**1. Microsoft Entra ID — Identity Source**

Microsoft Entra ID serves as the centralized identity platform, managing source users, security groups, application assignments, and account status used by the provisioning integration.

**2. Entra Enterprise Application**

The Dropbox Business enterprise application provides the integration configuration for user and group assignments, SCIM provisioning settings, attribute mappings, and synchronization scope.

**3. Microsoft Entra Provisioning Service**

The Microsoft Entra provisioning service automatically processes assigned identities, evaluates attribute mappings, and synchronizes user accounts and group memberships with Dropbox Business.

**4. SCIM 2.0 over HTTPS**

System for Cross-domain Identity Management (SCIM) 2.0 provides the standardized protocol used to exchange identity information between Microsoft Entra ID and Dropbox Business.

**5. Dropbox Business — Target Application**

Dropbox Business receives provisioned users, synchronized groups, membership changes, attribute updates, and account lifecycle changes initiated through Microsoft Entra ID.

**6. Identity Lifecycle Management**

The integration demonstrates automated identity lifecycle operations, including user provisioning, attribute updates, account suspension, account reactivation, and group membership removal.

**7. Monitoring and Troubleshooting**

Microsoft Entra provisioning logs and Provision on Demand provide visibility into synchronization activity, provisioning results, attribute mapping errors, remediation, and final verification.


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


### User Attribute Mapping Configuration

The following screenshot verifies the final SCIM username attribute mapping, where the Dropbox Business `userName` attribute is mapped to the Microsoft Entra ID `mail` attribute. This configuration was validated after updating the original mapping from `userPrincipalName` to `mail`.

![Verified SCIM Username Attribute Mapping](Screenshots/05-Attribute-Mapping/SCIM-Username-Mapping-Verified.png)

### Group Attribute Mapping Configuration

The following screenshot demonstrates the group attribute mappings used for SCIM group synchronization.

![Dropbox Group Attribute Mappings](Screenshots/05-Attribute-Mapping/Dropbox-Group-Attribute-Mappings.png)


### Phase 5 — Automated User Provisioning 

Validated the creation and synchronization of two test identities:

- **Alex Carter**
- **Jordan Lee**

The test verified that user identity attributes from Microsoft Entra ID were synchronized into Dropbox Business.

Validation included confirming that provisioned identities appeared in the target application with the expected attributes.


#### Enterprise Application User Assignments

Users were assigned to the Dropbox Business enterprise application in Microsoft Entra ID to establish the provisioning scope.

![Dropbox Enterprise Application User Assignments](Screenshots/06-User-Provisioning/Dropbox-Enterprise-App-User-Assignments.png)

#### Successful SCIM User Provisioning

The provisioning operation for Alex Carter completed successfully.

![Alex Carter SCIM Provisioning Success](Screenshots/06-User-Provisioning/SCIM-Alex-Carter-Provisioning-Success.png)

#### Initial Synchronization Completed

The Microsoft Entra provisioning service completed the initial synchronization cycle.

![Automatic Provisioning Initial Sync Completed](Screenshots/06-User-Provisioning/Automatic-Provisioning-Initial-Sync-Completed.png)

### Attribute Synchronization Verification

The following screenshot verifies that both test identities, Alex Carter and Jordan Lee, were successfully provisioned and synchronized from Microsoft Entra ID into Dropbox Business.

Both accounts were confirmed as active in Dropbox Business, demonstrating successful user provisioning and identity synchronization.

![Dropbox User Synchronization Verification](Screenshots/05-Attribute-Mapping/SCIM-Dropbox-Users-Synchronization-Verified.png)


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


#### Group Assignment in Microsoft Entra ID

The SCIM test group was assigned to the Dropbox Business enterprise application to establish the group provisioning scope.

![Dropbox SCIM Group Assignment](Screenshots/07-Group-Provisioning/Dropbox-SCIM-Group-Assignment.png)

#### Successful SCIM Group Provisioning

Microsoft Entra ID successfully provisioned the assigned group to Dropbox Business using SCIM 2.0.

![SCIM Group Provisioning Success](Screenshots/07-Group-Provisioning/SCIM-Group-Provisioning-Success.png)

#### Group Membership Verification

The synchronized group and its membership were verified in the Dropbox Business Admin Console.

![Dropbox SCIM Group Membership Verified](Screenshots/07-Group-Provisioning/Dropbox-SCIM-Group-Membership-Verified.png)

#### Group Membership Removal

Jordan Lee was removed from the test group in Microsoft Entra ID. The provisioning service processed the membership change.

![SCIM Group Membership Removal Success](Screenshots/07-Group-Provisioning/SCIM-Group-Membership-Removal-Success.png)

#### Final Group Membership Verification

The updated group membership was verified in Dropbox Business. Alex Carter remained the only member of the synchronized test group.

![Dropbox Group Membership After Removal](Screenshots/07-Group-Provisioning/Dropbox-Group-Membership-After-Removal.png)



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


#### Account Deactivation — Microsoft Entra ID

Jordan Lee's account was disabled in Microsoft Entra ID to initiate the account deactivation test.

![Jordan Lee Entra Account Disabled](Screenshots/08-Lifecycle-Management/Jordan-Lee-Entra-Account-Disabled.png)

#### SCIM Deactivation Verification

The Microsoft Entra provisioning service successfully processed the account deactivation.

![Jordan Lee SCIM Disable Success](Screenshots/08-Lifecycle-Management/Jordan-Lee-SCIM-Disable-Success.png)

#### Dropbox Business Account Suspension

The corresponding Dropbox Business account was verified as suspended.

![Jordan Lee Dropbox Account Suspended](Screenshots/08-Lifecycle-Management/Jordan-Lee-Dropbox-Account-Suspended.png)

#### Account Reactivation — Microsoft Entra ID

Jordan Lee's account was re-enabled in Microsoft Entra ID to initiate the reactivation test.

![Jordan Lee Entra Account Reenabled](Screenshots/08-Lifecycle-Management/Jordan-Lee-Entra-Account-Reenabled.png)

#### SCIM Reactivation Verification

The provisioning service successfully synchronized the account reactivation. The provisioning log recorded this operation as **Update — Success**.

![Jordan Lee SCIM Reactivation Success](Screenshots/08-Lifecycle-Management/Jordan-Lee-SCIM-Enable-Success.png)

#### Dropbox Business Account Reactivated

Jordan Lee's account was verified as active again in Dropbox Business.

![Jordan Lee Dropbox Account Reactivated](Screenshots/08-Lifecycle-Management/Jordan-Lee-Dropbox-Account-Reactivated.png)


### Phase 8 — Provisioning Logs and Monitoring

Used Microsoft Entra provisioning logs to review and validate synchronization activity.

Activities included:

- Reviewing provisioning operations and their statuses.
- Investigating user and group synchronization events.
- Using Provision on Demand for targeted testing.
- Comparing source attributes against target application values.
- Confirming the results of provisioning changes.

---


#### Automatic Provisioning Logs — Jordan Lee

Microsoft Entra ID provisioning logs were reviewed to monitor automated provisioning activity for Jordan Lee and validate synchronization operations.

![Automatic Provisioning Logs Jordan Lee](Screenshots/09-Provisioning-Logs/Automatic-Provisioning-Logs-Jordan-Lee.png)

#### SCIM Attribute Update — Successful Operation

The provisioning logs were used to verify that an identity attribute update was processed successfully by the provisioning service.

![SCIM Attribute Update Success](Screenshots/09-Provisioning-Logs/SCIM-Attribute-Update-Success.png)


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


### Troubleshooting Evidence — Failure Injection and Remediation

The following screenshots document the controlled SCIM attribute-mapping failure, its impact on Dropbox Business, and the corrective actions performed.

#### 1. Incorrect Surname Attribute Mapping

The `name.familyName` mapping was intentionally changed from `surname` to `givenName` to introduce an identity-data synchronization error.

![Incorrect Surname Attribute Mapping](Screenshots/10-Troubleshooting/SCIM-Incorrect-Surname-Attribute-Mapping.png)

#### 2. Modified Attribute Configuration

The modified mapping was reviewed before executing Provision on Demand for Alex Carter.

![Incorrect Mapping Modified Attribute](Screenshots/10-Troubleshooting/SCIM-Incorrect-Mapping-Modified-Attribute.png)

#### 3. Provisioning Operation Reported Success

Microsoft Entra ID reported a successful provisioning operation despite the incorrect attribute mapping.

![Incorrect Mapping Provisioning Success](Screenshots/10-Troubleshooting/SCIM-Incorrect-Mapping-Provisioning-Success.png)

#### 4. Incorrect Identity Data in Dropbox Business

Dropbox Business displayed the incorrect name **Alex Alex**, demonstrating the impact of the mapping misconfiguration.

![Incorrect Mapping Dropbox Impact](Screenshots/10-Troubleshooting/SCIM-Incorrect-Mapping-Dropbox-Impact.png)

#### 5. Corrected Surname Attribute Mapping

The mapping was restored to the correct source attribute, `surname`.

![Corrected Surname Attribute Mapping](Screenshots/10-Troubleshooting/SCIM-Corrected-Surname-Attribute-Mapping.png)

#### 6. Successful Remediation

Provision on Demand was executed again after correcting the mapping. The provisioning operation completed successfully.

![Surname Mapping Remediation Success](Screenshots/10-Troubleshooting/SCIM-Surname-Mapping-Remediation-Success.png)

#### 7. Final Dropbox Business Verification

Dropbox Business was checked to confirm that the user's name was restored to **Alex Carter**.

![Dropbox Surname Remediation Verified](Screenshots/10-Troubleshooting/SCIM-Dropbox-Surname-Remediation-Verified.png)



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


### Final Verification Evidence

The following screenshots document the final validation of the Microsoft Entra ID to Dropbox Business SCIM 2.0 integration after completing provisioning, lifecycle management, and troubleshooting.

#### 1. Automatic Provisioning Service Verification

The Microsoft Entra ID provisioning service was verified as running, with the initial synchronization completed successfully.

![Final Automatic Provisioning Verification](Screenshots/11-Final-Verification/SCIM-Final-Automatic-Provisioning-Verification.png)

#### 2. Dropbox Business User Verification

Both test users, Alex Carter and Jordan Lee, were verified as active in Dropbox Business following lifecycle testing and remediation.

![Final Dropbox Users Verification](Screenshots/11-Final-Verification/SCIM-Final-Dropbox-Users-Verification.png)

#### 3. Dropbox Business Group Membership Verification

The synchronized Dropbox Business group was verified with Alex Carter as its remaining member following Jordan Lee's removal from the source group.

![Final Dropbox Group Verification](Screenshots/11-Final-Verification/SCIM-Final-Dropbox-Group-Verification.png)

#### 4. User Attribute Mapping Verification

The final user attribute mappings were reviewed to confirm that the correct source attributes were configured, including the restored `surname` mapping for `name.familyName`.

![Final User Attribute Mappings](Screenshots/11-Final-Verification/SCIM-Final-User-Attribute-Mappings.png)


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
