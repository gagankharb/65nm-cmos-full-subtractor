# 65nm CMOS Full Subtractor

36-transistor, 9-NAND2 static CMOS Full Subtractor designed, sized, laid out, and verified in 65nm CMOS.

## Architecture & Transistor Sizing

The cell implements a 1-bit Full Subtractor using a uniform 9-gate, 2-input NAND (NAND2) static CMOS topology (36 transistors total):

- `DIFF = A ⊕ B ⊕ Bin`
- `BOUT = A'·B + (A ⊕ B)'·Bin`

Gate-level signal flow: `NAND1–NAND4` generate the intermediate propagate (`P = A ⊕ B`) and inverted generate (`G' = A + B'`) terms; `NAND5–NAND8` compute `DIFF = P ⊕ Bin`; `NAND9` combines `G'` and `N7 = P + Bin'` to produce `BOUT`.

![XCircuit 9-NAND2 Schematic](images/schematic.png)

Transistor widths were derived using Logical Effort under the following parameters:

- Fanout / electrical effort: `h = 4`
- Gate capacitance per unit width: `Cg = 1.5 fF/µm`
- Output load capacitances: `CL(Bout) = 8 fF`, `CL(Diff) = 5 fF`
- Equalized NAND2 pull-up and pull-down sizing: `Wp = Wn = 2u` (`u = 330 nm` for `NAND9`)

Final transistor widths:

- `NAND9` (`Bout` output stage): `660 nm`
- `NAND8` (`Diff` output stage): `410 nm`
- `NAND1–NAND7` (internal stages): `270 nm`

![Logical Effort Sizing Derivation](images/sizing.png)

## Functional Verification

Pre-layout functional verification was run in Eldo and inspected in EZwave (`fullsub_tb`) at `VDD = 1.0 V`. The transient stimulus sweeps all 8 input combinations of `(A, B, Bin)` in `5 ns` intervals across a `50 ns` simulation window (`0–50 ns`), confirming rail-to-rail switching and exact truth-table matching on `DIFF` and `BOUT`.

![EZwave 50 ns Transient Waveforms](images/waveforms.png)

## Custom Layout & Area Optimization

Two custom standard-cell layouts were drawn at a fixed 13-track cell height (`2.6 µm`). Layout V2 reduces cell width by 8 tracks and total area by 15% relative to Layout V1.

| Metric | Layout V1 (Unoptimized) | Layout V2 (Optimized) | Delta |
| :--- | :--- | :--- | :--- |
| Cell Height | `2.6 µm` | `2.6 µm` | `0` |
| Cell Width | `9.84 µm` | `8.375 µm` | `-1.465 µm` |
| Track Count | `13 × 50` tracks | `13 × 42` tracks | `-8` tracks |
| Total Area | `~25.60 µm²` | `~21.78 µm²` | `-15%` |

V2 optimization techniques:

- Shared N-well across PMOS devices
- Shared diffusion across adjacent transistors
- Compact Metal1 and Poly routing with minimal short Metal2 jumpers

![Layout V1 (Unoptimized)](images/layout_v1.png)

![Layout V2 (Optimized)](images/layout_v2.png)

## Physical Verification (Calibre DRC & LVS)

Layout V2 (`fullsub3`) passed sign-off physical verification in Mentor Graphics Calibre RVE (`v2013.1_34.21`):

- **DRC:** Clean — `0` violations across `1,583` checks (`fullsub3.drc.results`).
- **LVS:** Clean — layout cell `fullsub3` matches schematic cell `fullsub` (`23` nets, `36` instances, `7` ports).

![Calibre DRC Clean Report](images/drc_clean.png)

![Calibre LVS Clean Report](images/lvs_clean.png)

## PVT Corner & Monte Carlo Analysis

Pre-layout and post-layout parasitic-extracted (PEX) timing and dynamic power were characterized across Fast-Fast (`FF`), Typical-Typical (`TT`), and Slow-Slow (`SS`) corners:

| Parameter | Pre-Layout FF (`1.32 V, -40°C`) | Pre-Layout TT (`1.0 V, 25°C`) | Pre-Layout SS (`0.8 V, 125°C`) | Post-Layout (PEX) FF (`1.32 V, -40°C`) | Post-Layout (PEX) TT (`1.0 V, 25°C`) | Post-Layout (PEX) SS (`0.8 V, 125°C`) |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `T_PLH` | `104.1 ps` | `236.7 ps` | `586.7 ps` | `129.3 ps` | `293.1 ps` | `716.0 ps` |
| `T_PHL` | `132.2 ps` | `311.7 ps` | `799.4 ps` | `164.5 ps` | `383.8 ps` | `968.9 ps` |
| `T_pd` | `118.1 ps` | `274.2 ps` | `693.1 ps` | `146.9 ps` | `338.4 ps` | `842.5 ps` |
| Dynamic Power | `4.16 µW` | `2.33 µW` | `1.52 µW` | `4.77 µW` | `2.67 µW` | `1.75 µW` |

- **Worst-case propagation delay (`SS`):** `693.1 ps` (pre-layout) → `842.5 ps` (post-layout PEX).
- **Best-case contamination delay (`FF`):** `118.1 ps` (pre-layout) → `146.9 ps` (post-layout PEX).

Monte Carlo probability density functions (PDFs) were generated in EZwave for post-layout delay (`T_PLH`, `T_PHL`, `T_pd`) and dynamic power (`P_dynamic`):

![Monte Carlo PDF — Tplh, Tphl, and Tpd](images/mc_delay.png)

![Monte Carlo PDF — Dynamic Power](images/mc_power.png)

## Documentation & NDA Notice

- [End-Semester Presentation (`DVD_P2_11.pdf`)](docs/DVD_P2_11.pdf)
- [Mid-Semester Presentation (`DVD_P1_Group_11.pdf`)](docs/DVD_P1_Group_11.pdf)

*Note: Raw Cadence Virtuoso OA databases, 65nm foundry PDK files, and model cards are omitted in compliance with university and foundry NDAs.*
