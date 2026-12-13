# 01 - Domain Separation & Custom Data Model

## Project Overview
Implemented hierarchical **Domain Separation** and scoped custom data tables under application scope `x_1874165_nexus_0` so **Nexus IT Solutions (MSP)** can isolate tenant records, users, and workflows across three enterprise clients on a single shared ServiceNow instance.

## Objectives
- Configure a parent-child domain hierarchy (`TOP` -> `MSP` -> Client Domains) with explicit provider containment.
- Build scoped custom tables (`Tenant Profile`, `Tenant Onboarding`, `Tenant User`) extending native ServiceNow architecture.
- Map core company records (`core_company`) and test user personas to isolated customer domains.

## Environment
- **Platform:** ServiceNow Personal Developer Instance (Australia Release)
- **Application Scope:** `x_1874165_nexus_0`
- **Plugin:** Domain Support - Domain Extensions Installer

---

## Task 1: Configure Multi-Tenant Domain Hierarchy

### Navigation
`Domain Admin -> Domains`

### Problem & Solution
- **Problem:** Maintaining separate ServiceNow instances per client increases licensing and maintenance overhead, while a standard single instance exposes client records across organizations.
- **Solution:** Configured hierarchical Domain Separation under `TOP` with an MSP parent domain (`MSP`) and three isolated child customer domains.

### Domain Structure Inventory

| Domain Name | Domain Path | Type | Role in Architecture |
| :--- | :--- | :--- | :--- |
| **TOP** | `TOP` | Root Domain | Global platform root |
| **MSP** | `TOP/MSP` | Parent Service Provider | Nexus IT Solutions (`Contains: TOP` for centralized MSP visibility) |
| **ABC Bank** | `TOP/MSP/ABC Bank` | Child Customer Tenant | Isolated banking client domain |
| **CityCare Hospital** | `TOP/MSP/CityCare Hospital` | Child Customer Tenant | Isolated healthcare client domain |
| **Prime Insurance** | `TOP/MSP/Prime Insurance` | Child Customer Tenant | Isolated insurance client domain |

### Evidence
- `![Domain Hierarchy Map](../screenshots/01-domain-hierarchy.png)`
- `![Company Domain Assignments](../screenshots/02-company-domains.png)`

---

## Task 2: Build Scoped Custom Tables & Data Model

### Navigation
`System Applications -> Studio` (or `System Definition -> Tables`)

### Custom Table Inventory

| Table Label | Table Name | Number Prefix | Purpose |
| :--- | :--- | :--- | :--- |
| **Tenant Profile** | `x_1874165_nexus_0_tenant_profile` | `TEN` | Stores client organization profiles, lifecycle statuses, and domain bindings |
| **Tenant Onboarding** | `x_1874165_nexus_0_tenant_onboarding` | `ONB` | Manages intake and governance review before a tenant is activated |
| **Tenant User** | `x_1874165_nexus_0_tenant_user` | `NUSR` | Manages tenant-scoped user access requests and role assignments |

### Verified Tenant Profile Records
- **ABC Bank:** `TEN001079` (`Active` / `Approved`)
- **CityCare Hospital:** `TEN001006` (`Active` / `Approved`)
- **Prime Insurance:** `TEN001007` (`Active` / `Approved`)

### Key Fields Configured
- **`Tenant Profile`:** `number`, `tenant_name`, `u_tenant_id`, `company` (`core_company`), `sys_domain`, `sys_domain_path`, `tenant_status` (`Pending Approval`, `Active`, `Suspended`, `Offboarding`, `Inactive`), `approval_status` (`Requested`, `Approved`, `Rejected`), `tenant_administrator` (`sys_user`), `activation_date`, `offboarding_date`.
- **`Tenant Onboarding`:** `number`, `company`, `requester`, `onboarding_status` (`Draft`, `Pending Approval`, `Approved`, `Rejected`, `Activated`), `reviewed_by`, `approval_date`, `comments`, `sys_domain`, `sys_domain_path`.

### Evidence
- `![Tenant Profile Table Schema](../screenshots/03-tenant-profile-table.png)`
- `![Active Tenant Profiles](../screenshots/04-active-tenant-profiles.png)`
