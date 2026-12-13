# Nexus Multi-Tenant ITSM Platform
## Enterprise ServiceNow MSP Implementation (Domain Separation, Security, ITSM, ITOM & ATF)

### Project Overview
**Nexus Multi-Tenant ITSM Platform** (`x_1874165_nexus_0`) is an end-to-end Managed Service Provider (MSP) solution built on **ServiceNow (Australia Release)**. It enables **Nexus IT Solutions** to support multiple enterprise clients (**ABC Bank**, **CityCare Hospital**, and **Prime Insurance**) on a single shared instance while maintaining strict data isolation, least-privilege security, automated governance approvals, and proactive event-to-incident monitoring.

### Business Problem & Solution

| Business Problem | Nexus Solution |
|---|---|
| Multiple customers need IT services from one provider | Shared MSP instance with isolated customer domains (`TOP/MSP/...`) |
| Customer data must remain strictly separated | Hierarchical Domain Separation, custom RBAC roles, and record ACLs |
| New tenants and users require controlled onboarding | Scoped `Tenant Profile`, `Tenant Onboarding`, and `Tenant User` approval workflows |
| Support operations need structure and governance | Domain-separated Incident, Problem, Normal Change, and Software Catalog workflows |
| Customers need isolated self-service resources | Four tenant-specific Knowledge Bases and a governed Software Access Catalog |
| Infrastructure alerts require rapid response | ITOM Event Rules, CI Binding, and automated Alert-to-Incident creation |

### Environment & Architecture
- **Platform:** ServiceNow Personal Developer Instance (Australia Release)
- **Application Scope:** `x_1874165_nexus_0`
- **Domain Hierarchy:** `TOP` -> `MSP` (Nexus IT Solutions) -> `ABC Bank`, `CityCare Hospital`, `Prime Insurance`
- **Modules Implemented:** Domain Separation, Flow Designer, Server-Side Scripting (Business Rules & Script Includes), RBAC & ACLs, Incident/Problem/Change, Knowledge Management, Service Catalog, CMDB & Basic ITAM, UI Builder Workspace, ITOM Event Management, Automated Test Framework (ATF)

---

### Documentation Modules
Explore detailed implementation steps, configurations, and verified test evidence for each module:
1. [01 - Domain Separation & Custom Data Model](docs/01-domain-separation-and-data-model.md)
2. [02 - RBAC Security & Access Control Lists (ACLs)](docs/02-rbac-and-acl-security.md)
3. [03 - Flow Designer & Server-Side Business Rules](docs/03-flow-designer-and-business-rules.md)
4. [04 - Core ITSM, Knowledge Management & Service Catalog](docs/04-itsm-knowledge-and-catalog.md)
5. [05 - CMDB, Basic ITAM & UI Builder Dashboard](docs/05-cmdb-itam-and-ui-builder.md)
6. [06 - ITOM Event Management & ATF Test Suites](docs/06-itom-events-and-atf-testing.md)

---

### Verified Implementation Highlights
- **Tenant Profiles & Accounts:** Active isolated environments for **ABC Bank** (`TEN001079`), **CityCare Hospital** (`TEN001006`), and **Prime Insurance** (`TEN001007`).
- **Automation:** 7 active Flow Designer flows, 7 Business Rules, and 2 reusable Script Includes (`NexusIncidentResolutionGuard`, `NexusTenantRoleAssignment`).
- **ITOM End-to-End Pipeline:** Simulated event `NEXUS-ABC-SRV-001-AVAIL-009` -> `Alert0010088` -> auto-bound to `ABC-SRV-001` -> created `INC0010088` assigned to `Nexus Provider Support`.
- **Automated Quality Assurance:** 12 Automated Test Framework (ATF) suites validating forms, assignments, state transitions, and approval gates.
