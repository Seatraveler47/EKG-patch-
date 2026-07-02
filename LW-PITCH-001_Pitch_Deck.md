# Serenity Patch — Investor Pitch Deck

**© 2026 Greg Massey. All rights reserved.**

---

## Slide 1: Title

# Serenity Patch
### The Next Generation in Continuous Cardiac Monitoring
**Single-Piece | LTE-Connected | 45-Day Battery Life**

---

## Slide 2: The Problem

- **60+ million Americans** live with cardiovascular disease
- Current Holter monitors are bulky, short-duration (24–48 hrs), and require in-office visits
- Existing patches (Zio, Atens, Vivalink) still rely on **Bluetooth + phone/gateway** for data transmission
- Patients forget to carry phones, lose connectivity, or fail to sync data
- Clinicians wait **days to weeks** for data — missing critical arrhythmias in real-time
- Insurance reimbursement favors longer-duration, continuous monitoring (MCT, Extended Holter)

---

## Slide 3: The Solution — Serenity Patch

**A single-piece, flexible ECG patch with built-in cellular connectivity.**

| Feature | Serenity Patch | Zio XT | Atens | Vivalink |
|---------|-----------|--------|-------|----------|
| Form Factor | Single-piece patch | Single-piece patch | Multi-piece | Patch + gateway |
| Connectivity | **LTE-M (built-in)** | None (store & forward) | BLE + phone | BLE + gateway |
| Real-Time Transmission | **Yes (90-sec intervals)** | No | Partial | Partial |
| Phone/Gateway Required | **No** | N/A | Yes | Yes |
| Battery Life | **45 days** | 14 days | 7 days | 7 days |
| Monitoring Modes | MCT, Event, Holter, Extended Holter | Holter | Event/Holter | Event/Holter |
| Wear Duration | **30 days** | 14 days | 7 days | 7 days |

---

## Slide 4: How It Works

```
┌─────────────────────────────────────────────────────────┐
│                    Serenity Patch                       │
│                                                         │
│  ┌─────────┐   ┌──────────┐   ┌──────────┐   ┌─────┐  │
│  │ ECG     │──▶│ MCU +    │──▶│ LTE-M    │──▶│Cell │  │
│  │ Sensors │   │ Storage  │   │ Modem    │   │Tower│  │
│  │(Mod.LIII)│   │ (30-day) │   │(built-in)│   │     │  │
│  └─────────┘   └──────────┘   └──────────┘   └─────┘  │
│                                                         │
│  Hypoallergenic Adhesive Base (30-day wear)             │
└─────────────────────────────────────────────────────────┘
         │                                    │
         ▼                                    ▼
   Data stored locally              Transmits every 90 sec
   if connection lost               to cloud via LTE-M
   (up to 30 days)                  (no phone needed)
         │                                    │
         └──────────────┬─────────────────────┘
                        ▼
              ┌──────────────────┐
              │  Cloud Platform  │
              │  (HIPAA-compliant│
              │   AI Analysis)   │
              └────────┬─────────┘
                       ▼
              ┌──────────────────┐
              │  Physician       │
              │  Dashboard       │
              │  (Real-time      │
              │   alerts)        │
              └──────────────────┘
```

**Data Flow:**
1. ECG electrodes continuously sample at 250 Hz (Modified Lead II)
2. On-board MCU processes, compresses, and buffers data
3. Every **90 seconds**, data transmits via LTE-M cellular network
4. If connection lost → stores up to **30 days** of data locally
5. Auto-retransmits when connection re-established
6. Cloud AI flags arrhythmias → real-time physician alerts

---

## Slide 5: Monitoring Modes

Serenity Patch supports **all major cardiac monitoring modalities** in a single device:

### MCT (Mobile Cardiac Telemetry)
- Real-time, continuous monitoring with immediate transmission
- AI-detected arrhythmia alerts sent to monitoring center
- CPT Code: 93228/93229
- **Reimbursement: ~$700–$1,100 per monitoring period**

### Event Monitoring
- Patient-triggered or auto-triggered event recording
- Pre/post-event buffering (30 sec pre, 60 sec post)
- CPT Code: 93268–93272
- **Reimbursement: ~$200–$500 per monitoring period**

### Holter Monitoring (24–48 hr)
- Continuous recording with full disclosure
- CPT Code: 93224–93227
- **Reimbursement: ~$150–$350 per monitoring period**

### Extended Holter (up to 30 days)
- Extended continuous monitoring beyond traditional Holter
- CPT Code: 93241–93248
- **Reimbursement: ~$300–$800 per monitoring period**

---

## Slide 6: Device Mockup — Physical Design

```
                    TOP VIEW
    ┌──────────────────────────────────────┐
    │                                      │
    │    ╔══════════════════════════╗       │
    │    ║   Serenity Patch            ║       │
    │    ║   ┌────┐  ┌────┐      ║       │
    │    ║   │LTE │  │MCU │      ║       │
    │    ║   │Chip│  │+Mem│      ║       │
    │    ║   └────┘  └────┘      ║       │
    │    ║      ┌─────────┐      ║       │
    │    ║      │ Battery │      ║       │
    │    ║      │ (Li-Po) │      ║       │
    │    ║      └─────────┘      ║       │
    │    ║   [LED]    [●]AFE     ║       │
    │    ╚══════════════════════════╝       │
    │         ◄── Electronics Module──►    │
    │                                      │
    │  ○ Electrode 1          ○ Electrode 2│
    │  (RA position)          (LL position)│
    │                                      │
    │        Flexible PCB substrate        │
    │     Hypoallergenic adhesive base     │
    └──────────────────────────────────────┘
    
              SIDE VIEW (cross-section)
    ┌──────────────────────────────────────┐
    │▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓│ ← Waterproof top layer
    │ ┌──────────────────────────────────┐ │
    │ │  Electronics + Battery (3.2mm)   │ │ ← Central pod
    │ └──────────────────────────────────┘ │
    │▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒│ ← Flexible substrate
    │░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░│ ← Hydrocolloid adhesive
    │  ●                              ●   │ ← Ag/AgCl electrodes
    └──────────────────────────────────────┘
    
    Dimensions: 120mm × 50mm × 5.5mm (max at center pod)
    Weight: ~22g (with battery)
```

### Design Inspiration
- **Zio XT**: Single-piece simplicity, peel-and-stick application
- **Atens**: Slim profile, flexible substrate
- **Vivalink**: Real-time connectivity approach

### Serenity Patch Differentiators:
- Built-in LTE-M — no phone or gateway needed
- 30-day continuous wear with hypoallergenic adhesive
- 45-day total battery life (30 days with constant LTE transmission)
- Single-piece form factor — nothing to charge, pair, or carry

---

## Slide 7: Technical Specifications

### Core Electronics

| Component | Specification | Details |
|-----------|--------------|---------|
| ECG Configuration | Modified Lead II | RA-to-LL vector, 2 Ag/AgCl electrodes + reference |
| AFE (Analog Front-End) | TI ADS1293 or equivalent | 24-bit resolution, 3-channel capable |
| Sampling Rate | 250 Hz | Exceeds AAMI EC11 requirements |
| MCU | Nordic nRF9160 SiP | ARM Cortex-M33, integrated LTE-M/NB-IoT modem |
| Flash Storage | 4 GB NAND | Stores 30+ days of compressed ECG data |
| Antenna | Embedded LTE-M PCB antenna | Tuned for Band 2/4/12/13 (US carriers) |

### Connectivity

| Parameter | Specification |
|-----------|--------------|
| Protocol | LTE-M (Cat-M1) |
| Carriers | AT&T, T-Mobile, Verizon (multi-carrier SIM) |
| Transmission Interval | Every 90 seconds |
| Data per Transmission | ~5.6 KB (compressed 90-sec ECG segment) |
| Daily Data Usage | ~5.4 MB |
| Offline Storage | 30 days full ECG data (~162 MB compressed) |
| Reconnection | Auto-retransmit stored data when signal restored |
| Security | TLS 1.3, AES-256 encryption |

### Power

| Parameter | Specification |
|-----------|--------------|
| Battery Type | Lithium Polymer (LiPo), custom thin-cell |
| Battery Capacity | 1,200 mAh |
| Standby Life (no LTE) | 45 days |
| Active Life (constant LTE) | 30 days |
| Power Consumption (active) | ~1.7 mA average |
| Power Consumption (LTE TX) | ~230 mA peak (burst, <2 sec per 90-sec cycle) |

### Physical

| Parameter | Specification |
|-----------|--------------|
| Dimensions | 120mm × 50mm × 5.5mm |
| Weight | ~22g |
| Electrode Spacing | 80mm (Modified Lead II) |
| Electrode Type | Ag/AgCl with hydrogel |
| Adhesive | Medical-grade hydrocolloid, hypoallergenic |
| Adhesive Duration | 30 days continuous wear |
| Water Resistance | IPX7 (submersible to 1m for 30 min) |
| Operating Temperature | 10°C to 45°C |

### Software & Data

| Parameter | Specification |
|-----------|--------------|
| Data Format | HL7 aECG / FDA-compatible |
| Compression | Custom wavelet compression (~10:1 ratio) |
| AI Detection | Real-time arrhythmia classification (AF, VT, SVT, Brady, Tachy) |
| Cloud Platform | AWS HIPAA-compliant infrastructure |
| Physician Interface | Web dashboard + mobile app |
| Patient App | Optional (not required for operation) |

---

## Slide 8: Two Design Types

### Design A: Fully Disposable Patch

```
┌─────────────────────────────────────────┐
│           DESIGN A: DISPOSABLE          │
│                                         │
│  ┌───────────────────────────────────┐  │
│  │  All-in-one sealed unit           │  │
│  │  • Electronics permanently bonded │  │
│  │  • Battery non-removable          │  │
│  │  • Ship → Wear → Return → Recycle │  │
│  └───────────────────────────────────┘  │
│                                         │
│  Lifecycle:                             │
│  📦 Ship to patient                    │
│       ↓                                 │
│  👤 Patient applies (self-service)     │
│       ↓                                 │
│  📡 30 days of monitoring              │
│       ↓                                 │
│  📮 Return in prepaid mailer           │
│       ↓                                 │
│  ♻️  E-waste recycling                 │
└─────────────────────────────────────────┘
```

**Pros:**
- Simplest patient experience
- No charging required
- Lowest contamination risk
- FDA single-use device pathway (lower regulatory burden)

**Cons:**
- Higher per-use cost
- E-waste concerns
- Cannot reuse expensive components (LTE modem, MCU)

---

### Design B: Recyclable Core + Disposable Adhesive

```
┌─────────────────────────────────────────┐
│        DESIGN B: RECYCLABLE CORE        │
│                                         │
│  ┌───────────────────────────────────┐  │
│  │  Separable design:                │  │
│  │                                   │  │
│  │  ╔═══════════════════╗            │  │
│  │  ║  Reusable Core    ║ ◄─ Snap-in │  │
│  │  ║  • MCU + LTE      ║   housing  │  │
│  │  ║  • Battery (rech.) ║            │  │
│  │  ║  • Antenna         ║            │  │
│  │  ╚═══════════════════╝            │  │
│  │         ▼ snaps onto ▼            │  │
│  │  ┌───────────────────────┐        │  │
│  │  │  Disposable Adhesive  │        │  │
│  │  │  • Electrodes         │        │  │
│  │  │  • Adhesive layer     │        │  │
│  │  │  • Flex connector     │        │  │
│  │  └───────────────────────┘        │  │
│  └───────────────────────────────────┘  │
│                                         │
│  Lifecycle:                             │
│  📦 Ship core + adhesive patches       │
│       ↓                                 │
│  👤 Patient snaps core into patch      │
│       ↓                                 │
│  📡 30 days of monitoring              │
│       ↓                                 │
│  📮 Return core in prepaid mailer      │
│       ↓                                 │
│  🔋 Sanitize, charge, repackage       │
│       ↓                                 │
│  📦 Ship with new adhesive patch       │
└─────────────────────────────────────────┘
```

**Pros:**
- Lower per-use cost after initial investment
- Environmentally sustainable
- Expensive components reused (50+ cycles)
- Rechargeable battery (USB-C, 2-hour charge)

**Cons:**
- Slightly more complex patient application
- Requires return logistics + sanitization
- Higher upfront device cost
- Multi-use FDA regulatory pathway (more complex)

---

## Slide 9: Cost Analysis

### Design A: Fully Disposable — Bill of Materials (BOM)

| Component | Unit Cost | Notes |
|-----------|-----------|-------|
| Nordic nRF9160 SiP (MCU + LTE-M) | $8.50 | Integrated modem + processor |
| ECG AFE (ADS1293) | $4.20 | Analog front-end IC |
| LiPo Battery (1200mAh thin-cell) | $3.80 | Custom form factor |
| 4GB NAND Flash | $1.50 | Data storage |
| PCB (Flex, 4-layer) | $2.80 | Flexible polyimide substrate |
| Ag/AgCl Electrodes (pair) | $0.60 | Medical-grade |
| Antenna (PCB-integrated) | $0.40 | LTE-M band tuned |
| Passive Components | $1.20 | Capacitors, resistors, ESD protection |
| SIM (eSIM/iSIM) | $0.80 | Multi-carrier embedded SIM |
| Waterproof Enclosure | $1.50 | Medical-grade silicone overmold |
| Hypoallergenic Adhesive Patch | $1.80 | 30-day medical hydrocolloid |
| Assembly & Test | $4.50 | Pick-and-place, functional test, QC |
| Packaging & Shipping Materials | $2.20 | Prepaid return mailer included |
| **Total BOM (per unit)** | **$33.80** | |

### Design A: Full Cost Per Monitoring Session

| Cost Category | Amount | Notes |
|---------------|--------|-------|
| Device BOM | $33.80 | As above |
| Cellular Data (30 days) | $3.50 | ~5.4 MB/day × 30 days on IoT plan |
| Cloud Processing & Storage | $2.00 | Per-patient per-month |
| AI Analysis & Reporting | $5.00 | Automated arrhythmia detection |
| IDTF/Monitoring Center | $15.00 | If using external monitoring service |
| Shipping (outbound + return) | $8.00 | Priority mail |
| E-waste Recycling | $1.00 | Responsible disposal |
| **Total Cost Per Use** | **$68.30** | |
| **Suggested Service Price** | **$299–$499** | Based on monitoring mode |
| **Gross Margin** | **77%–86%** | |

---

### Design B: Recyclable Core — Bill of Materials

#### Reusable Core Module (one-time cost, amortized)

| Component | Unit Cost | Lifespan | Cost Per Use |
|-----------|-----------|----------|--------------|
| Nordic nRF9160 SiP | $8.50 | 50 uses | $0.17 |
| ECG AFE (ADS1293) | $4.20 | 50 uses | $0.08 |
| Rechargeable LiPo (1200mAh) | $5.50 | 50 cycles | $0.11 |
| 4GB NAND Flash | $1.50 | 50 uses | $0.03 |
| Rigid-Flex PCB | $4.20 | 50 uses | $0.08 |
| Antenna | $0.40 | 50 uses | $0.01 |
| Passive Components | $1.20 | 50 uses | $0.02 |
| eSIM | $0.80 | 50 uses | $0.02 |
| USB-C Charging Port | $0.30 | 50 uses | $0.01 |
| Waterproof Housing (snap-fit) | $3.50 | 50 uses | $0.07 |
| Assembly & Test (initial) | $6.00 | 50 uses | $0.12 |
| **Core Module Total** | **$36.10** | | **$0.72/use** |

#### Disposable Adhesive Patch (per use)

| Component | Unit Cost | Notes |
|-----------|-----------|-------|
| Ag/AgCl Electrodes (pair) | $0.60 | Medical-grade |
| Hypoallergenic Adhesive Base | $1.80 | 30-day hydrocolloid |
| Flex Connector (snap interface) | $0.50 | Mates with core module |
| Packaging | $0.80 | Sterile pouch |
| **Adhesive Patch Total** | **$3.70** | |

### Design B: Full Cost Per Monitoring Session

| Cost Category | Amount | Notes |
|---------------|--------|-------|
| Core Module (amortized) | $0.72 | 50-use lifespan |
| Disposable Adhesive Patch | $3.70 | Per use |
| Cellular Data (30 days) | $3.50 | Same as Design A |
| Cloud Processing & Storage | $2.00 | Per-patient per-month |
| AI Analysis & Reporting | $5.00 | Automated detection |
| IDTF/Monitoring Center | $15.00 | External monitoring |
| Shipping (outbound + return) | $8.00 | Priority mail |
| Sanitization & Repackaging | $4.00 | Cleaning, inspection, charging |
| **Total Cost Per Use** | **$41.92** | |
| **Suggested Service Price** | **$299–$499** | Based on monitoring mode |
| **Gross Margin** | **83%–92%** | |

---

### Cost Comparison Summary

| Metric | Design A (Disposable) | Design B (Recyclable) |
|--------|----------------------|----------------------|
| Upfront Device Cost | $33.80 | $36.10 (core) + $3.70 (patch) |
| Cost Per Use | $68.30 | $41.92 |
| Break-even (vs. Design A) | — | Use #2 |
| 5-Year Cost (1,000 patients/month) | $4.10M | $2.52M |
| 5-Year Savings | — | **$1.58M (38% reduction)** |
| Gross Margin | 77%–86% | 83%–92% |
| Environmental Impact | High (full e-waste) | Low (only adhesive disposed) |

---

## Slide 10: Market Opportunity

### Total Addressable Market (TAM)
- Global cardiac monitoring market: **$28.1B by 2028** (CAGR 6.2%)
- US ambulatory ECG monitoring: **$3.2B** annually
- Medicare/Medicaid reimbursement expansion for remote monitoring

### Serviceable Available Market (SAM)
- US outpatient cardiac monitoring patients: **~8 million/year**
- Average monitoring session revenue: $350–$700
- SAM: **$2.8B–$5.6B**

### Target Market (Initial)
- Cardiology practices (200,000+ US cardiologists)
- Remote Patient Monitoring (RPM) programs
- Heart failure management clinics
- Post-ablation and post-surgical monitoring

---

## Slide 11: Regulatory & Reimbursement Strategy

### FDA Pathway
- **510(k) clearance** — predicate devices: Zio XT (K141456), SEEQ MCT (K130832)
- Classification: Class II Medical Device (Product Code: DRT/MLC)
- Expected timeline: 12–18 months from submission

### Reimbursement Codes
| Code | Description | Avg. Reimbursement |
|------|-------------|-------------------|
| 93224–93227 | Holter (24–48 hr) | $150–$350 |
| 93241–93248 | Extended Holter (up to 15 days) | $300–$800 |
| 93268–93272 | Event Monitor (30 days) | $200–$500 |
| 93228–93229 | MCT (real-time) | $700–$1,100 |
| 99453–99458 | RPM (remote patient monitoring) | $120–$180/month |

### Key Advantage
Serenity Patch's LTE connectivity qualifies for **MCT reimbursement** ($700–$1,100) — the highest-paying ambulatory ECG code — because it provides real-time transmission without a phone gateway.

---

## Slide 12: Competitive Advantage

### Why Serenity Patch Wins

1. **No Phone Required** — Only patch with built-in LTE; eliminates patient compliance issues
2. **45-Day Battery** — Longest battery life in class; supports full 30-day monitoring
3. **All-in-One Modalities** — MCT + Event + Holter + Extended Holter in a single device
4. **Real-Time Data** — 90-second transmission enables MCT-level reimbursement
5. **30-Day Adhesive** — Industry-leading wear duration
6. **Offline Resilience** — 30-day local storage; no data loss during connectivity gaps
7. **Two Business Models** — Disposable for simplicity, recyclable for margin optimization

---

## Slide 13: Go-To-Market Strategy

### Phase 1 (Months 1–18): Development & Regulatory
- Complete device engineering and firmware development
- Perform biocompatibility testing (ISO 10993)
- Submit 510(k) to FDA
- Establish manufacturing partnerships (contract manufacturer)

### Phase 2 (Months 18–24): Limited Launch
- Partner with 10–20 cardiology practices for clinical validation
- Publish clinical data and case studies
- Establish IDTF (Independent Diagnostic Testing Facility) partnerships
- Build cloud platform and physician dashboard

### Phase 3 (Months 24–36): Commercial Scale
- National sales team deployment
- Payer contract negotiations (Medicare, major commercial)
- Scale manufacturing to 50,000+ units/month
- International expansion (CE marking for EU)

---

## Slide 14: Financial Projections

### Revenue Model (Design B — Recyclable, conservative)

| Year | Patients/Month | Revenue/Patient | Annual Revenue | COGS | Gross Profit |
|------|---------------|-----------------|----------------|------|--------------|
| Year 1 | 500 | $400 | $2.4M | $0.25M | $2.15M |
| Year 2 | 2,000 | $425 | $10.2M | $1.0M | $9.2M |
| Year 3 | 5,000 | $450 | $27.0M | $2.5M | $24.5M |
| Year 4 | 10,000 | $475 | $57.0M | $5.0M | $52.0M |
| Year 5 | 20,000 | $500 | $120.0M | $10.0M | $110.0M |

### Key Assumptions
- Average reimbursement grows as payer contracts mature
- Design B reduces per-unit cost by 38% vs. Design A
- 85% gross margin at scale
- Break-even by Month 20 of commercial launch

---

## Slide 15: The Ask

### Seeking: $12M Series A

| Use of Funds | Amount | Purpose |
|--------------|--------|---------|
| Engineering & Product Dev | $4.0M | Hardware, firmware, cloud platform |
| Regulatory (FDA 510(k)) | $2.0M | Testing, submission, clinical studies |
| Manufacturing Setup | $2.5M | Tooling, initial inventory, QC systems |
| Sales & Marketing | $2.0M | Launch team, physician education |
| Operations & Working Capital | $1.5M | G&A, legal, IP protection |
| **Total** | **$12.0M** | |

### Milestones This Round Achieves
- ✅ FDA 510(k) clearance
- ✅ First 500 patients monitored
- ✅ $2.4M ARR
- ✅ Manufacturing at 5,000 units/month
- ✅ Key payer contracts signed

---

## Slide 16: Team

### Leadership (To Be Filled)
- **CEO** — Medical device commercialization experience
- **CTO** — Embedded systems, wireless connectivity, wearables
- **VP Regulatory** — FDA 510(k)/PMA experience in cardiac devices
- **VP Clinical** — Board-certified cardiologist, KOL relationships
- **VP Engineering** — Hardware + firmware, ISO 13485 experience

### Advisors
- Cardiology Key Opinion Leaders
- Medical device regulatory consultants
- Healthcare reimbursement specialists

---

## Slide 17: Intellectual Property

### Patent Portfolio (Planned)
1. **LTE-M integrated single-piece ECG patch** — Novel architecture combining cellular modem within disposable/recyclable cardiac monitoring patch
2. **Adaptive transmission protocol** — 90-second burst transmission with intelligent store-and-forward
3. **30-day hypoallergenic adhesive system** — Extended-wear medical adhesive optimized for ECG electrode contact
4. **Dual-design recyclable core** — Snap-in reusable electronics module with disposable electrode patch

### Trade Secrets
- Custom wavelet compression algorithm (~10:1 for ECG)
- AI arrhythmia detection models
- Power management firmware (45-day battery optimization)

---

## Slide 18: Summary

# Serenity Patch

| | |
|---|---|
| **What** | Single-piece ECG patch with built-in LTE cellular connectivity |
| **Why** | Eliminates phone/gateway dependency; enables real-time MCT monitoring |
| **How** | Modified Lead II, 90-sec LTE transmission, 30-day wear, 45-day battery |
| **Market** | $3.2B US ambulatory ECG monitoring |
| **Margin** | 83%–92% gross (Design B) |
| **Ask** | $12M Series A |
| **Returns** | $120M ARR by Year 5 |

---

**Contact:**
Greg Massey
Serenity Patch

**© 2026 Greg Massey. All rights reserved.**

---

*This document contains confidential and proprietary information. Distribution without written consent is prohibited.*
