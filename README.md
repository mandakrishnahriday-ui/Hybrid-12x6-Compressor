# Hybrid 12:6 Compressor using Cascaded 4:2 Compressors

Full-custom schematic design, physical layout, Assura DRC/LVS verification, and Quantus RC parasitic extraction of a **hybrid 12:6 compressor** implemented in **180 nm CMOS (`gpdk180`)** at **1.8 V, 27 °C**.

> **Scope Note:** This project implements and physically verifies the **12:6 hybrid compressor sub-block** proposed by Thamizharasan & Parthipan (*Scientific Reports*, 2024) — **not** the full 4×4 binary multiplier.

---

## Key Highlights

- **Technology & Conditions:** `gpdk180` (180 nm CMOS), `VDD = 1.8 V`, `T = 27 °C`
- **Physical Verification (Assura):** `0` DRC violations, `0` net/device/pin/parameter mismatches (**LVS Match**) on all custom cells, all three 4:2 stages, and the top-level `compressor12_6` macro
- **Critical Pre-Layout Delay (`0.9 V` / 50% crossing):** `925.8 ps` (`Cin → S3`, rippling across two stages)
- **Parasitic Impact (Quantus RC, 100 ns `comp_test`):** Average power increased from **`31.39 µW`** (pre-layout) to **`46.24 µW`** (post-layout), a **`+47.3%`** rise due to layout RC parasitics
- **Full Report:** [`docs/hybrid_12_6_compressor_report.pdf`](docs/hybrid_12_6_compressor_report.pdf)

---

## Tools Used

- **Cadence Virtuoso 6.1.8** (Schematic Editor, Layout Suite XL, ADE L, Hierarchy Editor)
- **Spectre** (transient simulation, power & delay measurements)
- **Assura DRC / LVS** (physical design rule checking & schematic-to-layout verification)
- **Quantus QRC** (RC parasitic extraction to `av_extracted` view)

---

## Architecture Overview

The `compressor12_6` block (library `vsd1095`, attached to `gpdk180`) cascades **three distinct 4:2 compressor topologies** in series along the carry chain:

```text
Cin ──► design_1 (X1–X4) ──Carry1──► circuit2 (X5–X8) ──Carry2──► part3 (X9–X12) ──► cout
           │  │                          │  │                         │  │
           ▼  ▼                          ▼  ▼                         ▼  ▼
          S1  S2                        S3  S4                       S5  S6
        (Sum)(Cout)                   (Sum)(Cout)                  (Sum)(Cout)
```

- **Stage 1 (`design_1` — Design-1):** Inputs `x1–x4`, external `cin`; built with XOR gates, NAND gates, an inverter, and 2:1 multiplexers. Outputs `s1` (Sum), `s2` (Cout), and `Carry1`.
- **Stage 2 (`circuit2` — Design-2):** Inputs `x5–x8`, `Carry1` from Stage 1; gate-only realization using XOR/XNOR, NAND, OR, and inverter cells. Outputs `s3` (Sum), `s4` (Cout), and `Carry2`.
- **Stage 3 (`part3` — Design-3):** Inputs `x9–x12`, `Carry2` from Stage 2; multiplexer-based realization for the Cout, Sum, and Carry paths. Outputs `s5` (Sum), `s6` (Cout), and final `cout`.

Each 4:2 compressor stage satisfies:

$$X_1 + X_2 + X_3 + X_4 + C_{\text{in}} = \text{Sum} + 2 \times (\text{Carry} + C_{\text{out}})$$

- `Sum = X1 ⊕ X2 ⊕ X3 ⊕ X4 ⊕ Cin`
- `Cout = X1·X2 + X2·X3 + X1·X3` (majority function of `X1, X2, X3`)
- `Carry = (X1 ⊕ X2 ⊕ X3 ⊕ X4)·Cin + (X1 ⊕ X2 ⊕ X3 ⊕ X4)'·X4`

### Top-Level & Stage Schematics

![Top-level schematic of the 12:6 hybrid compressor](images/top_level_schematic.png)

| Stage 1 (`design_1`) | Stage 2 (`circuit2`) | Stage 3 (`part3`) |
| :---: | :---: | :---: |
| ![Design-1 gate-level schematic](images/design1_schematic.png) | ![Design-2 gate-level schematic](images/design2_schematic.png) | ![Design-3 gate-level schematic](images/design3_schematic.png) |

---

## Custom Standard Cells Built & Verified

Every gate used across the three compressor stages was designed as a dedicated schematic and layout cell in library `vsd1095` and individually verified with Assura:

| Standard Cell | Implementation Notes | Assura DRC | Assura LVS |
| :--- | :--- | :---: | :---: |
| **NAND** | 2 parallel PMOS, 2 series NMOS | Clean (0 errors) | Match |
| **NOR** | 2 series PMOS, 2 parallel NMOS | Clean (0 errors) | Match |
| **AND** | NAND followed by inverter | Clean (0 errors) | Match |
| **OR** | NOR followed by inverter | Clean (0 errors) | Match |
| **XOR** | Built from custom basic gates | Clean (0 errors) | Match |
| **XNOR** | Built from custom basic gates | Clean (0 errors) | Match |
| **2:1 MUX** | Built from custom basic gates | Clean (0 errors) | Match |

---

## Verification & Results

### 1. Physical Verification (Assura DRC / LVS)

Each stage layout was built in Layout Suite XL (PMOS devices in N-wells above NMOS devices, Metal1/Metal2 routing with vias) and assembled side by side to form `compressor12_6`.

| Cell | DRC Violations | Net Mismatch | Device Mismatch | Pin Mismatch | Param. Mismatch | LVS Status |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **`compressor12_6`** | **0** | **0** | **0** | **0** | **0** | **Match** |

| Design-1 Layout (`design_1`) | Complete 12:6 Layout (`compressor12_6`) |
| :---: | :---: |
| ![Design-1 layout](images/design1_layout.png) | ![Complete 12:6 compressor layout](images/compressor_12_6_layout.png) |

| Assura LVS Summary | Assura DRC Check |
| :---: | :---: |
| ![Assura LVS match summary](images/assura_lvs_match.png) | ![Assura DRC no errors found](images/assura_drc_clean.png) |

### 2. Pre-Layout Functional Simulation, Delay & Power

Design-1 was verified exhaustively across all 32 input combinations (`800 ns` transient run), and all three stages matched expected `Sum`, `Carry`, and `Cout` truth-table values.

![Exhaustive 32-combination transient response for Design-1](images/design1_exhaustive_waveform.png)

Four targeted input transitions were simulated on the top-level `compressor12_6` schematic in Spectre (`VDD = 1.8 V`, `27 °C`). Delays were measured between `0.9 V` (50%) crossings using the Virtuoso Calculator `delay()` function, and average power via `average(getData(":pwr" ?result "tran"))`:

| Case | Input Change | Measured Path | Delay | Avg. Power |
| :---: | :--- | :--- | :---: | :---: |
| **1** | `Cin` 0 → 1 | `Cin → S3` | **925.8 ps** | 2.863 µW |
| **1** | `Cin` 0 → 1 | `Cin → S1` | 449.3 ps | 2.863 µW |
| **2** | `Cin` 1 → 0 | `Cin → S1` | 385.7 ps | 2.817 µW |
| **3** | `X2` toggles | `X2 → S3` | 829.7 ps | 2.803 µW |
| **4** | `X12` toggles | `X12 → S5` | 472.9 ps | 1.062 µW |

- `Cin → S3` (**925.8 ps**) is the longest measured path because the transition ripples through both `design_1` and `circuit2`, whereas `Cin → S1` (`449.3 ps`) and `X12 → S5` (`472.9 ps`) traverse a single stage.
- Dynamic power tracks switching activity: only the final stage switches in Case 4 (`1.062 µW`), compared with ~`2.8 µW` when `Cin` or `X2` transitions propagate across earlier stages.

### 3. Parasitic Extraction & Pre- vs. Post-Layout Power

Quantus QRC extracted parasitic resistances and capacitances into the `av_extracted` view of `compressor12_6`. The `comp_test` testbench was simulated for `100 ns` at `27 °C` on both the schematic and the extracted config view (post-layout power evaluated for the `s3` case using `average(getData(":pwr"))`):

| Parameter | Pre-Layout (Schematic) | Post-Layout (`av_extracted`) | Change |
| :--- | :---: | :---: | :---: |
| **Average Power (100 ns)** | **31.39 µW** | **46.24 µW** | **+47.3%** |

| Quantus RC Extracted View (`av_extracted`) | Pre-Layout 12:6 Transient & Power |
| :---: | :---: |
| ![Quantus av_extracted view](images/av_extracted_view.png) | ![Pre-layout transient waveforms and instantaneous power](images/transient_waveforms.png) |

![ADE L average power comparison: pre-layout vs. post-layout](images/power_comparison.png)

---

## Repository Structure

```text
Hybrid-12x6-Compressor/
├── docs/
│   └── hybrid_12_6_compressor_report.pdf   # Full BECE303L project report
├── images/                                 # Curated Cadence schematics, layouts & waveforms
│   ├── top_level_schematic.png
│   ├── design1_schematic.png
│   ├── design2_schematic.png
│   ├── design3_schematic.png
│   ├── design1_exhaustive_waveform.png
│   ├── design1_layout.png
│   ├── compressor_12_6_layout.png
│   ├── assura_lvs_match.png
│   ├── assura_drc_clean.png
│   ├── av_extracted_view.png
│   ├── transient_waveforms.png
│   └── power_comparison.png
├── .gitignore
└── README.md
```

---

## Scope & Future Work

- **Not Captured in Course Window:** Post-layout RC-extracted propagation delays and exact total silicon layout area were not recorded during the course evaluation period.
- **Future Work:**
  - Measure post-layout critical-path delays (`Cin → S3`, `Cin → cout`, and per-stage paths) on the `av_extracted` view.
  - Record exact bounding-box silicon area for each 4:2 stage and the complete `compressor12_6` macro.
  - Integrate this 12:6 hybrid compressor into the full 4×4 hybrid compressor binary multiplier architecture and benchmark PPA (power, performance, area).

---

## Team & Attribution

**Vellore Institute of Technology (VIT)** — School of Electronics Engineering (SENSE)
Course: **VLSI System Design (BECE303L)** · Faculty Advisor: **Dr. S. Umadevi**

- **Krishna Hriday** (`24BVD1085`)
- **Rupaswathikaa S P** (`24BVD1095`)
- **Sirichandana** (`24BVD1114`)

### References

1. V. Thamizharasan and V. Parthipan, *"Design of efficient binary multiplier architecture using hybrid compressor with FPGA implementation,"* **Scientific Reports**, April 2024. DOI: [10.1038/s41598-024-58482-0](https://doi.org/10.1038/s41598-024-58482-0) *(copyrighted reference PDF intentionally excluded from this repository).*
2. Cadence Virtuoso 6.1.8, Assura, and Quantus QRC User Documentation.
