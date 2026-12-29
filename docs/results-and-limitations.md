# Results and Limitations

## Evidence categories

HELIOS includes computational and experimental evidence. They must remain clearly separated.

| Evidence type | Project material | What it supports |
|---|---|---|
| Electromagnetic simulation | HFSS antenna/tissue model | Predicted S11 and field/SAR behavior under modeled conditions |
| Experimental measurement | 2.35 GHz gel experiment | Temperature behavior observed in the stated laboratory setup |
| Post-processing | MATLAB analysis and plots | Visualization and interpretation of exported data |

## Computational findings

The 5.8 GHz tissue-loaded HFSS model showed a shift in S11 response relative to the isolated array. The supplied SAR visualization showed a nonuniform spatial distribution with a plotted maximum of approximately 24.5 W/kg.

This value is a simulation-specific output. It must not be treated as a standalone exposure or safety determination.

## Experimental findings

The separate 2.35 GHz experiment used skin-mimicking gel and two fiber-optic temperature probes. Under the reported low-gain conditions, the temperature traces did not show an increase; slight downward drift was observed.

This is a non-heating result under the tested conditions and is an important part of the project record.

## Important distinction

The 5.8 GHz HFSS model and 2.35 GHz gel experiment are separate investigations. The laboratory temperature result does not validate the computational model, and the computational SAR plot does not demonstrate measured heating.

## Claims intentionally not made

This repository does not claim:
- Clinical validation or therapeutic efficacy.
- Successful heating in the 2.35 GHz laboratory experiment.
- That the laboratory experiment validates the 5.8 GHz simulation.
- That a simulated SAR maximum alone establishes safe or unsafe human exposure.
- That simulated antenna performance is equivalent to measured performance.

## Additional documentation needed

Where available, add the original HFSS project, model settings, raw field/SAR exports, temperature data, RF operating conditions, and photographs. Preserve units, calibration details, and the provenance of each plot.
