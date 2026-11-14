git a# CONGEN DABS // Astronaut Health & Mission Telemetry Suite

[![Platform](https://img.shields.io/badge/Platform-Web%20%7C%20HTML5%20%7C%20WebGL-00E5FF.svg?style=for-the-badge&logo=html5&logoColor=white)](file:///c:/Users/joshi/OneDrive/Desktop/nasa/index.html)
[![3D Engine](https://img.shields.io/badge/3D%20Engine-Three.js%20r128-7CC4FF.svg?style=for-the-badge&logo=three.js&logoColor=white)](https://threejs.org/)
[![Charts](https://img.shields.io/badge/Telemetry-Chart.js%20v4.4.1-3F84C4.svg?style=for-the-badge&logo=chartdotjs&logoColor=white)](https://www.chartjs.org/)
[![Mission Framework](https://img.shields.io/badge/Clinical%20Standard-NASA%20HRP%20Flight%20Rules-F2B866.svg?style=for-the-badge&logo=nasa&logoColor=white)](https://www.nasa.gov/hrp)
[![License](https://img.shields.io/badge/License-MIT-32D74B.svg?style=for-the-badge)](file:///c:/Users/joshi/OneDrive/Desktop/nasa/LICENSE)

> **CONGEN DABS** is a next-generation autonomous astronaut health monitoring, telemetry evaluation, and spaceflight clinical decision-support platform. Engineered to support deep-space exploration—including Cislunar orbits, Artemis lunar surface expeditions, and long-duration Mars transit—CONGEN bridges multi-sensor physiological telemetry, real-time diagnostic ultrasound simulation, interactive 3D WebGL anatomy, and flight surgeon artificial intelligence into a unified, zero-dependency mission control interface.

---

## 📑 Table of Contents

1. [Executive Overview](#-executive-overview)
2. [System Architecture](#-system-architecture)
3. [Core Feature Directory (13 Mission Modules)](#-core-feature-directory-13-mission-modules)
   - [01. Surface & Earthrise Parallax](#01-surface--earthrise-parallax-hero)
   - [02. Different Planets Route Simulator](#02-different-planets-route-simulator-traj)
   - [03. Tutorial to Use Congen](#03-tutorial-to-use-congen-reel)
   - [04. Build Your Spacecraft & Flight Software Creator](#04-build-your-spacecraft--flight-software-creator-sec-builder)
   - [05. Biometric Readings & Flight Rules Engine](#05-biometric-readings--flight-rules-engine-sec-biometrics)
   - [06. Vitals at a Glance & Dynamic Charts](#06-vitals-at-a-glance--dynamic-charts-glance--sec-timeline)
   - [07. 3D WebGL Anatomy Atlas](#07-3d-webgl-anatomy-atlas-sec-atlas)
   - [08. Diagnostic POCUS Ultrasound & Doppler Suite](#08-diagnostic-pocus-ultrasound--doppler-suite-sec-ultrasound)
   - [09. Automated Countermeasures Engine](#09-automated-countermeasures-engine-sec-countermeasures)
   - [10. Medical Inventory & Stock Tracker](#10-medical-inventory--stock-tracker-sec-inventory)
   - [11. Symptom Field Guide & Locker Checkout Log](#11-symptom-field-guide--locker-checkout-log-sec-symptom-guide)
   - [12. The 5 Hazards of Human Spaceflight](#12-the-5-hazards-of-human-spaceflight-sec-hazards)
   - [13. Save Updates to Gmail & Cloud Telemetry](#13-save-updates-to-gmail--cloud-telemetry-sec-save-gmail)
4. [Autonomous Assistants & Special Utilities](#-autonomous-assistants--special-utilities)
   - [COSMO — AI Flight Medical Officer](#cosmo--ai-flight-medical-officer)
   - [Audible Emergency Medical SOS System](#audible-emergency-medical-sos-system)
   - [Crew Gamification & Vitality HQ](#crew-gamification--vitality-hq)
   - [Quindar Mission Audio Synthesizer](#quindar-mission-audio-synthesizer)
5. [Clinical Flight Medicine Algorithms & Reference Limits](#-clinical-flight-medicine-algorithms--reference-limits)
6. [Tech Stack & Engineering Design](#-tech-stack--engineering-design)
7. [Getting Started & Installation](#-getting-started--installation)
8. [File Structure](#-file-structure)
9. [Verification & Browser Compatibility](#-verification--browser-compatibility)

---

## 🔭 Executive Overview

During deep-space voyages outside low Earth orbit (LEO), communication latency between the crew and Earth-based Mission Control (Houston / Flight Surgeon Consoles) ranges from **1.3 seconds (Moon)** to **22 minutes each way (Mars)**. In emergency or acute health scenarios, real-time telemetry downlink and live clinical guidance are physically impossible. 

**CONGEN DABS** solves this fundamental barrier by placing a complete, automated medical intelligence workstation directly aboard the spacecraft avionics network. Astronauts and Crew Medical Officers (CMOs) can:

- Continuously record and triage multi-lead biometrics against NASA Human Research Program (HRP) flight rules.
- Identify at-risk organs on a dynamic 3D WebGL anatomical digital twin that glows and flags pathology.
- Perform guided Point-of-Care Ultrasound (POCUS) scans to diagnose Spaceflight-Associated Neuro-ocular Syndrome (SANS), internal jugular venous thrombosis, and microgravity muscle atrophy.
- Receive immediate clinical countermeasure prescriptions and medication recommendations matched against physical locker inventory.
- Model multi-planet trajectories with real-time biological impact briefs spanning all 8 major solar system destinations.

---

## 🏗️ System Architecture

```mermaid
flowchart TD
    subgraph UI["Persistent User Interface & Cockpit Layer"]
        SIDEBAR["Site-Wide Left Dock<br>(#congen-left-sidebar)"]
        DASH["Upper Gamification Bar<br>(XP, Streak, Level 04/05)"]
        COSMO["COSMO AI Medical Officer<br>(Floating Chat & Navigational Dispatch)"]
        SOS["Audible Medical SOS System<br>(Web Audio API 880Hz/440Hz Klaxon)"]
    end

    subgraph TELEMETRY["Physiological Engine & Flight Rules Core"]
        INPUTS["Biometric Sliders & Digital Twins<br>(Harshita, Bhavika, Samiyah, Amna, Disha)"]
        RULES["NASA Flight Medicine Rules Engine<br>(Score: 0-100, Clinical Excursion Flags)"]
        TRIAGE["Visual Triage Board<br>(Green: Nominal | Amber: Monitor | Red: Critical)"]
    end

    subgraph CLINICAL["Diagnostic & Simulation Modalities"]
        ATLAS["3D WebGL Anatomy Atlas<br>(Three.js r128 | 12 Organ Systems | Dynamic Glow)"]
        POCUS["Ultrasound & Doppler Suite<br>(Dual Canvas | SANS ONSD | IJV | Muscle | ECG)"]
        TIMELINE["Dynamic Time-Series Charts<br>(Chart.js | 7d, 30d, 180d Durations)"]
    end

    subgraph LOGISTICS["Mission Operations & Supply Infrastructure"]
        INVENTORY["Medical Inventory Matrix<br>(Lockers A, B, C | Live Stock Alerts)"]
        GUIDE["What to Use Guide & Medication Checkout Log"]
        HAZARDS["5 NASA Hazards Framework<br>(Radiation, Isolation, Distance, Gravity, Habitat)"]
        BUILDER["Spacecraft Architecture Configurator<br>(Tablet Preview & JSON Profile Export)"]
    end

    INPUTS --> RULES --> TRIAGE
    RULES --> ATLAS
    RULES --> POCUS
    RULES --> TIMELINE
    RULES --> INVENTORY
    RULES --> GUIDE
    UI -.-> TELEMETRY
    UI -.-> CLINICAL
    UI -.-> LOGISTICS
```

---

## 🚀 Core Feature Directory (13 Mission Modules)

### 01. Surface & Earthrise Parallax (`#hero`)
- **6-Layer Scroll Engine**: Sticky 340vh viewport physics orchestrating procedural stars, layered lunar basalt crater ridges, and a self-clearing electrostatic regolith dust veil.
- **Dynamic Earthrise**: High-resolution planetary orb with atmospheric scatter shading, cloud-deck gradients, and smooth scroll interpolation.
- **Typography Lede**: Dynamic responsive type rendered in `Bricolage Grotesque` and `Space Grotesk`.

### 02. Different Planets Route Simulator (`#traj`)
- **Self-Inking Trajectory Curve**: SVG vector cubic Bezier curve that renders progressively in lockstep with the scroll position.
- **Real-Time Telemetry Odometer**: Live computation of distance in kilometers (`km from Earth`) and mission elapsed transit time (`hours / days / years`).
- **8 Solar System Destinations**:
  | Destination | Transit Distance | Typical Transit Time | Surface Gravity | Primary Human Health Challenge |
  | :--- | :--- | :--- | :--- | :--- |
  | **Moon** | 384,400 km | 4 days (Apollo) | 0.16 g | Cephalad fluid shift, regolith lung irritation, ~1%/mo bone loss |
  | **Mercury** | 77,000,000 km | ~5 months (Mariner 10) | 0.38 g | Severe thermal extremes (+430°C / -180°C), 7x solar irradiance |
  | **Venus** | 38,000,000 km | ~3.5 months (Mariner 2) | 0.90 g | 92 bar crushing surface pressure; sulfuric acid aerosols in cloud habitats |
  | **Mars** | 55,000,000 km | ~7 months | 0.38 g | SANS vision loss, toxic perchlorate dust, ~300+ mSv GCR radiation |
  | **Jupiter** | 588,000,000 km | ~5 years (Juno) | 2.53 g | 2.53 g grey-out/syncope, lethal radiation belts, spinal compression |
  | **Saturn** | 1.2 billion km | ~6.7 years (Cassini) | 1.06 g | Severe bone demineralization (>35%), 80-min comms delay isolation |
  | **Uranus** | 2.6 billion km | ~8.4 years (Voyager 2) | 0.89 g | Circadian desynchronosis, -224°C cryogenic hazards, cognitive slowing |
  | **Neptune** | 4.3 billion km | ~12 years (Voyager 2) | 1.14 g | 4-hour one-way signal delay, total medical autonomy, severe re-loading risk |
- **Interactive Destination Chips**: Toggle any destination to re-calculate trajectory geometry, update astronomical renderings, and load physiological flight briefings.

### 03. Tutorial to Use Congen (`#reel`)
- **Archival 70mm Horizontal Film Reel**: Continuous horizontal scroll container styled with vintage 70mm film sprockets.
- **5-Step Operational Flow**:
  1. **Enter Your Biometrics**: Input blood pressure, heart rate, blood glucose, core temp, and sleep into the telemetry dashboard.
  2. **Check Your Vitals at a Glance**: Switch between crew digital twins to inspect live ECG strips, 7-day trend graphs, and stress distributions.
  3. **Find the Issue**: Inspect glowing flagged organ systems on the 3D Anatomy Atlas, measure optic nerve sheath diameter via ultrasound, and query COSMO AI.
  4. **Check Inventory**: Verify remaining medical stock and locate prescribed pharmaceuticals across Lockers A, B, and C.
  5. **Take Action**: Execute prescribed countermeasure protocols, complete scheduled shift prompts to earn XP, or trigger the Medical SOS alarm.

### 04. Build Your Spacecraft & Flight Software Creator (`#sec-builder`)
- **Spacecraft Mission Configurator**:
  - Mission ID input (e.g., `ARTEMIS-III // LUNAR SOUTH POLE`).
  - Crew Count scalar ($1 - 12$ crew members).
  - Digital Twin astronaut selector: **Harshita (Commander)**, **Bhavika (Medical Officer)**, **Samiyah (Mission Specialist)**, **Amna (Flight Engineer)**, **Disha (Payload Officer)**.
  - Multi-Environment Presets:
    - **Deep Space Craft**: $0.00\,\text{G}$, $1.45\,\text{mSv/day}$ GCR radiation, water-wall storm shelter rules.
    - **Space Station**: $0.00\,\text{G}$, $0.52\,\text{mSv/day}$, blue-enriched circadian lighting, $2.5\,\text{h}$ mandatory ARED workout.
    - **Pressurized Planetary Rover**: $0.16/0.38\,\text{G}$, $0.95\,\text{mSv/day}$, vibration monitoring, $56.5\,\text{kPa}$ hypobaric EVA pre-breathe.
    - **Planetary Base**: $0.35\,\text{mSv/day}$, electrostatic regolith washdown chambers, hypercapnia scrub bed monitors.
- **Sensor Roster Customization**: Checkbox toggles for 12-Lead ECG, continuous CNAP blood pressure, ICP ultrasound, active SPE silicon dosimeters, metabolic masks, and circadian rings.
- **Live Flight Tablet Avionics HUD**: High-fidelity tablet mockup reflecting active telemetry cards and warning states in real time.
- **Export & Simulation Engine**:
  - **Download Flight Profile**: Generates and downloads `astronaut_health_software_profile.json`.
  - **Copy JSON Schema**: Copies the full machine-readable avionics configuration to the system clipboard.
  - **Simulate Bio-Alert**: Triggers an artificial $148\,\text{BPM}$ cardiac tachycardia excursion with audible alarm and HUD notification.

### 05. Biometric Readings & Flight Rules Engine (`#sec-biometrics`)
- **14 Monitored Physiological Indicators**:
  - Systolic Blood Pressure ($90 - 200\,\text{mmHg}$)
  - Diastolic Blood Pressure ($50 - 120\,\text{mmHg}$)
  - Heart Rate ($40 - 180\,\text{BPM}$)
  - Respiration Rate ($8 - 35\,\text{breaths/min}$)
  - Stress Level ($1 - 10$ subjective / galvanic score)
  - Hydration Baseline ($0 - 100\%$)
  - Daily Countermeasure Exercise ($0 - 240\,\text{min}$)
  - Cognitive Readiness Index ($0 - 100\%$)
  - Cumulative Space Radiation ($0 - 600\,\text{mSv}$)
  - Blood Glucose ($50 - 250\,\text{mg/dL}$)
  - Core Body Temperature ($35.0 - 41.0\,^\circ\text{C}$)
  - Circadian Sleep Duration ($0 - 12\,\text{hours}$)
  - Mood & Psychological Index ($1 - 10$)
  - Pulse Oximetry $\text{SpO}_2$ ($80 - 100\%$)
- **Automated Score Calculation**: Evaluates biometrics against NASA flight medicine limits, generating a composite **Flight Readiness Score ($0 - 100$)** with color-coded warning banners.

### 06. Vitals at a Glance & Dynamic Charts (`#glance` & `#sec-timeline`)
- **Unified Multi-Crew Cockpit**: Switch between crew roster profiles to inspect vital statistics at a glance.
- **Color-Coded Status Matrix**: Standardized triage indicators:
  - 🟢 **NOMINAL (`#32D74B`)**: Within NASA safe physiological baseline.
  - 🟡 **MONITOR (`#FFD60A`)**: Minor drift, precautionary countermeasure required.
  - 🔴 **CRITICAL (`#FF3B3B`)**: Flight limit excursion, immediate CMO intervention.
- **Live Canvas ECG Strip**: Continuous animated cardiac rhythm waveform with sweep-line rasterization.
- **Stress Level Distribution**: Real-time crew cognitive load bar charts.
- **Daily Target Rings**: Circular progress rings for Hydration, Resistance Exercise, Nutrition, and Sleep.
- **Dynamic Multi-Metric Timeline (Chart.js)**:
  - Filterable by metric: Heart Rate, Systolic BP, Optic Nerve Sheath Diameter (SANS ONSD), Radiation Dose, Sleep Duration.
  - Filterable by timeframe: **7 Days**, **30 Days**, **180 Days**.
  - Displays clinical safe-zone reference badges directly above the graph.

### 07. 3D WebGL Anatomy Atlas (`#sec-atlas`)
- **12 Interactive Organ Systems**:
  - `Skeletal (Realistic Anatomical Model)`: Medical-grade osteological reconstruction including cranial vault (calvaria, frontal, occipital, temporal, mastoid, brow ridge), bilateral orbital sockets, nasal bone & piriform aperture, zygomatic arches, maxilla & mandible with dental arches, TMJ condyles; C1–C7 cervical spine (lordosis), T1–T12 thoracic spine (kyphosis with spinous & transverse processes), L1–L5 lumbar spine with intervertebral discs; 12 pairs of anatomically curved ribs (true ribs 1–7, false ribs 8–10, floating ribs 11–12), sternum (manubrium, gladiolus, xiphoid); S-curved clavicles, scapulae with dorsal spines, acromion & coracoid; humerus with spherical heads & epicondyles; distinct radius and ulna with olecranon & interosseous space; carpal wrist, 5 metacarpal palm rays, and articulated multi-jointed phalanges; full pelvic bowl with flared iliac crests, acetabular hip sockets, pubic symphysis, ischial tuberosities, obturator foramina, curved sacrum & coccyx; femurs with angled necks, greater/lesser trochanters & condyles; patella; distinct medial tibia & lateral fibula with malleoli; calcaneus heel, talus, tarsal arch, 5 metatarsal shafts, and articulated toes.
  - `Muscular`: Pectoralis, deltoids, biceps, rectus abdominis, gluteus, quadriceps, gastrocnemius, trapezius.
  - `Cardiovascular`: 4-chamber heart, aorta arch, vena cava, carotid, brachial, and femoral arteries.
  - `Digestive`: Esophagus, stomach, liver, gallbladder, small intestine curves, large intestine loops.
  - `Endocrine`: Pineal gland, pituitary gland, thyroid.
  - `Nervous`: Brain hemispheres, spinal cord, central nerve trunks.
  - `Respiratory`: Trachea, left and right lung lobes, bronchial trees.
  - `Immune / Lymphatic`: Spleen, thymus, thoracic duct, major lymph nodes.
  - `Urinary`: Kidneys, renal pelvis, ureters, urinary bladder.
  - `Female Reproductive` & `Male Reproductive`: Sex-specific reproductive anatomy.
  - `Integumentary`: Outer skin boundary shell with transparency controls.
- **Biological Sex Adaptation**: Instant toggle between male and female physiological models.
- **Dynamic Pathology Glow**: When biometrics exceed thresholds, affected organ systems glow brightly in warning amber or critical red. Clicking any glowing organ reveals a detailed pathological diagnosis and recommended flight action.
- **Camera Controls**: OrbitControls with smooth damping, zoom limits, auto-spin toggle, X-ray wireframe mode, and view reset.

### 08. Diagnostic POCUS Ultrasound & Doppler Suite (`#sec-ultrasound`)
- **Dual-Canvas Synced Ultrasound Simulator**: High-fidelity B-mode ultrasound display with procedural acoustic speckle noise, gain attenuation, and synchronized ECG rhythm strip.
- **4 Clinical Spaceflight Scanning Views**:
  1. **SANS Optic Nerve Sheath Diameter (ONSD)**: Transorbital scan placed $3\,\text{mm}$ behind the globe; normal $<5.8\,\text{mm}$. Detects intracranial hypertension.
  2. **Internal Jugular Vein (IJV) & Carotid Artery**: Vascular neck scan assessing cephalad venous stasis, cross-sectional area, and retrograde flow risk.
  3. **Rectus Femoris Quadriceps**: Long-axis musculoskeletal scan measuring muscle thickness ($24\,\text{mm}$ nominal) and fiber pennation angle ($16^\circ$ nominal) to monitor microgravity atrophy.
  4. **Apical Four-Chamber Heart View**: Echocardiogram displaying ventricular contractility, cardiac cycle timing, and ejection fraction ($>55\%$ nominal).
- **Acoustic Controls**:
  - **Color Doppler**: Superimposes directional hemodynamic flow vectors (yellow toward probe, blue away).
  - **Freeze Frame**: Pauses live acquisition for acoustic measurement.
  - **High / Low Frequency**: Toggles between $7.5\,\text{MHz}$ (high-resolution superficial) and $3.5\,\text{MHz}$ (deep penetration).
  - **Gain & Depth Calibrators**: Slider adjustments for echo amplification ($0-200\%$) and depth scaling ($20-180\,\text{mm}$).
  - **Electronic Millimeter Calipers**: Click two points on the scan to draw dashed calipers and compute real-time tissue dimensions in millimeters.

### 09. Automated Countermeasures Engine (`#sec-countermeasures`)
- **Algorithmic Clinical Rule Matching**: Scans real-time biometrics and automatically generates evidence-based NASA countermeasures:
  - *Elevated SANS / Fluid Shift*: 60-minute Lower Body Negative Pressure (LBNP) chamber protocol at $-25\,\text{mmHg}$; tighten Braslet occlusion cuffs.
  - *Tachycardia / Orthostatic Drift*: Oral electrolyte rehydration salts bolus ($1.0\,\text{L}$ chilled saline); vagal stimulation; bedrest angle adjustment.
  - *Bone Mineral Loss Warning*: Increase ARED deadlift / squat loading cycle to $2.5\,\text{hours}$; prescribe vitamin D3 + bisphosphonate protocol.
  - *Circadian Disruption / Sleep Debt*: Command module lighting to $480\,\text{nm}$ blue morning spectrum or $620\,\text{nm}$ amber sleep cycle; administer $0.5\,\text{mg}$ melatonin.

### 10. Medical Inventory & Stock Tracker (`#sec-inventory`)
- **Distributed Locker Architecture**: Real-time tracking of spaceflight medical gear across **Lockers A, B, and C**.
- **Tracked Supplies**:
  - Acoustic Ultrasound Gel ($250\,\text{mL}$ bottles)
  - Normal Saline IV Bags ($1000\,\text{mL}$)
  - Hydrogel Burn & Abrasion Dressings
  - Combat Medical Tourniquets (CAT Gen-7)
  - Active SPE Silicon Dosimeters
  - Sterile Syringes & Blood Collection Tubes
  - Endotracheal Intubation Packs
- **Dynamic Stock Depletion**: Interactive increment/decrement controls with automatic color-coded warning badges (`IN STOCK`, `LOW STOCK - REORDER`, `CRITICAL`).

### 11. Symptom Field Guide & Locker Checkout Log (`#sec-symptom-guide`)
- **Targeted Spaceflight Pharmaceutical Reference**: Cross-references crew symptoms to approved flight medications:
  - *Space Motion Sickness (SMS)*: Ondansetron $4\,\text{mg}$ oral dissolving tablets or Promethazine $25\,\text{mg}$ IM.
  - *SANS Retrobulbar Pressure*: Acetazolamide (Diamox) $250\,\text{mg}$ oral bid.
  - *Acute Pain / Fracture*: Morphine sulfate auto-injector $10\,\text{mg}$ or Ketorolac $30\,\text{mg}$ IV.
  - *Allergic Anaphylaxis*: Epinephrine auto-injector $0.3\,\text{mg}$ (EpiPen).
  - *Circadian Insomnia*: Zolpidem $5\,\text{mg}$ oral or Melatonin $3\,\text{mg}$.
- **One-Click Locker Checkout**: Clicking **"Log Checkout from Locker"** automatically deducts medication units from the active inventory and appends a timestamped crew checkout record into the persistent audit trail.

### 12. The 5 Hazards of Human Spaceflight (`#sec-hazards`)
- **NASA Human Research Program (HRP) Matrix**:
  1. **Space Radiation**: Galactic Cosmic Rays (GCR) and Solar Particle Events (SPE). Ionizing damage, cataracts, acute radiation syndrome, elevated career cancer risk. Countermeasures: Water-wall storm shelters, active dosimetry, antioxidants.
  2. **Isolation & Confinement**: Circadian desynchronosis, sleep deprivation, sensory monotony, interpersonal tension. Countermeasures: Blue-enriched LED schedules, private comms channels, behavioral health logs.
  3. **Distance from Earth**: 44-minute round-trip comms latency (Mars). Inability to evacuate to Earth hospitals. Countermeasures: Autonomous medical diagnosis, 3D printing of surgical instruments, POCUS suites.
  4. **Gravity Fields**: Microgravity ($0\,\text{g}$), lunar gravity ($0.16\,\text{g}$), Martian gravity ($0.38\,\text{g}$). Bone demineralization (-1.5%/mo), neuro-vestibular disorientation, orthostatic intolerance. Countermeasures: ARED resistance workouts, LBNP suits, Braslet cuffs.
  5. **Hostile Closed Environments**: ECLSS air revitalization, toxic $\text{CO}_2$ pocket accumulation, jagged lunar silicate regolith dust. Countermeasures: Electrostatic airlock washdowns, hypercapnia scrub beds, cabin circulation fans ($>0.15\,\text{m/s}$).

### 13. Save Updates to Gmail & Cloud Telemetry (`#sec-save-gmail`)
- **Single-Click Telemetry Dispatch**: Generates a pre-formatted, URL-encoded email payload linking active crew vitals, calculated flight readiness score, flagged symptoms, and spacecraft profile directly to Gmail:
  ```url
  https://mail.google.com/mail/?view=cm&fs=1&su=Congen+Mission+Health+%26+Telemetry+Update&body=...
  ```
- Ensures remote mission archiving and easy export to terrestrial flight surgeons.

---

## 🤖 Autonomous Assistants & Special Utilities

### COSMO — AI Flight Medical Officer
- **Fixed Floating Assistant**: Minimizable floating widget in the lower right corner with pulsing status dot and quick-prompt chips.
- **Deep Spaceflight Medical Brain**:
  - Triages acute spaceflight complaints (headache, SANS vision blur, calf cramping, presyncope, sleep debt).
  - Provides instant navigational action buttons that automatically scroll the user to the relevant module and trigger diagnostic actions (e.g. *Open Ultrasound*, *Examine 3D Cardiovascular Model*, *Check Locker B Stock*).
  - Responds to natural language clinical queries from non-physician astronauts.

### Audible Emergency Medical SOS System
- **Synthesized Dual-Tone Klaxon**: Utilizes the native HTML5 Web Audio API to synthesize an authentic emergency evacuation siren ($880\,\text{Hz}$ / $440\,\text{Hz}$ alternating square/sine wave frequency).
- **Full-Screen Emergency Banner**: Displays flashing red HUD indicators, logs an emergency dispatch packet, and alerts the Crew Medical Officer.

### Crew Gamification & Vitality HQ
- **XP Progression Engine**: Astronauts earn $+75$ to $+200\,\text{XP}$ for completing scheduled health routines (vitals logging, ultrasound checks, ARED workouts, hydration tracking).
- **Rank Tiers**: Level 01 *Space Cadet* $\rightarrow$ Level 04 *Radiation Shield Master* $\rightarrow$ Level 05 *Apex Commander*.
- **14-Day Streak Counter**: Promotes daily protocol adherence during long-duration confinement.
- **4 Mission Badges**: 🛡️ *SANS Shield*, ⚡ *Radiation Fortress*, 💧 *Hydration Hero*, 🏋️ *ARED Iron Muscle*.

### Quindar Mission Audio Synthesizer
- **Authentic NASA Audio**: Synthesizes the authentic $2525\,\text{Hz}$ intro and $2475\,\text{Hz}$ outro Quindar beep tones using Web Audio oscillators for genuine mission control acoustic feedback.

---

## 📊 Clinical Flight Medicine Algorithms & Reference Limits

The flight rules engine evaluates biometrics using standard aerospace clinical thresholds:

$$\text{MAP} = \text{Diastolic BP} + \frac{1}{3}(\text{Systolic BP} - \text{Diastolic BP})$$

$$\text{Readiness Score} = 100 - \sum (\text{Penalty}_{\text{HR}} + \text{Penalty}_{\text{BP}} + \text{Penalty}_{\text{Rad}} + \text{Penalty}_{\text{Glucose}} + \text{Penalty}_{\text{Temp}} + \text{Penalty}_{\text{Sleep}})$$

| Physiological Metric | Nominal Range (Green) | Advisory Range (Amber) | Critical Excursion (Red) | Clinical Spaceflight Mechanism |
| :--- | :--- | :--- | :--- | :--- |
| **Heart Rate** | $55 - 85\,\text{BPM}$ | $86 - 105\,\text{BPM}$ or $45 - 54$ | $> 105\,\text{BPM}$ or $< 45$ | Deconditioning, hypovolemia, arrhythmia |
| **Systolic BP** | $105 - 128\,\text{mmHg}$ | $129 - 139\,\text{mmHg}$ or $95 - 104$ | $> 140\,\text{mmHg}$ or $< 90$ | Cephalad fluid shift, intracranial pressure |
| **Diastolic BP** | $65 - 85\,\text{mmHg}$ | $86 - 92\,\text{mmHg}$ or $55 - 64$ | $> 92\,\text{mmHg}$ or $< 50$ | Peripheral vascular resistance changes |
| **Optic Sheath (ONSD)**| $< 5.8\,\text{mm}$ | $5.8 - 6.2\,\text{mm}$ | $> 6.2\,\text{mm}$ | SANS retrobulbar fluid hypertension |
| **Daily Radiation** | $< 1.0\,\text{mSv/day}$ | $1.0 - 2.5\,\text{mSv/day}$ | $> 2.5\,\text{mSv/day}$ | Solar Particle Event (SPE) storm alert |
| **Blood Glucose** | $70 - 110\,\text{mg/dL}$ | $111 - 139\,\text{mg/dL}$ or $60 - 69$ | $> 140\,\text{mg/dL}$ or $< 60$ | Metabolic shift, space motion anorexia |
| **Core Temperature** | $36.4 - 37.2\,^\circ\text{C}$ | $37.3 - 37.9\,^\circ\text{C}$ | $\ge 38.0\,^\circ\text{C}$ or $< 35.5$ | Space fever (impaired radiative dissipation) |
| **Sleep Duration** | $\ge 7.0\,\text{hours}$ | $5.5 - 6.9\,\text{hours}$ | $< 5.5\,\text{hours}$ | Circadian disruption, cognitive fatigue |
| **Pulse Oximetry** | $96 - 100\%$ | $93 - 95\%$ | $< 93\%$ | Cabin depressurization or ECLSS hypoxia |

---

## 💻 Tech Stack & Engineering Design

```
+------------------------------------------------------------------------+
|                      CONGEN DABS CLIENT PLATFORM                       |
+------------------------------------------------------------------------+
| Core Runtime     | Vanilla HTML5 / ES6+ JavaScript (Zero Build Steps) |
| 3D Engine        | Three.js (r128) + OrbitControls.js                 |
| Data Charts      | Chart.js (v4.4.1)                                  |
| Audio Engine     | HTML5 Web Audio API (Oscillators & Gain Nodes)     |
| UI / Styling     | Custom CSS3 (CSS Variables, Flexbox, CSS Grid)     |
| Typography       | Space Grotesk, Syne, JetBrains Mono, Bricolage     |
| Color Tokens     | #05070D (Void), #0B1020 (Deep), #0A1F4D (Navy),    |
|                  | #7CC4FF (Ink), #EEF1F7 (Bone), #F2B866 (Ember)     |
| Persistence      | HTML5 Web Storage API (localStorage) & JSON Blob   |
+------------------------------------------------------------------------+
```

- **Zero-Dependency Architecture**: Runs directly in the browser by opening [`index.html`](file:///c:/Users/joshi/OneDrive/Desktop/nasa/index.html) without requiring Node.js, Webpack, Vite, or external compilation servers.
- **High Frame-Rate WebGL**: 3D anatomy rendering maintains 60 FPS utilizing native requestAnimationFrame rendering loops, shared geometries, and efficient raycasting caches.
- **Responsive Layout**: Fluid typography using `clamp()` and adaptive CSS grid layouts accommodating desktop flight consoles, mission control wall displays, and astronaut handheld tablets.

---

## ⚡ Getting Started & Installation

### Option 1: Direct Browser Launch (Recommended)
Because the platform is self-contained within single-file architectures, **no build step or web server is required**:

1. Navigate to the project root directory:
   ```
   c:\Users\joshi\OneDrive\Desktop\nasa
   ```
2. Double-click [`index.html`](file:///c:/Users/joshi/OneDrive/Desktop/nasa/index.html) (or right-click $\rightarrow$ *Open with* $\rightarrow$ *Google Chrome* / *Microsoft Edge* / *Mozilla Firefox*).
3. The platform will boot instantly with full WebGL, audio, and charting capabilities.

### Option 2: Local HTTP Server (Optional)
If you prefer running through a local development server:

```powershell
# Using Python 3 built-in HTTP server
python -m http.server 8080

# Or using npx serve (if Node.js is installed)
npx serve .
```
Then navigate to `http://localhost:8080` in your browser.

---

## 📁 File Structure

```
c:\Users\joshi\OneDrive\Desktop\nasa\
│
├── index.html                                        # Primary integrated application (346 KB)
├── Congen_ Astronaut Health Dashboard (2) (2).html   # Verified mirror deployment file
├── README.md                                         # Comprehensive technical documentation
│
└── src\                                              # Optional React / Vite component library
    ├── App.tsx                                       # React application entrypoint
    ├── components\
    │   ├── TelemetryHeader.tsx                       # React HUD navigation header
    │   └── SoftwareBuilderSection.tsx                # React spacecraft software configurator
    └── ...
```

---

## 🧪 Verification & Browser Compatibility

| Browser | Minimum Version | WebGL 1.0 / 2.0 | Web Audio API | CSS Backdrop Filter | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Google Chrome** | 90+ | Full Support | Full Support | Full Support | Verified Pass |
| **Microsoft Edge** | 90+ | Full Support | Full Support | Full Support | Verified Pass |
| **Mozilla Firefox** | 88+ | Full Support | Full Support | Full Support | Verified Pass |
| **Apple Safari** | 14+ | Full Support | Full Support | Full Support | Verified Pass |

---

## 👨‍🚀 Mission Roster

- **Harshita**: Commander & Flight Director
- **Bhavika**: Crew Medical Officer (CMO)
- **Samiyah**: Mission Specialist & Systems Operator
- **Amna**: Flight Engineer & ECLSS Specialist
- **Disha**: Payload Officer & Lead Researcher

---

## 📄 License

This project is licensed under the MIT License — see the [`LICENSE`](file:///c:/Users/joshi/OneDrive/Desktop/nasa/LICENSE) file for details. Built in accordance with NASA Human Research Program (HRP) open-source medical architecture guidelines.
