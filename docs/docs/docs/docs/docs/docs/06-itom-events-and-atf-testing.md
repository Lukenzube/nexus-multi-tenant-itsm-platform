# 06 - ITOM Event Management & ATF Test Suites

## Project Overview
Implemented proactive **ITOM Event Management** to automatically bind incoming infrastructure events to CMDB CIs and generate routed incidents, and built **12 Automated Test Framework (ATF) suites** to validate end-to-end platform reliability.

## Objectives
- Configure Event Rules, CI Binding, and Alert Management Rules for automated incident creation.
- Automate regression testing across forms, business rules, roles, and multi-tier approvals using ATF.

---

## Task 1: ITOM Event-to-Alert-to-Incident Pipeline

### Navigation
`Event Management -> All Events`, `Event Rules`, `Alert Management Rules`

### End-to-End Automated Pipeline
1. **Event Rule (`Nexus - ABC Server CI Binding`):**
   - Parses incoming availability monitoring events, extracts node details, and binds the resulting alert directly to CMDB CI **`ABC-SRV-001`**.
2. **Alert Management Rule:**
   - Evaluates critical alerts bound to tenant CIs and automatically generates an Incident routed to **`Nexus Provider Support`**.
3. **Verified Simulation Trace:**
   - **Raw Event Ingested:** `NEXUS-ABC-SRV-001-AVAIL-009`
   - **Alert Generated:** `Alert0010088` (automatically bound to CI `ABC-SRV-001`)
   - **Incident Created:** `INC0010088` (automatically assigned to `Nexus Provider Support`)

### Evidence
- `![ITOM Alert and CI Binding](../screenshots/17-itom-alert-ci-binding.png)`
- `![Auto-Generated Incident INC0010088](../screenshots/18-itom-incident-created.png)`

---

## Task 2: Automated Test Framework (ATF) Validation

### Navigation
`Automated Test Framework (ATF) -> Tests & Suites`

### Validation Coverage (12 ATF Suites)
1. **Tenant Governance & Validation:** Automated tests verifying mandatory company enforcement, automatic `sys_domain` stamping, and duplicate `u_tenant_id` rejection.
2. **Security & Domain Isolation:** Impersonated provider and tenant personas (`ABC Bank`, `CityCare Hospital`, `Prime Insurance`) to confirm strict domain boundaries and ACL enforcement.
3. **Change Approval Workflow (`Nexus - Change Approval Workflow`):**
   - Impersonated an ABC Bank requester and created a Normal Change Request.
   - Transitioned state to `Assess`, queried and approved the `Nexus Provider Admin` group approval (`sysapproval_group`), and verified automatic transition to `Authorize` with `Nexus CAB Team` approval generation.
4. **Execution Result:** All **12 ATF test suites** executed and passed.

### Evidence
- `![ATF Test Suites Overview](../screenshots/19-atf-suites.png)`
- `![ATF Test Execution Results - Passed](../screenshots/20-atf-results-passed.png)`
