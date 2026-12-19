# Parallel Plate Capacitor & Dielectric Mediums Lab

An interactive, educational single-page web application designed for physics educators, students, and electrical engineering learners. It demonstrates the electrostatic behavior of parallel plate capacitors, the microscopic and macroscopic impact of inserting dielectric mediums, and the distinction between series and parallel circuit configurations.

---

## ⚡ Features Overview

### 1. Top Navigation & Circuit Topology Toggle
- **Series Combination (`C_eq = C/2`)**:
  - Capacitors connected end-to-end in a single loop.
  - Same charge $Q$ accumulates on each capacitor ($Q_1 = Q_2 = Q_{\text{total}}$).
  - Terminal voltage divides across each capacitor ($V_{\text{total}} = V_1 + V_2$).
  - Total equivalent capacitance is halved: $C_{eq} = \frac{C}{2}$.
- **Parallel Combination (`C_eq = 2C`)**:
  - Capacitors connected across shared branch nodes directly to the DC voltage source.
  - Same potential difference $V$ across each capacitor ($V_1 = V_2 = V_{\text{battery}}$).
  - Charges add up ($Q_{\text{total}} = Q_1 + Q_2$).
  - Total equivalent capacitance is doubled: $C_{eq} = 2C$.
- **4× Ratio Insight**:
  $$\frac{C_{\text{parallel}}}{C_{\text{series}}} = \frac{2C}{C/2} = 4.0\times$$

### 2. Dynamic 2D Circuit Diagram
- **Vector-rendered SVG Circuit**: High-contrast, clean 2D schematic featuring:
  - DC Battery source ($12\text{V}$ default with adjustable voltage).
  - Knife switch (toggleable between closed active and open isolated states).
  - Large parallel plates with clear physical gap ($d = 1.0\text{ mm}$).
  - Surface charges marked in red ($+Q$) and blue ($-Q$).
  - Animated dielectric medium slab sliding into the inter-plate space.
  - Molecular dipoles ($\ominus \oplus$) illustrating polarization opposing the external electric field.
  - Electric field lines ($\vec{E}$) indicating the reduced internal field $E = E_0 / \varepsilon_r$.
  - Animated yellow current flow tracers along conducting wires when closed.

### 3. Dielectric Medium Controls
A grid of 10 selectable buttons plus an accessible dropdown selector. Each material displays its **Relative Permittivity ($\varepsilon_r$) prominently in bold**:

| # | Dielectric Material | Relative Permittivity ($\varepsilon_r$) | Physical Classification |
|---|---------------------|-----------------------------------------|--------------------------|
| 1 | **Vacuum** | **$\varepsilon_r = 1$** | Standard Reference Base |
| 2 | **Air** | **$\varepsilon_r = 1.0006$** | Dry Atmospheric Gas |
| 3 | **Paraffined Paper** | **$\varepsilon_r = 2$** | Waxed Solid Dielectric |
| 4 | **Teflon** | **$\varepsilon_r = 2.1$** | Non-polar Fluoropolymer |
| 5 | **Benzene** | **$\varepsilon_r = 2.284$** | Aromatic Hydrocarbon Liquid |
| 6 | **Rubber** | **$\varepsilon_r = 2.94$** | Vulcanized Elastomer |
| 7 | **Plexiglas** | **$\varepsilon_r = 3.40$** | Transparent Acrylic (PMMA) |
| 8 | **Glass** | **$\varepsilon_r = 7.0$** | Inorganic Silicate Glass |
| 9 | **Germanium** | **$\varepsilon_r = 16$** | Covalent Semiconductor |
| 10 | **Distilled Water** | **$\varepsilon_r = 78.5$** | High-Dipole Polar Liquid |

### 4. Real-Time Calculations & Live Results Panel
- **Dynamic Text Highlight Banner**:
  > *"Inserting [Material Name] increases the base capacitance by [εᵣ] times!"*
- **Base Physical Constants**:
  - Area $A = 0.02\text{ m}^2$ ($200\text{ cm}^2$)
  - Distance $d = 0.001\text{ m}$ ($1.0\text{ mm}$)
  - Free Space Permittivity $\varepsilon_0 = 8.8541878 \times 10^{-12}\text{ F/m}$
  - Base Vacuum Capacitance $C_0 = \frac{A \cdot \varepsilon_0}{d} \approx 177.08\text{ pF}$
- **Calculations Displayed**:
  - Single Capacitor Capacitance $C = \frac{A \cdot \varepsilon_0 \cdot \varepsilon_r}{d}$ in Picofarads ($\text{pF}$), Nanofarads ($\text{nF}$), and scientific notation ($\text{F}$).
  - Total Equivalent Capacitance $C_{eq}$ based on selected topology.
  - Stored Charge $Q = C_{eq} \times V$ in Nanocoulombs ($\text{nC}$).
  - Stored Electrostatic Energy $U = \frac{1}{2} C_{eq} V^2$ in Nanojoules ($\text{nJ}$).
  - Step-by-step substitution box with real-time numeric derivations.

### 5. Styling
- Modern, clean academic design system using Tailwind CSS.
- Academic deep blue (`#0B2545`, `#133E87`, `#1D4ED8`) and clean white contrast palette.
- Smooth transitions for dielectric insertion, switch actuation, and card selections.

---

## 🚀 How to Run

1. Simply open `index.html` in any modern web browser (Google Chrome, Microsoft Edge, Mozilla Firefox, Safari).
2. Alternatively, run a lightweight local server:
   ```bash
   # Using Python
   python -m http.server 8080

   # Or using Node.js / npx
   npx serve .
   ```
   Then open `http://localhost:8080` in your browser.
