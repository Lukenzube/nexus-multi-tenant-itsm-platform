# 01 - Domain Separation & Custom Data Model

## Project Overview
Implemented hierarchical **Domain Separation** and scoped custom data tables under application scope `x_1874165_nexus_0` so **Nexus IT Solutions (MSP)** can isolate tenant records across three enterprise clients on a single shared ServiceNow instance.

## Objectives
- Configure a parent-child domain hierarchy (`TOP` -> `MSP` -> Client Domains).
- Build scoped custom tables (`Tenant Profile`, `Tenant Onboarding`, `Tenant User`) extending standard ServiceNow architecture.
- Map core company records and user personas to isolated customer domains.

## Environment
- **Platform:** ServiceNow (Australia Release)
- **Application Scope:** `x_1874165_nexus_0`
- **Plugin:** Domain Support - Domain Extensions Installer

---

## Task 1: Configure Domain Hierarchy

### Navigation
`Domain Admin -> Domains`

### Steps Performed
1. Activated the **Domain Support - Domain Extensions Installer** plugin.
2. Configured the parent service provider domain **`MSP`** (Nexus IT Solutions) with explicit domain containment (`Contains: TOP`) for centralized provider visibility.
3. Created three isolated child customer domains under `TOP/MSP`:
   - **`ABC Bank`** (`TOP/MSP/ABC Bank`)
   - **`CityCare Hospital`** (`TOP/MSP/CityCare Hospital`)
   - **`Prime Insurance`** (`TOP/MSP/Prime Insurance`)
4. Mapped `core_company` records and test user accounts to their respective domains.

### Evidence
- `![Domain Hierarchy Map](../screenshots/01-domain-hierarchy.png)`
- `![Company Domain Assignments](../screenshots/02-company-domains.png)`

---

## Task 2: Build Scoped Custom Tables

### Navigation
`System Applications -> Studio` (or `System Definition -> Tables`)

### Steps Performed
1. Created **`Tenant Profile`** (`x_1874165_nexus_0_tenant_profile`, prefix `TEN`):
   - Key fields: `number`, `tenant_name`, `u_tenant_id`, `company`, `sys_domain`, `sys_domain_path`, `tenant_status`, `approval_status`, `tenant_administrator`, `activation_date`, `offboarding_date`.
   - Verified active tenant records: **ABC Bank** (`TEN001079`), **CityCare Hospital** (`TEN001006`), **Prime Insurance** (`TEN001007`).
2. Created **`Tenant Onboarding`** (`x_1874165_nexus_0_tenant_onboarding`, prefix `ONB`):
   - Key fields: `number`, `company`, `requester`, `onboarding_status`, `reviewed_by`, `approval_date`, `comments`, `sys_domain`, `sys_domain_path`.
3. Created **`Tenant User`** (`x_1874165_nexus_0_tenant_user`, prefix `NUSR`) to manage tenant-scoped user access requests and role assignments.

### Evidence
- `![Tenant Profile Table Schema](../screenshots/03-tenant-profile-table.png)`
- `![Active Tenant Profiles](../screenshots/04-active-tenant-profiles.png)`
