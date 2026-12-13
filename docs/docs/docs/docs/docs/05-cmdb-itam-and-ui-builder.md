# 05 - CMDB, Basic ITAM & UI Builder Dashboard

## Project Overview
Populated domain-separated **Configuration Items (CIs)** and **IT Asset Management (ITAM)** records for client infrastructure, and built a consolidated **UI Builder** workspace dashboard (`Nexus Tenant Management Dashboard`) for operational visibility.

## Objectives
- Map server and application CIs (such as `ABC-SRV-001`) and IT assets to specific client domains.
- Link CIs directly to Incidents, Changes, and ITOM Alerts for impact tracking.
- Build a unified **UI Builder** dashboard for MSP administrators and support teams.

---

## Task 1: CMDB & Basic ITAM Configuration

### Navigation
`Configuration -> Servers` & `Asset -> Portfolios -> Hardware Assets`

### Steps Performed
1. **Domain-Separated CMDB Configuration Items:**
   - Created tenant-scoped server and infrastructure CIs under each client domain, including critical banking server **`ABC-SRV-001`** under `TOP/MSP/ABC Bank`.
   - Linked CIs to Incident, Change, and ITOM Event rules so infrastructure alerts automatically bind to the affected server.
2. **Basic ITAM Asset Tracking:**
   - Populated hardware and software asset records associated with tenant companies (`ABC Bank`, `CityCare Hospital`, `Prime Insurance`) to track ownership and lifecycle status.

### Evidence
- `![CMDB Configuration Items](../screenshots/15-cmdb-cis.png)`

---

## Task 2: UI Builder Workspace Dashboard

### Navigation
`Now Experience Framework -> UI Builder`

### Steps Performed
1. Built the **`Nexus Tenant Management Dashboard`** in UI Builder under the `Nexus` scope.
2. Configured real-time data visualizations and filtered lists displaying:
   - Active vs. Pending Tenant Profiles (`TEN`)
   - Pending Tenant Onboarding requests (`ONB`)
   - Open tenant Incidents and Change approvals

### Evidence
- `![Nexus Tenant Management Dashboard](../screenshots/16-ui-builder-dashboard.png)`
