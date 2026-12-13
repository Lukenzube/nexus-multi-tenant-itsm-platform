# 02 - RBAC Security & Access Control Lists (ACLs)

## Project Overview
Enforced the **Principle of Least Privilege** across the Nexus Multi-Tenant ITSM Platform using **6 custom scoped roles**, **20+ granular Access Control Lists (ACLs)**, and reusable server-side security logic (`NexusIncidentResolutionGuard`) without granting global `admin` privileges to operational users.

## Objectives
- Separate MSP provider privileges from customer tenant privileges.
- Restrict record visibility, modification, and approval actions by role and domain.
- Prevent unauthorized incident resolution using reusable server-side script logic.

---

## Task 1: Custom Scoped Roles Inventory

### Navigation
`System Security -> Users and Groups -> Roles`

| Role Name | Target Persona | Responsibility |
| :--- | :--- | :--- |
| `x_1874165_nexus_0.provider_admin` | Nexus MSP Administrator (`nexus.provider`) | Full MSP oversight, tenant approvals, and cross-tenant administration |
| `x_1874165_nexus_0.provider_support_agent` | MSP IT Support Agent | Incident, Problem, Change, and Alert resolution across supported tenants |
| `x_1874165_nexus_0.tenant_admin` | Customer Tenant Administrator | Manages tenant-level users, requests, and local administration |
| `x_1874165_nexus_0.tenant_approver` | Customer Manager / Approver | Reviews and approves tenant-scoped software and change requests |
| `x_1874165_nexus_0.tenant_employee` | Customer End-User | Submits incidents, catalog requests, and reads tenant Knowledge Bases |
| `x_1874165_nexus_0.tenant_onboarding_user` | Onboarding Requester | Grants module navigation access for tenant onboarding intake |

### Evidence
- `![Custom Scoped Roles](../screenshots/05-scoped-roles.png)`

---

## Task 2: Access Control Lists (ACLs) & Security Script Include

### Navigation
`System Security -> Access Control (ACL)` & `System Definition -> Script Includes`

### Key Security Controls Implemented
1. **Scoped Table ACLs (`Create`, `Read`, `Write`, `Delete`):**
   - Configured across `x_1874165_nexus_0_tenant_profile`, `x_1874165_nexus_0_tenant_onboarding`, and `x_1874165_nexus_0_tenant_user` to restrict record operations to authorized provider and tenant roles.
2. **Narrowly Scoped Company Lookup ACL (`core_company`):**
   - Granted `Read` access on `core_company` to `provider_admin` so MSP admins can select client companies during onboarding without gaining write or delete rights on global company records.
3. **Approval Record Isolation (`sysapproval_approver`):**
   - Configured a scoped `Read` ACL with condition `current.getValue('approver') == gs.getUserID()` so approvers only view pending approvals assigned directly to them.
4. **Incident Resolution Guardrail (`NexusIncidentResolutionGuard`):**
   - Built a reusable Script Include enforcing role-based resolution checks on Incident records (verified on `INC0010055`) to prevent unauthorized users from closing or resolving incidents.

### Evidence
- `![Custom ACL Configuration](../screenshots/06-acl-rules.png)`
- `![Incident Resolution Guard Verification](../screenshots/07-incident-resolution-guard.png)`
