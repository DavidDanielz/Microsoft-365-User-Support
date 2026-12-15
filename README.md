<p align="center">
  <img src="https://img.shields.io/badge/Microsoft_365-0078D4?style=for-the-badge" width="420" alt="Microsoft 365"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/ServiceNow-003366?style=for-the-badge" width="180" alt="ServiceNow"/>
  <img src="https://img.shields.io/badge/Exchange_Online-0078D4?style=for-the-badge" width="180" alt="Exchange Online"/>
</p>

<h1 align="center">Microsoft 365 — Administration &amp; End-User Support</h1>
<h3 align="center">Cloud Administration, Application Troubleshooting, and ServiceNow Incident Management</h3>

<p align="center">
  <img src="https://img.shields.io/badge/IT_Support-Help_Desk-0078D4?style=flat-square&labelColor=003366" height="25"/>
  <img src="https://img.shields.io/badge/Environment-Cloud-0078D4?style=flat-square&labelColor=003366" height="25"/>
  <img src="https://img.shields.io/badge/Ticketing-ServiceNow-0078D4?style=flat-square&labelColor=003366" height="25"/>
</p>

---

## 📋 Project Overview

I'm building this hands-on lab to practice everyday Microsoft 365 administration and end-user support responsibilities in a Help Desk environment.

I'm returning to **Westeros Enterprises**, the fictional organization introduced in my Microsoft Entra ID project. This time, the IT Help Desk will support employee accounts, email, collaboration, file access and synchronization using Microsoft 365 and ServiceNow.

The focus is on investigating problems from both the administrator's and employee's perspective, making authorized changes, verifying results and documenting the work.

Winter is coming, but hopefully the mailboxes will be ready first.

**Project status:** In progress — planned exercises are documented below. Results and screenshots will be added as the work is completed. All employee requests are simulated; technical outcomes will be based on actual lab observations.

---

## 🧠 Skills Practiced (Planned)

- Microsoft 365 user provisioning, licensing and service plans
- Outlook client and webmail troubleshooting
- Exchange Online message tracing and mailbox delegation
- Distribution list and Microsoft 365 group administration
- Teams membership and application access troubleshooting
- SharePoint permissions and OneDrive synchronization
- Employee onboarding, offboarding and least privilege
- Service Health review, incident triage, escalation and technical documentation

---

## 🏰 Organizational Environment

| Attribute | Planned configuration |
| :--- | :--- |
| Organization | Westeros Enterprises |
| IT support technician | David Peralta |
| Test employees | Jon Snow (Security), Arya Stark (Operations), Tyrion Lannister (Finance) |
| Administrative access | Separate administrator account; limited roles where supported |
| Subscription | Business Standard trial with Teams, subject to eligibility |
| Shared mailbox | Finance |
| Distribution list | Westeros Announcements |
| Team and SharePoint site | Operations |
| Ticketing platform | ServiceNow Personal Developer Instance |
| Client environment | Windows, browser and licensed desktop applications |

---

## ⏱️ At a Glance

| What This Project Covers | Where to Look | Status |
| :--- | :--- | :--- |
| Verify tenant and services | Step 1 | Planned |
| Configure ServiceNow | Step 2 | Planned |
| Establish working baseline | Step 3 | Planned |
| M365-001 — Employee onboarding | Step 4 | Planned |
| M365-002 — License troubleshooting | Step 5 | Planned |
| M365-003 — Outlook and email troubleshooting | Step 6 | Planned |
| M365-004 — Shared mailbox permissions | Step 7 | Planned |
| M365-005 — Teams access troubleshooting | Step 8 | Planned |
| M365-006 — SharePoint permissions | Step 9 | Planned |
| M365-007 — OneDrive synchronization | Step 10 | Planned |
| M365-008 — Employee offboarding | Step 11 | Planned |
| Ticket review and knowledge article | Step 12 | Planned |
| Independent assessment and cleanup | Step 13 | Planned |

---

## 🖥️ Technologies and Environment

- Microsoft 365 admin center
- Microsoft Exchange admin center
- Microsoft Teams admin center
- Microsoft Entra admin center and available sign-in logs
- Microsoft Outlook
- Microsoft Exchange Online
- Microsoft Teams
- Microsoft SharePoint Online
- Microsoft OneDrive for Business
- ServiceNow Personal Developer Instance (manual ticket tracking, no automated integration)
- Windows and web browsers

---

## ⚙️ Lab Implementation

<h3>
  <img src="https://img.shields.io/badge/STEP_1-VERIFY_TENANT_AND_SERVICES-0078D4?style=for-the-badge&labelColor=003366" alt="Step 1: Verify tenant and services"/>
</h3>

**Goal:** Establish the available Microsoft 365 environment.

**Planned procedure:**

1. Open the [Microsoft 365 admin center](https://admin.microsoft.com).
2. Review the tenant, subscription, available seats and enabled services.
3. Review **Health → Service health** and **Message center**.
4. Confirm renewal terms and available desktop applications before proceeding.

**Evidence to capture:** Tenant subscription and available licenses

<!-- ![Tenant subscription and available licenses](images/01-tenant-subscription.png) -->

**Evidence to capture:** Service Health overview

<!-- ![Service Health overview](images/02-service-health.png) -->

**Result:** Pending practical validation.

---

<h3>
  <img src="https://img.shields.io/badge/STEP_2-CONFIGURE_SERVICENOW-0078D4?style=for-the-badge&labelColor=003366" alt="Step 2: Configure ServiceNow"/>
</h3>

**Goal:** Prepare a minimal enterprise support workflow.

**Planned procedure:**

1. Open the existing ServiceNow Personal Developer Instance.
2. Create Westeros Enterprises as a fictional organization.
3. Create employee caller records.
4. Configure an IT Service Desk assignment group.
5. Configure a technician account with the appropriate role, such as `itil`, if available.
6. Verify incident access and ticket management functionality.
7. Use request records where available for onboarding and offboarding. Otherwise, explicitly document the request type in the lab record.

**Evidence to capture:** ServiceNow developer instance

<!-- ![ServiceNow developer instance](images/03-servicenow-instance.png) -->

**Evidence to capture:** Company, assignment group and technician configuration

<!-- ![Company, assignment group and technician configuration](images/04-servicenow-configuration.png) -->

**Result:** Pending practical validation.

---

<h3>
  <img src="https://img.shields.io/badge/STEP_3-ESTABLISH_WORKING_BASELINE-0078D4?style=for-the-badge&labelColor=003366" alt="Step 3: Establish working baseline"/>
</h3>

**Goal:** Verify healthy Microsoft 365 services before introducing technical problems.

**Planned procedure:**

1. Create and license Arya Stark and Tyrion Lannister, reserving a license for Jon Snow during onboarding.
2. Create the Finance shared mailbox.
3. Create the Westeros Announcements distribution list.
4. Create the Operations team and its associated SharePoint site.
5. Configure approved group memberships.
6. Install licensed Microsoft 365 desktop applications in a safe test profile if needed.
7. Verify Outlook, Teams, SharePoint and OneDrive functionality using test accounts.
8. Use synthetic files and email messages only.

**Evidence to capture:** Baseline users and licenses

<!-- ![Baseline users and licenses](images/05-users-and-licenses.png) -->

**Evidence to capture:** Groups and shared mailbox configuration

<!-- ![Groups and shared mailbox configuration](images/06-groups-and-mailbox.png) -->

**Evidence to capture:** Working employee application baseline

<!-- ![Working employee application baseline](images/07-application-baseline.png) -->

**Result:** Pending practical validation.

---

<h3>
  <img src="https://img.shields.io/badge/STEP_4-ONBOARD_NEW_EMPLOYEE-0078D4?style=for-the-badge&labelColor=003366" alt="Step 4: Employee onboarding"/>
</h3>

**Goal:** Practice employee onboarding from the technician and employee perspectives.

### Service Request Summary

| Ticket information | Planned details |
| :--- | :--- |
| Lab reference | M365-001 |
| Record type | Service request |
| Requested by | Human Resources |
| Employee | Jon Snow |
| Department | Security |
| Assignment group | IT Service Desk |
| Priority / record number | Pending actual ServiceNow record |
| Status | Planned |

<h4>
  <img src="https://img.shields.io/badge/REPORTED_REQUEST-EMPLOYEE_ONBOARDING-D32F2F?style=for-the-badge" alt="Reported request"/>
</h4>

> Hi IT,
>
> Jon Snow will be joining our Security department. Please create his Microsoft 365 account and make sure he has access to the applications and resources required for his first day.
>
> — Human Resources, Westeros Enterprises

<h4>
  <img src="https://img.shields.io/badge/INVESTIGATION_AND_CONFIGURATION-E67E22?style=for-the-badge" alt="Investigation and configuration"/>
</h4>

**Planned procedure:**

1. Review the simulated onboarding approval and required access.
2. Navigate to **Users → Active users → Add a user** in the Microsoft 365 admin center.
3. Create Jon Snow's employee account.
4. Configure the appropriate usage location.
5. Assign an available Microsoft 365 license.
6. Configure approved group memberships.
7. Allow the required services to finish provisioning.
8. Avoid assigning unnecessary administrative privileges.

**Evidence to capture:** New employee account and license

<!-- ![New employee account and license](images/08-onboarding-account.png) -->

<h4>
  <img src="https://img.shields.io/badge/VERIFICATION-228B22?style=for-the-badge" alt="Verification"/>
</h4>

**Verification criteria:**

- Employee account successfully provisioned.
- Appropriate license and group memberships assigned.
- Employee can successfully sign in.
- Mailbox and licensed application access verified.

**Evidence to capture:** Employee application access

<!-- ![Employee application access](images/09-onboarding-verification.png) -->

<h4>
  <img src="https://img.shields.io/badge/SERVICENOW_DOCUMENTATION-003366?style=for-the-badge" alt="ServiceNow documentation"/>
</h4>

**Evidence to capture:** Onboarding request record

<!-- ![Onboarding request record](images/10-onboarding-ticket.png) -->

**Actual findings and root cause:** Pending investigation.

**Resolution and user communication:** Pending verification. Record the actual actions, test results and employee-facing update in ServiceNow. Escalate if the request cannot be safely completed.

---

<h3>
  <img src="https://img.shields.io/badge/STEP_5-TROUBLESHOOT_LICENSING-0078D4?style=for-the-badge&labelColor=003366" alt="Step 5: License troubleshooting"/>
</h3>

**Goal:** Identify and resolve Microsoft 365 application access issues caused by licensing or service plan configuration.

### Incident Summary

| Ticket information | Planned details |
| :--- | :--- |
| Lab reference | M365-002 |
| Record type | Incident |
| Requested by | Jon Snow |
| Department | Security |
| Assignment group | IT Service Desk |
| Priority / record number | Pending actual ServiceNow record |
| Status | Planned |

<h4>
  <img src="https://img.shields.io/badge/REPORTED_PROBLEM-APPLICATION_ACCESS_FAILURE-D32F2F?style=for-the-badge" alt="Reported problem"/>
</h4>

> Hi IT,
>
> I can sign in to my Microsoft 365 account, but one of my applications is no longer available. Can someone help me figure out what's wrong?
>
> — Jon Snow, Security

**Controlled lab simulation:** Record a healthy baseline, then disable one selected service plan on the test account if supported.

**Evidence to capture:** Employee service access failure

<!-- ![Employee service access failure](images/11-license-symptom.png) -->

<h4>
  <img src="https://img.shields.io/badge/TECHNICAL_INVESTIGATION-E67E22?style=for-the-badge" alt="Technical investigation"/>
</h4>

**Planned procedure:**

1. Determine which application or service is affected.
2. Determine whether the problem affects one employee or multiple employees.
3. Review Microsoft 365 Service Health.
4. Verify the employee's account status.
5. Navigate to **Users → Active users → Licenses and apps**.
6. Review the assigned product license and enabled service plans.
7. Compare the configuration with the expected working baseline.

**Evidence to capture:** License and service plan investigation

<!-- ![License and service plan investigation](images/12-license-diagnosis.png) -->

<h4>
  <img src="https://img.shields.io/badge/ROOT_CAUSE-7952B3?style=for-the-badge" alt="Root cause"/>
</h4>

**Actual findings and root cause:** Pending investigation.

<h4>
  <img src="https://img.shields.io/badge/CORRECTIVE_ACTION-0078D4?style=for-the-badge" alt="Corrective action"/>
</h4>

Restore the original approved service entitlement and allow sufficient provisioning time. Avoid removing the entire license unnecessarily.

<h4>
  <img src="https://img.shields.io/badge/VERIFICATION-228B22?style=for-the-badge" alt="Verification"/>
</h4>

**Verification criteria:**

- Required service plan enabled.
- Previously unavailable application works again for Jon.
- Actual cause and propagation time documented.

**Evidence to capture:** Restored access and ticket resolution

<!-- ![Restored access and ticket resolution](images/13-license-restored.png) -->

<h4>
  <img src="https://img.shields.io/badge/SERVICENOW_RESOLUTION-003366?style=for-the-badge" alt="ServiceNow resolution"/>
</h4>

**Resolution and user communication:** Pending verification. Record the actual corrective action, test results and employee-facing update in ServiceNow. Escalate if the issue cannot be safely resolved.

---

<h3>
  <img src="https://img.shields.io/badge/STEP_6-TROUBLESHOOT_OUTLOOK_AND_EMAIL-0078D4?style=for-the-badge&labelColor=003366" alt="Step 6: Outlook and email troubleshooting"/>
</h3>

**Goal:** Investigate Outlook connectivity and email delivery using Microsoft 365 and Exchange Online.

### Incident Summary

| Ticket information | Planned details |
| :--- | :--- |
| Lab reference | M365-003 |
| Record type | Incident |
| Requested by | Tyrion Lannister |
| Department | Finance |
| Assignment group | IT Service Desk |
| Priority / record number | Pending actual ServiceNow record |
| Status | Planned |

<h4>
  <img src="https://img.shields.io/badge/REPORTED_PROBLEM-OUTLOOK_CONNECTIVITY-D32F2F?style=for-the-badge" alt="Reported problem"/>
</h4>

> Hi IT,
>
> Outlook isn't connecting properly, and I'm concerned that my emails aren't being delivered. I have several important messages that need to go out today.
>
> — Tyrion Lannister, Finance

**Controlled lab simulation:** Use Work Offline in classic Outlook as a reversible test fault if available. Otherwise, select a supported client-side fault.

**Evidence to capture:** Outlook connection symptom

<!-- ![Outlook connection symptom](images/14-outlook-symptom.png) -->

<h4>
  <img src="https://img.shields.io/badge/TECHNICAL_INVESTIGATION-E67E22?style=for-the-badge" alt="Technical investigation"/>
</h4>

**Planned procedure:**

1. Determine the scope of the reported problem.
2. Review Microsoft 365 Service Health.
3. Verify the employee's account and Exchange Online license.
4. Compare Outlook on the web with desktop Outlook.
5. Review the desktop application's connection status.
6. Investigate whether the issue is client-side or service-side.
7. Restore connectivity using an appropriate corrective action.

### Exchange Online Message Trace

To investigate email delivery separately from Outlook connectivity:

1. Send a test message between licensed employees.
2. Open the [Exchange admin center](https://admin.exchange.microsoft.com).
3. Navigate to **Mail flow → Message trace**.
4. Search using the sender, recipient and appropriate date range.
5. Review the message delivery status and available event details.
6. Review a nondelivery report (NDR) only if one is actually observed.

**Evidence to capture:** Message trace investigation

<!-- ![Message trace investigation](images/15-exchange-message-trace.png) -->

<h4>
  <img src="https://img.shields.io/badge/ROOT_CAUSE-7952B3?style=for-the-badge" alt="Root cause"/>
</h4>

**Actual findings and root cause:** Pending investigation.

<h4>
  <img src="https://img.shields.io/badge/CORRECTIVE_ACTION-0078D4?style=for-the-badge" alt="Corrective action"/>
</h4>

Apply the appropriate client-side correction based on the investigation. Distinguish Outlook connectivity problems from Exchange mail transport problems.

<h4>
  <img src="https://img.shields.io/badge/VERIFICATION-228B22?style=for-the-badge" alt="Verification"/>
</h4>

**Verification criteria:**

- Desktop Outlook connectivity tested.
- Outlook on the web access verified.
- Test message successfully sent and received.
- Message trace results reviewed separately.
- Any testing limitations documented.

**Evidence to capture:** Verified Outlook connectivity and email delivery

<!-- ![Verified Outlook connectivity and email delivery](images/16-outlook-restored.png) -->

<h4>
  <img src="https://img.shields.io/badge/SERVICENOW_RESOLUTION-003366?style=for-the-badge" alt="ServiceNow resolution"/>
</h4>

**Resolution and user communication:** Pending verification. Record the actual corrective action, test results and employee-facing update in ServiceNow. Escalate if the issue cannot be safely resolved.

---

<h3>
  <img src="https://img.shields.io/badge/STEP_7-MANAGE_SHARED_MAILBOX_ACCESS-0078D4?style=for-the-badge&labelColor=003366" alt="Step 7: Shared mailbox permissions"/>
</h3>

**Goal:** Configure and troubleshoot shared mailbox permissions using Exchange Online.

### Incident Summary

| Ticket information | Planned details |
| :--- | :--- |
| Lab reference | M365-004 |
| Record type | Service request / access incident |
| Requested by | Tyrion Lannister |
| Department | Finance |
| Resource | Finance shared mailbox |
| Assignment group | IT Service Desk |
| Priority / record number | Pending actual ServiceNow record |
| Status | Planned |

<h4>
  <img src="https://img.shields.io/badge/REPORTED_PROBLEM-SHARED_MAILBOX_PERMISSIONS-D32F2F?style=for-the-badge" alt="Reported problem"/>
</h4>

> Hi IT,
>
> I can open the Finance shared mailbox and read the messages, but whenever I try to send an email from it, I receive a permission error.
>
> — Tyrion Lannister, Finance

**Controlled lab simulation:** With approved Full Access already configured, reproduce missing Send As permission.

**Evidence to capture:** Shared mailbox sending symptom

<!-- ![Shared mailbox sending symptom](images/17-mailbox-permission-symptom.png) -->

<h4>
  <img src="https://img.shields.io/badge/TECHNICAL_INVESTIGATION-E67E22?style=for-the-badge" alt="Technical investigation"/>
</h4>

**Planned procedure:**

1. Verify the employee's authorization to use the shared mailbox.
2. Open the Exchange admin center.
3. Navigate to **Recipients → Mailboxes**.
4. Select the Finance shared mailbox.
5. Review the existing mailbox delegation permissions.
6. Identify which permission is required for the employee's task.

### Shared Mailbox Permission Types

| Permission | Purpose |
| :--- | :--- |
| Full Access | Allows a delegated user to open and manage mailbox contents. |
| Send As | Allows messages to appear as though they were sent directly from the shared mailbox. |
| Send on Behalf | Allows messages to identify the delegate as sending on behalf of the mailbox. |

Full Access does not automatically grant permission to send messages from a shared mailbox.

**Evidence to capture:** Mailbox delegation investigation and correction

<!-- ![Mailbox delegation investigation and correction](images/18-mailbox-delegation.png) -->

<h4>
  <img src="https://img.shields.io/badge/ROOT_CAUSE-7952B3?style=for-the-badge" alt="Root cause"/>
</h4>

**Actual findings and root cause:** Pending investigation.

<h4>
  <img src="https://img.shields.io/badge/CORRECTIVE_ACTION-0078D4?style=for-the-badge" alt="Corrective action"/>
</h4>

Grant only the approved mailbox delegation permission and allow sufficient time for the change to propagate.

<h4>
  <img src="https://img.shields.io/badge/VERIFICATION-228B22?style=for-the-badge" alt="Verification"/>
</h4>

**Verification criteria:**

- Tyrion can open the Finance shared mailbox.
- Tyrion can send an authorized test message.
- The recipient receives the message.
- The sender identity is verified.
- No unnecessary permissions are granted.

**Evidence to capture:** Successful shared mailbox sending

<!-- ![Successful shared mailbox sending](images/19-mailbox-verification.png) -->

<h4>
  <img src="https://img.shields.io/badge/SERVICENOW_RESOLUTION-003366?style=for-the-badge" alt="ServiceNow resolution"/>
</h4>

**Resolution and user communication:** Pending verification. Record the actual corrective action, test results and employee-facing update in ServiceNow. Escalate if the issue cannot be safely resolved.

---

<h3>
  <img src="https://img.shields.io/badge/STEP_8-TROUBLESHOOT_TEAMS_ACCESS-0078D4?style=for-the-badge&labelColor=003366" alt="Step 8: Teams access troubleshooting"/>
</h3>

**Goal:** Investigate Microsoft Teams access problems involving licensing, membership and application availability.

### Incident Summary

| Ticket information | Planned details |
| :--- | :--- |
| Lab reference | M365-005 |
| Record type | Incident |
| Requested by | Arya Stark |
| Department | Operations |
| Resource | Operations team |
| Assignment group | IT Service Desk |
| Priority / record number | Pending actual ServiceNow record |
| Status | Planned |

<h4>
  <img src="https://img.shields.io/badge/REPORTED_PROBLEM-TEAMS_ACCESS_FAILURE-D32F2F?style=for-the-badge" alt="Reported problem"/>
</h4>

> Hi IT,
>
> I can sign in to Microsoft Teams, but I can no longer access the Operations team. I need to review some information shared by my department.
>
> — Arya Stark, Operations

**Controlled lab simulation:** Use a private test team and remove Arya from its membership while preserving an owner.

**Evidence to capture:** Missing team access

<!-- ![Missing team access](images/20-teams-access-symptom.png) -->

<h4>
  <img src="https://img.shields.io/badge/TECHNICAL_INVESTIGATION-E67E22?style=for-the-badge" alt="Technical investigation"/>
</h4>

**Planned procedure:**

1. Determine whether Arya can access Microsoft Teams itself.
2. Review Microsoft 365 Service Health.
3. Verify the employee's Teams license and enabled service plans.
4. Compare Teams web and desktop access where available.
5. Open the [Microsoft Teams admin center](https://admin.teams.microsoft.com).
6. Review the Operations team's membership.
7. Verify whether the employee has the appropriate authorization.

**Evidence to capture:** Team membership investigation

<!-- ![Team membership investigation](images/21-teams-membership.png) -->

<h4>
  <img src="https://img.shields.io/badge/ROOT_CAUSE-7952B3?style=for-the-badge" alt="Root cause"/>
</h4>

**Actual findings and root cause:** Pending investigation.

<h4>
  <img src="https://img.shields.io/badge/CORRECTIVE_ACTION-0078D4?style=for-the-badge" alt="Corrective action"/>
</h4>

Restore the employee's approved team membership and allow the change to propagate.

<h4>
  <img src="https://img.shields.io/badge/VERIFICATION-228B22?style=for-the-badge" alt="Verification"/>
</h4>

**Verification criteria:**

- Arya can successfully sign in to Teams.
- The Operations team is accessible again.
- Approved team resources are available.
- Team authorization is distinguished from application authentication.

**Evidence to capture:** Restored Teams access

<!-- ![Restored Teams access](images/22-teams-restored.png) -->

<h4>
  <img src="https://img.shields.io/badge/SERVICENOW_RESOLUTION-003366?style=for-the-badge" alt="ServiceNow resolution"/>
</h4>

**Resolution and user communication:** Pending verification. Record the actual corrective action, test results and employee-facing update in ServiceNow. Escalate if the issue cannot be safely resolved.

---

<h3>
  <img src="https://img.shields.io/badge/STEP_9-TROUBLESHOOT_SHAREPOINT_PERMISSIONS-0078D4?style=for-the-badge&labelColor=003366" alt="Step 9: SharePoint permissions"/>
</h3>

**Goal:** Investigate SharePoint access problems while maintaining appropriate security permissions.

### Incident Summary

| Ticket information | Planned details |
| :--- | :--- |
| Lab reference | M365-006 |
| Record type | Incident |
| Requested by | Jon Snow |
| Department | Security |
| Resource | Restricted test document library |
| Assignment group | IT Service Desk |
| Priority / record number | Pending actual ServiceNow record |
| Status | Planned |

<h4>
  <img src="https://img.shields.io/badge/REPORTED_PROBLEM-SHAREPOINT_ACCESS_DENIED-D32F2F?style=for-the-badge" alt="Reported problem"/>
</h4>

> Hi IT,
>
> I've been authorized to review a document in SharePoint, but whenever I try to open it, I receive an access denied message.
>
> — Jon Snow, Security

**Controlled lab simulation:** Use a separate restricted test library or site so the Teams exercise remains intact.

**Evidence to capture:** SharePoint access denied

<!-- ![SharePoint access denied](images/23-sharepoint-access-denied.png) -->

<h4>
  <img src="https://img.shields.io/badge/TECHNICAL_INVESTIGATION-E67E22?style=for-the-badge" alt="Technical investigation"/>
</h4>

**Planned procedure:**

1. Identify the affected SharePoint site, document or library.
2. Confirm the employee's authorization.
3. Verify the employee's account and application access.
4. Review the site's existing permissions.
5. Investigate group membership and permission inheritance.
6. Determine whether the employee has the appropriate access level.

### SharePoint Permission Levels

| Permission level | General purpose |
| :--- | :--- |
| Read | View and open permitted content. |
| Edit | Modify content and perform additional actions allowed by the permission level. |
| Full Control | Manage site settings, content and permissions. |

The appropriate permission level depends on the employee's business requirements and organizational policies.

**Evidence to capture:** Permission investigation and correction

<!-- ![Permission investigation and correction](images/24-sharepoint-permissions.png) -->

<h4>
  <img src="https://img.shields.io/badge/ROOT_CAUSE-7952B3?style=for-the-badge" alt="Root cause"/>
</h4>

**Actual findings and root cause:** Pending investigation.

<h4>
  <img src="https://img.shields.io/badge/CORRECTIVE_ACTION-0078D4?style=for-the-badge" alt="Corrective action"/>
</h4>

Grant the approved read access using an appropriate permission assignment. Avoid unnecessary privileges and public sharing links.

<h4>
  <img src="https://img.shields.io/badge/VERIFICATION-228B22?style=for-the-badge" alt="Verification"/>
</h4>

**Verification criteria:**

- Jon can open the authorized test document.
- The assigned permissions match the approved access level.
- An unauthorized test employee remains restricted.
- No unnecessary administrative privileges are granted.

**Evidence to capture:** Authorized and unauthorized access tests

<!-- ![Authorized and unauthorized access tests](images/25-sharepoint-verification.png) -->

<h4>
  <img src="https://img.shields.io/badge/SERVICENOW_RESOLUTION-003366?style=for-the-badge" alt="ServiceNow resolution"/>
</h4>

**Resolution and user communication:** Pending verification. Record the actual corrective action, test results and employee-facing update in ServiceNow. Escalate if the issue cannot be safely resolved.

---

<h3>
  <img src="https://img.shields.io/badge/STEP_10-TROUBLESHOOT_ONEDRIVE_SYNC-0078D4?style=for-the-badge&labelColor=003366" alt="Step 10: OneDrive synchronization"/>
</h3>

**Goal:** Diagnose and resolve a OneDrive synchronization problem from the employee's perspective.

### Incident Summary

| Ticket information | Planned details |
| :--- | :--- |
| Lab reference | M365-007 |
| Record type | Incident |
| Requested by | Arya Stark |
| Department | Operations |
| Application | OneDrive for Business |
| Assignment group | IT Service Desk |
| Priority / record number | Pending actual ServiceNow record |
| Status | Planned |

<h4>
  <img src="https://img.shields.io/badge/REPORTED_PROBLEM-ONEDRIVE_SYNC_FAILURE-D32F2F?style=for-the-badge" alt="Reported problem"/>
</h4>

> Hi IT,
>
> I created a new document on my workstation, but it isn't appearing in OneDrive online. I'm concerned that my files are no longer synchronizing.
>
> — Arya Stark, Operations

**Controlled lab simulation:** Use a dedicated test Windows profile and synthetic file. Pause synchronization in the OneDrive client, create a test file and compare the local and web views.

**Evidence to capture:** Paused or failed synchronization

<!-- ![Paused or failed synchronization](images/26-onedrive-sync-symptom.png) -->

<h4>
  <img src="https://img.shields.io/badge/TECHNICAL_INVESTIGATION-E67E22?style=for-the-badge" alt="Technical investigation"/>
</h4>

**Planned procedure:**

1. Determine whether the issue affects one file or multiple files.
2. Review Microsoft 365 Service Health.
3. Verify the employee's OneDrive account.
4. Review the OneDrive desktop client's synchronization status.
5. Compare the local OneDrive folder with OneDrive on the web.
6. Review connectivity and available storage where relevant.
7. Identify the cause of the synchronization interruption.

<h4>
  <img src="https://img.shields.io/badge/ROOT_CAUSE-7952B3?style=for-the-badge" alt="Root cause"/>
</h4>

**Actual findings and root cause:** Pending investigation.

<h4>
  <img src="https://img.shields.io/badge/CORRECTIVE_ACTION-0078D4?style=for-the-badge" alt="Corrective action"/>
</h4>

Resume synchronization and monitor the OneDrive client for successful completion. Do not unlink or reset a personal OneDrive account.

<h4>
  <img src="https://img.shields.io/badge/VERIFICATION-228B22?style=for-the-badge" alt="Verification"/>
</h4>

**Verification criteria:**

- OneDrive synchronization resumes.
- The test file appears in OneDrive online.
- The local and cloud copies are verified.
- Any remaining synchronization errors are documented.

**Evidence to capture:** Restored synchronization and cloud file

<!-- ![Restored synchronization and cloud file](images/27-onedrive-sync-restored.png) -->

<h4>
  <img src="https://img.shields.io/badge/SERVICENOW_RESOLUTION-003366?style=for-the-badge" alt="ServiceNow resolution"/>
</h4>

**Resolution and user communication:** Pending verification. Record the actual corrective action, test results and employee-facing update in ServiceNow. Escalate if the issue cannot be safely resolved.

---

<h3>
  <img src="https://img.shields.io/badge/STEP_11-OFFBOARD_EMPLOYEE-0078D4?style=for-the-badge&labelColor=003366" alt="Step 11: Employee offboarding"/>
</h3>

**Goal:** Practice secure employee offboarding and access revocation.

### Service Request Summary

| Ticket information | Planned details |
| :--- | :--- |
| Lab reference | M365-008 |
| Record type | Service request |
| Requested by | Human Resources |
| Employee | Jon Snow |
| Department | Security |
| Assignment group | IT Service Desk |
| Priority / record number | Pending actual ServiceNow record |
| Status | Planned |

<h4>
  <img src="https://img.shields.io/badge/REPORTED_REQUEST-EMPLOYEE_OFFBOARDING-D32F2F?style=for-the-badge" alt="Reported request"/>
</h4>

> Hi IT,
>
> Jon Snow has left Westeros Enterprises. Please secure his Microsoft 365 account, revoke his access and ensure any required business information is preserved.
>
> — Human Resources, Westeros Enterprises

<h4>
  <img src="https://img.shields.io/badge/INVESTIGATION_AND_AUTHORIZATION-E67E22?style=for-the-badge" alt="Investigation and authorization"/>
</h4>

**Planned procedure:**

1. Review the simulated offboarding authorization.
2. Confirm the correct employee account.
3. Review existing licenses, groups and resource permissions.
4. Review mailbox and OneDrive data preservation requirements.
5. Determine whether any information requires transfer to an authorized employee.

<h4>
  <img src="https://img.shields.io/badge/ADMINISTRATIVE_ACTIONS-0078D4?style=for-the-badge" alt="Administrative actions"/>
</h4>

1. Block the employee's sign-in.
2. Revoke existing sessions.
3. Remove obsolete group memberships and resource permissions.
4. Complete or document required data preservation and handoff actions.
5. Reclaim the Microsoft 365 license only when appropriate.
6. Retain the test account if needed for evidence.

**Evidence to capture:** Blocked sign-in and access changes

<!-- ![Blocked sign-in and access changes](images/28-offboarding-account.png) -->

<h4>
  <img src="https://img.shields.io/badge/VERIFICATION-228B22?style=for-the-badge" alt="Verification"/>
</h4>

**Verification criteria:**

- Fresh employee sign-in is blocked.
- Session revocation has been initiated.
- Obsolete access permissions are removed.
- License reclaimed when appropriate.
- Data preservation decisions documented.

Session revocation does not necessarily terminate every existing session immediately.

**Evidence to capture:** Offboarding verification and request record

<!-- ![Offboarding verification and request record](images/29-offboarding-verification.png) -->

<h4>
  <img src="https://img.shields.io/badge/SERVICENOW_DOCUMENTATION-003366?style=for-the-badge" alt="ServiceNow documentation"/>
</h4>

**Actual findings and root cause:** Pending investigation.

**Resolution and user communication:** Pending verification. Record the actual administrative actions, verification results and HR-facing update in ServiceNow. Escalate if the request cannot be safely completed.

**Security consideration:** Employee offboarding must follow organizational authorization, data retention and security procedures. Blocking access and preserving business information are separate responsibilities.

---

<h3>
  <img src="https://img.shields.io/badge/STEP_12-REVIEW_TICKETS_AND_CREATE_KNOWLEDGE_ARTICLE-0078D4?style=for-the-badge&labelColor=003366" alt="Step 12: Review tickets and create knowledge article"/>
</h3>

**Goal:** Demonstrate professional incident documentation, technical communication and knowledge management using ServiceNow.

### ServiceNow Ticket Lifecycle

Throughout the project, support records will follow an appropriate incident or service request workflow.

```mermaid
flowchart LR
    A[Ticket Intake] --> B[Categorization]
    B --> C[Prioritization]
    C --> D[Assignment]
    D --> E[Investigation]
    E --> F[Corrective Action]
    F --> G[Verification]
    G --> H[Resolution]
    H --> I[Closure]
    E --> J[Escalation if Required]
```

### Ticket Documentation Standards

| Field | Purpose |
| :--- | :--- |
| Caller | Identify the affected employee. |
| Short description | Summarize the reported issue. |
| Description | Document symptoms and relevant details. |
| Impact | Determine the extent of business disruption. |
| Urgency | Determine how quickly assistance is required. |
| Priority | Establish the appropriate response priority. |
| Assignment group | Route the ticket to the appropriate team. |
| Work notes | Record technical investigations and findings. |
| Additional comments | Communicate updates to the employee. |
| Root cause | Document the confirmed cause when known. |
| Resolution notes | Record corrective actions and verification. |
| Escalation | Transfer issues requiring additional expertise. |

### Final Ticket Review

| Lab reference | Support scenario | Record type | Status |
| :--- | :--- | :--- | :--- |
| M365-001 | Employee onboarding | Service request | Planned |
| M365-002 | License troubleshooting | Incident | Planned |
| M365-003 | Outlook and email troubleshooting | Incident | Planned |
| M365-004 | Shared mailbox permissions | Request / Incident | Planned |
| M365-005 | Teams access troubleshooting | Incident | Planned |
| M365-006 | SharePoint permissions | Incident | Planned |
| M365-007 | OneDrive synchronization | Incident | Planned |
| M365-008 | Employee offboarding | Service request | Planned |

The M365 identifiers are internal lab references. Actual ServiceNow record numbers will be documented as the exercises are completed.

**Evidence to capture:** ServiceNow ticket list and final states

<!-- ![ServiceNow ticket list and final states](images/30-final-ticket-review.png) -->

### Knowledge Base Article

<h4>
  <img src="https://img.shields.io/badge/KNOWLEDGE_BASE-KB001-0078D4?style=for-the-badge&labelColor=003366" alt="Knowledge base article"/>
</h4>

| Attribute | Details |
| :--- | :--- |
| Lab reference | KB001 |
| Article title | Troubleshooting Microsoft 365 Licensing and Application Access Issues |
| Category | Microsoft 365 |
| Intended audience | IT Service Desk |
| Related incident | M365-002 |
| Status | Planned |

The article will be based on the verified licensing incident and will document:

- Common symptoms.
- Initial diagnostic questions.
- Service Health review.
- Account and license verification.
- Service plan investigation.
- Appropriate corrective actions.
- End-user verification.
- Escalation criteria.

**Evidence to capture:** Licensing troubleshooting knowledge article

<!-- ![Licensing troubleshooting knowledge article](images/31-knowledge-article.png) -->

**Result:** Pending practical validation.

---

<h3>
  <img src="https://img.shields.io/badge/STEP_13-INDEPENDENT_ASSESSMENT_AND_CLEANUP-0078D4?style=for-the-badge&labelColor=003366" alt="Step 13: Independent assessment and cleanup"/>
</h3>

**Goal:** Verify technical understanding without relying entirely on guided instructions.

### Independent Troubleshooting Assessment

Complete three unfamiliar support exercises or case assessments.

| Assessment | Objective | Result |
| :--- | :--- | :--- |
| Assessment 1 | Investigate an unfamiliar Microsoft 365 support issue. | Pending |
| Assessment 2 | Identify the appropriate administrative tools and corrective actions. | Pending |
| Assessment 3 | Document, verify or escalate a technical support incident. | Pending |

Record which assessments were hands-on and which were discussion-only, the reasoning used, any assistance needed and areas for further practice.

### Environment Cleanup

- Preserve sanitized screenshots and technical documentation.
- Export or summarize relevant ServiceNow ticket records.
- Restore modified test configurations where appropriate.
- Remove unnecessary test accounts and synthetic data when no longer required.
- Cancel the Microsoft 365 trial or disable renewal according to its terms.
- Release the ServiceNow developer instance when no longer needed.

**Assessment and cleanup results:** Pending.

---

## 🔄 End-User Support Workflow

The following diagram illustrates the troubleshooting methodology used throughout the project.

```mermaid
flowchart TD
    A[Employee Reports Issue or Submits Request] --> B[Verify Identity and Authorization]
    B --> C[Record Symptoms, Scope and Priority]
    C --> D[Review Relevant Service Health]
    D --> E[Investigate Identity, Licenses and Permissions]
    E --> F[Compare Client and Web Behavior When Applicable]
    F --> G{Cause Identified and Change Authorized?}
    G -->|Yes| H[Apply Targeted Corrective Action]
    G -->|No| K[Continue Investigation or Escalate]
    H --> I{User-Side Verification Successful?}
    I -->|Yes| J[Communicate and Document Resolution]
    I -->|No| K
    J --> L[Resolve Ticket]

    classDef intake fill:#003366,color:#ffffff,stroke:#003366
    classDef investigation fill:#E67E22,color:#ffffff,stroke:#E67E22
    classDef corrective fill:#0078D4,color:#ffffff,stroke:#0078D4
    classDef verification fill:#228B22,color:#ffffff,stroke:#228B22
    classDef escalation fill:#7952B3,color:#ffffff,stroke:#7952B3

    class A,B,C intake
    class D,E,F investigation
    class H corrective
    class I,J,L verification
    class K escalation
```

---

## 📝 Documentation and Security Considerations

- All accounts, files and requests are controlled lab examples.
- Verify employee identity and approval before account or permission changes in production.
- Follow the principle of least privilege.
- Avoid making unnecessary administrative changes.
- Do not publish passwords, authentication tokens, MFA QR codes, payment information or sensitive tenant details.
- Record actual observations rather than expected results.
- A healthy administrator screen alone does not prove successful end-user access.
- Service availability, licensing and interface differences may require adapting exercises.
- Document any untested or simulated-only tasks.
- Keep detailed ticket notes in ServiceNow and export or summarize sanitized records before releasing the instance.

---

## 💡 What I Learned

*To be completed after the practical exercises.*

This section will document the most useful technical discoveries, unexpected problems and how the evidence informed my troubleshooting approach.

### Personal Reflection

*To be written after completing the lab, in my own words.*

---

## 🔗 Related Projects

- [osTicket — Help Desk Deployment & Administration](https://github.com/DavidDanielz/osticket-prereqs)
- [Active Directory — Deployment & Administration in Azure](https://github.com/DavidDanielz/configure-ad)
- [Microsoft Entra ID — User Support & Identity Management](https://github.com/DavidDanielz/Entra-ID-User-Support-Lab)

---

## 👨‍💻 Author

**David Peralta**

Interested in IT Support, troubleshooting, and Identity and Access Management.

[LinkedIn](https://www.linkedin.com/in/daviddperalta/) | [GitHub](https://github.com/DavidDanielz)
