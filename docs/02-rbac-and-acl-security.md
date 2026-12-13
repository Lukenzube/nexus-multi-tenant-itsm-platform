# 02 - RBAC Security & Access Control Lists (ACLs)

## Project Overview
Enforced the **Principle of Least Privilege** across the Nexus Multi-Tenant ITSM Platform using custom scoped roles, 20+ granular **Access Control Lists (ACLs)**, and server-side security guardrails (`NexusIncidentResolutionGuard`) without granting global `admin` privileges to operational users.

## Objectives
- Separate MSP provider privileges from customer tenant privileges.
- Restrict record visibility, modification, and approval actions by role and domain.
- Prevent unauthorized incident resolution using reusable server-side script logic.

---

## Task 1: Configure Custom Scoped Roles

### Navigation
`System Security -> Users and Groups -> Roles`

### Steps Performed
1. Created 6 custom scoped roles under `x_1874165_nexus_0`:
   - `x_1874165_nexus_0.provider_admin` — Nexus MSP Administrator (`nexus.provider`)
   - `x_1874165_nexus_0.provider_support_agent` — MSP IT Support Agent
   - `x_1874165_nexus_0.tenant_admin` — Customer Tenant Administrator
   - `x_1874165_nexus_0.tenant_approver` — Customer Manager / Approver
   - `x_1874165_nexus_0.tenant_employee` — Customer End-User
   - `x_1874165_nexus_0.tenant_onboarding_user` — Module navigation access role

### Evidence
- `![Custom Scoped Roles](../screenshots/05-scoped-roles.png)`

---

## Task 2: Configure Table & Record ACLs + Security Script Include

### Navigation
`System Security -> Access Control (ACL)` & `System Definition -> Script Includes`

### Steps Performed
1. Configured table-level **Create, Read, Write, and Delete ACLs** on `x_1874165_nexus_0_tenant_profile`, `x_1874165_nexus_0_tenant_onboarding`, and `x_1874165_nexus_0_tenant_user`.
2. Added a narrowly scoped **Read ACL** on `core_company` for `provider_admin` to allow company lookups during onboarding without write/delete access.
3. Added a scoped **Read ACL** on `sysapproval_approver` (`current.getValue('approver') == gs.getUserID()`) so approvers only view approvals assigned to them.
4. Created Script Include **`NexusIncidentResolutionGuard`** to enforce role-based resolution checks on Incident records (verified on `INC0010055`).

### Evidence
- `![Custom ACL Configuration](../screenshots/06-acl-rules.png)`
- `![Incident Resolution Guard Verification](../screenshots/07-incident-resolution-guard.png)`
