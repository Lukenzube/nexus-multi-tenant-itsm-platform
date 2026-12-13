# 03 - Flow Designer & Server-Side Business Rules

## Project Overview
Automated tenant domain stamping, duplicate ID prevention, tenant approval lifecycles, and user role provisioning using **7 Flow Designer flows**, **7 Business Rules**, and reusable **Script Includes**.

## Objectives
- Guarantee every tenant and onboarding record inherits its company's exact `sys_domain`.
- Prevent duplicate Tenant IDs (`u_tenant_id`) at the database level.
- Automate governance approvals for new tenants, onboarding records, software access, and tenant user role assignments.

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
`Process Automation -> Flow Designer` (Workflow Studio)

### Principal Flow Designer Inventory
Seven flows were built, published, and activated across the `Nexus` (`x_1874165_nexus_0`) and `Global` scopes:

| Flow Name | Application Scope | Published | Active |
| :--- | :--- | :--- | :--- |
| **Nexus Business Software Access Approval** | Global | Yes | Yes |
| **Nexus Business Software Access Approval - Record Trigger** | Global | Yes | Yes |
| **Nexus Complete Software Access Request** | Global | Yes | Yes |
| **Nexus Tenant Activation** | Nexus | Yes | Yes |
| **Nexus Tenant Approval and Activation** | Nexus | Yes | Yes |
| **Nexus Tenant Onboarding Approval** | Nexus | Yes | Yes |
| **Nexus Tenant User Approval and Account Creation** | Nexus | Yes | Yes |

---

### Flow Breakdowns

#### 1. Nexus Tenant Approval and Activation
- **Problem:** A new tenant must not become operational simply because a profile has been submitted; the MSP must review and approve the tenant before activation.
- **Trigger:** `Tenant Profile` Created where `Tenant Status` is `Pending Approval`.
- **Approval Logic:**
  - Routes an approval request to **Nexus Provider Admin** (`nexus.provider`).
  - **On Approval:** Updates `Tenant Status` to `Active` and `Approval Status` to `Approved`.
  - **On Rejection:** Sets `Approval Status` to `Rejected` and keeps the tenant inactive.

#### 2. Nexus Tenant Activation
- **Problem:** Tenant activation needs to follow a controlled process rather than relying on inconsistent manual record updates.
- **Implementation:** Published and Active in the `Nexus` application scope to manage the controlled activation lifecycle once onboarding and approval prerequisites are met.

#### 3. Nexus Tenant Onboarding Approval
- **Problem:** Tenant onboarding requires provider review and a recorded governance decision before a customer proceeds through the onboarding lifecycle.
- **Implementation:** Published and Active in the `Nexus` application scope to manage approvals on `Tenant Onboarding` (`ONB`) records.

#### 4. Nexus Tenant User Approval and Account Creation
- **Problem:** Tenant employees and approvers must not receive platform accounts and scoped roles without formal approval.
- **Implementation:** Published and Active in the `Nexus` application scope; works alongside the custom `Tenant User` (`NUSR`) table and `NexusTenantRoleAssignment` Script Include to automate user request approvals and role provisioning.

### Evidence
- `![Flow Designer Tenant Activation](../screenshots/10-flow-designer-tenant-activation.png)`
