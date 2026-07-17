# Serenity Patch

## Project Overview

**© 2026 Greg Massey. All rights reserved.**

This repository contains the full design, build, pitch deck, and patent support documentation for the **Serenity Patch** — a medical-grade, wearable, single-piece flexible Modified Lead II ECG monitoring patch with built-in LTE-M cellular connectivity.

**Serenity Patch is the first single-piece ECG patch that transmits real-time cardiac data over the mobile network without requiring a smartphone, Bluetooth gateway, or any external device.**

---

## Documents

| Document | Description |
|----------|-------------|
| [`LW-PITCH-001_Pitch_Deck.md`](LW-PITCH-001_Pitch_Deck.md) | Full investor pitch deck — problem, solution, market, financials |
| [`LW-TECH-001_Technical_Specifications.md`](LW-TECH-001_Technical_Specifications.md) | Detailed technical specs, device mockup, firmware architecture |
| [`Serenity_Patch_Technical_Specifications.pdf`](Serenity_Patch_Technical_Specifications.pdf) | PDF export of the complete technical specifications |
| [`Serenity_Patch_Realistic_Mockup.png`](Serenity_Patch_Realistic_Mockup.png) | Realistic visual mockup of the Serenity Patch device |
| [`Serenity_Patch_Ultra_Realistic_Mockup.png`](Serenity_Patch_Ultra_Realistic_Mockup.png) | Ultra-realistic visual mockup of the Serenity Patch device |
| [`LW-COST-001_Cost_Analysis.md`](LW-COST-001_Cost_Analysis.md) | Cost analysis for Design A (disposable) and Design B (recyclable) |
| `LW-DBD-001_Design_Build_Description.md` | Full technical design and build specification |
| `LW-PAT-001_Patent_Support_Document.md` | Patent disclosure and support document |

---

## Key Specifications

| Parameter | Value |
|---|---|
| ECG Configuration | Modified Lead II |
| Monitoring Modes | MCT, Event, Holter, Extended Holter |
| Sampling Rate | 250 Hz |
| Resolution | 24-bit |
| Connectivity | **LTE-M (built-in cellular — no phone/gateway)** |
| Transmission Interval | Every 90 seconds |
| Battery Life (total) | 45 days |
| Battery Life (active LTE) | 30 days continuous |
| Wear Duration | 30 days (hypoallergenic adhesive) |
| Offline Storage | 30 days (auto-retransmit on reconnection) |
| Data Format | HL7 aECG |
| Water Resistance | IPX7 |
| Form Factor | Single-piece flexible patch |
| Dimensions | 120mm × 50mm × 5.5mm |
| Weight | ~22g |

---

## Two Design Types

### Design A: Fully Disposable
- Single-use sealed device
- Ship → Wear → Return → Recycle
- **Cost per session: $72.33**
- **Gross margin: 84%**

### Design B: Recyclable Core + Disposable Adhesive
- Reusable electronics core (50+ cycles) with USB-C charging
- Disposable hypoallergenic adhesive patch (per use)
- **Cost per session: $44.20**
- **Gross margin: 90%**
- **38% cost reduction vs. Design A**

---

## Competitive Advantage

| Feature | Serenity Patch | Zio XT | Atens | Vivalink |
|---------|-----------|--------|-------|----------|
| Built-in Cellular (no phone) | ✅ | ❌ | ❌ | ❌ |
| Battery Life | 45 days | 14 days | 7 days | 7 days |
| Real-Time Transmission | ✅ (90 sec) | ❌ | Partial | Partial |
| Wear Duration | 30 days | 14 days | 7 days | 7 days |
| MCT + Holter + Event | ✅ | Holter only | Partial | Partial |

---

## Copyright

© 2026 Greg Massey. All rights reserved. Protected under 17 U.S.C. § 102 and international copyright conventions.

*This repository contains confidential and proprietary information. Distribution without written consent is prohibited.*