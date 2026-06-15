# The Centipede: Recommended Equipment Stack & Mechanical Design Deep-Dive

## Best-Fit Component Selection

This document identifies the optimal off-the-shelf (or near-off-the-shelf) components for building the Centipede prototype, organized by subsystem. PDF datasheets are saved in the corresponding subfolders.

---

## 1. CUTTING HEADS

### Primary Pick: KEMROC KRD 45 (Direct Drive)

| Spec | Value |
|---|---|
| Drum diameter | 447 mm |
| Cutting width | 743 mm |
| Power | 45 kW |
| Weight | **380 kg** (lightest in class) |
| RPM | 110 |
| Torque | 6,100 Nm @ 380 bar |
| Cutting force | 27.5 kN |
| Hydraulic flow | 110 L/min recommended |
| Picks | 46 (PH 22 pick boxes) |
| Drive | Direct hydraulic motor (no gearbox) |
| Max rock UCS | 40 MPa |
| Product page | https://www.kemroc.com/en/products/rotary-drum-cutters/krd-range/krd-45/ |

**Why it wins:** Lightest unit in its class by 90-190kg. Direct drive = fewer mechanical failure points, simpler maintenance, and shorter overall length. Explicitly designed for long-arm excavator applications — essentially an arm-tip rock cutter already. The 380kg weight is critical when you're mounting 8 of these on robotic arms; every kilogram at the tip multiplies into arm structural requirements.

### Runner-up: Epiroc/Erkat ER 250 X

| Spec | Value |
|---|---|
| Drum diameter | 400 mm (exact target) |
| Power | 45 kW |
| Weight | 520 kg |
| Torque | 5,200 Nm @ 350 bar |
| Hydraulic flow | 60-85 L/min (much lower than KEMROC) |
| Product page | https://www.erkat.com/en/products/er/er250x |

**Why consider it:** Requires significantly less hydraulic flow (60-85 vs 110 L/min). When running 8 cutters simultaneously, total hydraulic flow demand is a major constraint. 8x KEMROC KRD 45 = 880 L/min vs 8x Erkat ER 250 X = 480-680 L/min. That's the difference between a massive custom HPU and a more manageable one.

### Hard Rock Option: Antraquip AQ-2

| Spec | Value |
|---|---|
| Drum diameter | 420 mm |
| Power | 45 kW |
| Weight | 470 kg |
| Torque | 5,925 Nm |
| Cutting force | **31.3 kN** (highest in class) |
| Product page | https://www.antraquip.net/products/aq-2-hydraulic-cutter |
| **PDF saved** | `cutting-heads/Antraquip_AQ2_Specification_Sheet.pdf` |

**Why consider it:** Highest cutting force (31.3 kN). The gearbox acts as a shock absorber protecting the hydraulic motor — relevant for hard rock where impact loads are severe. Made in USA (Maryland) — easier supply chain for a US-based project.

### Recommendation for Centipede Prototype

**Use the Erkat ER 250 X** as the primary head. The lower hydraulic flow requirement is the deciding factor at 8x scale. The KEMROC KRD 45's weight advantage matters less than the hydraulic system sizing. Keep the Antraquip AQ-2 as the hard rock swap option via the quick-change coupler.

**Total cutting system (8 arms):**
- 8x Erkat ER 250 X: ~4,160 kg of cutting heads
- Total cutting power: 360 kW
- Total hydraulic flow demand: 480-680 L/min
- Total cutting force: 208 kN across 8 heads simultaneously

---

## 2. ROBOTIC ARMS

### Primary Pick: Brokk 300 Pedestal Boom Arm (Modified)

| Spec | Value |
|---|---|
| Arm type | 3-part boom (boom + inner arm + outer arm) |
| DOF | ~4 (base slew + 3 pivot joints) |
| Max attachment weight | 500 kg |
| Horizontal reach | 6,100 mm (with tool) |
| Machine weight (full robot) | 3,650 kg |
| Power | 37 kW |
| System pressure | 18 MPa (23 MPa to tool) |
| Pump flow | 100 L/min |
| Product pages | https://www.brokk.com/us/product/brokk-300/ |
|  | https://www.brokk.com/us/brokk-pedestal-boom/ |
| **PDF saved** | `arms/Brokk_Breakers_BHB305-705_Specs.pdf` |

**Why it wins:** The Brokk Pedestal Boom is literally a demolition-rated robotic arm on a fixed mount — exactly what we need. The 3-part arm handles repeated high-impact loads (breaker operation at 1,250 bpm, 0.86 kJ per blow). 500 kg tip capacity matches the Erkat ER 250 X (520 kg service weight — slightly over, but the arm can be derated to reduced reach).

**Critical modification needed:** The Brokk 300 arm has ~6.1m reach — far more than the 2.0-2.5m we need. The arm would need to be **shortened** by using truncated boom and inner arm segments. This actually helps: shorter arm = stiffer structure = better force transmission = less vibration amplification. A shortened Brokk arm at 2.0-2.5m reach with the same cylinder sizing would have dramatically higher stiffness and force capacity than the stock configuration.

**Estimated arm weight (shortened, without base/chassis):** ~800-1,200 kg per arm.

### Alternative: TopTec 5500 Arm

| Spec | Value |
|---|---|
| Reach | up to 7 m |
| Lifting capacity | 1,280 kg |
| Product page | https://toptec-germany.de/en/portfolio-items/toptec-5500-e-5500-d/ |

**Why consider it:** 1,280 kg capacity gives massive headroom for heavier cutting heads (disc cutters for hard rock could weigh 800-1000kg). Nuclear-rated construction means extreme durability. But: no public specs on hydraulic pressures, DOF details, or force ratings — would require direct engagement with TopTec.

### Key Design Insight: Brokk Arm Mounting on Centipede

The Brokk Pedestal Boom uses a slewing ring (360-degree rotation) on a bolted pedestal. For the Centipede:

```
                    Slewing ring (from Brokk Pedestal Boom)
                         |
    =====================|=====================
    |           Centipede Segment Body          |
    =====================|=====================
                         |
                    Slewing ring
```

Each arm mounts via its own slewing ring recessed into the segment body. The slewing ring handles all radial and moment loads from cutting. The segment body acts as the reaction structure.

**8 arms x ~1,000 kg each = ~8,000 kg of arm assemblies.** This is a major fraction of the total machine weight, which validates the MT520-class (45-50 tonne) sizing.

---

## 3. ARTICULATION JOINTS (Chassis Segments)

### Primary Approach: Custom Hitch + Dana Brevini SD Slewing Drive

No off-the-shelf articulation joint assembly exists for this application. The solution is to combine:

**A) Custom cast/welded center hitch** — designed using the geometry of proven articulated mining vehicles as reference:
- Cat 745 ADT: ±45° steering, spherical roller bearings, cast steel head
- Sandvik LH621i: ±8° oscillation, dual hydraulic cylinders
- Epiroc ST18: 2x 125mm steering cylinders

| Reference PDF | Folder |
|---|---|
| Cat 745 specs | `joints/Cat_745_Technical_Specifications.pdf` |
| Sandvik LH621i specs | `joints/Sandvik_LH621i_Spec_Sheet.pdf` |
| Epiroc ST18 specs | `joints/Epiroc_ST18_Spec.pdf` |

**B) Dana Brevini SD-Series Slewing Drive** as the powered articulation actuator:
- Output torque: up to **140,000 Nm** (massively sufficient)
- Gear ratios: 4.04 to 8,000
- Accepts hydraulic or electric motor input
- Modular design — can be sized precisely to the joint torque requirement
- **PDF download failed** (Dana CDN SSL issue) — manual download needed from:
  - https://medialibrary.dana-industrial.com/wp-content/uploads/Dana_Brevini_Slewing_Drive_SD-Series_web.pdf
  - https://medialibrary.dana-industrial.com/wp-content/uploads/Technical-catalogue-Slewing-Drives-1.pdf

**C) Bosch Rexroth LAGC Steering Unit** for hydraulic control:
- Heavy-duty, anti-rebound, manual backup if pump fails
- Proven on articulated mining vehicles
- **PDF saved:** `joints/Bosch_Rexroth_LAGU_Steering_Unit.pdf`

### Joint Locking: Hydraulic Clamp (Not MR Fluid)

**Critical finding:** Commercial MR brakes max out at ~20 Nm (Parker/Lord RD-8250-1). Our requirement is ~10,000+ Nm — roughly 500x beyond what's commercially available. MR fluid locking is not viable with current technology.

**Practical alternative:** Hydraulic disc brake calipers on each joint axis, combined with load-holding valves on the steering cylinders. This gives:
- Near-instant locking via hydraulic pressure release (fail-safe: locks when pressure drops)
- Torque capacity limited only by brake disc sizing (easily 50,000+ Nm)
- Proven technology from crane slewing brakes

The Lord **MagneLok** band brake technology (military/defense) is the closest path to high-torque electrically-switched locking, but it's a custom contract product.
- **PDF saved:** `joints/Lord_MagneLok_NDIA_Presentation.pdf`

### Driveshaft Reference
- Dana Spicer off-highway driveshafts for any inter-segment power transfer needs
- **PDF saved:** `joints/Dana_Spicer_Off_Highway_Driveshafts.pdf`

---

## 4. QUICK-CHANGE TOOL COUPLERS

### Primary Pick: OilQuick OQ 80

| Spec | Value |
|---|---|
| Carrier class | 25-40 tonne excavators |
| Max working pressure | 35 MPa |
| Hydraulic connections | Multiple sizes for tool circuits |
| Safety | Hose break valves, symmetrical lock |
| **PDF saved** | `quick-couplers/OilQuick_Excavator_Brochure.pdf` |
| Product page | https://www.oilquick.com/us/our-products/oq/oq-80/ |

**Why it wins:** OilQuick's tight symmetrical fit and load-bearing hose break valves are specifically designed for high-vibration tools (hammers, shears). Rock cutting produces similar vibration profiles. The OQ 80 is sized for the arm force class we're targeting. Attachment change time is ~15-20 seconds — matches our target.

### Alternative: Steelwrist SQ70

| Spec | Value |
|---|---|
| Max breakout torque | 293 kNm |
| Lifting hook | 8 tonnes |
| Weight | 310 kg minimum |
| Front Pin Lock safety | Yes |
| Product page | https://steelwrist.com/en-uk/products/quick-couplers/sq70/ |

### Alternative: Lehnhoff Variolock HS-V

- Fully hydraulic, permanent pressurization for zero backlash
- **PDF saved:** `quick-couplers/Lehnhoff_Variolock_12-40T_Brochure.pdf`
- The zero-backlash feature is particularly relevant for cutting precision

---

## 5. SENSOR STACK

### 5A. Face Geometry: Maptek SR3 3D LiDAR

| Spec | Value |
|---|---|
| Weight | 9.6 kg |
| Accuracy | 4 mm |
| Range | 600 m |
| Scan window | -40 to 90° vertical, 360° horizontal |
| Scan time | <1 minute full scan |
| Protection | **IP65** (dust-tight, water-jet proof) |
| Product page | https://www.maptek.com/sr3/ |

**Why it wins:** Purpose-built for underground mining. IP65 is critical — tunnel dust destroys consumer-grade sensors in hours. 4mm accuracy is sufficient for fracture mapping. Lightweight enough to mount on the articulated sensor head.

### 5B. Rock Lookahead (GPR): IDS GeoRadar TULIPS

| Spec | Value |
|---|---|
| Type | Multi-frequency GPR array |
| Mounting | Designed for TBM cutterhead |
| Frequencies | Low (deep penetration) + 2x high (fracture resolution) |
| Method | Ring-to-ring tracking of geological features |
| Manufacturer | IDS GeoRadar (now Hexagon) |
| Product page | https://idsgeoradar.com/about-us/news-overview/2017/06/ids-georadar-successfully-participated-to-the-nettun-project |

**Why it wins:** The only GPR system specifically designed for mounting on a TBM cutting face. Multi-frequency approach gives both depth and resolution. For the Centipede, the antennas would mount on the sensor head (Segment 1) rather than the cutterhead, but the technology transfers directly.

### 5C. Seismic Prediction: Amberg TSP 603 Wireless + TSP Impact

| Spec | Value |
|---|---|
| Prediction range | **100m ahead of face** |
| Method | P-wave + S-wave 3D velocity model |
| Receivers | Wireless, placed 1.5m behind lining |
| Source | TSP Impact pneumatic hammer (uses TBM compressed air) |
| Track record | **2,000+ tunnel projects worldwide** |
| Product page | https://ambergtechnologies.com/solutions-services/amberg-geophysics/tunnel-seismic-prediction |

**Why it wins:** Industry standard with massive track record. 100m prediction range is extraordinary — the AI can plan strategy for the next 100m of advance. The TSP Impact source can be adapted: instead of a separate pneumatic hammer, one of the Centipede's arms could serve as the seismic source (controlled impact with a cutting head), while geophones on the other arms listen.

### 5D. Thermal Imaging: FLIR A700f

| Spec | Value |
|---|---|
| Resolution | 640 x 480 thermal pixels |
| Temperature range | -20 to 2000°C |
| NETD | <30 mK (very sensitive) |
| Protection | **IP67** |
| Operating temp | -30 to +50°C |
| Power | Single PoE cable |
| Analytics | Built-in, MQTT + Modbus TCP |
| Product page | https://www.flir.com/products/a500f_a700f-environmental-housing-camera/ |

**Why it wins:** IP67 in an industrial housing. PoE = single cable for power and data. Built-in analytics can pre-process thermal data before sending to the AI. 30mK sensitivity can detect sub-degree temperature differences from water seepage.

### 5E. Per-Arm Vibration Sensing: PCB Piezotronics 393B04

| Spec | Value |
|---|---|
| Sensitivity | 1 V/g |
| Frequency range | 0.05 to 750 Hz |
| Noise floor | 0.000003 g rms |
| Weight | 50 g |
| Power | ICP (single cable) |
| Product page | https://www.pcb.com/products?m=393b04 |

Mount one on each arm near the cutting head. The AI monitors vibration signatures to:
- Detect rock hardness changes in real-time
- Predict cutter pick wear before failure
- Identify approaching voids (vibration character changes)
- Provide force feedback for arm coordination

### 5F. Geophones: Geospace GS-20DX + Sercel SG-5

| Component | Role |
|---|---|
| Geospace GS-20DX | Face-contact geophones for seismic sounding |
| Sercel SG-5 | High-sensitivity (80 V/m/s) for single-sensor deployment |
| **PDF saved** | `sensors/Sercel_Geophones_Specifications.pdf` |

Mounted on extensible contact probes on the sensor head. During scanning pauses, probes press against the face and record seismic signals from arm taps.

---

## 6. MECHANICAL DESIGN: ARM/JOINT DEEP-DIVE

### 6.1 Arm Architecture (Modified Brokk 300 Pedestal Boom)

The stock Brokk 300 arm is a 3-part articulated boom designed for 6.1m reach. We shorten it to ~2.2m reach while keeping the same hydraulic cylinder bore sizes, creating a dramatically stiffer, higher-force arm.

```
STOCK BROKK 300 ARM (6.1m reach):

    [Slew] --- [Boom 2.5m] --- [Inner Arm 2.0m] --- [Outer Arm 1.6m] --- [Tool]
         pivot            pivot                 pivot              coupler

MODIFIED CENTIPEDE ARM (2.2m reach):

    [Slew] --- [Boom 1.0m] --- [Inner Arm 0.7m] --- [Outer Arm 0.5m] --- [Coupler + Cutter]
         pivot            pivot                 pivot              OilQuick OQ80
```

**Scaling effects of shortening:**
- Bending moment at shoulder = Force x Distance. At 2.2m vs 6.1m reach, the moment is ~36% of original for the same tip force
- Same cylinder bore + shorter lever arm = **~2.7x higher tip force** before reaching cylinder pressure limits
- Shorter arm = higher natural frequency = less vibration amplification from cutting
- Estimated tip force capacity: **70-100 kN** (vs ~25-35 kN at full 6.1m reach)

This meets our 50-100 kN reaction force requirement using entirely stock Brokk hydraulic components — just in shorter structural members.

### 6.2 Arm Mounting Detail

Each arm mounts to the segment body via:

1. **Slewing ring** (from Brokk Pedestal Boom system) — provides 360° rotation
2. **Mounting flange** — welded to segment structural frame, bolt pattern matches slewing ring
3. **Hydraulic rotary union** — at the slewing ring center, passes hydraulic fluid from segment manifold to rotating arm circuits
4. **Cable pass-through** — center bore of slewing ring carries sensor cables (accelerometer, force sensors) and electrical for the tool circuit

```
Side view of arm mounting:

     Cutting Head (Erkat ER 250 X, 520 kg)
          |
     OilQuick OQ 80 coupler
          |
     Outer Arm (0.5m, shortened)
          |  <-- wrist pivot cylinder
     Inner Arm (0.7m, shortened)
          |  <-- elbow pivot cylinder
     Boom (1.0m, shortened)
          |  <-- shoulder pivot cylinder
     Slewing Ring (360°)
          |
     ======SEGMENT BODY======
```

### 6.3 Inter-Segment Joint Design

Each joint between chassis segments provides 2 DOF:

```
PLAN VIEW (yaw):

    [Segment N]  ----<  pivot  >----  [Segment N+1]
                    ↑           ↑
                 steering    steering
                cylinder L  cylinder R
                (125mm bore) (125mm bore)

SIDE VIEW (pitch):

    [Segment N]  ----<  pivot  >----  [Segment N+1]
                         ↑
                    pitch cylinder
                    (100mm bore)
```

**Joint components:**
- **Main pivot:** Spherical roller bearing (per Cat 745 hitch design), cast steel housing
- **Yaw actuation:** 2x 125mm bore hydraulic cylinders (per Epiroc ST18), ±15° range
- **Pitch actuation:** 1x 100mm bore hydraulic cylinder, ±10° range
- **Locking:** Hydraulic disc brake on each axis (fail-safe locked, hydraulic pressure to unlock)
- **Control:** Bosch Rexroth LAGC steering unit per joint
- **Powered rotation (optional):** Dana Brevini SD slewing drive for active articulation under load

**Load path:** Cutting forces from arms → segment body → joint bearing → adjacent segment → tracks → ground. The spherical roller bearing handles combined axial, radial, and moment loads.

### 6.4 Segment Structural Design

Each segment is a welded steel box-frame:

```
Cross-section of Cutter Bay segment:

    ┌─────────────────────────────┐
    │  Upper arm mount  Upper arm │   ← Slewing rings recessed
    │      (L)           (R)      │      into top plate
    │                             │
    │   Hydraulic manifold        │   ← Central spine carries
    │   ═══════════════════       │      hoses and conveyor
    │   Muck conveyor             │
    │                             │
    │  Lower arm mount  Lower arm │   ← Slewing rings recessed
    │      (L)           (R)      │      into bottom plate
    └─────────────────────────────┘
         Track pad    Track pad       ← Independent crawlers
```

- **Material:** High-strength structural steel (S690QL or equivalent)
- **Segment dimensions:** ~2.5m long x 2.5m wide x 2.0m tall
- **Plate thickness:** 20-30mm top/bottom (arm mounting), 15-20mm sides
- **Weight per segment:** ~3,000-4,000 kg (structure only, without arms or equipment)

### 6.5 Hydraulic System Architecture

```
                    ┌─────────────────────┐
                    │  SEGMENT 4:          │
                    │  Main HPU            │
                    │  3x Variable Pumps   │
                    │  350 bar, 250 L/min  │
                    │  each = 750 L/min    │
                    │  total               │
                    └──────┬──────────────┘
                           │
              High-pressure rail (350 bar)
              Running through chassis spine
                           │
         ┌─────────┬───────┼───────┬─────────┐
         │         │       │       │         │
    [Seg 1]   [Seg 2]  [Seg 3]  [Seg 4]  [Seg 5]
    Sensors  4x Arms  4x Arms  Steering  Conveyor
    Steering  Steering          Tracks    Tracks
              Tracks            Cooling
```

**Per-arm hydraulic circuit:**
- Servo valve manifold (Bosch Rexroth or Parker) — one per arm
- 3x proportional directional valves (boom, inner arm, outer arm cylinders)
- 1x proportional valve (slew motor)
- 1x tool circuit valve (cutter head motor, 110 L/min for KEMROC or 85 L/min for Erkat)
- Pressure + flow sensors on every circuit (for AI health monitoring)
- Load-holding valves on all boom cylinders (safety)

**Total hydraulic flow budget (8 arms cutting simultaneously):**
- 8x Erkat ER 250 X cutters: 8 x 85 = 680 L/min
- 8x arm positioning: ~8 x 15 = 120 L/min (intermittent)
- Steering/tracks: ~50 L/min
- **Peak total: ~850 L/min** → 3x 250 L/min variable pumps with margin

---

## 7. COMPLETE BILL OF MATERIALS (Prototype)

### Cutting System
| Qty | Component | Unit Weight | Total Weight | Est. Unit Cost |
|---|---|---|---|---|
| 8 | Erkat ER 250 X drum cutter | 520 kg | 4,160 kg | ~$15,000 |
| 4 | Antraquip AQ-2 (hard rock spares) | 470 kg | 1,880 kg | ~$12,000 |
| 8 | OilQuick OQ 80 coupler (arm side) | ~200 kg | 1,600 kg | ~$8,000 |
| 8 | OilQuick OQ 80 adapter plate (tool side) | ~150 kg | 1,200 kg | ~$3,000 |

### Arms
| Qty | Component | Unit Weight | Total Weight | Est. Unit Cost |
|---|---|---|---|---|
| 8 | Modified Brokk 300 Pedestal Boom arm | ~1,000 kg | 8,000 kg | ~$80,000 |
| 8 | Slewing ring + hydraulic rotary union | ~150 kg | 1,200 kg | ~$5,000 |

### Chassis & Joints
| Qty | Component | Unit Weight | Total Weight | Est. Unit Cost |
|---|---|---|---|---|
| 5 | Welded segment bodies | ~3,500 kg | 17,500 kg | ~$50,000 |
| 4 | Inter-segment joint assemblies | ~500 kg | 2,000 kg | ~$30,000 |
| 4 | Dana Brevini SD slewing drives | ~200 kg | 800 kg | ~$15,000 |
| 4 | Bosch Rexroth LAGC steering units | ~20 kg | 80 kg | ~$3,000 |
| 10 | Track pads (2 per segment) | ~300 kg | 3,000 kg | ~$10,000 |

### Sensors
| Qty | Component | Unit Weight | Total Weight | Est. Unit Cost |
|---|---|---|---|---|
| 1 | Maptek SR3 LiDAR | 9.6 kg | 9.6 kg | ~$80,000 |
| 1 | IDS GeoRadar TULIPS GPR system | ~50 kg | 50 kg | ~$200,000 |
| 1 | Amberg TSP 603 Wireless + TSP Impact | ~30 kg | 30 kg | ~$150,000 |
| 2 | FLIR A700f thermal cameras | ~3 kg | 6 kg | ~$15,000 |
| 8 | PCB 393B04 accelerometers | 0.05 kg | 0.4 kg | ~$800 |
| 6 | Geospace GS-20DX geophones | 0.09 kg | 0.5 kg | ~$200 |
| 2 | Sercel SG-5 geophones | 0.1 kg | 0.2 kg | ~$500 |
| 1 | Stereo camera pair (industrial) | ~2 kg | 2 kg | ~$5,000 |
| 1 | Gas sensor array (CH4, CO, H2S) | ~5 kg | 5 kg | ~$3,000 |

### Power & Hydraulics
| Qty | Component | Unit Weight | Total Weight | Est. Unit Cost |
|---|---|---|---|---|
| 3 | Variable-displacement axial piston pumps (250 L/min, 350 bar) | ~80 kg | 240 kg | ~$15,000 |
| 1 | Electric motor (500 kW, 1000V) | ~800 kg | 800 kg | ~$30,000 |
| 1 | Hydraulic oil cooler system | ~200 kg | 200 kg | ~$8,000 |
| 8 | Servo valve manifolds (per arm) | ~15 kg | 120 kg | ~$6,000 |
| 1 | Battery pack (50 kWh emergency) | ~400 kg | 400 kg | ~$25,000 |

### Compute & Control
| Qty | Component | Est. Cost |
|---|---|---|
| 2 | NVIDIA Jetson AGX Orin (or successor) | ~$2,000 |
| 1 | Safety PLC (Siemens or Allen-Bradley) | ~$15,000 |
| 1 | EtherCAT fieldbus network | ~$10,000 |
| 1 | Fiber optic backbone | ~$5,000 |

### Estimated Totals
- **Total machine weight: ~42,000 kg (~42 tonnes)** — within MT520 class envelope
- **Estimated component cost: ~$1.5-2.0M** (excluding engineering, assembly, software development)
- **Estimated total prototype cost (incl. engineering): ~$5-8M**

---

## 8. PDFs SAVED IN THIS FOLDER

### cutting-heads/
- `Antraquip_AQ2_Specification_Sheet.pdf` — full spec sheet for AQ-2 drum cutter

### arms/
- `Brokk_Breakers_BHB305-705_Specs.pdf` — Brokk hydraulic breaker line (shows arm force class)
- `Epiroc_Terrah_TS100_SC_Spec.pdf` — underground rock scaler with boom system
- `Schilling_Titan4_Datasheet.pdf` — subsea manipulator (reference for high-DOF arm design)

### joints/
- `Cat_745_Technical_Specifications.pdf` — articulated truck (hitch design reference)
- `Sandvik_LH621i_Spec_Sheet.pdf` — underground loader (articulation joint reference)
- `Epiroc_ST18_Spec.pdf` — Scooptram (steering cylinder sizing reference)
- `Bosch_Rexroth_LAGU_Steering_Unit.pdf` — hydraulic steering unit datasheet
- `Dana_Spicer_Off_Highway_Driveshafts.pdf` — driveshaft/U-joint specs
- `Lord_MagneLok_NDIA_Presentation.pdf` — high-torque electromagnetic brake research

### quick-couplers/
- `OilQuick_Excavator_Brochure.pdf` — full OilQuick product line brochure
- `Lehnhoff_Variolock_12-40T_Brochure.pdf` — zero-backlash hydraulic coupler

### sensors/
- `Sercel_Geophones_Specifications.pdf` — full geophone line specs

### PDFs that need manual download (CDN blocked automated download):
- Dana Brevini SD-Series Slewing Drives: https://medialibrary.dana-industrial.com/wp-content/uploads/Dana_Brevini_Slewing_Drive_SD-Series_web.pdf
- Dana Brevini Technical Catalog: https://medialibrary.dana-industrial.com/wp-content/uploads/Technical-catalogue-Slewing-Drives-1.pdf

---

## 9. KEY PRODUCT PAGES (Not Available as PDFs)

| Component | URL |
|---|---|
| KEMROC KRD 45 | https://www.kemroc.com/en/products/rotary-drum-cutters/krd-range/krd-45/ |
| KEMROC KR 45 | https://www.kemroc.com/en/products/rotary-drum-cutters/kr-range/kr-45/ |
| Erkat ER 250 X | https://www.erkat.com/en/products/er/er250x |
| Brokk 300 | https://www.brokk.com/us/product/brokk-300/ |
| Brokk Pedestal Boom | https://www.brokk.com/us/brokk-pedestal-boom/ |
| TopTec 5500 | https://toptec-germany.de/en/portfolio-items/toptec-5500-e-5500-d/ |
| OilQuick OQ 80 | https://www.oilquick.com/us/our-products/oq/oq-80/ |
| Steelwrist SQ70 | https://steelwrist.com/en-uk/products/quick-couplers/sq70/ |
| Maptek SR3 | https://www.maptek.com/sr3/ |
| IDS GeoRadar TULIPS | https://idsgeoradar.com/about-us/news-overview/2017/06/ids-georadar-successfully-participated-to-the-nettun-project |
| Amberg TSP 603 | https://ambergtechnologies.com/solutions-services/amberg-geophysics/tunnel-seismic-prediction |
| FLIR A700f | https://www.flir.com/products/a500f_a700f-environmental-housing-camera/ |
| PCB 393B04 | https://www.pcb.com/products?m=393b04 |
| Geospace GS-20DX | https://www.geospace.com/products/sensors-and-geophones/gs-20dx/ |
| Parker/Lord MR Products | https://www.shoplordmr.com/ |
| Indeco Pedestal Booms | https://indeco-breakers.com/pedestal-boom-systems/ |
