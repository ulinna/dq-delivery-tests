# DQ Strategy Document — DQ_Delivery

**Author:** [your name]
**Project:** DQ_Delivery
**Last updated:** [date]
**Status:** Draft — In Progress

> This document is built incrementally throughout Course 1. Each module adds to a specific section.
> Do not delete the guiding questions — answer them inline, then remove the guidance text in italics once filled in.
> Mentor reviews this document in full at the Phase 1 → Phase 2 checkpoint (end of Block II).

---

## 1. Purpose & Scope

### 1.1 Business Goal

*What is DQ_Delivery and what business problem does the data platform solve? Who uses the Operations Dashboard and what decisions does it support?*

RutaRapida is a Spanish courier company with a network of 80 riders handling around 3000 orders for 1000 customers. As the company expanded across multiple hubs, relying on manual spreadsheets and random operational systems checks slowed down processes and caused the spot delays, revenue leaks, staffing gaps.
DQ_Delivery is an operational analytics dashboard built for RutaRapida to give the Operations Lead and Finance Lead visibility across the core areas:
- Service quality: identifying where late deliveries and SLA breaches happen so the the team can fix these bottlenecks before the customer satisfaction drops;
- Commercial performance: understanding how much revenue the company actually keeps after accounting for order cancellation and refunds;
- Resource planning: balancing the 80-rider fleet across different hubs and peak order periods so the company avoids both courier shortage during high-demand hours and idle capacity during low periods.


### 1.2 Data Sources in Scope

*List the three source systems and what each one provides. One line per source is enough at this stage*

| Source System | Format | Provides |
|---|---|---|
| CRM |   CSV  | Customer profiles, delivery addresses|
| OMS |  JSON  | End-to-end order lifecycle data, order line items, status change history, product catalog, courier assignments|
| PMS | Parquet| Financial transaction records, including customer payments, payments processors, payment statuses, refunds|

### 1.3 Project Team & DQE Responsibilities

*Who would realistically be on a team running this kind of pipeline (even if some roles are hypothetical for this training project)? What is the DQE specifically responsible for here — and what is explicitly NOT the DQE's job?*

My vision of the team running the project:
- Data Owner
- Data Engineer
- Analytics Engineer
- DQE
- Operatins Lead
- Finance lead

The DQEs are responsible for:
- Quarantine policy (Responsible) alongside an Analytics Engineer, Data Owner is Accountable.
- Data quality issue flagging (Accountable & Responsible).
- Data quality issue fix priority (Responsible) while Data Owner is Accountable.
- Dashboard acceptance sign-off (Responsible) while Operations Lead and Finance Lead are Accountable.

And Not responsible for:
- Source systems contracts: the DQE is only Consulted, the Data Engineer is Responsible, the Data Owner is Accountable.
- Standardization rules: the DQE is only Consulted and Analytice Engineer is Responsible and Accountable.
- Production fix implementation: the DQE is only Consulted on bug fixes and the Data Engineer and Analytics Engineer are Responsible for the fixes.
- On-time delivery definition, Revenue/refund definitions, Courier productivity definition: the DQE is only Consulted, Analytics Engineer is Responsible and Data Owner is Accountable, Operations/Finance Leads are Responsible as Consumers.

### 1.4 Definition of "Done"

*What does "this project's data quality work is done" mean? Be specific — not "all bugs fixed," but a real, testable definition for a DQE engagement.*

Data quality work is considered Done when the dashboard numbers are trustworthy enough for the Operations Lead and Finance Lead to act on them, confirmed by full cross-team sign-off. The following conditions must be true across all three sections before business decisions can be made:
- Delivery Performance (for Operations Lead decisions): on-time delivery rates must align between order snapshots and actual delivery history, cancelled order count must match the order management system without data loss from joins, KPI cards must show valid period-over-period comparisons.
- Revenue (for Finance Lead): total revenue and refund rates must match official payment system and finance records, duplicate source payments must be handled so net revenue is never inflated, week-over-week or month-over-month trends must compare against true prior calendar periods.
- Resource Load (for Operations Lead): the share of unassigned orders must reflect actual unassigned orders in the system, average workload per courier must remain consistent with overall order volume changes, top courier regions must reflect actual courier productivity rankings.

Sign-off requirement:
- DQE confirms all quality tests pass.
- Analytics Engineer confirms the calculation logic is valid.
- Business Owners (Operations Lead for Delivery and Resource Load, Finance Lead for Revenue) provide final sign-off.
---

## 2. Acronyms & Definitions

*Business and technical terms specific to this project. Add to this table as new terms appear in later modules — don't try to fill it all in now.*

| Term | Definition |
|---|---|
| DQE | Data Quality Engineer |
| STM | Source-to-Target Mapping |
| CRM | Customer Relationship Management|
| OMS | Order Management System |
| PMS | Payment Management System |
| Total Revenue| SUM(amount) where payment_status = 'completed', filtered by payments.created_at. Includes completed payments from cancelled orders (which are tracked separately under Cancelled Revenue Lost). |

---

## 3. Entry & Exit Criteria

### 3.1 Entry Criteria

*Under what conditions does DQ testing start in this project? What needs to exist before you can begin (data availability, environment readiness, documentation)?*

[Your answer]

### 3.2 Exit Criteria

*Under what conditions is testing considered complete for a given scope (e.g., for Phase 1, or for a specific layer)? Include measurable acceptance thresholds where possible, not just "testing is finished."*

[Your answer]

### 3.3 Four Lines of Defense — Mapped to DQ_Delivery

*Map the four lines of defense to the actual DQ_Delivery pipeline. What gets checked at each line?*

| Line of Defense | What It Checks in DQ_Delivery |
|---|---|
| Pre-Screening | |
| 1st Line of Defense | |
| 2nd Line of Defense | |
| 3rd Line of Defense | |

---

## 4. DQ Best Practices for This Project

### 4.1 Profiling Metrics to Track

*Which metrics will you track over time, and why? (e.g., row counts per layer, null rates per critical column, job run times once pipelines run on a schedule)*

[Your answer]

### 4.2 SCD Mapping

*Which tables in DQ_Delivery are candidates for Slowly Changing Dimension tracking? Which SCD type applies, and why?*

[Your answer]

### 4.3 Data Contracts

*What should a Data Contract define before data is accepted into the staging layer? Sketch the shape of a contract for one source (e.g., crm.customers_staging) — fields, types, required/optional, allowed values.*

[Your answer]

---

## 5. Testing Types & Levels

*Which testing types apply to this project, and at what level? Map them to the DQ_Delivery pipeline. If a testing type does not apply to DQ_Delivery, put a dash (—) and briefly explain why.*

| Testing Type | Level | Applies Where in DQ_Delivery | Comment |
|---|---|---|---|
| Data Contract & Schema Validation | | | |
| Business Rules Validation | | | |
| Anomaly & Outlier Detection | | | |
| Data Migration Testing | | | |
| Idempotency Testing | | | |
| Volume Testing | | | |
| Data Masking & Governance | | | |
| Timeliness / SLA Monitoring | | | |
| Smoke Testing | | | |
| Regression Testing | | | |
| Reconciliation Testing| | |

---

## 6. Test Data & Environment (TDM Strategy)

### 6.1 PII Inventory

*List every field across the schema that qualifies as PII. Classify as Sensitive or Non-Sensitive.*

| Table | Field | PII Type |
|---|---|---|
| | | |

### 6.2 TDM Approach

*How will test data be handled for this project? Masking, synthetic generation, or both? Which fields need which approach?*

[Your answer]

### 6.3 Environment Notes

*Local Docker setup specifics relevant to testing — anything a future reader of this document needs to know to reproduce your test environment.*

[Your answer]

---

## 7. DQ Dimensions & Measurement Structure

*For each dimension, identify the most critical fields in DQ_Delivery, define how quality will be measured, and set an acceptable threshold.*

| Dimension | Table | Column | Formula | Threshold | Priority | Comments |
|---|---|---|---|---|---|---|
| Completeness | | | | | | |
| Uniqueness | | | | | | |
| Validity | | | | | | |
| Accuracy | | | | | | |
| Consistency | | | | | | |
| Timeliness | | | | | | |

---

## 8. Test Cases

*Minimum 15 test cases, each traceable to a business rule.*

| ID | Table | Column | DQ Dimension | Business Rule | Expected Result |  Severity |
|---|---|---|---|---|---|---|
| TC-001 | | | | | | |
| TC-002 | | | | | | |

*Add rows as test cases are designed. Each test case implemented in SQL or pytest should reference its ID (e.g., a comment `-- TC-014` in the SQL file).*

---

## Document History

| Date | Module | Change |
|---|---|---|
| | M01 | Initial draft — Section 1 |
