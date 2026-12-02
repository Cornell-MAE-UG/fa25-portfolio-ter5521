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

The objective of this project is to design a non-ratcheting, 3/8-inch drive horizontally indicating torque wrench rated for a fully reversed torque of **$T = \pm 600\text{ in-lbf}$** over **$10^5$ cycles**. 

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

The baseline design uses **M42 Tool Steel** with a uniform rectangular cantilever geometry ($L = 16\text{ in}$, $h = 0.45\text{ in}$, $b = 0.50\text{ in}$) subjected to a lateral end force $F = M/L = 37.5\text{ lbf}$ ($M = 600\text{ in-lbf}$).

* **Key Material Properties (Granta EduPack):** $E = 32.0 \times 10^6\text{ psi}$, $\nu = 0.29$, $\sigma_u = 370\text{ ksi}$, $K_{Ic} = 15.0\text{ ksi}\sqrt{\text{in}}$, $S_f = 150\text{ ksi}$ ($10^5$ cycles, $R = -1$), $\rho = 0.29\text{ lb/in}^3$, Cost = 6.00 USD/lb.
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
| **Material Cost** | Minimize | 6.26 USD | — |
| **Recyclability / Corrosion / Machinability** | — | Yes / Acceptable (fresh water) / Average | — |

This design fails two requirements: it is far too stiff to meet the minimum 1.00 in deflection (0.421 in), and its low fracture toughness ($K_{Ic} = 15.0\text{ ksi}\sqrt{\text{in}}$) leaves it with a crack-growth safety factor of only $X_K = 1.06$, well below the required 2.00.

#### 2. FEM Calculation Results (ANSYS)

To run the baseline FEM, I imported the provided CAD geometry into **ANSYS Mechanical (Static Structural)** and assigned **M42 Steel** material properties ($E = 32.0 \times 10^6\text{ psi}$, $\nu = 0.29$). I applied zero-displacement constraints on the upper 0.40 in of the 3/8-inch square drive and a lateral force of $F = 37.5\text{ lbf}$ at $L = 16.0\text{ in}$.

| Metric | Baseline Hand Calc | Baseline FEM (ANSYS) | % Difference |
| :--- | :--- | :--- | :--- |
| **Load-Point Deflection ($L = 16.0\text{ in}$)** | 0.421 in | 0.515 in (0.5146 in) | +22.1% |
| **Max Normal Stress (anywhere)** | 35.56 ksi | 84.66 ksi (-84,661 psi) | +138.1% |

---

### 1.2 Comparison Questions

#### 1. How do the FEM and hand-calculated maximum normal stresses compare? If they differ significantly, why?

The FEM maximum normal stress magnitude (84.66 ksi, occurring at -84,661 psi on the compressive side—with +75.32 ksi on the tensile side—and reversing to tension under $\pm 600\text{ in-lbf}$ loading) is **138.1% higher** (2.38×) than the hand-calculated bending stress (35.56 ksi). 1D Euler-Bernoulli beam theory ($\sigma = Mc/I$) assumes a uniform prismatic cantilever and ignores local 3D geometry transitions. In the baseline CAD model, the 3/8-inch square drive meets the flat handle at a **sharp 90° re-entrant corner with no fillet**, creating a severe geometric stress concentration (theoretically a stress singularity in linear elasticity, where peak stress climbs further with mesh refinement). Multiaxial bending-plus-torsion stresses at the drive-to-handle junction further amplify this localized peak compared to pure 1D bending—which is the main reason I added fillets to the drive-to-handle junction in my own design.

#### 2. How do the FEM and hand-calculated displacements compare? If they differ, why?

The FEM load-point deflection (0.515 in) is **22.1% higher** than the hand-calculated deflection (0.421 in). Because deflection integrates strain over the entire length of the wrench rather than depending on a single sharp-corner peak, the FEM and analytical displacements agree much more closely than the peak stresses. The extra 0.093 in of deflection comes from 3D compliance neglected by the idealized rigidly clamped cantilever model—primarily **torsional twist in the unclamped lower portion of the 3/8-inch square drive** (which rotates the entire 16.0 in handle like a lever arm), along with local elastic deformation at the drive-to-handle junction and transverse shear deformation in the beam.

---

## 2 My Design

### 2.1 Results

#### 1. CAD Model and Key Dimensions

I modeled my redesigned torque wrench in **Autodesk Fusion**. Starting from my uniform hand-calculation dimensions ($L = 18.0\text{ in}$, $h = 0.30\text{ in}$, $b = 0.90\text{ in}$), I gave the shaft a **symmetrically tapered out-of-plane thickness** ($b$ tapering from 0.90 in near the drive head down to 0.50 in at the $L = 18.0\text{ in}$ load point, then staying constant across a 2.0 in grip extension to 20.0 in overall). I added the taper to cut weight and offset the extra stiffness from the circular drive head, and I put fillets at the head-to-handle junction and square drive base to avoid the sharp-corner stress spike I saw in the baseline model.

![Overall Torque Wrench CAD Geometry and Handle Dimensions]({{ "/assets/images/ZoomedoutCAD.png" | relative_url }}){: .project-img }
*Figure 1a: Overall CAD view of the redesigned torque wrench highlighting the shaft length ($L = 18.0\text{ in}$ load arm, 20.0 in overall), constant bending width ($h = 0.30\text{ in}$), and root thickness ($b = 0.90\text{ in}$, symmetrically tapered to 0.50 in at the grip).*

![Close-Up of 3/8-Inch Square Drive Head]({{ "/assets/images/CloseupCAD.png" | relative_url }}){: .project-img }
*Figure 1b: Close-up view of the circular drive head showing the 0.375 in × 0.375 in (3/8-inch) square drive dimensions, upper 0.40 in clamped region, and stress-relief fillets.*

---

#### 2. Material Selection and Mechanical Properties

For my design, I chose **Low Alloy Steel, AISI 6150 (Chrome-Vanadium spring steel), oil quenched & tempered at 425°C**, pulling the property data from **Granta EduPack 2026 R1**.

**Material Justification:**
* Commercial beam-type torque wrenches commonly use Cr-V spring steels like AISI 6150 because they balance high yield and fatigue strength with strong fracture toughness at low raw material cost.
* Compared to the baseline M42 tool steel, AISI 6150 (425°C) increases fracture toughness ($K_{Ic}$) by **~2.6×** (39.6 vs. 15.0 ksi·in⁰·⁵) while cutting raw material cost by **~10×** (0.601 vs. 6.00 USD/lb).

| Property | Granta Range (AISI 6150, OQT 425°C) | Midpoint Used in Analysis |
| :--- | :--- | :--- |
| **Young's Modulus ($E$)** | 29.2 – 30.7 × 10⁶ psi | 29.95 × 10⁶ psi |
| **Poisson's Ratio ($\nu$)** | 0.285 – 0.295 | 0.290 |
| **Yield Strength ($\sigma_y$)** | 173 – 212 ksi | 192.5 ksi |
| **Tensile Strength ($\sigma_u$)** | 187 – 230 ksi | 208.5 ksi |
| **Fracture Toughness ($K_{Ic}$)** | 28.2 – 51.0 ksi·in⁰·⁵ *(est.)* | 39.6 ksi·in⁰·⁵ |
| **Fatigue Strength ($10^5$ cycles, $R = -1$)** | 85 – 130 ksi *(Granta $S\text{–}N$ curve)* | 107.5 ksi |
| **Density ($\rho$)** | 0.282 – 0.285 lb/in³ | 0.2835 lb/in³ |
| **Price** | 0.476 – 0.726 USD/lb *(est.)* | 0.601 USD/lb |

**First-Cut Hand Calculation Results — AISI 6150 Steel (OQT 425°C)**  
First, I reused my MATLAB script from the baseline model to test AISI 6150 and tweak the dimensions until all of the requirements were met. *(Uniform rectangular cantilever basis: $L = 18.0\text{ in}$, $h = 0.30\text{ in}$, $b = 0.90\text{ in}$, $M = 600\text{ in-lbf}$)*

| Category | Metric | Target | Hand Calc Value | Status |
| :--- | :--- | :--- | :--- | :--- |
| **Stress & Deflection** | Applied Force ($F$) | — | 33.33 lbf | — |
| | Load-Point Deflection ($\delta$) | $\ge 1.00\text{ in}$ | 1.068 in | **PASS** |
| | Max Normal Stress ($\sigma_{\max}$) | — | 44.44 ksi | — |
| | Torque Wrench Sensitivity | Maximize | 0.00178 in/(in-lbf) (0.178 in / 100 in-lbf) | — |
| **Safety Factors** | Strength ($X_o$) | $\ge 2.00$ | 4.33 | **PASS** |
| | Crack Growth ($X_K$) | $\ge 2.00$ | 2.24 | **PASS** |
| | Fatigue ($X_S$) | $\ge 1.50$ | 2.42 | **PASS** |
| **Economic & Environmental** | Weight (uniform bar) | Minimize | 1.38 lb | — |
| | Material Cost (uniform bar) | Minimize | 0.83 USD | — |
| | Recyclability / Corrosion / Machinability | — | Yes / Acceptable (fresh water) / Average (37 sfm) | — |

---

#### 3. FEM Loads and Boundary Conditions

I exported my Fusion CAD model as a `.STEP` file and brought it into **ANSYS Mechanical (Static Structural)** using U.S. Customary units and custom Engineering Data properties for AISI 6150 (OQT 425°C).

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

Overall, my final tapered design clears every mechanical requirement with solid margin: I got **1.192 in** of deflection at the load point (beating the 1.00 in minimum by 19.2% with a sensitivity of **0.199 in / 100 in-lbf**), while keeping the max normal stress down to **43.03 ksi**—well below the 49.87 ksi crack-growth limit—for final safety factors of **$X_o = 4.47$**, **$X_K = 2.32$**, and **$X_S = 2.50$**.

---

#### 6. Weight, Cost, and Environmental / Manufacturing Summary

| Factor | Final Design Value / Rating | Notes |
| :--- | :--- | :--- |
| **Weight** | 1.26 lb | Calculated from final CAD volume (4.4494 in³ × 0.2835 lb/in³); lighter than the 1.38 lb untapered bar |
| **Material Cost** | 0.76 USD | Raw material cost at 0.601 USD/lb |
| **Recyclability** | **Yes** | Granta: Recycle ✓, Functional recycle ✓ |
| **Machinability** | **Average** (37 sfm) | Typical for medium-carbon alloy steels; straightforward to machine with standard tooling |
| **Corrosion Resistance (Fresh Water)** | **Acceptable** | In commercial production, a thin electroplated chrome or nickel coating would be added to prevent rust |

---

### 2.2 Reflection

#### 1. What other environmental, economic, safety or aesthetic factors would you consider in a design that you were going to manufacture and sell?

If I were actually going to manufacture and sell this wrench, I would need to consider much more than I did in this analysis. One big factor would be cost. I would have to factor in the cost of shaping and machining the metal, heat treating it to get the AISI 6150 strength, and adding the indicator bar, scale plate, and grip. For safety and usability, the wrench would need a comfortable ergonomic handle so the user naturally pulls at the 18 in mark and doesn't slip under load, along with a design that visibly bends before breaking if someone overloads it. Since AISI 6150 only has acceptable resistance to fresh water, it would also need a rust-resistant coating for real shop conditions, ideally using a process that isn't harmful to the environment and still allows the steel to be recycled. Aesthetically, a clean metal finish with a clear, easy to read scale would make the tool feel reliable and easier to use accurately.

#### 2. What additional information, knowledge and skills would you need to acquire to fully design, cost and manufacture such a torque wrench?

To take this from a basic CAD and ANSYS model to a real product, I would need to learn a lot more about manufacturing processes and tolerances. Specifically, I would need to figure out the most practical way to mass-produce the tapered shape and how tightly the 3/8-inch square drive needs to be dimensioned so sockets fit cleanly without wobbling. On the analysis and testing side, I would need to learn how to model real contact between the drive and a socket instead of using a simplified fixed support, understand how surface finish or coatings affect fatigue life, and learn how to physically test and calibrate prototypes so the scale reads accurately. Finally, I would need to learn how to estimate full production costs, including tooling, labor, vendor quotes, quality checks, and packaging.

#### 3. Beyond Google searching and AI queries, and if your job depended on it, how would you go about acquiring the requisite knowledge and skills and where might you find needed information?

If my job depended on figuring this out, I would start by talking to people who already have hands-on experience with it, like senior engineers, since they know practical limits and common mistakes that don't always show up online. I would also go to primary engineering references like textbooks, manufacturing handbooks, industry standards for torque tools, and material data sheets directly from steel suppliers. Beyond reading and asking experts, I would learn by working with real hardware: buying a few commercial beam torque wrenches to inspect and measure, building prototypes in a shop, and running physical tests to compare real deflection and strength against my calculations. 

#### 4. As you consider the above questions, why do you think that lifelong learning is essential for engineers? How do you envision yourself approaching continuous learning throughout your career?

Even a straightforward tool like a beam torque wrench shows that textbook stress and deflection equations are only one small piece of engineering. Turning an analysis into a real product brings in manufacturing, materials processing, testing, cost, and safety requirements that you can't all learn in school. Because materials, manufacturing methods, and engineering software keep evolving (especially with AI these days!), an engineering degree mainly builds the foundation and teaches you how to figure out new problems rather than giving you every answer upfront. Throughout my career, I plan to approach continuous learning by staying curious on every project and exercising that curiosity through asking questions of more experienced engineers and machinists, digging into handbooks and standards when I run into something unfamiliar, and learning through hands-on prototyping and testing.