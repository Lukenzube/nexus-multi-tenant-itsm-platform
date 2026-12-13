# 03 - Flow Designer & Server-Side Business Rules

## Project Overview
Automated tenant domain stamping, duplicate ID prevention, tenant approval lifecycles, and user role provisioning using **7 Flow Designer flows**, **7 Business Rules**, and reusable **Script Includes**.

## Objectives
- Guarantee every tenant and onboarding record inherits its company's exact `sys_domain`.
- Prevent duplicate Tenant IDs (`u_tenant_id`) at the database level.
- Automate governance approvals for new tenants and tenant user role assignments.

---

## Task 1: Server-Side Validation & Domain Routing (Business Rules)

### Navigation
`System Definition -> Business Rules`

### Steps Performed
1. Created **`Nexus - Set Tenant Profile Domain`** and **`Nexus - Set Tenant Onboarding Domain`** (`Before Insert / Update`):
   - Validates that a `Company` is selected, retrieves the company's `sys_domain`, and writes it to the record's `sys_domain` field so records never leak into `Global`.
2. Created **`Prevent Duplicate Tenant ID`** (`Before Insert / Update` on `x_1874165_nexus_0_tenant_profile`):
   - Queries existing records via `GlideRecord` (excluding the current `sys_id` on updates) and aborts submission if `u_tenant_id` is already taken.
3. Created Script Include **`NexusTenantRoleAssignment`** to programmatically provision scoped roles to approved `Tenant User` records.

### Evidence
- `![Domain Assignment Business Rule](../screenshots/08-domain-business-rule.png)`
- `![Duplicate Tenant ID Prevention](../screenshots/09-duplicate-id-validation.png)`

---

## Task 2: Governance & Provisioning Workflows (Flow Designer)

### Navigation
`Process Automation -> Flow Designer`

### Steps Performed
1. Built **`Nexus Tenant Approval and Activation`**:
   - Triggers when a `Tenant Profile` is created with `Tenant Status = Pending approval`.
   - Sends an **Ask for Approval** action to `Nexus Provider Admin`.
   - Sets `Tenant Status = Active` and `Approval Status = Approved` upon approval, or marks `Approval Status = Rejected` while keeping the tenant inactive.
2. Built onboarding and user role provisioning flows (7 active flows total) connecting `Tenant Onboarding`, `Tenant Profile`, and `Tenant User` lifecycles.

### Evidence
- `![Flow Designer Tenant Activation](../screenshots/10-flow-designer-tenant-activation.png)`
