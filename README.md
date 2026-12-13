# Nexus Multi-Tenant ITSM Platform
## Final Project Implementation and Technical Documentation

- **Service Provider:** Nexus IT Solutions
- **Application Scope:** `x_1874165_nexus_0`
- **Platform:** ServiceNow Personal Developer Instance (Release: Australia)
- **Architecture:** MSP Multi-Tenant ITSM using Domain Separation
- **Customer Tenants:** ABC Bank, CityCare Hospital, and Prime Insurance
- **Documentation Basis:** Available project history, configuration records, screenshots, and test evidence

---

## 1. Executive Summary
Managed Service Providers (MSPs) often manage IT services for several customer organisations. Separate ITSM platforms increase administration, maintenance, and operational complexity, while a shared platform creates a security challenge where one customer must not gain unauthorised access to another customer's information.

**Nexus** solves this problem by providing one centrally managed ServiceNow platform where an MSP can support multiple customers while separating their data, controlling access, automating service processes, and monitoring their IT infrastructure.

**Implemented Capabilities:** Domain Separation; tenant profiles and onboarding; approval automation; RBAC and ACLs; tenant user provisioning; Incident, Problem, and Change Management; Knowledge Management; software catalogue requests; basic ITAM and CMDB; Flow Designer; server-side logic; Automated Test Framework (ATF); UI Builder; and ITOM Event Management.

---

## 2. Business Requirements and Solution Design

| Business Problem | Nexus Solution |
| :--- | :--- |
| Multiple customers need services from one provider | Shared MSP platform with separate customer domains |
| Customer information must remain separate | Domain Separation, RBAC, and ACLs |
| New customers and users need controlled registration | Tenant Profile, Tenant Onboarding, and approval flows |
| IT support work needs structure and governance | Incident, Problem, and Change Management |
| Customers need relevant support information and services | Separate Knowledge Bases and Service Catalogue |
| Infrastructure issues need timely attention | ITOM Event Management and automated incident creation |

---

## 3. Multi-Tenant Domain Architecture
- **Problem:** An MSP supports several organisations, each with its own employees, IT assets, incidents, problems, and knowledge. Without separation, customer information may be visible outside its intended organisation.
- **Solution & Hierarchy:**
  - **`TOP`** — Root domain
  - **`MSP`** — Nexus IT Solutions provider domain (configured with explicit domain containment: `Contains: TOP`)
  - **`TOP/MSP/ABC Bank`** — ABC Bank customer domain
  - **`TOP/MSP/CityCare Hospital`** — CityCare Hospital customer domain
  - **`TOP/MSP/Prime Insurance`** — Prime Insurance customer domain
- **Result:** A shared provider environment with separate customer domain contexts and tenant-aware company associations.

---

## 4. Custom Data Model and Tenant Tables

### 4.1 Tenant Profile (`x_1874165_nexus_0_tenant_profile`)
- **Numbering:** Auto-number prefix `TEN`; starting number `1001`; six-digit format.
- **Fields:** `number`, `tenant_name`, `u_tenant_id`, `company` (`core_company` reference), `sys_domain`, `sys_domain_path`, `tenant_status`, `approval_status`, `tenant_administrator` (`sys_user` reference), `activation_date`, and `offboarding_date`.
- **Tenant Statuses:** `Pending Approval`, `Active`, `Suspended`, `Offboarding`, `Inactive`.
- **Approval Statuses:** `Requested`, `Approved`, `Rejected`.

### 4.2 Tenant Onboarding (`x_1874165_nexus_0_tenant_onboarding`)
- **Numbering:** Auto-number prefix `ONB`; starting number `1001`; six-digit format.
- **Fields:** `company`, `requester`, `onboarding_status`, `reviewed_by`, `approval_date`, `comments`, `sys_domain`, and `sys_domain_path`.
- **Statuses:** `Draft`, `Pending Approval`, `Approved`, `Rejected`, `Activated`.

### 4.3 Tenant User Requests (`x_1874165_nexus_0_nexus_tenant_user`)
- **Purpose:** Tracks tenant access requests, requested roles (`Tenant Employee`, `Tenant Approver`, `Tenant Onboarding User`), approval decisions, and account-creation progress separately from platform `sys_user` records.
- **Statuses:** `Pending`, `Requested`, `Approved`, `Rejected`, `Created`, `Active`, `Inactive`.
- **Verified Requests:**
  - `NUSR000019`
  - `NUSR000023` — David Routing Test 2 (`Tenant Employee`, `Created`)
  - `NUSR000025` — ABC Bank test approver (`Tenant Onboarding User`, `Created`)
  - `NUSR000026` — CityCare Tenant Approver (`Created`)
  - `NUSR000027` — Prime Tenant Approver (`Created`)
  - `NUSR000028`

---

## 5. Tenant Records and Customer Accounts

### 5.1 Confirmed Tenant Profiles (Audit Count: 8)

| Customer | Tenant Profile | Tenant ID | Administrator | Approver |
| :--- | :--- | :--- | :--- | :--- |
| **ABC Bank** | `TEN001079` | `NEXUS-ABC-002` | ABC Bank Tenant Admin | Rebecca Anderson |
| **CityCare Hospital** | `TEN001006` | `NEXUS-CITY-003` | CityCare Tenant Admin | CityCare Tenant Approver |
| **Prime Insurance** | `TEN001007` | `NEXUS-PRI-004` | Prime Tenant Admin | Prime Tenant Approver |

> *Audit Notes:* ABC Bank profile `TEN001067` was also observed as active/approved with some tenant fields unpopulated; older CityCare profile `TEN001038` was observed as a pending duplicate.

### 5.2 Confirmed Platform Users

| User ID | Name | Company | Active |
| :--- | :--- | :--- | :--- |
| `citycare.employee2` | CityCare Employee Two | CityCare Hospital | Yes |
| `citycare.tenant.admin` | CityCare Tenant Admin | CityCare Hospital | Yes |
| `citycare.approver` | CityCare Tenant Approver | CityCare Hospital | Yes |
| `prime.employee2` | Prime Employee Two | Prime Insurance | Yes |
| `prime.tenant.admin` | Prime Tenant Admin | Prime Insurance | Yes |
| `prime.approver` | Prime Tenant Approver | Prime Insurance | Yes |

---

## 6. Flow Designer Automation

| Flow / Subflow Name | Application | Published | Active | Function |
| :--- | :--- | :--- | :--- | :--- |
| **Nexus Business Software Access Approval** | Global | Yes | Yes | Automates approval of software catalogue requests |
| **Nexus Business Software Access Approval - Record Trigger** | Global | Yes | Yes | Record-triggered automation for software access requests |
| **Nexus Complete Software Access Request** | Global | Yes | Yes | Handles post-approval software request fulfilment |
| **Nexus Tenant Activation** | Nexus | Yes | Yes | Controls tenant activation after onboarding and approval prerequisites |
| **Nexus Tenant Approval and Activation** | Nexus | Yes | Yes | Triggers on `Tenant Profile` creation (`Tenant Status = Pending Approval`); routes approval to `Nexus Provider Admin` (`nexus.provider`), updating to `Active`/`Approved` or `Rejected` |
| **Nexus Tenant Onboarding Approval** | Nexus | Yes | Yes | Manages provider governance review on `Tenant Onboarding` records |
| **Nexus Tenant User Approval and Account Creation** | Nexus | Yes | Yes | Automates approval and account/role provisioning for `Tenant User` requests |
| **Nexus - Create Alert Incident** *(Subflow)* | Nexus | Yes | Yes | 13-step subflow creating Incidents from qualifying Alerts mapped to `Nexus Provider Support` / `Nexus Support Agent` with CI Company & Domain |

---

## 7. Business Rules, Script Includes & Client Scripts

### 7.1 Active Business Rules Inventory

| Business Rule | Table | Application | Order | Function |
| :--- | :--- | :--- | :--- | :--- |
| **Nexus - Set Tenant Profile Domain** | Tenant Profile | Nexus | 100 | Retrieves the selected company's assigned domain and writes it to the profile |
| **Nexus - Set Tenant Onboarding Domain** | Tenant Onboarding | Nexus | 100 | Populates `sys_domain` from the selected company on onboarding records |
| **Nexus Protect Completed Software Access** | Catalog Task (`sc_task`) | Global | 100 | Protects completed software fulfilment tasks from unintended updates |
| **Nexus Block Tenant Incident Resolution** | Incident | Nexus | 100 | Enforces role-based incident resolution using `NexusIncidentResolutionGuard` |
| **Nexus Auto Assign Tenant Incidents** | Incident | Global | 90 | Routes tenant incidents to the appropriate support group |
| **Nexus Auto Assign Support Agent** | Incident | Global | 100 | Assigns the designated provider support agent |
| **Nexus Auto Assign Problem Coordinator** | Problem | Nexus | 90 | Validates active status, `problem_coordinator` role, and group membership (`nexus.support` under `Nexus Provider Support`) |

> *Historical Validation Note:* `Prevent Duplicate Tenant ID` (`Before Insert/Update` `GlideRecord` validation on `u_tenant_id`) was also documented during build history.

### 7.2 Script Includes & Client Scripts
- **`NexusIncidentResolutionGuard`** (`x_1874165_nexus_0.NexusIncidentResolutionGuard`) — Active, read-only protected Script Include centralising tenant incident resolution validation.
- **`NexusTenantRoleAssignment`** (`x_1874165_nexus_0.NexusTenantRoleAssignment`) — Active, read-only protected Script Include supporting `tenant_employee`, `tenant_approver`, and `tenant_onboarding_user` provisioning with approval validation and duplicate prevention.
- **`Nexus Completed Software Task Read Only`** — Active `onLoad` Client Script on `sc_task` (Global).

---

## 8. Security Architecture: RBAC & Access Control Lists (ACLs)

### 8.1 Custom Scoped Roles
- `x_1874165_nexus_0.provider_admin`
- `x_1874165_nexus_0.provider_support_agent`
- `x_1874165_nexus_0.tenant_admin`
- `x_1874165_nexus_0.tenant_approver`
- `x_1874165_nexus_0.tenant_employee`
- `x_1874165_nexus_0.tenant_onboarding_user`

### 8.2 ACL Audit Summary
- **Tenant Profile (`x_1874165_nexus_0_tenant_profile`) — 13 Active ACLs:**
  - *Create:* `provider_admin`, `tenant_admin`, `admin`
  - *Read:* `provider_support_agent`, `tenant_approver`, `tenant_admin`, `provider_admin`, `admin` (including advanced script check `answer = gs.hasRole('x_1874165_nexus_0.provider_admin');`)

  • Write: tenant_admin, provider_admin, admin
• Delete: provider_admin, admin
• Tenant User (x_1874165_nexus_0_nexus_tenant_user) — 7 Active ACLs:
	• Create: tenant_admin, provider_admin
	• Read: tenant_admin, tenant_approver, provider_admin
	• Write: tenant_admin, provider_admin
	• Delete: provider_admin
• Additional Historical ACLs: core_company Read ACL for provider_admin company lookup during onboarding; sysapproval_approver Read ACL (current.getValue('approver') == gs.getUserID()).

9. Core ITSM, Knowledge Management & Service Catalogue

• Incident Management: Verified on INC0010055, where a tenant employee attempting to resolve the ticket was blocked with: "Tenant employees cannot resolve incidents. Please contact Nexus Provider Support." Configured outbound email via Nexus Gmail SMTP (Active, Port 587, STARTTLS).
• Problem Management: Verified on PRB0040007 (ABC Bank recurring M365 email failures, linked to INC0010055 and assigned to Nexus Provider Support).
• Change Management: Governed by Nexus Normal Change Approval Policy (Provider Admin in Assess -> CAB in Authorize). Verified on CHG0030016 and CHG0030020 (Normal Change, ABC Bank, Risk: High, requested by David Routing Test 2, retaining manual approval gates).
• Knowledge Management: Four isolated Knowledge Bases (Nexus Provider, ABC Bank, CityCare Hospital, Prime Insurance) with verified articles (KB0010003 Provider M365 email, KB0010004 ABC online banking, KB0010005 CityCare, KB0010006 Prime).
• Service Catalogue: Request Business Software Access (sc_cat_item, $0, sys_id: be36ea909370dfd0aed3703efaba101c) with variables software_required (Microsoft 365, Adobe Acrobat, Microsoft Project, Other), business_justification, access_required_date, and access_duration (tested with REQ0010002, REQ0010003, REQ0010006).

10. CMDB, Basic ITAM & UI Builder Workspace

• CMDB & Basic ITAM: Configured domain-separated Configuration Items and active (In use) assets including Nexus Provider Support Server (TOP/MSP), ABC Banking Application, ABC Email Server, CityCare Clinical Application Server, Prime Claims Application Server, ABC-SRV-001, ABC-HW-001, CityCare-SRV-001, CITY-HW-001, Prime-SRV-001, and NEXUS-SRV-001.
• UI Builder Workspace: Built Nexus Tenant Management Dashboard inside Nexus ITSM Workspace connected to Platform Analytics (Default Dashboard), displaying consolidated tenant metrics (Total Tenants = 7 in preview).

11. ITOM Event Management (End-to-End Verification)

• Event Rule (Nexus - ABC Server CI Binding): Active, Order 80, Source Nexus Infrastructure Monitor, CI matching type CI field matching (Server), mapping serial_number=${resource}.
• Alert Management Rule (Nexus - ABC Server Availability to Incident): Active, Severity Major, CI ABC-SRV-001, invoking subflow Nexus - Create Alert Incident.
• Verified End-to-End Trace (Event -> Alert -> CI Binding -> Incident):
	• Event: NEXUS-ABC-SRV-001-AVAIL-009
	• Alert: Alert0010088
	• Generated Incident: INC0010088 (Caller: Event Management, Domain: TOP/MSP/ABC Bank, Company: ABC Bank, CI: ABC-SRV-001, Impact: 3 - Low, Urgency: 1 - High, Priority: 3 - Moderate, Channel: Alert, State: In Progress, Assignment Group: Nexus Provider Support, Assigned To: Nexus Support Agent)

12. Automated Test Framework (ATF — 12 Test Suites)


ATF Test Name	Recorded Result
Problem Form Validation	2/2 Passed
Problem Auto Assignment on Save	5/5 Passed
Change Form Validation	3/3 Passed
Normal Change Submission	3/3 Passed
Change Approval Workflow	5/5 Passed (8-step historical workflow also verified)
Incident Submission Validation	4/4 Passed
Incident Field Values and State Validation	2/2 Passed
Tenant User Form Validation	Completed
Tenant User Approval Workflow	Completed (client error TypeError: Option is not a constructor whitelisted)
Tenant Profile Form Validation	Completed
Business Software Access Catalog Submission	Completed (REQ0010006 with rollback)


13. Platform Health & Application Files Summary

• Systems Events & Jobs Dashboard: Active Delegators: 1, Active Processors: 34, Active Jobs: 26, Stuck Jobs: 0, Permanent Error Jobs: 0.
• Application Files Inventory: 624 total scoped configuration records captured across policies, rules, subflows, dashboards, menus, modules, and ATF steps.

14. Detailed Module Documentation (docs/)

1. 01 - Domain Separation & Custom Data Model
2. 02 - RBAC Security & Access Control Lists (ACLs)
3. 03 - Flow Designer & Server-Side Business Rules
4. 04 - Core ITSM, Knowledge Management & Service Catalog
5. 05 - CMDB, Basic ITAM & UI Builder Dashboard
6. 06 - ITOM Event Management & ATF Test Suites

