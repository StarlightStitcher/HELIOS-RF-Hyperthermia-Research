# Computational Study — 5.8 GHz RF Hyperthermia Investigation

## Objective

The computational portion of HELIOS investigated a 2 × 2 patch-array antenna design in the presence of a simplified biological-tissue phantom. The study examined antenna response and electromagnetic energy distribution in the modeled tissue.

## Tissue phantom

The model represented a simplified head using concentric spherical regions for:
- Skin
- Cortical bone
- Brain grey matter

Dielectric properties were assigned from a published tissue-property reference. This simplified geometry is useful for a controlled electromagnetic modeling exercise, but it does not represent the full anatomical complexity or variability of a human head.

## Simulation questions

The HFSS work examined:
- S11 response before and after introducing the tissue phantom;
- resonant behavior associated with dielectric loading;
- electric- and magnetic-field distributions;
- SAR distribution within the modeled tissue volume.

The tissue-loaded model showed a shift in S11 relative to the isolated array. The SAR visualization showed a nonuniform spatial distribution.

## Reported SAR visualization

The supplied SAR view shows a plotted maximum of approximately **24.5 W/kg**. This value is a simulation output. Its interpretation depends on the model geometry, dielectric properties, excitation, boundary conditions, mesh, and SAR averaging definition.

A plotted maximum by itself is not a clinical exposure assessment and does not establish whether a real-world treatment configuration would be safe or effective.

## Limitations

- The phantom is a simplified, layered spherical representation.
- Tissue dielectric properties are model inputs and may not capture biological variability.
- SAR is dependent on the simulation setup and averaging convention.
- Simulated fields and SAR are not physical temperature measurements.
- The computational 5.8 GHz study is distinct from the 2.35 GHz laboratory experiment documented separately.

## Source artifacts to add

- Original HFSS project
- Geometry and material-property definitions
- Excitation and boundary-condition settings
- Mesh and convergence information
- S11 and field exports
- SAR export with averaging definition and units
- MATLAB post-processing scripts, where applicable
