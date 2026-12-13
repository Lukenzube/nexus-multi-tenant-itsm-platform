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

### Steps Performed
1. Configured Event Rule **`Nexus - ABC Server CI Binding`** and Alert Management Rules to correlate availability events with CMDB CIs.
2. Executed end-to-end simulation:
   - Ingested event **`NEXUS-ABC-SRV-001-AVAIL-009`**.
   - Generated **`Alert0010088`** and automatically bound it to CI **`ABC-SRV-001`**.
   - Triggered automatic creation of Incident **`INC0010088`** assigned to **`Nexus Provider Support`**.

### Evidence
- `![ITOM Alert and CI Binding](../screenshots/17-itom-alert-ci-binding.png)`
- `![Auto-Generated Incident INC0010088](../screenshots/18-itom-incident-created.png)`

---

## Task 2: Automated Test Framework (ATF) Validation

### Navigation
`Automated Test Framework (ATF) -> Tests & Suites`

### Steps Performed
1. Created and executed **12 ATF test suites** covering tenant onboarding, duplicate ID rejection, domain assignment, role-based access, and Normal Change approval workflows (`Nexus - Change Approval Workflow`).
2. Verified all assertions pass cleanly across impersonated provider and tenant personas.

### Evidence
- `![ATF Test Suites Overview](../screenshots/19-atf-suites.png)`
- `![ATF Test Execution Results](../screenshots/20-atf-results-passed.png)`
