# LeadWear™ ECG Patch — Cost Analysis Report

**Document ID:** LW-COST-001  
**Version:** 1.0  
**Date:** July 2026  
**© 2026 Greg Massey. All rights reserved.**

---

## 1. Executive Summary

This document provides a detailed cost analysis comparing two design approaches for the LeadWear™ ECG patch:

- **Design A:** Fully disposable single-use device
- **Design B:** Recyclable electronics core with disposable adhesive patch

At scale (10,000+ units/month), Design B achieves a **38% cost reduction** per monitoring session compared to Design A, with break-even occurring at the second use of each core module.

---

## 2. Design A: Fully Disposable — Detailed Cost Breakdown

### 2.1 Bill of Materials (BOM)

#### Electronics

| Component | Part Number | Qty | Unit Cost | Extended |
|-----------|-------------|-----|-----------|----------|
| Nordic nRF9160 SiP | nRF9160-SICA | 1 | $8.50 | $8.50 |
| ECG AFE | TI ADS1293 | 1 | $4.20 | $4.20 |
| NAND Flash 4GB | Micron MT29F4G01 | 1 | $1.50 | $1.50 |
| LDO Regulator | TI TPS7A02 | 2 | $0.45 | $0.90 |
| Crystal 32.768 kHz | Abracon ABS07 | 1 | $0.25 | $0.25 |
| ESD Protection | TI TPD4E05U06 | 1 | $0.30 | $0.30 |
| Decoupling Caps (0402) | Various | 22 | $0.01 | $0.22 |
| Resistors (0402) | Various | 15 | $0.005 | $0.08 |
| Inductors (power) | Murata LQM | 3 | $0.15 | $0.45 |
| LED (status) | Everlight 19-213 | 1 | $0.08 | $0.08 |
| SIM (iSIM) | Integrated in nRF9160 | — | $0.80 | $0.80 |
| **Electronics Subtotal** | | | | **$17.28** |

#### Power

| Component | Part Number | Qty | Unit Cost | Extended |
|-----------|-------------|-----|-----------|----------|
| LiPo Battery 1200mAh | Custom pouch cell | 1 | $3.80 | $3.80 |
| Battery Protection IC | TI BQ29700 | 1 | $0.35 | $0.35 |
| **Power Subtotal** | | | | **$4.15** |

#### Mechanical & Substrate

| Component | Description | Qty | Unit Cost | Extended |
|-----------|-------------|-----|-----------|----------|
| Flex PCB (4-layer polyimide) | 120×50mm, 0.2mm | 1 | $2.80 | $2.80 |
| LTE-M Antenna (PCB trace) | Integrated in PCB | 1 | $0.40 | $0.40 |
| Silicone Overmold | Medical-grade encapsulation | 1 | $1.50 | $1.50 |
| **Mechanical Subtotal** | | | | **$4.70** |

#### Electrodes & Adhesive

| Component | Description | Qty | Unit Cost | Extended |
|-----------|-------------|-----|-----------|----------|
| Ag/AgCl Electrodes | Medical-grade, printed | 2 | $0.30 | $0.60 |
| Electrode Hydrogel | Conductive adhesive gel | 2 | $0.20 | $0.40 |
| Hydrocolloid Adhesive | 30-day hypoallergenic | 1 | $1.40 | $1.40 |
| Liner (release) | Silicone-coated PET | 1 | $0.10 | $0.10 |
| **Electrode/Adhesive Subtotal** | | | | **$2.50** |

#### Assembly & Packaging

| Item | Description | Cost |
|------|-------------|------|
| SMT Assembly | Pick-and-place, reflow | $2.50 |
| Functional Test | Automated ICT + ECG signal test | $1.00 |
| Battery Attachment | Conductive adhesive + cure | $0.50 |
| Overmolding | Silicone injection | $0.50 |
| Adhesive Lamination | Die-cut + alignment | $0.30 |
| Final QC | Visual + electrical | $0.20 |
| Sterile Packaging | Pouch + Tyvek seal | $0.80 |
| Outer Box + Instructions | Printed cardboard | $0.60 |
| Return Mailer | Prepaid envelope | $0.80 |
| **Assembly/Packaging Subtotal** | | **$7.20** |

### 2.2 Total BOM — Design A

| Category | Cost |
|----------|------|
| Electronics | $17.28 |
| Power | $4.15 |
| Mechanical & Substrate | $4.70 |
| Electrodes & Adhesive | $2.50 |
| Assembly & Packaging | $7.20 |
| **Total BOM** | **$35.83** |

*Note: At volume >50K units, expect 10–15% reduction through volume pricing.*

### 2.3 Operational Costs Per Monitoring Session — Design A

| Category | Cost | Notes |
|----------|------|-------|
| Device (BOM) | $35.83 | Per above |
| Cellular Data Plan | $3.50 | IoT MVNO, ~162MB/month |
| Cloud Infrastructure | $2.00 | AWS per-patient/month |
| AI/ML Processing | $5.00 | Arrhythmia detection compute |
| IDTF Monitoring | $15.00 | 24/7 human oversight (if MCT) |
| Outbound Shipping | $4.50 | USPS Priority Mail |
| Return Shipping | $3.50 | Prepaid return label |
| E-waste Processing | $1.00 | Responsible recycling |
| Customer Support (allocated) | $2.00 | Call center, per-patient |
| **Total Operational Cost** | **$72.33** | |

### 2.4 Revenue & Margin — Design A

| Monitoring Mode | Reimbursement | Cost | Gross Profit | Margin |
|-----------------|---------------|------|--------------|--------|
| Holter (24–48hr) | $250 | $72.33 | $177.67 | 71% |
| Extended Holter (14 days) | $550 | $72.33 | $477.67 | 87% |
| Event (30 days) | $400 | $72.33 | $327.67 | 82% |
| MCT (30 days) | $900 | $72.33 | $827.67 | 92% |
| **Weighted Average** | **$450** | **$72.33** | **$377.67** | **84%** |

---

## 3. Design B: Recyclable Core — Detailed Cost Breakdown

### 3.1 Reusable Core Module BOM

#### Electronics (same as Design A)

| Component | Part Number | Qty | Unit Cost | Extended |
|-----------|-------------|-----|-----------|----------|
| Nordic nRF9160 SiP | nRF9160-SICA | 1 | $8.50 | $8.50 |
| ECG AFE | TI ADS1293 | 1 | $4.20 | $4.20 |
| NAND Flash 4GB | Micron MT29F4G01 | 1 | $1.50 | $1.50 |
| LDO Regulator | TI TPS7A02 | 2 | $0.45 | $0.90 |
| Crystal 32.768 kHz | Abracon ABS07 | 1 | $0.25 | $0.25 |
| ESD Protection | TI TPD4E05U06 | 1 | $0.30 | $0.30 |
| Passive Components | Various | 40 | ~$0.01 | $0.30 |
| LED (status) | Everlight 19-213 | 1 | $0.08 | $0.08 |
| iSIM | Integrated | — | $0.80 | $0.80 |
| **Electronics Subtotal** | | | | **$16.83** |

#### Power (Rechargeable)

| Component | Part Number | Qty | Unit Cost | Extended |
|-----------|-------------|-----|-----------|----------|
| Rechargeable LiPo 1200mAh | Custom pouch cell | 1 | $5.50 | $5.50 |
| Charge Controller IC | TI BQ25100 | 1 | $0.90 | $0.90 |
| USB-C Connector | Molex 2171750001 | 1 | $0.30 | $0.30 |
| Battery Protection IC | TI BQ29700 | 1 | $0.35 | $0.35 |
| **Power Subtotal** | | | | **$7.05** |

#### Mechanical (Durable Housing)

| Component | Description | Qty | Unit Cost | Extended |
|-----------|-------------|-----|-----------|----------|
| Rigid-Flex PCB | 4-layer, gold-plated contacts | 1 | $4.20 | $4.20 |
| Top Housing | Polycarbonate, injection molded | 1 | $1.80 | $1.80 |
| Bottom Housing | Polycarbonate + contact springs | 1 | $2.20 | $2.20 |
| Gasket (IP67 seal) | Silicone O-ring | 1 | $0.30 | $0.30 |
| Spring Contacts (pogo pins) | 3-pin electrode interface | 1 | $0.80 | $0.80 |
| LTE-M Antenna | Embedded PCB antenna | 1 | $0.40 | $0.40 |
| **Mechanical Subtotal** | | | | **$9.70** |

#### Assembly (Core)

| Item | Description | Cost |
|------|-------------|------|
| SMT Assembly | Pick-and-place, reflow | $2.80 |
| Functional Test | Full ICT + LTE + ECG test | $1.50 |
| Housing Assembly | Ultrasonic weld + gasket | $0.80 |
| Final QC + Programming | Firmware + carrier activation | $0.60 |
| Packaging (core only) | Box + documentation | $0.50 |
| **Assembly Subtotal** | | **$6.20** |

### 3.2 Total Core Module Cost

| Category | Cost |
|----------|------|
| Electronics | $16.83 |
| Power (rechargeable) | $7.05 |
| Mechanical (durable) | $9.70 |
| Assembly | $6.20 |
| **Total Core Module** | **$39.78** |

### 3.3 Amortized Core Cost Per Use

| Assumption | Value |
|------------|-------|
| Core Module Life | 50 uses |
| Core Cost | $39.78 |
| Refurbishment Reserve (per use) | $0.50 |
| **Amortized Cost Per Use** | **$1.30** |

### 3.4 Disposable Adhesive Patch BOM (Per Use)

| Component | Description | Qty | Unit Cost | Extended |
|-----------|-------------|-----|-----------|----------|
| Ag/AgCl Electrodes | Printed, medical-grade | 2 | $0.30 | $0.60 |
| Electrode Hydrogel | Conductive gel pads | 2 | $0.20 | $0.40 |
| Flex Circuit | Electrode traces + contact pads | 1 | $0.80 | $0.80 |
| Hydrocolloid Adhesive | 30-day hypoallergenic | 1 | $1.40 | $1.40 |
| Core Module Receptacle | Molded recess + alignment | 1 | $0.30 | $0.30 |
| Release Liner | Silicone-coated PET | 1 | $0.10 | $0.10 |
| Assembly & Packaging | Die-cut, laminate, sterile pouch | 1 | $0.80 | $0.80 |
| **Adhesive Patch Total** | | | | **$4.40** |

### 3.5 Operational Costs Per Monitoring Session — Design B

| Category | Cost | Notes |
|----------|------|-------|
| Core Module (amortized) | $1.30 | $39.78 / 50 uses + refurb reserve |
| Disposable Adhesive Patch | $4.40 | Per above |
| Cellular Data Plan | $3.50 | Same as Design A |
| Cloud Infrastructure | $2.00 | Same |
| AI/ML Processing | $5.00 | Same |
| IDTF Monitoring | $15.00 | Same |
| Outbound Shipping (patch) | $3.00 | Lighter package |
| Return Shipping (core) | $3.50 | Prepaid return |
| Sanitization & QC | $3.00 | IPA wipe, UV-C, functional test |
| Charging Labor | $0.50 | USB-C charge station (batch) |
| Repackaging | $1.00 | New box, instructions |
| Customer Support (allocated) | $2.00 | Same |
| **Total Operational Cost** | **$44.20** | |

### 3.6 Revenue & Margin — Design B

| Monitoring Mode | Reimbursement | Cost | Gross Profit | Margin |
|-----------------|---------------|------|--------------|--------|
| Holter (24–48hr) | $250 | $44.20 | $205.80 | 82% |
| Extended Holter (14 days) | $550 | $44.20 | $505.80 | 92% |
| Event (30 days) | $400 | $44.20 | $355.80 | 89% |
| MCT (30 days) | $900 | $44.20 | $855.80 | 95% |
| **Weighted Average** | **$450** | **$44.20** | **$405.80** | **90%** |

---

## 4. Comparative Analysis

### 4.1 Per-Session Cost Comparison

| Metric | Design A (Disposable) | Design B (Recyclable) | Difference |
|--------|----------------------|----------------------|------------|
| Device/Hardware Cost | $35.83 | $5.70 | -$30.13 (-84%) |
| Operational Cost | $36.50 | $38.50 | +$2.00 (+5%) |
| **Total Cost/Session** | **$72.33** | **$44.20** | **-$28.13 (-39%)** |
| Gross Margin (avg.) | 84% | 90% | +6 pts |

### 4.2 Scale Economics (Monthly Volume Analysis)

| Monthly Volume | Design A Total Cost | Design B Total Cost | Monthly Savings |
|----------------|--------------------|--------------------|-----------------|
| 500 patients | $36,165 | $22,100 | $14,065 |
| 1,000 patients | $72,330 | $44,200 | $28,130 |
| 5,000 patients | $361,650 | $221,000 | $140,650 |
| 10,000 patients | $723,300 | $442,000 | $281,300 |
| 20,000 patients | $1,446,600 | $884,000 | $562,600 |

### 4.3 Five-Year Total Cost of Ownership

**Assumptions:**
- Growth from 500 to 20,000 patients/month over 5 years
- Total patients monitored over 5 years: ~540,000

| Metric | Design A | Design B |
|--------|----------|----------|
| Total Hardware Spend | $19.3M | $3.1M |
| Total Operational Spend | $19.7M | $20.8M |
| **Total 5-Year Cost** | **$39.0M** | **$23.9M** |
| **5-Year Savings** | — | **$15.1M (39%)** |

### 4.4 Break-Even Analysis

| Question | Answer |
|----------|--------|
| When does Design B become cheaper than Design A? | **Use #2** of each core module |
| Design B upfront investment (1,000 cores) | $39,780 |
| Payback period | < 2 months at 500 patients/month |
| NPV advantage (5-year, 10% discount) | $11.2M favor Design B |

---

## 5. Sensitivity Analysis

### 5.1 Key Variables Impact on Per-Session Cost

| Variable | Base Case | -20% | +20% | Impact |
|----------|-----------|------|------|--------|
| nRF9160 price | $8.50 | $6.80 | $10.20 | ±$1.70 (A), ±$0.07 (B) |
| Battery price | $3.80/$5.50 | $3.04/$4.40 | $4.56/$6.60 | ±$0.76 (A), ±$0.02 (B) |
| Cellular data | $3.50 | $2.80 | $4.20 | ±$0.70 (both) |
| IDTF cost | $15.00 | $12.00 | $18.00 | ±$3.00 (both) |
| Core lifespan | 50 uses | 40 uses | 60 uses | N/A (A), ±$0.20 (B) |
| Adhesive cost | $1.40 | $1.12 | $1.68 | ±$0.28 (both) |

**Key Insight:** Design B is highly insensitive to component cost fluctuations due to amortization across 50 uses.

### 5.2 Risk Factors

| Risk | Impact | Mitigation |
|------|--------|------------|
| Core module failure before 50 uses | +$0.80/use if life = 30 uses | Robust testing, conformal coating |
| Return rate < 100% (Design B) | +$8/session if 20% non-return | Deposit system, tracking |
| Cellular rate increases | +$1–3/session | Long-term IoT contracts |
| Component shortage (nRF9160) | +$2–5/unit | Second-source qualification |
| Adhesive complaints/early removal | Patient satisfaction, repeat prescriptions | Enhanced adhesive R&D |

---

## 6. Recommendation

### Primary Recommendation: **Dual-Track Strategy**

1. **Launch with Design A (Disposable)** — simpler regulatory pathway, faster time-to-market, lower initial capital requirement
2. **Develop Design B (Recyclable) in parallel** — introduce at 12–18 months post-launch when volume justifies recycling infrastructure
3. **Transition to Design B as primary** — once logistics and sanitization processes are validated at scale

### Financial Impact of Dual-Track

| Phase | Duration | Design | Monthly Volume | Monthly Cost |
|-------|----------|--------|----------------|--------------|
| Phase 1 | Months 1–12 | A only | 500–1,500 | $36K–$108K |
| Phase 2 | Months 13–24 | A (70%) + B (30%) | 2,000–5,000 | $115K–$269K |
| Phase 3 | Months 25+ | B (80%) + A (20%) | 5,000–20,000 | $232K–$922K |

**Estimated 5-year blended savings vs. Design A only: $10.8M**

---

**© 2026 Greg Massey. All rights reserved.**

*This document contains confidential financial and proprietary information. Distribution without written consent is prohibited.*
