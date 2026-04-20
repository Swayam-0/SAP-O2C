# 💊 SAP-SD-MediCare-P2P-O2C

> **End-to-End SAP SD/MM/FI/QM Implementation — Procure-to-Pay (P2P) & Order-to-Cash (O2C) for a Pharmaceutical Enterprise**

**Capstone Project · Kalinga Institute of Industrial Technology (KIIT) · 2025–26**  
**Author:** Swayam Kashyap · Roll No. 2305258  
**Program:** SAP SD / FI / MM Functional Consultant

---

## 📋 Project Overview

This capstone project implements the complete **Procure-to-Pay (P2P)** and **Order-to-Cash (O2C)** business cycles within **SAP SD / MM / FI / QM** for a fictitious pharmaceutical manufacturer — **MediCare Pharmaceuticals Pvt. Ltd.** — based in Hyderabad, India.

The project is executed from the perspective of an **SAP SD/MM Functional Consultant**, with a strong emphasis on pharmaceutical-specific integration patterns: mandatory Quality Management (QM) batch inspection for Schedule H APIs, batch-split delivery for drug serialisation, CGST/SGST split tax postings, and GSTN e-Invoice IRN compliance.

### 🏭 About MediCare Pharmaceuticals Pvt. Ltd.
| Attribute | Detail |
|---|---|
| Company Code | MPC1 |
| Products | PuraCet 500mg (OTC Tablets), AmoxiMed 250mg (Capsules), MediGel (Topical Gel) |
| Brand | VedaMed |
| Plant | Hyderabad Manufacturing Plant |
| Sales Org | MPC_D — MediCare Domestic Sales |
| Distribution Channel | 20 — Pharma Distributor |
| Division | OT — Over-the-Counter (OTC) Drugs |

---

## 🔄 Process Architecture

```
P2P CYCLE                              O2C CYCLE
────────────────────────               ────────────────────────────────────
ME21N  →  MIGO  →  QA32  →  MIRO      VA01  →  VL02N  →  VF01  →  F-28
  │          │        │        │          │          │         │        │
  PO       GR +    Batch     3-Way     Sales     PGI +     Billing   Payment
          QM Lot  Release    Match     Order    Batch Split  + IRN   Clearing
```

---

## ⚙️ Step-by-Step Integration Workflow

### Phase 1 — Procure-to-Pay (P2P)

#### Step 1 · ME21N — Purchase Order (API Procurement)
- PO **4500002210** raised for GMP-approved vendor **BioSynth Labs Ltd. (V3001)**
- Materials: Paracetamol API (500 KG), Amoxicillin API (200 KG), MCC Excipient (1,000 KG), HDPE Bottles (50,000 EA)
- Total PO value: **INR 22.55 Lakhs**
- **3-level release strategy** enforced (mandatory for Schedule H drug procurement >INR 5L):  
  `PG01 Purchase Group → QA Officer → Procurement Head`

#### Step 2 · MIGO (Mvt 101) — Goods Receipt with QM Inspection
- APIs received at Plant MPC1, SLoc **RM01**
- QM integration auto-creates **Inspection Lots IL-001-24 to IL-003-24** for all batches
- Batches placed in **QI (Quality Inspection) stock** — quarantined from production
- HPLC purity test threshold: **>99.5%** (Paracetamol API)
- QA32 usage decision releases batch to unrestricted stock post-QA sign-off
- **Schedule H Compliance:** No API enters production without QA release

#### Step 3 · MIRO — Invoice Verification (3-Way Match)
- Vendor invoice **INV-BSL-2024-00812** matched against PO and GR
- All 4 line items matched without variance
- Tax Code **V0 (0% GST)** applied — APIs exempt under Pharma Notification No. 12/2017
- FI auto-posting: `Dr. 191900 GR/IR Clearing / Cr. 200100 Vendor Payables`
- Vendor liability posted: **INR 17,75,000** · Due: **06.09.2024** (Payment Terms Z045)

---

### Phase 2 — Order-to-Cash (O2C)

#### Step 4 · VA01 — Sales Order Creation
- Order type **OR** for customer **MedPlus Pharma Distributors (C4001)**
- Products: PuraCet 500mg Tabs (10,000 strips), AmoxiMed 250mg Caps (6,000 strips), MediGel 50g (3,000 tubes)
- **Integration events at save:**
  - ✅ ATP Check (SD→MM): Batch PCM-FG-0814 confirmed from FG01 + SLED filter passes
  - ✅ Credit Check (SD→FI): INR 7.92L vs INR 1Cr limit — PASSED via MPC_CCA
  - ✅ Pricing: PR00 (MRP) → K007 (5% trade discount) → MWST (12% GST CGST+SGST)
  - ✅ Drug License Validation: DLN-AP-MED-00421 checked for Schedule H supply
- Net Order Value: **INR 7,92,350**

#### Step 5 · ATP Check (CO09) — Shelf-Life Expiry Filter
- Check rule **'A'** (all MRP elements) + **SLED filter** (pharma-specific)
- Batches with remaining shelf life < 180 days are **rejected** from confirmation
- Prevents near-expiry drugs from being committed in sales orders

#### Step 6 · VL02N (Mvt 601) — Post Goods Issue with Batch Split
- **Batch-split delivery** — pharma-mandatory configuration:
  - PuraCet: Batch `PCM-FG-0814`
  - AmoxiMed: Batch `AMX-FG-0814`
  - MediGel: Batch `GEL-FG-0814`
- PGI simultaneously:
  - Reduces FG01 batch stock in MM
  - Auto-posts COGS: `Dr. 500100 / Cr. 115000 FG Inventory`
  - Unlocks billing due list for VF01
- Full serialisation + drug recall traceability at line-item level

#### Step 7 · VF01 — Billing Document with e-Invoice
- Commercial invoice for MedPlus: **INR 8,92,808**
- Simultaneous FI postings at save:
  - `Dr. 120000 Trade Receivables`
  - `Cr. 400100 OTC Sales Revenue`
  - `Cr. 700100 CGST Output 6%`
  - `Cr. 700200 SGST Output 6%`
- **e-Invoice IRN `MPC-IRN-2024-0814-21045`** auto-generated via GSTN portal integration
- Invoice PDF auto-emailed to MedPlus with batch details and drug license reference

#### Step 8 · F-28 — Incoming Payment Clearing
- MedPlus remits INR 8,92,808 within 45 days (Payment Terms Z045)
- F-28 clears open A/R item in GL 120000 to zero
- Sales Order billing status → **Fully Invoiced** | Delivery → **Cleared**

---

## 🏗️ SAP Organisational Structure

| Org. Element | SAP ID | Value |
|---|---|---|
| Company Code | MPC1 | MediCare Pharmaceuticals Pvt. Ltd. |
| Sales Organisation | MPC_D | MediCare Domestic Sales |
| Distribution Channel | 20 | Pharma Distributor |
| Division | OT | Over-the-Counter (OTC) Drugs |
| Plant | MPC1 | Hyderabad Manufacturing Plant |
| Shipping Point | MPC_SP1 | Hyderabad Dispatch Dock |
| Storage Locations | RM01 / FG01 / QC01 | API Store / Finished Goods / Quality Hold |
| Credit Control Area | MPC_CCA | MediCare Credit Control |

---

## 🛠️ Tech Stack

| Module | Full Name | Integration Role |
|---|---|---|
| **SAP SD** | Sales & Distribution | Core O2C orchestrator — Sales Order, Delivery, Billing, e-Invoice |
| **SAP MM** | Materials Management | Material Master, API inventory, batch management, GR/GI, ATP stock |
| **SAP FI** | Financial Accounting | A/R posting, CGST/SGST/IGST, vendor payables, payment clearing |
| **SAP QM** | Quality Management | Inspection lots at GR, usage decision, Schedule H batch release control |
| **SAP WM** | Warehouse Management | Transfer orders, batch-split picking, storage bin management at FG01 |

---

## 📟 Key Transaction Codes

| T-Code | Description | T-Code | Description |
|---|---|---|---|
| **ME21N** | Create Purchase Order (API & Excipient) | **VA01** | Create Sales Order |
| **MIGO** | Goods Receipt Mvt 101 + QM Inspection Lot | **VL01N** | Create Outbound Delivery |
| **QA32** | Batch Usage Decision — API QM Release | **VL02N** | Post Goods Issue Mvt 601 |
| **MIRO** | Logistics Invoice Verification (3-Way Match) | **VF01** | Create Billing Document + e-IRN |
| **F110** | Automatic Vendor Payment Run (NEFT/RTGS) | **F-28** | Post Incoming Customer Payment |
| **MM01** | Create Material Master (ROH/FERT + Batch) | **FD32** | Customer Credit Limit Maintenance |
| **CO09** | Availability Overview (ATP + SLED) | **XD01** | Create Customer Master |

---

## 💡 Key Integration Features & Business Value

| Business Value Delivered | Technical Integration Differentiator |
|---|---|
| Schedule H compliance — no API enters production without QA release | MIGO Mvt 101 auto-creates QM Inspection Lot; batch blocked in QI stock until QA32 decision |
| End-to-end batch traceability enables instant drug recall across distributor network | Batch-split at VL02N assigns production batch per line item for full serialisation |
| Automated CGST/SGST/IGST posting eliminates manual tax journal entries | PGI triggers automatic COGS recognition in FI — zero manual accounting entry |
| e-Invoice IRN compliance satisfies GST mandate for high-turnover pharma companies | VF01 save auto-generates IRN + QR code via GSTN portal integration |
| 3-way match in MIRO prevents fraudulent or duplicate vendor invoices | PO ↔ GR ↔ Invoice match with quantity and price tolerance checks |
| ATP + SLED tracking prevents despatch of near-expiry drugs | Batch classification stores production date, expiry date, and HPLC purity result per batch |

---

## 💳 Pricing Procedure — MPC_PRICE

| Step | Condition Type | Description | Logic |
|---|---|---|---|
| 10 | PR00 | MRP / Base List Price | DPCO 2013 controlled; stored in VK11 |
| 20 | K007 | Trade Discount (%) | 5% for General Trade; 8% for Modern Trade |
| 30 | K029 | Volume Discount | Additional 2% for orders >5,000 strips |
| 40 | FRT1 | Freight Surcharge | Cold chain freight for temperature-sensitive drugs |
| 50 | — | Net Value Subtotal | PR00 − K007 − K029 + FRT1 |
| 60 | MWST | GST — CGST + SGST | 12% OTC drugs intra-state; IGST 12% inter-state |
| 70 | SKTO | Cash Discount | Statistical; FI calculates actual at payment |
| 80 | — | Final Invoice Value | Net Value + CGST 6% + SGST 6% |

---

## 🔌 BAPI & IDOC Integration Framework

### BAPIs (Synchronous Real-Time Integration)
| BAPI | Direction | Use Case |
|---|---|---|
| `BAPI_SALESORDER_CREATEFROMDAT2` | Inbound | MedPlus / Apollo portal pushes orders directly to SAP |
| `BAPI_DELIVERY_GETLIST` | Outbound | Cold chain logistics queries batch details for temperature tracking |
| `BAPI_MATERIAL_AVAILABILITY` | Outbound | Hospital pharmacy queries real-time stock + SLED |
| `BAPI_BATCH_GETLIST` | Outbound | CDSCO portal retrieves batch traceability for regulatory reporting |

### IDOCs (Asynchronous High-Volume Integration)
| IDOC Type | Message Type | Direction | Business Event |
|---|---|---|---|
| ORDERS05 | ORDERS | Inbound | MedPlus sends bulk monthly PO (EDI 850 / EDIFACT) |
| ORDRSP | ORDRSP | Outbound | SAP sends order acknowledgement with confirmed batch + SLED |
| DESADV | DELVRY07 | Outbound | SAP sends advance shipping notice with batch certificate |
| INVOIC02 | INVOIC | Outbound | SAP sends electronic tax invoice with e-IRN to distributor ERP |

---

## ✅ Testing & Validation Results

| TC# | Test Scenario | Expected Outcome | Modules | Result |
|---|---|---|---|---|
| 01 | Create Customer Master (XD01) with Recon. Acct + DLN | FI link + Drug License validation active | SD, FI | ✅ PASS |
| 02 | Create Material Master FERT with QM control key + SLED 180d | Inspection lot fires at GR; SLED filter active | MM, QM | ✅ PASS |
| 03 | MIGO GR for Paracetamol API — QM inspection lot creation | IL-001-24 auto-created; batch in QI stock | MM, QM, FI | ✅ PASS |
| 04 | QA32 usage decision — HPLC purity 99.7% → PASS | Batch released to unrestricted RM01 | QM, MM | ✅ PASS |
| 05 | MIRO 3-way match — V0 (0% GST) on APIs | Vendor liability posted; no ITC (exempt supply) | MM, FI | ✅ PASS |
| 06 | VA01 — ATP check with SLED filter active | Batch with SLED < 180 days rejected | SD, MM | ✅ PASS |
| 07 | VL02N PGI with batch-split per delivery line | Each line gets production batch; COGS posted | SD, MM, FI | ✅ PASS |

---

## 🚀 Future Integration Roadmap

- **SAP S/4HANA Migration** — Fiori UX + in-memory HANA for real-time batch expiry dashboards, sub-second ATP, and live DSO analytics
- **EDI / IDOC Integration** — Automate bidirectional order and invoice exchange with Modern Trade partners (Reliance Retail, Apollo Pharmacy) via EDIFACT/X12 and SAP Integration Suite
- **SAP Analytics Cloud (SAC)** — Live P2P + O2C dashboards tracking API procurement lead times, QM inspection pass rates, billing cycle duration, and collection DSO by channel
- **ML-Based Demand Forecasting** — SAP IBP predictive models integrated with ATP engine to optimise finished drug safety stock and reduce Schedule H stockout risk
- **Collections Automation** — SAP Collections Management for automated dunning of overdue distributor receivables + NACH mandate auto-debit settlement

---

## 📁 Repository Contents

```
├── MediCare_O2C_Capstone.pdf          # Capstone project report with SAP screenshots
├── MediCare_Project_Documentation.docx # Full project documentation (master data, BAPI/IDOC, testing)
└── README.md                          # This file
```

---

## 🎓 Academic Context

| Field | Detail |
|---|---|
| Institution | Kalinga Institute of Industrial Technology (KIIT), Deemed University |
| Program | SAP SD / FI / MM Functional Consultant |
| Academic Year | 2025–26 |
| Submission Date | April 21, 2026 |
| Student | Swayam Kashyap (Roll No. 2305258) |

---

> *"The P2P and O2C cycles in pharma are not merely business processes — they are living compliance maps, where every batch is a regulated entity, every transaction is an audit trail, and every module boundary is a quality control checkpoint."*
