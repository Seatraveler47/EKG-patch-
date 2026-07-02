# Serenity Patch — Technical Specifications & Device Mockup

**Document ID:** LW-TECH-001  
**Version:** 1.0  
**Date:** July 2026  
**© 2026 Greg Massey. All rights reserved.**

---

## 1. Device Overview

The Serenity Patch is a single-piece, wearable ECG monitoring patch that provides continuous Modified Lead II cardiac monitoring with built-in LTE-M cellular connectivity. The device transmits ECG data every 90 seconds directly over the mobile network without requiring a smartphone, Bluetooth gateway, or any external device.

---

## 2. Physical Design & Mockup

### 2.1 External Dimensions

```
                         120mm
    ◄──────────────────────────────────────►
    
    ┌──────────────────────────────────────┐  ▲
    │                                      │  │
    │         ┌──────────────────┐         │  │
    │         │                  │         │  │
    │         │   Central Pod    │         │  │ 50mm
    │         │   (electronics)  │         │  │
    │         │                  │         │  │
    │         └──────────────────┘         │  │
    │                                      │  │
    └──────────────────────────────────────┘  ▼

    Central Pod: 45mm × 30mm × 5.5mm
    Wing Area:   Tapers to 1.2mm at edges
```

### 2.2 Cross-Section View

```
    CROSS-SECTION (Side View — not to scale)
    
    5.5mm ┬  ╔══════════════════════════╗
          │  ║ Waterproof silicone top  ║ (0.5mm)
          │  ╠══════════════════════════╣
          │  ║ Electronics Module       ║
          │  ║ ┌────┐┌────┐┌────┐      ║
          │  ║ │nRF ││AFE ││Flash│     ║ (3.2mm)
          │  ║ │9160││1293││4GB │      ║
          │  ║ └────┘└────┘└────┘      ║
          │  ║ ┌──────────────────┐    ║
          │  ║ │  LiPo Battery    │    ║
          │  ║ └──────────────────┘    ║
          │  ╠══════════════════════════╣
          │  ║ Flex PCB Substrate       ║ (0.3mm)
          │  ╠══════════════════════════╣
          │  ║ Hydrocolloid Adhesive    ║ (1.0mm)
          │  ╠══════════════════════════╣
          │  ║ Ag/AgCl Electrodes       ║ (0.5mm)
    0mm   ┴  ╚══════════════════════════╝
              ◄── Skin contact surface ──►
```

### 2.3 Top View — Component Layout

```
    ┌──────────────────────────────────────────────────────────┐
    │                                                          │
    │     Adhesive Wing (left)         Adhesive Wing (right)   │
    │                                                          │
    │            ╔══════════════════════════════╗               │
    │            ║         CENTRAL POD          ║               │
    │            ║                              ║               │
    │            ║  ┌───────┐    ┌───────┐     ║               │
    │            ║  │nRF9160│    │ADS1293│     ║               │
    │            ║  │(MCU + │    │(ECG   │     ║               │
    │            ║  │ LTE-M)│    │ AFE)  │     ║               │
    │            ║  └───────┘    └───────┘     ║               │
    │            ║                              ║               │
    │            ║  ┌──────────────────────┐   ║               │
    │            ║  │   LiPo Battery       │   ║               │
    │            ║  │   1200mAh            │   ║               │
    │            ║  └──────────────────────┘   ║               │
    │            ║                              ║               │
    │            ║  ┌─────┐ ┌──┐ ┌───┐        ║               │
    │            ║  │Flash│ │🔴│ │ANT│        ║               │
    │            ║  │4GB  │ │LED│ │LTE│        ║               │
    │            ║  └─────┘ └──┘ └───┘        ║               │
    │            ║                              ║               │
    │            ╚══════════════════════════════╝               │
    │                                                          │
    │   ●(Electrode 1)                      ●(Electrode 2)    │
    │   RA position                          LL position       │
    │   (upper-right chest)            (lower-left ribcage)    │
    │                                                          │
    │     ◄─────── 80mm electrode spacing ────────►            │
    │                                                          │
    └──────────────────────────────────────────────────────────┘
```

### 2.4 Application Placement

```
    Patient Torso — Anterior View
    
              ┌─────────────┐
              │    Head      │
              └──────┬──────┘
                     │
         ┌───────────┼───────────┐
         │           │           │
         │    ┌──────┴──────┐    │
         │    │             │    │
         │    │   ╔═══╗     │    │
         │    │   ║ ♥ ║     │    │
         │    │   ╚═══╝     │    │
         │    │             │    │
         │    │  ┌────────────────┐
         │    │  │  Serenity Patch    ││
         │    │  │  Patch Here   ││  ◄── Left pectoral area
         │    │  │  (Mod Lead II)││      (V1-V2 region)
         │    │  └────────────────┘
         │    │             │    │
         │    └─────────────┘    │
         │                       │
         └───────────────────────┘
    
    Placement: Left pectoral region
    Orientation: Electrode 1 (RA) upper-right
                 Electrode 2 (LL) lower-left
    Vector: Modified Lead II (RA → LL axis)
```

---

## 3. Detailed Technical Specifications

### 3.1 ECG Acquisition

| Parameter | Specification |
|-----------|--------------|
| Lead Configuration | Modified Lead II |
| Number of Electrodes | 2 sensing + 1 reference/DRL |
| Electrode Material | Ag/AgCl with wet hydrogel |
| Electrode Spacing | 80mm |
| Sampling Rate | 250 Hz (programmable up to 512 Hz) |
| ADC Resolution | 24-bit |
| Input Referred Noise | < 4 µVpp (0.05–40 Hz) |
| CMRR | > 100 dB |
| Input Impedance | > 1 GΩ |
| Bandwidth | 0.05 Hz – 150 Hz (diagnostic mode) |
| High-Pass Filter | 0.05 Hz (hardware) / 0.5 Hz (monitoring mode) |
| Low-Pass Filter | 40 Hz (monitoring) / 150 Hz (diagnostic) |
| Notch Filter | 50/60 Hz (adaptive, digital) |
| Lead-Off Detection | AC excitation, <50 nA |
| Pace Detection | Yes (pacemaker spike detection) |

### 3.2 Processor & Memory

| Parameter | Specification |
|-----------|--------------|
| System-on-Chip | Nordic nRF9160 SiP |
| CPU | ARM Cortex-M33, 64 MHz |
| RAM | 256 KB |
| Flash (program) | 1 MB |
| External Storage | 4 GB NAND Flash (Micron MT29F4G) |
| Storage Capacity | 30+ days ECG data (compressed) |
| Compression | Custom wavelet, ~10:1 ratio |
| Raw Data Rate | 250 samples × 24 bits = 6,000 bits/sec = 750 bytes/sec |
| Compressed Data Rate | ~75 bytes/sec |
| Operating System | Zephyr RTOS |
| Bootloader | MCUboot (secure, OTA-capable) |

### 3.3 Cellular Connectivity

| Parameter | Specification |
|-----------|--------------|
| Technology | LTE-M (Cat-M1) per 3GPP Release 14 |
| Modem | Integrated in nRF9160 |
| SIM | iSIM (integrated) or eSIM |
| Supported Bands | B2, B4, B5, B12, B13, B25, B26 (North America) |
| Carrier Support | AT&T, T-Mobile, Verizon (multi-carrier MVNO) |
| Max TX Power | 23 dBm |
| Antenna | Embedded meandered PIFA, PCB-integrated |
| Antenna Gain | -2 dBi (body-worn condition) |
| Protocol Stack | IP (IPv4/IPv6), CoAP/DTLS or MQTT/TLS |
| Security | TLS 1.3, AES-256-GCM, X.509 certificates |
| Transmission Interval | 90 seconds |
| Payload per TX | ~5.6 KB (compressed ECG + metadata) |
| Daily Data Volume | ~5.4 MB (uplink) |
| Monthly Data Volume | ~162 MB |
| Latency (network) | < 10 seconds (typical LTE-M) |
| PSM (Power Saving Mode) | Enabled between transmissions |
| eDRX | Configured for 90-second cycle |

### 3.4 Power System

| Parameter | Specification |
|-----------|--------------|
| Battery Chemistry | Lithium Polymer (LiPo) |
| Capacity | 1,200 mAh |
| Nominal Voltage | 3.7V |
| Cell Configuration | Single cell |
| Form Factor | Custom pouch cell (40mm × 25mm × 2.5mm) |
| Energy | 4.44 Wh |

#### Power Budget

| Subsystem | Active Current | Duty Cycle | Average Current |
|-----------|---------------|------------|-----------------|
| MCU (processing) | 3 mA | 5% | 0.15 mA |
| MCU (sleep) | 3 µA | 95% | 0.003 mA |
| ECG AFE (sampling) | 0.3 mA | 100% | 0.30 mA |
| LTE-M TX (burst) | 230 mA | 0.7% | 1.61 mA |
| LTE-M RX | 45 mA | 0.1% | 0.045 mA |
| LTE-M PSM | 2.5 µA | 99.2% | 0.0025 mA |
| Flash (write) | 15 mA | 0.5% | 0.075 mA |
| LED (status) | 5 mA | 0.01% | 0.0005 mA |
| **Total Average** | | | **~1.67 mA** |

#### Battery Life Calculation

| Mode | Average Current | Battery Life |
|------|----------------|--------------|
| Active (LTE every 90s) | 1.67 mA | **30 days** |
| Low-power (store only, no LTE) | 0.35 mA | **143 days** |
| Standby (no ECG, no LTE) | 0.006 mA | **years** |
| Specified Active Life | — | **30 days (guaranteed)** |
| Specified Total Life | — | **45 days (with standby buffer)** |

### 3.5 Data Management

| Parameter | Specification |
|-----------|--------------|
| Local Storage | 4 GB NAND Flash |
| Storage Duration | 30 days continuous ECG |
| Buffer Strategy | Circular buffer with priority queue |
| Offline Behavior | Store all data locally; timestamp each segment |
| Reconnection | Auto-detect connectivity; transmit stored backlog |
| Backlog TX Rate | 4× normal rate when clearing stored data |
| Data Integrity | CRC-32 per segment; SHA-256 per session |
| Encryption at Rest | AES-128-CTR |
| Data Format | Proprietary compressed → HL7 aECG on cloud decode |

### 3.6 Environmental & Safety

| Parameter | Specification |
|-----------|--------------|
| Water Resistance | IPX7 (1m submersion for 30 min) |
| Operating Temperature | 10°C to 45°C |
| Storage Temperature | -20°C to 60°C |
| Humidity | 20% to 95% RH (non-condensing) |
| Biocompatibility | ISO 10993-5, -10 (cytotoxicity, sensitization) |
| Electrical Safety | IEC 60601-1 (Type BF applied part) |
| EMC | IEC 60601-1-2 |
| MRI Safety | MR Unsafe (remove before MRI) |
| Altitude | 0 to 5,000m |

### 3.7 Adhesive System

| Parameter | Specification |
|-----------|--------------|
| Adhesive Type | Medical-grade hydrocolloid |
| Hypoallergenic | Yes — acrylate-free, latex-free |
| Biocompatibility | ISO 10993-5, -10 compliant |
| Wear Duration | 30 days continuous |
| Peel Strength | 3–5 N/25mm (initial) |
| Moisture Vapor Transmission | > 800 g/m²/24hr |
| Skin-Friendly Features | Breathable, moisture-wicking border |
| Electrode Gel | Hydrogel with >72-hour moisture retention |
| Adhesive Area | ~45 cm² (total skin contact) |
| Removal | Gentle edge-lift, minimal residue |

---

## 4. Design B — Recyclable Core Module

### 4.1 Core Module Physical Design

```
    RECYCLABLE CORE MODULE — Exploded View
    
    ┌─────────────────────────────────┐
    │    Top Housing (snap-fit lid)    │  ← Polycarbonate, IP67
    │    Dimensions: 45×30×4mm        │
    └─────────────────┬───────────────┘
                      │
    ┌─────────────────┴───────────────┐
    │    Electronics Assembly          │
    │    ┌───────┐ ┌───────┐ ┌─────┐  │
    │    │nRF9160│ │ADS1293│ │Flash│  │
    │    └───────┘ └───────┘ └─────┘  │
    │    ┌────────────────────────┐    │
    │    │  Rechargeable LiPo     │    │
    │    │  1200mAh               │    │
    │    └────────────────────────┘    │
    │    [USB-C port]  [LED]  [ANT]   │
    └─────────────────┬───────────────┘
                      │
    ┌─────────────────┴───────────────┐
    │    Bottom Housing               │  ← Snap connectors (4x)
    │    Spring-loaded contact pads    │  ← Mate with electrode flex
    │    ● ● ● (3 contacts: +, -, DRL)│
    └─────────────────┬───────────────┘
                      │ snaps onto
    ┌─────────────────┴───────────────┐
    │    DISPOSABLE ADHESIVE PATCH     │
    │                                  │
    │    ┌─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─┐   │
    │    │  Core module receptacle  │   │  ← Molded recess
    │    │  ● ● ● (contact pads)   │   │
    │    └─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─┘   │
    │                                  │
    │    Flex traces to electrodes     │
    │    ●(Electrode 1)    ●(Elect.2)  │
    │                                  │
    │    Hypoallergenic adhesive base  │
    └──────────────────────────────────┘
```

### 4.2 Charging Specifications (Design B)

| Parameter | Specification |
|-----------|--------------|
| Charging Interface | USB-C |
| Charging IC | TI BQ25100 (linear charger) |
| Charge Current | 500 mA |
| Charge Time | < 2.5 hours (0% to 100%) |
| Charge Indicator | LED (red=charging, green=full) |
| Battery Cycle Life | 500+ cycles to 80% capacity |
| Usable Cycles (device) | 50 uses (before full refurbishment) |
| Sanitization | Isopropyl alcohol wipe + UV-C (medical grade) |

---

## 5. Firmware Architecture

```
┌─────────────────────────────────────────────────┐
│                APPLICATION LAYER                 │
│  ┌──────────┐ ┌──────────┐ ┌──────────────────┐│
│  │ ECG Proc │ │ Arrhythmia│ │ Data Management  ││
│  │ Pipeline │ │ Detection │ │ (Store/Forward)  ││
│  └──────────┘ └──────────┘ └──────────────────┘│
├─────────────────────────────────────────────────┤
│                MIDDLEWARE LAYER                  │
│  ┌──────────┐ ┌──────────┐ ┌──────────────────┐│
│  │ Power    │ │ Security │ │ OTA Update       ││
│  │ Manager  │ │ (TLS/AES)│ │ Manager          ││
│  └──────────┘ └──────────┘ └──────────────────┘│
├─────────────────────────────────────────────────┤
│                    OS LAYER                      │
│  ┌──────────────────────────────────────────┐   │
│  │         Zephyr RTOS (v3.x)               │   │
│  └──────────────────────────────────────────┘   │
├─────────────────────────────────────────────────┤
│                 DRIVER LAYER                    │
│  ┌────────┐ ┌────────┐ ┌──────┐ ┌──────────┐  │
│  │SPI/I2C │ │LTE-M   │ │Flash │ │GPIO/LED  │  │
│  │(AFE)   │ │Modem   │ │Driver│ │Drivers   │  │
│  └────────┘ └────────┘ └──────┘ └──────────┘  │
├─────────────────────────────────────────────────┤
│                 HARDWARE                        │
│  nRF9160 + ADS1293 + MT29F4G + LiPo + Antenna  │
└─────────────────────────────────────────────────┘
```

### 5.1 Data Transmission Protocol

```
Every 90 seconds:
┌─────────┐     ┌──────────┐     ┌─────────┐     ┌─────────┐
│ ECG     │────▶│ Compress │────▶│ Encrypt │────▶│ LTE TX  │
│ Buffer  │     │ (wavelet)│     │(AES-256)│     │ (CoAP)  │
│ 90s data│     │ ~5.6KB   │     │ +header │     │ +ACK    │
└─────────┘     └──────────┘     └─────────┘     └─────────┘
                                                       │
                                                       ▼
                                              ┌─────────────┐
                                     Success? │ ACK received│
                                              └──────┬──────┘
                                                     │
                                          ┌──── YES ─┴─ NO ────┐
                                          ▼                     ▼
                                   ┌────────────┐      ┌────────────┐
                                   │ Clear      │      │ Store to   │
                                   │ TX buffer  │      │ Flash queue│
                                   └────────────┘      └────────────┘
```

---

## 6. Cloud Platform Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     AWS CLOUD (HIPAA)                        │
│                                                             │
│  ┌──────────┐   ┌──────────────┐   ┌───────────────────┐   │
│  │ IoT Core │──▶│ Lambda       │──▶│ DynamoDB          │   │
│  │ (MQTT/   │   │ (Decode +    │   │ (Patient records) │   │
│  │  CoAP)   │   │  Decompress) │   └───────────────────┘   │
│  └──────────┘   └──────┬───────┘                            │
│                         │                                   │
│                         ▼                                   │
│              ┌──────────────────┐   ┌───────────────────┐   │
│              │ AI/ML Engine     │──▶│ Alert Service     │   │
│              │ (Arrhythmia      │   │ (Push/SMS to MD)  │   │
│              │  Classification) │   └───────────────────┘   │
│              └──────────────────┘                            │
│                         │                                   │
│                         ▼                                   │
│              ┌──────────────────┐                            │
│              │ Physician        │                            │
│              │ Dashboard (Web)  │                            │
│              └──────────────────┘                            │
└─────────────────────────────────────────────────────────────┘
```

---

## 7. Regulatory Compliance Matrix

| Standard | Requirement | Status |
|----------|-------------|--------|
| FDA 21 CFR 870.2340 | Electrocardiograph (ambulatory) | Planned 510(k) |
| IEC 60601-1 | Medical electrical equipment — Safety | Design-in |
| IEC 60601-1-2 | EMC requirements | Design-in |
| IEC 60601-2-47 | Ambulatory ECG systems | Design-in |
| ISO 13485 | Quality management system | Planned |
| ISO 14971 | Risk management | Planned |
| ISO 10993-5, -10 | Biocompatibility | Planned testing |
| HIPAA | Data privacy & security | Architecture compliant |
| FCC Part 15/22 | Radio emissions (LTE-M) | Module pre-certified |
| AAMI EC11 | Diagnostic ECG devices | Exceeds requirements |
| IEC 62133 | Battery safety | Compliant cell selected |

---

## 8. Manufacturing Considerations

### 8.1 Design A (Disposable) — Assembly Process

1. SMT assembly of flex PCB (pick-and-place)
2. Battery attachment (spot welding or conductive adhesive)
3. Functional test (ECG signal, LTE connectivity, memory)
4. Silicone overmold (waterproofing)
5. Electrode and adhesive lamination
6. Final test and packaging (sterile pouch)
7. Labeling and box packaging with return mailer

### 8.2 Design B (Recyclable) — Assembly Process

**Core Module (one-time):**
1. SMT assembly of rigid-flex PCB
2. Battery installation (connector-based, replaceable)
3. Housing assembly (ultrasonic welding)
4. Functional test suite
5. Firmware programming and carrier activation
6. Packaging

**Adhesive Patch (per use):**
1. Flex circuit printing (electrode traces)
2. Electrode deposition (Ag/AgCl)
3. Hydrogel application
4. Adhesive lamination
5. Sterile packaging

---

**© 2026 Greg Massey. All rights reserved.**

*This document contains confidential and proprietary technical information. Distribution without written consent is prohibited.*
