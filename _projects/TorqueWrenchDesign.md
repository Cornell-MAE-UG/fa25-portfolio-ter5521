---
layout: default
title: Torque Wrench Design
description: Torque wrench design for mechanics of materials class.
technologies: ANSYS, CAD, Material Mechanics
image: "/assets/images/ANSYScontour.png"
---
# Torque Wrench Design

---

## Project Overview

The objective of this project is to design a non-ratcheting, 3/8-inch drive horizontally indicating torque wrench rated for a fully reversed torque of **$T = \pm 600\text{ in-lbf}$** over **$10^5$ cycles**. Torque is transduced by bending deflection of the wrench shaft relative to an unloaded indicator bar, so maximizing load-point deflection improves sensitivity and readability while maintaining safety against yielding, crack growth, and fatigue.

### Design Requirements & Constraints

| Metric | Requirement |
| :--- | :--- |
| **Rated Torque ($T$)** | $\pm 600\text{ in-lbf}$ ($10^5$ cycles, $R = -1$) |
| **Load-Point Deflection ($\delta$)** | $\ge 1.00\text{ in}$ (maximize for higher sensitivity) |
| **Static Strength Safety Factor ($X_o$)** | $\ge 2.0$ (yield criterion for ductile material) |
| **Crack Growth Safety Factor ($X_K$)** | $\ge 2.0$ (assumed surface crack depth $a = 0.04\text{ in} / 1\text{ mm}$) |
| **Fatigue Safety Factor ($X_S$)** | $\ge 1.5$ ($10^5$ cycles, fully reversed) |
| **Economic & Environmental Goals** | Low cost, low weight, good machinability, recyclable, corrosion-resistant |

---

## 1 The Baseline Design

### 1.1 Results

#### 1. Hand Calculation Results (M42 Steel)

The provided baseline design uses **M42 Tool Steel** with a uniform rectangular cantilever geometry ($L = 16\text{ in}$, $h = 0.45\text{ in}$, $b = 0.50\text{ in}$) subjected to a lateral end force $F = M/L = 37.5\text{ lbf}$ ($M = 600\text{ in-lbf}$).

* **Key Material Properties (Granta EduPack):** $E = 32.0 \times 10^6\text{ psi}$, $\nu = 0.29$, $\sigma_u = 370\text{ ksi}$, $K_{Ic} = 15.0\text{ ksi}\sqrt{\text{in}}$, $S_f = 150\text{ ksi}$ ($10^5$ cycles, $R = -1$), $\rho = 0.29\text{ lb/in}^3$, Cost $= \$6.00/\text{lb}$.
* **Analytical Equations Used:**
  * Second moment of area: $I = \frac{bh^3}{12}$
  * Load-point deflection: $\delta = \frac{FL^3}{3EI}$
  * Maximum normal bending stress: $\sigma_{\max} = \frac{M(h/2)}{I}$
  * Stress intensity factor ($Y = 1.12$, $a = 0.04\text{ in}$): $K_I = Y\sigma_{\max}\sqrt{\pi a}$

| Metric | Target | Baseline Hand Calc (M42) | Status |
| :--- | :--- | :--- | :--- |
| **Load-Point Deflection ($\delta$)** | $\ge 1.00\text{ in}$ | 0.421 in | **FAIL** |
| **Max Normal Stress ($\sigma_{\max}$)** | — | 35.56 ksi | — |
| **Strength Safety Factor ($X_o$)** | $\ge 2.00$ | 10.4 | **PASS** |
| **Crack Growth Safety Factor ($X_K$)** | $\ge 2.00$ | 1.06 | **FAIL** |
| **Fatigue Safety Factor ($X_S$)** | $\ge 1.50$ | 4.22 | **PASS** |
| **Weight** | Minimize | 1.04 lb | — |
| **Material Cost** | Minimize | \$6.26 | — |
| **Recyclability / Corrosion / Machinability** | — | Yes / Acceptable (fresh water) / Average | — |

The baseline design fails two hard requirements: it is far too stiff to meet the minimum 1.00 in deflection (0.421 in), and its low fracture toughness ($K_{Ic} = 15.0\text{ ksi}\sqrt{\text{in}}$) leaves it with a crack-growth safety factor of only $X_K = 1.06$, well below the required 2.00.

#### 2. FEM Calculation Results (ANSYS)

The provided baseline CAD geometry was imported into **ANSYS Mechanical (Static Structural)** using **M42 Steel** material properties ($E = 32.0 \times 10^6\text{ psi}$, $\nu = 0.29$), a fixed support on the upper 0.40 in of the 3/8-inch square drive, and a lateral force of $F = 37.5\text{ lbf}$ applied at $L = 16.0\text{ in}$.

| Metric | Baseline Hand Calc | Baseline FEM (ANSYS) | % Difference |
| :--- | :--- | :--- | :--- |
| **Load-Point Deflection ($L = 16.0\text{ in}$)** | 0.421 in | `[INSERT FEM DEFLECTION] in` | `[INSERT %]` |
| **Max Normal Stress (anywhere)** | 35.56 ksi | `[INSERT FEM STRESS] ksi` | `[INSERT %]` |

---

### 1.2 Comparison Questions

#### 1. How do the FEM and hand-calculated maximum normal stresses compare? If they differ significantly, why?

The FEM maximum normal stress (`[INSERT FEM STRESS] ksi`) is **`[INSERT %]` `[higher/lower]`** than the hand-calculated value (35.56 ksi). Simple 1D Euler-Bernoulli beam theory ($\sigma = Mc/I$) assumes a uniform prismatic cantilever rigidly fixed at $x = 0$ and ignores 3D geometry transitions. In the 3D FEM model, local stress concentrations at the junction between the rectangular handle and the 3/8-inch drive head—as well as multiaxial bending-plus-torsion stresses near the drive and clamped boundary—cause the peak local stress to deviate from the idealized 1D bending estimate.

#### 2. How do the FEM and hand-calculated displacements compare? If they differ, why?

The FEM load-point deflection (`[INSERT FEM DEFLECTION] in`) is **`[INSERT %]` `[higher/lower]`** than the hand-calculated deflection (0.421 in). Because displacement integrates deformation over the full length of the beam rather than depending on a single local peak, the FEM and analytical results typically agree more closely for deflection than for peak stress. The remaining difference arises from 3D compliance neglected by Euler-Bernoulli beam theory—specifically torsional twist in the unclamped lower portion of the 3/8-inch square drive, local compliance at the drive-to-handle junction, and transverse shear deformation—offset slightly by the added stiffness of the wider drive head boss.

---

## 2 Your Design

### 2.1 Results

#### 1. CAD Model and Key Dimensions

The redesigned torque wrench was modeled in **Autodesk Fusion**. Guided by the uniform hand-calculation basis ($L = 18.0\text{ in}$, $h = 0.30\text{ in}$, $b = 0.90\text{ in}$), the 3D CAD geometry uses a **symmetrically tapered out-of-plane thickness** ($b$ tapering from 0.90 in near the drive head down to 0.50 in at the $L = 18.0\text{ in}$ load point, then staying constant across a 2.0 in grip extension to 20.0 in overall). Tapering $b$ reduces weight and offsets stiffening from the circular drive head boss, while generous fillets at the head-to-handle junction and square drive base keep stress concentrations low.

![Overall Torque Wrench CAD Geometry and Handle Dimensions]({{ "/assets/images/ZoomedoutCAD.png" | relative_url }}){: .project-img }
*Figure 1a: Overall CAD view of the redesigned torque wrench highlighting the shaft length ($L = 18.0\text{ in}$ load arm, 20.0 in overall), constant bending width ($h = 0.30\text{ in}$), and root thickness ($b = 0.90\text{ in}$, symmetrically tapered to 0.50 in at the grip).*

![Close-Up of 3/8-Inch Square Drive Head]({{ "/assets/images/CloseupCAD.png" | relative_url }}){: .project-img }
*Figure 1b: Close-up view of the circular drive head showing the 0.375 in × 0.375 in (3/8-inch) square drive dimensions, upper 0.40 in clamped region, and stress-relief fillets.*

---

#### 2. Material Selection and Mechanical Properties

The selected material is **Low Alloy Steel, AISI 6150 (Chrome-Vanadium spring steel), oil quenched & tempered at 425°C**, sourced from **Granta EduPack 2026 R1**.

**Material Justification:**
* Commercial beam-type torque wrenches commonly use Cr-V spring steels like AISI 6150 because they balance high yield and fatigue strength with strong fracture toughness at low raw material cost.
* Compared to the baseline M42 tool steel, AISI 6150 (425°C) increases fracture toughness ($K_{Ic}$) by **~2.6×** (39.6 vs. 15.0 ksi·in⁰·⁵) while cutting raw material cost by **~10×** (\$0.601/lb vs. \$6.00/lb).
* Granta Level 3 reports fatigue strength at **$10^7$ cycles** (74.1–85.7 ksi). Using this endurance-limit range directly for the $10^5$-cycle requirement adds a conservative safety margin on fatigue life.

| Property | Granta Range (AISI 6150, OQT 425°C) | Midpoint Used in Analysis |
| :--- | :--- | :--- |
| **Young's Modulus ($E$)** | 29.2 – 30.7 × 10⁶ psi | 29.95 × 10⁶ psi |
| **Poisson's Ratio ($\nu$)** | 0.285 – 0.295 | 0.290 |
| **Yield Strength ($\sigma_y$)** | 173 – 212 ksi | 192.5 ksi |
| **Tensile Strength ($\sigma_u$)** | 187 – 230 ksi | 208.5 ksi |
| **Fracture Toughness ($K_{Ic}$)** | 28.2 – 51.0 ksi·in⁰·⁵ *(est.)* | 39.6 ksi·in⁰·⁵ |
| **Fatigue Strength ($10^7$ cycles, $R = -1$)** | 74.1 – 85.7 ksi *(est.)* | 79.9 ksi |
| **Density ($\rho$)** | 0.282 – 0.285 lb/in³ | 0.2835 lb/in³ |
| **Price** | \$0.476 – \$0.726 / lb *(est.)* | \$0.601 / lb |

**First-Cut Hand Calculation Results — AISI 6150 Steel (OQT 425°C)**  
*(Uniform rectangular cantilever basis: $L = 18.0\text{ in}$, $h = 0.30\text{ in}$, $b = 0.90\text{ in}$, $M = 600\text{ in-lbf}$)*

| Category | Metric | Target | Hand Calc Value | Status |
| :--- | :--- | :--- | :--- | :--- |
| **Stress & Deflection** | Applied Force ($F$) | — | 33.33 lbf | — |
| | Load-Point Deflection ($\delta$) | $\ge 1.00\text{ in}$ | 1.068 in | **PASS** |
| | Max Normal Stress ($\sigma_{\max}$) | — | 44.44 ksi | — |
| | Torque Wrench Sensitivity | Maximize | 0.00178 in/(in-lbf) (0.178 in / 100 in-lbf) | — |
| **Safety Factors** | Strength ($X_o$) | $\ge 2.00$ | 4.33 | **PASS** |
| | Crack Growth ($X_K$) | $\ge 2.00$ | 2.24 | **PASS** |
| | Fatigue ($X_S$) | $\ge 1.50$ | 1.80 | **PASS** |
| **Economic & Environmental** | Weight (uniform bar) | Minimize | 1.38 lb | — |
| | Material Cost (uniform bar) | Minimize | \$0.83 | — |
| | Recyclability / Corrosion / Machinability | — | Yes / Acceptable (fresh water) / Average (37 sfm) | — |

---

#### 3. FEM Loads and Boundary Conditions

The CAD model was exported as a `.STEP` file and analyzed in **ANSYS Mechanical (Static Structural)** using U.S. Customary units and custom Engineering Data properties for AISI 6150 (OQT 425°C).

![ANSYS Loads and Boundary Conditions]({{ "/assets/images/ANSYSinputs.png" | relative_url }}){: .project-img }
*Figure 2: Static Structural fixed support and lateral load applied in ANSYS Mechanical.*

* **Fixed Support:** Applied to the four vertical faces and top face of the upper **0.40 in** of the 3/8-inch square drive (split in CAD).
* **Applied Load:** A lateral force of **$F = T / L = 600 / 18 = 33.33\text{ lbf}$** applied at the **$L = 18.0\text{ in}$** split edge/face, pushing perpendicular to the 0.30 in bending width.

---

#### 4. Maximum Normal Stress Contour Plot

![ANSYS Maximum Normal Stress Contour Plot]({{ "/assets/images/ANSYScontour.png" | relative_url }}){: .project-img }
*Figure 3: Normal stress contour plot under $T = 600\text{ in-lbf}$ ($F = 33.33\text{ lbf}$ at $L = 18.0\text{ in}$). Note that the maximum normal stress is reflected in the minimum here as the max normal stress is on the compressed side.*

---

#### 5. Summary of FEM Results

| Metric | Requirement | Hand Calc (Uniform Basis) | Final FEM (Tapered CAD) | Status |
| :--- | :--- | :--- | :--- | :--- |
| **Load-Point Deflection ($L = 18.0\text{ in}$)** | $\ge 1.00\text{ in}$ | 1.068 in | 1.192 in (1.1919 in) | **PASS** |
| **Max Normal Stress (anywhere)** | $\le 49.87\text{ ksi}$ *(for $X_K \ge 2$)* | 44.44 ksi | 43.03 ksi (43,026 psi) | **PASS** |

The final tapered design clears every mechanical requirement with comfortable margin: load-point deflection reaches **1.192 in** (exceeding the 1.00 in minimum by 19.2% and delivering a sensitivity of **0.199 in / 100 in-lbf**), while maximum normal stress stays at **43.03 ksi**—well below the 49.87 ksi crack-growth ceiling—yielding safety factors of **$X_o = 4.47$**, **$X_K = 2.32$**, and **$X_S = 1.86$**.

---

#### 6. Weight, Cost, and Environmental / Manufacturing Summary

| Factor | Final Design Value / Rating | Notes |
| :--- | :--- | :--- |
| **Weight** | 1.26 lb | Calculated from final CAD volume (4.4494 in³ × 0.2835 lb/in³); lighter than the 1.38 lb untapered bar |
| **Material Cost** | \$0.76 | Raw material cost at \$0.601/lb |
| **Recyclability** | **Yes** | Granta: Recycle ✓, Functional recycle ✓ |
| **Machinability** | **Average** (37 sfm) | Well suited to commercial drop forging followed by finish machining |
| **Corrosion Resistance (Fresh Water)** | **Acceptable** | In commercial production, a thin electroplated chrome or nickel coating would be added to prevent rust |

---

### 2.2 Reflection

#### 1. What other environmental, economic, safety or aesthetic factors would you consider in a design that you were going to manufacture and sell?

Moving from a first-cut beam to a commercial product introduces major manufacturing and economic drivers beyond raw steel cost, including drop-forging die tooling, controlled oil-quench-and-temper heat treatment, finish machining of the square drive, and assembling the pointer bar, calibrated scale plate, and pivoted grip. From a safety and usability standpoint, I would add a non-slip, ergonomically pivoted handle so hand force is consistently applied at the exact 18.0 in calibration point, verify that overload produces obvious ductile yielding rather than brittle fracture, and design the tool to comply with torque-instrument accuracy standards (such as ASME B107.300). Because AISI 6150 only has acceptable resistance to fresh water and would encounter oil, road salt, and solvents in a shop, a protective surface finish is necessary—which ties directly into environmental and aesthetic decisions, such as specifying lower-impact trivalent chrome or nickel plating over hexavalent chrome, designing for long service life and easy steel recycling, and pairing a clean polished finish with a high-contrast, wear-resistant engraved scale.

#### 2. What additional information, knowledge and skills would you need to acquire to fully design, cost and manufacture such a torque wrench?

Fully engineering the wrench for production would require deeper Design for Manufacturing (DFM) and GD&T knowledge—specifically forging draft angles and die geometry, CNC fixturing, tight tolerance stack-ups for the 3/8-inch square drive and spring-loaded detent ball, and ways to control warping or surface decarburization during heat treatment. On the analysis and validation side, I would need to learn nonlinear contact FEA (modeling real socket-to-drive contact instead of an idealized fixed boundary), fatigue knockdown factors for surface roughness and electroplating (including hydrogen embrittlement baking requirements for high-strength steels), and physical test methods to calibrate deflection against a certified torque transducer and verify $10^5$-cycle fatigue life. Finally, I would need cost-engineering skills to build a full bill of materials and unit-cost model covering tooling amortization, machining cycle times, heat-treat and plating vendor quotes, scrap rates, inspection, and packaging.

#### 3. Beyond Google searching and AI queries, and if your job depended on it, how would you go about acquiring the requisite knowledge and skills and where might you find needed information?

I would start with authoritative primary engineering sources: purchasing and reading the relevant standards (such as ASME B107.300 and ASTM fatigue/fracture testing standards), referencing *ASM Handbooks* for alloy-steel heat treatment and forging practices alongside *Machinery's Handbook* for tolerances and machining feeds, and requesting material certifications and process specs directly from steel suppliers and heat-treating houses. Just as importantly, I would talk directly with experienced practitioners—senior mechanical engineers, machinists, metallurgists, forging-house applications engineers, and metrology technicians—who catch real-world production and failure modes that rarely appear in textbooks. To ground that knowledge in hardware, I would tear down and benchmark commercial beam torque wrenches, build physical prototypes, and run shop and lab tests (hardness, calibration, and cyclic loading) while supplementing gaps through targeted professional training such as ASME, GD&T, or vendor-led FEA courses.

#### 4. As you consider the above questions, why do you think that lifelong learning is essential for engineers? How do you envision yourself approaching continuous learning throughout your career?

Even a relatively simple mechanical product like a beam torque wrench quickly moves beyond textbook stress and deflection equations into metallurgy, surface chemistry, forging processes, metrology, environmental regulations, and supply-chain economics. Because materials, manufacturing techniques, simulation software, and industry standards constantly evolve, an engineering degree provides the analytical foundation and problem-solving habits rather than a permanent set of answers. Throughout my career, I plan to approach continuous learning by pairing primary technical reading—standards, handbooks, and research literature—with hands-on design-build-test cycles and direct collaboration with mentors, machinists, and cross-functional specialists. Treating every new project as a chance to pick up a new manufacturing process, validation method, or software tool will keep my engineering judgment grounded and adaptable over time.