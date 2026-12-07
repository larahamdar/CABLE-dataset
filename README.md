# Thermal Datasets of Buried Three-Core HVAC Power Cables

This repository holds finite-element datasets of the **maximum steady-state cable temperature** as a function of **load current**, for buried three-core power cables. All data were produced with the same 2D coupled **magneto-thermal FE model** (Gmsh + GetDP / ONELAB). Starting from one **base case**, we made two controlled changes:

1. **Same geometry, different soil thermal conductivity.** Only the soil changes.
2. **Different cable geometry and operating conditions.** A different cable design, voltage, soil and ambient temperature.

The datasets are designed for **transfer learning**: a surrogate model is pre-trained on the base case and fine-tuned on the changed cases.

```
├── Base Case - dry soil/
├── Same Geometry Different Thermal Conductivity/
└── Different Cable Geometry and Operating Conditions/
```

Every CSV file has the same two columns:

| Column | Unit | Description |
|--------|------|-------------|
| `Current_A` | A | RMS load current per phase (balanced three-phase, 50 Hz) |
| `Max_Temperature_C` | °C | Maximum temperature in the cable cross-section |

---

## 1. Common model description

- 2D cross-section of a three-core cable. The cores sit in a **trefoil (equilateral triangle)** arrangement inside a common outer covering.
- Each core consists of a copper conductor, an inner semi-conductive screen, XLPE insulation, an outer semi-conductive screen, an aluminium (APL) sheath and a polyethylene sheath.
- Coupled analysis: an electromagnetic problem gives the Joule losses in the metallic parts of the cable, and a thermal problem uses those losses as heat sources.
- Linear magneto-thermal resolution, stranded conductors.
- The cable is buried in homogeneous soil. Forced convection is applied at the soil/air interface (wind speed 1.2 m/s).

### Material properties (same in all cases except soil κ)

| Material | σ (S/m) | κ (W/m·K) | ε_r | μ_r |
|----------|---------|-----------|-----|-----|
| Copper | 5.99 × 10⁷ | 400 | 1 | 1 |
| Aluminium | 3.77 × 10⁷ | 237 | 1 | 1 |
| Steel | 4.7 × 10⁶ | 50.2 | 1 | 4 |
| XLPE | 1 × 10⁻¹⁸ | 0.46 | 2.5 | 1 |
| Semi-conductor | 2 | 10 | 2.25 | 1 |
| Polyethylene | 1 × 10⁻¹⁸ | 0.46 | 2.25 | 1 |
| Soil | 28 | **case-dependent** | 1 | 1 |
| Air | — | 0.0255 | 1 | 1 |

---

## 2. Base case: 132 kV cable in dry soil

This is the initial reference cable. It is used as the **source domain** for pre-training.

### Geometry

| Layer (per core, inside → out) | Thickness | Diameter over layer |
|-------------------------------|-----------|---------------------|
| Copper conductor | — | 18.4 mm |
| Inner semi-conductor | 1.4 mm | 21.2 mm |
| XLPE insulation | 11.0 mm | 43.2 mm |
| Outer semi-conductor | 1.4 mm | 46.0 mm |
| Aluminium (APL) sheath | 2.0 mm | 50.0 mm |
| Polyethylene sheath | 1.0 mm | 52.0 mm |

| Common layers | Thickness |
|---------------|-----------|
| Steel wire armour | 4.0 mm |
| Steel pipe | 4.0 mm |
| Polyethylene outer covering | 1.0 mm |
| **Overall diameter** | **135 mm** |

### Operating conditions

| Parameter | Value |
|-----------|-------|
| Voltage | 132 kV |
| Soil thermal conductivity | **0.4 W/(m·K)** (dry soil) |
| Ambient temperature | 15 °C |
| Burial depths | 0.5, 1, 1.5, 2, 2.5, 3 m |
| Current sweep | 200 → 599 A, 1 A steps (400 points per depth) |

---

## 3. Same geometry, different soil thermal conductivity

**What changed compared with the base case:** only the soil thermal conductivity. The cable geometry, materials, voltage (132 kV) and ambient temperature (15 °C) are identical.

| Parameter | Base case | This case |
|-----------|-----------|-----------|
| Soil thermal conductivity | 0.4 W/(m·K) | **1.04 W/(m·K)** and **2.51 W/(m·K)** |
| Burial depths | 0.5 – 3 m | 0.5, 1, 1.5, 2, 2.5, 3 m |
| Current sweep | 200 → 599 A | 200 → 599 A |

- `parametric_results_<depth>m_burrial_depth`: κ_soil = 1.04 W/(m·K)
- `parametric_results_<depth>m_2.51_burrial_depth`: κ_soil = 2.51 W/(m·K)

A soil that conducts heat better removes heat from the cable faster, so temperatures are much lower.

---

## 4. Different cable geometry and operating conditions (33 kV cable)

**What changed compared with the base case:** the cable design itself, as well as the voltage, soil and ambient temperature.

### Geometry changes

| Layer | Base case (132 kV) | This case (33 kV) |
|-------|--------------------|-------------------|
| Conductor | 18.4 mm diameter | **20.6 mm** (300 mm² stranded Cu) |
| Inner semi-conductor | 1.4 mm | **1.0 mm** |
| XLPE insulation | 11.0 mm | **8.0 mm** |
| Outer semi-conductor | 1.4 mm | **1.0 mm** |
| Aluminium (APL) sheath | 2.0 mm | **1.0 mm** |
| Polyethylene sheath | 1.0 mm | 1.0 mm |
| Steel wire armour | 4.0 mm | **removed** |
| Steel pipe | 4.0 mm | **removed** |
| Polyethylene outer covering | 1.0 mm | 1.0 mm |

### Operating condition changes

| Parameter | Base case | This case |
|-----------|-----------|-----------|
| Voltage | 132 kV | **33 kV** |
| Soil thermal conductivity | 0.4 W/(m·K) | **1.2 W/(m·K)** |
| Ambient temperature | 15 °C | **20 °C** |
| Burial depths | 0.5 – 3 m | **1, 1.7, 2.6 m** |
| Current sweep | 200 → 599 A | **50 → 599 A**, 1 A steps |

---

## 5. Data and Code availability
The FEM-generated datasets used in this study are publicly available at [GitHub link].
The source code is not publicly released at this stage but the network architecture, training procedure, hyperparameters and evaluation protocol are fully described in Section II, enabling the results to be reproduced from the provided datasets.

## 6. Limitations

- 2D steady-state model: no longitudinal or transient effects, and no neighbouring cables.
- Homogeneous soil with constant thermal conductivity (no moisture migration).
- Temperatures above about 90 °C exceed the usual XLPE limit. They are kept to cover a wide range for surrogate training.

## 7. Citation
If you use this dataset in your research, please acknowledge the authors:

Lara Hamdar, Hatice Çalik, Ruth V. Sabariego, and Dirk Van Hertem
EnergyVille & KU Leuven.


## 8. License

This dataset is distributed under the Creative Commons Attribution 4.0 International (CC BY 4.0) licence.

https://creativecommons.org/licenses/by/4.0/

If you use or redistribute this dataset, please provide appropriate credit to the authors
