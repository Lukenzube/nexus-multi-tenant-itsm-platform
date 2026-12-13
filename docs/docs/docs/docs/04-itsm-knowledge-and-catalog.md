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

### Steps Performed
1. Verified domain-separated **Incident** (`INC0010055`) and **Problem** (`PRB0040007`) management across ABC Bank, CityCare Hospital, and Prime Insurance.
2. Configured multi-tier approval routing for **Normal Change Requests** (verified on `CHG0030020`):
   - Routed initial approval to **Nexus Provider Admin** during the `Assess` state before transitioning to `Authorize` for **CAB (`Nexus CAB Team`)** approval.

### Evidence
- `![Domain-Separated ITSM Records](../screenshots/11-itsm-isolation.png)`
- `![Normal Change Multi-Tier Approval](../screenshots/12-change-approval-workflow.png)`

---

## Task 2: Domain-Separated Knowledge Bases & Software Access Catalog

### Navigation
`Knowledge -> Administration -> Knowledge Bases` & `Service Catalog -> Catalog Definitions -> Maintain Items`

### Steps Performed
1. Configured **4 isolated Knowledge Bases** so tenant employees only view articles published to their organization's domain.
2. Built a governed **Software Access Catalog Item** with domain-aware fulfillment and approval routing.

### Evidence
- `![Domain-Separated Knowledge Bases](../screenshots/13-knowledge-isolation.png)`
- `![Software Access Catalog Item](../screenshots/14-service-catalog-item.png)`
