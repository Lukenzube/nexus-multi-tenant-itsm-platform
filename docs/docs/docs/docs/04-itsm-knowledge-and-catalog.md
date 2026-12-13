# 04 - Core ITSM, Knowledge Management & Service Catalog

## Project Overview
Extended native ServiceNow ITSM processes (**Incident**, **Problem**, **Normal Change**), **Knowledge Management**, and **Service Catalog** across isolated customer domains so support agents and end users operate strictly within their authorized tenant boundaries.

## Objectives
- Verify zero cross-tenant data leakage across Incident, Problem, and Change records.
- Configure multi-tier Change Management approvals (Provider Admin -> CAB).
- Deploy 4 domain-separated Knowledge Bases and a governed Software Access Catalog item.

---

## Task 1: Core ITSM & Multi-Tier Change Approvals

### Navigation
`Incident`, `Problem`, `Change`

### Module Implementations & Verified Records
1. **Incident Management (`INC0010055`, `INC0010088`):**
   - Extended native `incident` with domain separation so client users only see tickets within their own domain while `Nexus Provider Support` manages escalations across tenants.
2. **Problem Management (`PRB0040007`):**
   - Configured domain-isolated root-cause analysis and problem tracking linked to recurring tenant incidents.
3. **Multi-Tier Normal Change Management (`CHG0030016`, `CHG0030020`):**
   - Configured a two-stage governance approval workflow for Normal Change Requests:
     - **Stage 1 (`Assess`):** Routes initial technical approval to **Nexus Provider Admin**.
     - **Stage 2 (`Authorize`):** Transitions automatically to **CAB (`Nexus CAB Team`)** approval before implementation.

### Evidence
- `![Domain-Separated ITSM Records](../screenshots/11-itsm-isolation.png)`
- `![Normal Change Multi-Tier Approval](../screenshots/12-change-approval-workflow.png)`

---

## Task 2: Domain-Separated Knowledge Bases & Software Access Catalog

### Navigation
`Knowledge -> Administration -> Knowledge Bases` & `Service Catalog -> Catalog Definitions -> Maintain Items`

### Steps Performed
1. **Four Isolated Knowledge Bases:**
   - Configured dedicated Knowledge Bases mapped to `MSP`, `ABC Bank`, `CityCare Hospital`, and `Prime Insurance` so internal MSP runbooks and client-specific SOPs never leak across tenants.
2. **Governed Software Access Catalog Item:**
   - Built a **Business Software Access** catalog item integrated with the `Nexus Business Software Access Approval` and `Nexus Complete Software Access Request` Flow Designer workflows for automated approval routing and fulfillment.

### Evidence
- `![Domain-Separated Knowledge Bases](../screenshots/13-knowledge-isolation.png)`
- `![Software Access Catalog Item](../screenshots/14-service-catalog-item.png)`
