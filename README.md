<div align="center">

![HELIOS project banner](assets/helios-banner.png)

# HELIOS — RF Hyperthermia Research

**Computational and experimental investigation of RF interactions with biological tissue.**

</div>

HELIOS documents an academic research project exploring radio-frequency (RF) hyperthermia through electromagnetic simulation and a separate laboratory temperature experiment. The work combines antenna-array modeling, a simplified biological-tissue phantom, specific absorption rate (SAR) visualization, and experimental measurements in skin-mimicking gel.

The project contains two related but distinct investigations:

1. **5.8 GHz computational study:** HFSS modeling of a 2 × 2 patch-array antenna and a simplified layered head phantom.
2. **2.35 GHz laboratory study:** an RF chamber experiment using skin-mimicking gel and fiber-optic temperature probes.

These studies must not be conflated: the 2.35 GHz temperature experiment did not validate heating predicted by the 5.8 GHz simulation.

## Research overview

### 01 · Electromagnetic tissue modeling — 5.8 GHz

A 2 × 2 patch-array model was investigated with a simplified spherical tissue phantom representing:
- Skin
- Cortical bone
- Brain grey matter

Dielectric properties were assigned using a published tissue-property reference. HFSS was used to examine antenna matching, field distributions, and SAR in the modeled tissue.

The supplied SAR visualization reports a maximum of approximately **24.5 W/kg**. This is a simulation output tied to the model assumptions and setup—not a clinical exposure assessment, safety determination, or evidence of therapeutic efficacy.

### 02 · Experimental temperature investigation — 2.35 GHz

A separate laboratory experiment used:
- Skin-mimicking gel
- An RF chamber
- A 2.35 GHz antenna setup
- Two fiber-optic temperature probes positioned at different depths

Under the low-gain conditions described in the project report, the temperature traces did not show an increase. This negative result is retained as part of the experimental record and is not presented as successful heating validation.

## Methods and tools

| Area | Method / tool |
|---|---|
| Antenna-array modeling | Ansys HFSS |
| Tissue representation | Simplified layered spherical phantom |
| Electromagnetic evaluation | S-parameters, field distributions, SAR |
| Laboratory investigation | RF chamber and skin-mimicking gel |
| Temperature measurement | Fiber-optic temperature probes |
| Data analysis and visualization | MATLAB |

## Results and interpretation

- The tissue-loaded HFSS model showed a shift in S11 response relative to the isolated array.
- The SAR visualization showed a spatially nonuniform distribution, with a plotted maximum of approximately 24.5 W/kg.
- The separate 2.35 GHz gel experiment showed no measurable temperature increase under the reported low-gain conditions.
- The simulation and laboratory experiment used different frequencies and different configurations; one does not validate the other.

## Scope and limitations

HELIOS is an academic engineering investigation, not a clinically validated hyperthermia treatment system.

This repository does not claim:
- Demonstrated therapeutic heating or clinical efficacy.
- That the 2.35 GHz experiment validates the 5.8 GHz simulation.
- That a simulated SAR maximum alone establishes safe or unsafe human exposure.
- That simulated electromagnetic performance is equivalent to measured physical performance.

SAR interpretation depends on geometry, dielectric properties, excitation, boundary conditions, mesh, and averaging method. Any future discussion of exposure or safety must include the relevant simulation and measurement conditions.

## Repository organization

```text
HELIOS-RF-Hyperthermia-Research/
├── README.md
├── docs/
│   ├── computational-study.md
│   ├── experimental-study.md
│   └── results-and-limitations.md
├── assets/
│   ├── README.md
│   └── helios-banner.png
└── data/
    └── README.md
```

## Archive status

The HELIOS documentation archive is complete for the source materials currently available. It includes separate computational and experimental study notes, an evidence and limitations summary, and guidance for future source-data additions. Original simulation projects and raw experimental data were not supplied in a form that could be added to this repository; their absence is recorded rather than filled with generated substitutes. The project banner is included in `assets/helios-banner.png`.

## Project provenance

This documentation is based on the course materials and working files associated with:
- *HW 5: 5.8 GHz Probe Fed Patch Antenna Array*
- *HW 6: Hyperthermia Measurements*
- MATLAB antenna-calculation and Ansys field-plotting scripts
- HFSS field plots and model visualizations reproduced in the supplied reports

The supplied reports and documentation form the current portfolio archive. The original HFSS project files, raw SAR/field exports, raw temperature CSVs, and complete MATLAB source set were not included in the available materials. They have not been reconstructed. Figures and derived plots should be labeled according to whether they are simulated, measured, or post-processed.

---

**HELIOS** · Biomedical Electromagnetics · RF Hyperthermia · Tissue Modeling · SAR Analysis
