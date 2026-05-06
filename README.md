# Aurelius-1: Integrated Predictive Maintenance & IIoT Deployment
### Project Management Capstone | TS Academy

> **Industry:** Oil & Gas | Data Analytics  
> **Project Manager:** Omokhoa Oshose Tosayoname — Mechanical Engineer / Junior PM  
> **Programme:** TS Academy — Project Management Capstone  
> **Project Start Date:** May 13, 2026  
> **Total Project Duration:** 24 Weeks (6 Months)  
> **Total Authorised Budget:** USD $575,000

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [The Problem Statement](#2-the-problem-statement)
3. [Proposed Solution](#3-proposed-solution)
4. [Strategic Impact & Success Criteria](#4-strategic-impact--success-criteria)
5. [Project Charter Summary](#5-project-charter-summary)
6. [Scope & Work Breakdown Structure](#6-scope--work-breakdown-structure)
7. [Project Schedule & Gantt Chart](#7-project-schedule--gantt-chart)
8. [Network Diagram & Critical Path](#8-network-diagram--critical-path)
9. [Budget Baseline](#9-budget-baseline)
10. [Stakeholder & Communication Plan](#10-stakeholder--communication-plan)
11. [RACI Matrix](#11-raci-matrix)
12. [Risk Management](#12-risk-management)
13. [Quality & Change Control](#13-quality--change-control)
14. [Governance & PMO Structure](#14-governance--pmo-structure)
15. [Certification](#15-certification)
16. [Repository Structure](#16-repository-structure)

---

## 1. Project Overview

The **Aurelius-1 Predictive Maintenance & Data Integration Project** is a strategic initiative designed to modernise offshore oilwell servicing operations. It bridges the gap between traditional Mechanical Engineering and advanced Data Science by implementing an **Industrial Internet of Things (IIoT)** framework that transitions the organisation from a *Run-to-Failure* (Reactive) maintenance paradigm to a *Condition-Based* (Predictive) maintenance model.

---

## 2. The Problem Statement

Current maintenance protocols across the organisation's offshore assets are predicated on scheduled-interval servicing or, more critically, reactive repairs following asset failure. This approach generates significant **Non-Productive Time (NPT)**, with unplanned equipment failures costing the organisation an average of **USD 150,000 per idle day** in lost production revenue and emergency mobilisation expenditure. Furthermore, the reliance on manual physical inspection routines within **High-Pressure, High-Temperature (HPHT)** environments presents a persistent and escalating safety risk to field personnel.

---

## 3. Proposed Solution

The Aurelius-1 project entails the procurement, deployment, and commissioning of a sophisticated **multi-sensor array** comprising Vibration, Thermal, and Pressure transducers across three active wellheads. These sensors feed real-time telemetry data into a **cloud-based Machine Learning (ML) inference engine**.

Two distinct but interdependent workstreams drive the delivery:

- **Engineering Phase:** Physical procurement, offshore logistics, and installation of IIoT hardware on subsea wellheads (Wellheads A1, A2, and B1).
- **Digital Phase:** Development and commissioning of a centralised predictive analytics dashboard capable of alerting maintenance engineers to mechanical anomalies before catastrophic asset failure.

---

## 4. Strategic Impact & Success Criteria

| Success Metric | Target |
|---|---|
| Reduction in Non-Productive Time (NPT) | 25% within Year 1 |
| Reduction in annual maintenance OpEx | Minimum 15% |
| ML dashboard anomaly detection accuracy | 90% or greater |
| Reduction in HPHT manual inspections | 40% via remote monitoring |
| Data transmission packet loss | Less than 2% |
| Field engineer dashboard certification | 100% of team |
| Lost Time Injuries (LTI) during installation | Zero |

---

## 5. Project Charter Summary

| Charter Element | Detail |
|---|---|
| **Project Title** | Aurelius-1: Integrated Predictive Maintenance & IoT Deployment |
| **Project Manager** | Omokhoa Oshose Tosayoname — Mechanical Engineer / Junior PM |
| **Project Sponsor** | Director of Operations, Oilwell Servicing Division |
| **Business Case** | Reactive maintenance at offshore assets generates recurring NPT averaging USD 150,000/day. IIoT telemetry and ML analytics will transition the organisation to proactive, condition-based maintenance. |
| **Critical Path Duration** | 22 Weeks |
| **Contingency Reserve** | USD $50,000 (10%) |
| **Management Reserve** | USD $25,000 (5%) — released by Sponsor only |

**Key Risks Identified at Charter Stage:**
- Offshore weather disruptions causing mobilisation delays
- Sensor calibration errors leading to false-positive alerts
- Cybersecurity breaches compromising SCADA/OT network integrity
- Scope creep due to unforeseen mechanical incompatibilities

---

## 6. Scope & Work Breakdown Structure

### In-Scope
- Procurement of offshore-grade IIoT hardware (50+ sensors)
- Sensor installation on Wellheads A1, A2, and B1
- Cloud infrastructure setup (AWS/Azure)
- Development of a centralised data analytics dashboard
- Field engineer training and formal system handover

### Out-of-Scope
- Structural mechanical repairs to existing wellhead infrastructure
- Satellite internet bandwidth upgrades
- Data archiving beyond a 5-year horizon
- Modifications to existing SCADA or DCS architecture
- Work activities on any wellhead beyond A1, A2, and B1

### WBS Summary

| WBS ID | Work Package |
|---|---|
| 1.0 | Project Management (Charter, PMP, Governance) |
| 2.0 | Infrastructure & Hardware (Procurement, Mobilisation, Installation) |
| 3.0 | Data & Software Development (Cloud, API, ML Model, Dashboard) |
| 4.0 | Operational Readiness & Training (SOPs, Workshops, UAT) |
| 5.0 | Project Closeout (Lessons Learned, Formal Handover) |

---

## 7. Project Schedule & Gantt Chart

The project is structured across a **24-week lifecycle** subdivided into seven sequential and concurrent phases. The critical path runs through Hardware Procurement, Offshore Installation, and System Integration.

**Critical Path:** Charter Approval → IoT Sensor Sourcing → Offshore Mobilisation → Sensor Installation → System Integration → Training & Handover → Project Closeout *(Total: 22 Weeks)*

| Phase | Duration | Weeks | Type |
|---|---|---|---|
| Phase 1: Initiation & Charter | 2 wks | W1 - W2 | MILESTONE: Charter Approval |
| Phase 2: Hardware & Procurement | 6 wks | W3 - W8 | MILESTONE: Hardware Mobilised |
| Phase 3: Data & Software Development | 10 wks | W3 - W12 | Concurrent with Phase 2 |
| Phase 4: Offshore Installation | 4 wks | W9 - W12 | CRITICAL PATH |
| Phase 5: System Integration & Testing | 4 wks | W13 - W16 | MILESTONE: Integration Complete |
| Phase 6: Training & Handover | 4 wks | W17 - W20 | MILESTONE: Training Complete |
| Phase 7: Project Closeout | 2 wks | W21 - W22 | MILESTONE: Project Closed |

### Gantt Chart — 24-Week Schedule

![Aurelius-1 Gantt Chart](assets/gantt_chart.png)

---

## 8. Network Diagram & Critical Path

The network diagram below illustrates the logical sequencing of all project activities. The **Critical Path** (red) determines the minimum project duration of 22 weeks. The secondary Data & Software path (teal) carries approximately 1 week of float before converging at the System Integration milestone (Week 13).

**Total Float on Critical Path: Zero (0).** Any delay to a critical path activity will directly extend the project end date.

![Network Diagram & Critical Path Analysis](assets/network_diagram.png)

---

## 9. Budget Baseline

Cost performance is tracked using **Earned Value Management (EVM)** — Cost Performance Index (CPI) and Schedule Performance Index (SPI) — reported monthly to the Project Sponsor.

| WBS | Work Package | Estimated Cost (USD) |
|---|---|---|
| 1.0 | Project Management | $45,000 |
| 2.0 | Infrastructure & Hardware | $185,000 |
| 3.0 | Data & Software Development | $210,000 |
| 4.0 | Operational Readiness & Training | $45,000 |
| 5.0 | Project Closeout | $15,000 |
| | **Subtotal (Project Work)** | **$500,000** |
| | Contingency Reserve (10%) | $50,000 |
| | Management Reserve (5%) | $25,000 |
| | **TOTAL AUTHORISED BUDGET** | **$575,000** |

**Largest cost centre:** Data & Software Development at $210,000, covering cloud infrastructure, ML engineering labour (2 Senior Engineers x 4 months), and dashboard UI/UX design.

---

## 10. Stakeholder & Communication Plan

### Stakeholder Power/Interest Matrix

| Stakeholder | Power | Interest | Engagement Strategy |
|---|---|---|---|
| Operations Director (Sponsor) | High | High | Manage Closely |
| Asset Manager | High | High | Manage Closely |
| NUPRC / NMDPRA (Regulators) | High | Low | Keep Satisfied |
| HSE Department | High | Low | Keep Satisfied |
| Field Engineers (End Users) | Low | High | Keep Informed |
| Data Science / IT Team | Low | High | Keep Informed |
| Third-Party Logistics Providers | Low | Low | Monitor |

### Communication Management Plan

![Communication Management Plan](assets/communication_plan.png)

---

## 11. RACI Matrix

![RACI Matrix — Key Responsibilities](assets/raci_matrix.png)

**Legend:** R = Responsible | A = Accountable | C = Consulted | I = Informed

---

## 12. Risk Management

The risk register is reviewed and updated on a **bi-weekly** basis by the Project Manager. Risk Score = Probability (P) x Impact (I).

| # | Risk | Score | Rating | Risk Owner |
|---|---|---|---|---|
| 1 | Adverse offshore weather disrupts mobilisation | 12 | HIGH | PM / Logistics Coordinator |
| 2 | Sensor calibration errors — false-positive alerts | 9 | MEDIUM | Lead Field Engineer |
| 3 | Cybersecurity breach on OT/IT network | 10 | HIGH | IT Security Lead |
| 4 | Scope creep — wellhead mechanical incompatibilities | 12 | HIGH | PM / Lead Mechanical Engineer |
| 5 | ML Engineer unavailability or departure | 8 | MEDIUM | PM / HR |
| 6 | Cloud infrastructure cost overrun | 6 | MEDIUM | IT / Data Science Lead |
| 7 | Regulatory approval delays from NUPRC | 8 | MEDIUM | PM / Project Sponsor |

**Top mitigation strategies:**
- 2-week weather contingency buffer built into the schedule for Risk 1
- OT cybersecurity consultant engaged; network segmentation between SCADA and IT layers for Risk 3
- Pre-installation wellhead survey conducted in Week 1 for Risk 4

---

## 13. Quality & Change Control

### Quality Assurance (QA)
- Weekly peer code reviews of all ML algorithm development
- Mandatory ISO certification verification for all procured hardware
- Phase Gate Reviews — the project cannot advance without Steering Committee sign-off
- Adherence to **API RP 17N** (Subsea Production System Reliability) and **IEC 62443** (OT Cybersecurity)

### Quality Control (QC)
- **Stress Test:** Simulated pump failure event must trigger a Category 1 dashboard alert within 5 seconds
- **Transmission Validation:** Live telemetry benchmarked against the less-than-2% packet loss success criterion
- **Sensor Calibration:** Each sensor cross-validated against a certified reference instrument to within +/-1.5% tolerance
- **UAT:** Structured user acceptance testing with field engineers; all defects resolved before go-live

### Change Control Process

All proposed changes to the approved scope, schedule, or cost baseline must follow the **Integrated Change Control (ICC)** process: Change Request Form (CRF) submission → Impact Analysis by PM → Change Control Board (CCB) Review → Project Management Plan Update.

---

## 14. Governance & PMO Structure

### PMO Type: Controlling PMO

A **Controlling PMO** was selected to balance the dual-workstream nature of the project: mandating standardised templates and compliance reporting for the safety-critical Engineering workstream while permitting appropriate autonomy for the iterative Agile cycles of the Digital/ML workstream. This aligns with PMBOK® Guide principles of tailored governance.

### Governance Framework
- **Steering Committee:** Operations Director (Chair), Head of IT, Lead Mechanical Engineer — monthly meetings to review S-Curve (EVM) and adjudicate change requests
- **Escalation Protocol:** Field/workstream issues unresolved within 48 hours escalate to PM; issues breaching contingency budget escalate to Steering Committee
- **Phase Gate Reviews:** Formal quality gate sign-off by Project Sponsor before each phase transition

### Team Leadership Approach
- **Engineering Workstream:** Task-Oriented Leadership with explicit directives and Permit to Work (PTW) protocol enforcement
- **Digital Workstream:** Empowerment-Based Leadership with 2-week Agile Sprint cycles for ML and software development

---

## 15. Certification

This project was completed as the capstone deliverable for the **TS Academy Project Management Programme** (3-month training).

![TS Academy Project Management Certificate](assets/certificate.jpg)

---

## 16. Repository Structure

```
aurelius1-iiot-pm-capstone/
├── README.md
├── Aurelius1_PM_Plan_Final_By_Omokhoa_Oshose_Tosayoname.docx
└── assets/
    ├── gantt_chart.png
    ├── network_diagram.png
    ├── communication_plan.png
    ├── raci_matrix.png
    └── certificate.jpg
```

---

## Author

**Omokhoa Oshose Tosayoname**  
Mechanical Engineering Student | Junior Project Manager | Data Science Intern  
University of Nigeria, Nsukka | SPE Member  

[![GitHub](https://img.shields.io/badge/GitHub-Tosa9-181717?style=flat&logo=github)](https://github.com/Tosa9)

---

*TS Academy Project Management Capstone — Aurelius-1 IIoT Deployment Plan*
