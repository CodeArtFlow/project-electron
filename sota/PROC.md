# Process — state of the art

Topic code `PROC`. Last reviewed 2026-12-05.

> Derived from the claim ledger. Every statement traces to a claim; nothing here is composed freehand.

## Current position

### current

- **1400 mA** — The ion source current during the film deposition was 1.4 A.
  - `CLM-PROC-0077` · material Ta₂O₅, chamber_temperature 160 °C, acceleration_voltage 250 V · grade B · credibility unknown · measured · as of 2026-11-19
  - sources: SRC-00402
  - ⚙ automated extraction (gemini-3.6-flash; 5 quote(s) verified verbatim against the paper)

### energy

- **1.45798e-05 fJ** — The root-mean-square deviation of the formation free energy per formula unit for fluorides is reduced to 0.091 eV.
  - `CLM-PROC-0031` · error_metric root-mean-square deviation per formula unit · grade B · credibility unknown · simulated · as of 2026-10-13
  - sources: SRC-00137
  - ⚙ automated extraction (gemini-3.6-flash; 4 quote(s) verified verbatim against the paper)

### energy advantage ratio

- **≈73 ×** — VP-DDBM predicts phase and concentration evolution approximately 73x faster than the phase-field solver.
  - `CLM-PROC-0058` · surrogate_model VP-DDBM, baseline_model phase-field solver · grade B · credibility unknown · simulated · as of 2026-11-03
  - sources: SRC-00293
  - ⚙ automated extraction (gemini-3.6-flash; 4 quote(s) verified verbatim against the paper)
- **≈417 ×** — Deterministic U-Net achieves a wall-clock speedup of approximately 417x over the phase-field solver.
  - `CLM-PROC-0062` · surrogate_model deterministic U-Net · grade B · credibility unknown · simulated · as of 2026-11-03
  - sources: SRC-00293
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)

### frequency

- **7.9 GHz** — The two-channel holder equipped with a representative Si/Si3N4 TEM chip exhibits a -3 dB bandwidth of 7.9 GHz.
  - `CLM-PROC-0032` · holder_type two-channel holder, chip_type Si/Si3N4 chip, metric -3 dB bandwidth · grade B · credibility unknown · measured · as of 2026-10-15
  - sources: SRC-00152
  - ⚙ automated extraction (gemini-3.6-flash; 5 quote(s) verified verbatim against the paper)
- **≈4.5 GHz** — For the four-channel configuration, the -3 dB bandwidth reaches approximately 4.5 GHz.
  - `CLM-PROC-0033` · holder_type four-channel configuration, metric -3 dB bandwidth · grade B · credibility unknown · measured · as of 2026-10-15
  - sources: SRC-00152
  - ⚙ automated extraction (gemini-3.6-flash; 4 quote(s) verified verbatim against the paper)
- **0.00061 GHz** — The laser system operating repetition rate is 610 kHz.
  - `CLM-PROC-0038` · component laser system · grade B · credibility unknown · measured · as of 2026-10-23
  - sources: SRC-00231
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)
- **18 GHz** — In a 70 nm-thick region of a 1T-TaS2 flake, edge contrast modulation contains fast wavefronts at a frequency of 18 GHz.
  - `CLM-PROC-0040` · material 1T-TaS2 flake, flake_thickness 70 nm, wavefront_type fast wavefronts · grade B · credibility unknown · measured · as of 2026-10-23
  - sources: SRC-00231
  - ⚙ automated extraction (gemini-3.6-flash; 6 quote(s) verified verbatim against the paper)
- **≈8 GHz** — In a 70 nm-thick region of a 1T-TaS2 flake, edge contrast modulation contains a slower mode at a frequency of approximately 8 GHz.
  - `CLM-PROC-0041` · material 1T-TaS2 flake, flake_thickness 70 nm, wavefront_type slower mode · grade B · credibility unknown · measured · as of 2026-10-23
  - sources: SRC-00231
  - ⚙ automated extraction (gemini-3.6-flash; 6 quote(s) verified verbatim against the paper)
- **0.0001 GHz** — The fundamental beam laser repetition rate during the angle-resolved SHG measurements was 100 kHz.
  - `CLM-PROC-0074` · pulse_duration approximately 225 fs, beam_diameter approximately 25 μm · grade B · credibility unknown · measured · as of 2026-11-19
  - sources: SRC-00402
  - ⚙ automated extraction (gemini-3.6-flash; 4 quote(s) verified verbatim against the paper)

### length device

- **0.068 nm** — FRC analysis between AI inference and the ePIE reference in the held-out AuPd representative region yields a cutoff of 0.68 Å.
  - `CLM-PROC-0003` · defocus 30 nm · grade B · credibility unknown · measured · as of 2026-09-22
  - sources: SRC-00023
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)
- **0.077 nm** — At 0 nm defocus on HEA-NP, FRC analysis relative to the ePIE reference yields a cutoff of 0.77 Å.
  - `CLM-PROC-0004` · material HEA-NP, defocus 0 nm · grade B · credibility unknown · measured · as of 2026-09-22
  - sources: SRC-00023
  - ⚙ automated extraction (gemini-3.6-flash; 4 quote(s) verified verbatim against the paper)
- **3.2 nm** — Multislice electron ptychography with joint Bayesian optimization yields an amorphous-layer thickness of 3.2 nm at a final FIB milling voltage of 2 kV.
  - `CLM-PROC-0011` · feature amorphous-layer thickness · grade B · credibility unknown · simulated · as of 2026-10-07
  - sources: SRC-00100
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)
  - **live contradiction:** CFL-0029, CFL-0030, CFL-0031 — see the open register
- **5 nm** — Multislice electron ptychography with joint Bayesian optimization yields an amorphous-layer thickness of 5.0 nm at a final FIB milling voltage of 5 kV.
  - `CLM-PROC-0012` · feature amorphous-layer thickness · grade B · credibility unknown · simulated · as of 2026-10-07
  - sources: SRC-00100
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)
  - **live contradiction:** CFL-0029, CFL-0032, CFL-0033 — see the open register
- **7 nm** — Multislice electron ptychography with joint Bayesian optimization yields an amorphous-layer thickness of 7.0 nm at a final FIB milling voltage of 8 kV.
  - `CLM-PROC-0013` · feature amorphous-layer thickness · grade B · credibility unknown · simulated · as of 2026-10-07
  - sources: SRC-00100
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)
  - **live contradiction:** CFL-0030, CFL-0032, CFL-0034 — see the open register
- **26.4 nm** — Multislice electron ptychography with joint Bayesian optimization yields an amorphous-layer thickness of 26.4 nm at a final FIB milling voltage of 30 kV.
  - `CLM-PROC-0014` · milling_voltage 30 kV, feature amorphous-layer thickness · grade B · credibility unknown · simulated · as of 2026-10-07
  - sources: SRC-00100
  - ⚙ automated extraction (gemini-3.6-flash; 4 quote(s) verified verbatim against the paper)
  - **live contradiction:** CFL-0031, CFL-0033, CFL-0034 — see the open register
- **23.2 nm** — In the 2 kV region top subregion, joint Bayesian optimization yields a total specimen thickness of 23.2 nm.
  - `CLM-PROC-0015` · subregion top, milling_voltage 2 kV · grade B · credibility unknown · simulated · as of 2026-10-07
  - sources: SRC-00100
  - ⚙ automated extraction (gemini-3.6-flash; 4 quote(s) verified verbatim against the paper)
- **24.5 nm** — In the 2 kV region middle subregion, joint Bayesian optimization yields a total specimen thickness of 24.5 nm.
  - `CLM-PROC-0016` · subregion middle, milling_voltage 2 kV · grade B · credibility unknown · simulated · as of 2026-10-07
  - sources: SRC-00100
  - ⚙ automated extraction (gemini-3.6-flash; 4 quote(s) verified verbatim against the paper)
- **26.5 nm** — In the 2 kV region bottom subregion, joint Bayesian optimization yields a total specimen thickness of 26.5 nm.
  - `CLM-PROC-0017` · subregion bottom, milling_voltage 2 kV · grade B · credibility unknown · simulated · as of 2026-10-07
  - sources: SRC-00100
  - ⚙ automated extraction (gemini-3.6-flash; 4 quote(s) verified verbatim against the paper)
- **50 nm** — Experimental vertically oriented wide-trench lines milled through a gold film achieved a linewidth of 50.0±2.7 nm.
  - `CLM-PROC-0030` · feature wide -trench line · grade B · credibility unknown · measured · as of 2026-10-09
  - sources: SRC-00133
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)
- **≤ 150 nm** — For slab-style parameterization training data generation, total layer thickness is restricted not to exceed 1500 Angstroms.
  - `CLM-PROC-0036` · parameterization_type slab-style · grade B · credibility unknown · simulated · as of 2026-10-21
  - sources: SRC-00195
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)
- **2260 nm** — The GaN layer thickness determined from FTIR measurements for sample S1 is 2.26 µm.
  - `CLM-PROC-0045` · sample S1, layer GaN · grade B · credibility unknown · measured · as of 2026-10-29
  - sources: SRC-00272
  - ⚙ automated extraction (gemini-3.6-flash; 4 quote(s) verified verbatim against the paper)
- **610 nm** — The GaN layer thickness determined from FTIR measurements for sample S3 is 0.61 µm.
  - `CLM-PROC-0046` · sample S3, layer GaN · grade B · credibility unknown · measured · as of 2026-10-29
  - sources: SRC-00272
  - ⚙ automated extraction (gemini-3.6-flash; 4 quote(s) verified verbatim against the paper)
- **1060 nm** — The GaN layer thickness determined from FTIR measurements for sample S6 is 1.06 µm.
  - `CLM-PROC-0047` · sample S6, layer GaN · grade B · credibility unknown · measured · as of 2026-10-29
  - sources: SRC-00272
  - ⚙ automated extraction (gemini-3.6-flash; 4 quote(s) verified verbatim against the paper)
- **0.0308 nm** — The standard deviation reconstructed from the experimental CBED pattern of monolayer graphene is 0.308 Å.
  - `CLM-PROC-0048` · sample monolayer graphene · grade B · credibility unknown · measured · as of 2026-10-30
  - sources: SRC-00275
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)
- **0.0229 nm** — From the experimental CBED pattern of twisted bilayer graphene-hBN, the reconstructed standard deviation for the graphene layer is 0.229 Å.
  - `CLM-PROC-0049` · sample twisted bilayer graphene-hBN · grade B · credibility unknown · measured · as of 2026-10-30
  - sources: SRC-00275
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)
  - **live contradiction:** CFL-0102 — see the open register
- **0.0244 nm** — From the experimental CBED pattern of twisted bilayer graphene-hBN, the reconstructed standard deviation for the hBN layer is 0.244 Å.
  - `CLM-PROC-0050` · sample twisted bilayer graphene-hBN · grade B · credibility unknown · measured · as of 2026-10-30
  - sources: SRC-00275
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)
  - **live contradiction:** CFL-0102 — see the open register
- **≤ ≈1500 nm** — The laser fabrication of vibrating microcavities leads to a surface bulging height of up to 1.5 µm.
  - `CLM-PROC-0063` · process single ultrashort laser pulses · grade B · credibility unknown · measured · as of 2026-11-05
  - sources: SRC-00308
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)
- **1540 nm** — The dome of the microcavity formed by a single pulse at a peak fluence of F = 603 ± 30 mJ/cm2 features a maximum height of h = 1.54 µm.
  - `CLM-PROC-0064` · peak_fluence 603 ± 30 mJ/cm2 · grade B · credibility unknown · measured · as of 2026-11-05
  - sources: SRC-00308
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)
  - **live contradiction:** CFL-0115 — see the open register
- **25200 nm** — The microcavity formed at a peak fluence of F = 603 ± 30 mJ/cm2 has a radius of r = 25.2 µm.
  - `CLM-PROC-0065` · peak_fluence 603 ± 30 mJ/cm2, measurement_method AFM · grade B · credibility unknown · measured · as of 2026-11-05
  - sources: SRC-00308
  - ⚙ automated extraction (gemini-3.6-flash; 4 quote(s) verified verbatim against the paper)
  - **live contradiction:** CFL-0115, CFL-0190, CFL-0191 — see the open register

### qualitative

- The scaling factor applied to SEM-EDS experimental results to account for detector efficiency and collection solid angle is 1.13.
  - `CLM-PROC-0010` · voltage 20 kV · grade B · credibility unknown · measured · as of 2026-10-01
  - sources: SRC-00064
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)
- For a 330 µm-wide deflector, the FEM calculated deflection angle per unit applied voltage is 16 µrad·V-1.
  - `CLM-PROC-0034` · slit_width 330 µm, method finite-element modelling · grade B · credibility unknown · simulated · as of 2026-10-15
  - sources: SRC-00152
  - ⚙ automated extraction (gemini-3.6-flash; 4 quote(s) verified verbatim against the paper)
- The calculated longitudinal sound velocity along the crystallographic c axis of 1T-TaS2 is approximately 2.38 km s-1.
  - `CLM-PROC-0042` · crystallographic_axis c axis · grade B · credibility unknown · simulated · as of 2026-10-23
  - sources: SRC-00231
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)
- For case 2 N2 dissociation on the GaN(0001̅) surface with a coverage of 7 Ga adatoms, the DFT dissociation energy barrier is 2.944 eV.
  - `CLM-PROC-0051` · surface GaN(0001̅), pyramid_orientation case 2, ga_coverage 7 Ga adatoms · grade B · credibility unknown · simulated · as of 2026-11-02
  - sources: SRC-00283
  - ⚙ automated extraction (gemini-3.6-flash; 5 quote(s) verified verbatim against the paper)
- The DFT dissociation energy calculated for the N2 molecule is 9.756 eV.
  - `CLM-PROC-0052` · species N2 molecule · grade B · credibility unknown · simulated · as of 2026-11-02
  - sources: SRC-00283
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)
- The DFT energy gain for a pair of N glue atoms on the GaN(0001̅) surface is 1.171 eV at a Ga coverage of 7 adatoms in case 2.
  - `CLM-PROC-0053` · surface GaN(0001̅), pyramid_orientation case 2 · grade B · credibility unknown · simulated · as of 2026-11-02
  - sources: SRC-00283
  - ⚙ automated extraction (gemini-3.6-flash; 4 quote(s) verified verbatim against the paper)
- The DFT energy gain for a pair of N glue atoms on the GaN(0001̅) surface is 2.186 eV at a Ga coverage of 12 adatoms in case 2.
  - `CLM-PROC-0054` · surface GaN(0001̅), pyramid_orientation case 2, ga_coverage 12 adatoms · grade B · credibility unknown · simulated · as of 2026-11-02
  - sources: SRC-00283
  - ⚙ automated extraction (gemini-3.6-flash; 5 quote(s) verified verbatim against the paper)
- The DFT dissociation energy of P2 diatomic molecules is 5.15 eV.
  - `CLM-PROC-0055` · grade B · credibility unknown · simulated · as of 2026-11-02
  - sources: SRC-00283
  - ⚙ automated extraction (gemini-3.6-flash; 2 quote(s) verified verbatim against the paper)
- Including charge-transfer kinetics reduces the fraction of anodic current through Ge to 0.07%.
  - `CLM-PROC-0056` · boundary_type charge-transfer kinetics, electrolyte_conductivity 10 S m−1 · grade B · credibility unknown · simulated · as of 2026-11-03
  - sources: SRC-00291
  - ⚙ automated extraction (gemini-3.6-flash; 5 quote(s) verified verbatim against the paper)
- The decay length λ of the current feeding the front through the electrolyte-filled gap is approximately 1.7 µm.
  - `CLM-PROC-0057` · grade B · credibility unknown · simulated · as of 2026-11-03
  - sources: SRC-00291
  - ⚙ automated extraction (gemini-3.6-flash; 2 quote(s) verified verbatim against the paper)
- The maximum measurable surface inclination of the ring-light system reaches 84.6° using a 4× objective with NA = 0.20.
  - `CLM-PROC-0066` · system ring-light system, objective_magnification 4×, numerical_aperture 0.20 · grade B · credibility unknown · measured · as of 2026-11-09
  - sources: SRC-00326
  - ⚙ automated extraction (gemini-3.6-flash; 5 quote(s) verified verbatim against the paper)
- The maximum measurable surface inclination for OS-SIM is 30.6° using a 4× objective with NA = 0.20.
  - `CLM-PROC-0067` · system OS-SIM, objective_magnification 4×, numerical_aperture 0.20 · grade B · credibility unknown · measured · as of 2026-11-09
  - sources: SRC-00326
  - ⚙ automated extraction (gemini-3.6-flash; 5 quote(s) verified verbatim against the paper)
- The system captured pin sidewall angles up to 78.1° in the chip pin experiment.
  - `CLM-PROC-0068` · sample chip pins, objective_magnification 4 · grade B · credibility unknown · measured · as of 2026-11-09
  - sources: SRC-00326
  - ⚙ automated extraction (gemini-3.6-flash; 4 quote(s) verified verbatim against the paper)
- Across 154 reviewed microscopy cases, two domain experts corrected geometries in 152 cases.
  - `CLM-PROC-0079` · queue_size 154 reviewed microscopy cases · grade B · credibility unknown · measured · as of 2026-11-24
  - sources: SRC-00456
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)

### relative deviation

- **≤ 1.1125 percent** — The maximum relative deviation between the third-order polynomial model fit and Monte Carlo simulations for characteristic X-ray yield is 1.1125%.
  - `CLM-PROC-0006` · voltage 20 kV, model third-order polynomial · grade B · credibility unknown · simulated · as of 2026-10-01
  - sources: SRC-00064
  - ⚙ automated extraction (gemini-3.6-flash; 4 quote(s) verified verbatim against the paper)
- **≤ 0.5479 percent** — The maximum relative deviation between the fourth-order polynomial model fit and Monte Carlo simulations is 0.5479%.
  - `CLM-PROC-0007` · voltage 20 kV · grade B · credibility unknown · simulated · as of 2026-10-01
  - sources: SRC-00064
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)
- **≤ 0.5461 percent** — The maximum relative deviation between the fifth-order polynomial model fit and Monte Carlo simulations is 0.5461%.
  - `CLM-PROC-0008` · voltage 20 kV · grade B · credibility unknown · simulated · as of 2026-10-01
  - sources: SRC-00064
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)
- **≤ 0.3757 percent** — The maximum relative deviation between the sixth-order polynomial model fit and Monte Carlo simulations is 0.3757%.
  - `CLM-PROC-0009` · voltage 20 kV · grade B · credibility unknown · simulated · as of 2026-10-01
  - sources: SRC-00064
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)
- **0.023 percent** — For the grade 1 no-target group of 34 public test images, training with all 244 images resulted in a false-positive area fraction of 0.023%.
  - `CLM-PROC-0018` · training_set_size full 244-image public training set, test_subset No target, grade 1 (including mapped −1) · grade B · credibility unknown · measured · as of 2026-10-08
  - sources: SRC-00107
  - ⚙ automated extraction (gemini-3.6-flash; 4 quote(s) verified verbatim against the paper)
- **0.624 percent** — On 10 confirmed negative internal test images, the mean-score ensemble yielded a false-positive area fraction of 0.624%.
  - `CLM-PROC-0019` · test_dataset 10 images confirmed negative by multiple observers · grade B · credibility unknown · measured · as of 2026-10-08
  - sources: SRC-00107
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)
- **4.5 percent** — For the polycrystalline rolled Au reference sample, the mean normalized mean absolute error (NMAE) is 4.5% across 10 continuous measurements.
  - `CLM-PROC-0020` · material polycrystalline rolled Au, measurement_type 10-times continuous measurement · grade B · credibility unknown · measured · as of 2026-10-08
  - sources: SRC-00109
  - ⚙ automated extraction (gemini-3.6-flash; 4 quote(s) verified verbatim against the paper)
  - **live contradiction:** CFL-0035, CFL-0036, CFL-0037, CFL-0038 — see the open register
- **162 percent** — For the polycrystalline rolled Au reference sample, the mean RMSE-to-MAE ratio (RMR) is 1.62 across 10 continuous measurements.
  - `CLM-PROC-0021` · material polycrystalline rolled Au, measurement_type 10-times continuous measurement · grade B · credibility unknown · measured · as of 2026-10-08
  - sources: SRC-00109
  - ⚙ automated extraction (gemini-3.6-flash; 4 quote(s) verified verbatim against the paper)
  - **live contradiction:** CFL-0035, CFL-0039, CFL-0040, CFL-0041 — see the open register
- **215 percent** — For the polycrystalline rolled Au sample, the mean Durbin-Watson (DW) statistic is 2.15 across 10 continuous measurements.
  - `CLM-PROC-0022` · material polycrystalline rolled Au, measurement_type 10-times continuous measurement · grade B · credibility unknown · measured · as of 2026-10-08
  - sources: SRC-00109
  - ⚙ automated extraction (gemini-3.6-flash; 4 quote(s) verified verbatim against the paper)
  - **live contradiction:** CFL-0036, CFL-0039, CFL-0042, CFL-0043 — see the open register
- **4.2 percent** — For the polycrystalline rolled Au sample, the mean difference of the coefficients of determination (∆R2) is 0.042 across 10 continuous measurements.
  - `CLM-PROC-0023` · material polycrystalline rolled Au, measurement_type 10-times continuous measurement · grade B · credibility unknown · measured · as of 2026-10-08
  - sources: SRC-00109
  - ⚙ automated extraction (gemini-3.6-flash; 4 quote(s) verified verbatim against the paper)
  - **live contradiction:** CFL-0037, CFL-0040, CFL-0042, CFL-0044 — see the open register
- **184 percent** — For the polycrystalline rolled Au sample, the mean optimal exponent n is 1.84.
  - `CLM-PROC-0024` · material polycrystalline rolled Au · grade B · credibility unknown · measured · as of 2026-10-08
  - sources: SRC-00109
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)
  - **live contradiction:** CFL-0038, CFL-0041, CFL-0043, CFL-0044 — see the open register
- **≈5700 percent** — Applying a two-component model to the 30th PYS measurement of the heavily doped p-type Si (PL) sample improves the AIC by approximately 57 relative to the single-component model.
  - `CLM-PROC-0025` · measurement_number 30th measurement · grade B · credibility unknown · measured · as of 2026-10-08
  - sources: SRC-00109
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)
- **≈13.2 percent** — The mean W-column phase increases by approximately 13.2% from the monolayer to the bilayer region.
  - `CLM-PROC-0026` · material WS2 · grade B · credibility unknown · measured · as of 2026-10-09
  - sources: SRC-00129
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)
  - **live contradiction:** CFL-0056 — see the open register
- **4.7 percent** — The mean W-column phase increases by 4.7% from the bilayer to the trilayer region.
  - `CLM-PROC-0027` · material WS2 · grade B · credibility unknown · measured · as of 2026-10-09
  - sources: SRC-00129
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)
  - **live contradiction:** CFL-0056 — see the open register
- **≈12.5 percent** — Simulations show an increase of about 12.5% in simulated mean phase value from monolayer to bilayer.
  - `CLM-PROC-0028` · model ttWS2 simulation model · grade B · credibility unknown · simulated · as of 2026-10-09
  - sources: SRC-00129
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)
  - **live contradiction:** CFL-0057 — see the open register
- **≈4.4 percent** — Simulations show an increase of about 4.4% in simulated mean phase value from bilayer to trilayer.
  - `CLM-PROC-0029` · model ttWS2 simulation model · grade B · credibility unknown · simulated · as of 2026-10-09
  - sources: SRC-00129
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)
  - **live contradiction:** CFL-0057 — see the open register
- **5 percent** — The full spin-resolved PNR synthetic data emulation applies a magnetic field resolution smearing dq/q of 0.05.
  - `CLM-PROC-0035` · data_type synthetic full spin-resolved PNR data · grade B · credibility unknown · simulated · as of 2026-10-21
  - sources: SRC-00195
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)
- **1000 percent** — For the polymer-brush example parameterization, the continuous brush profile is discretized into 10 slices of equal thickness.
  - `CLM-PROC-0037` · model polymer-brush · grade B · credibility unknown · simulated · as of 2026-10-21
  - sources: SRC-00195
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)
- **15.5 percent** — A bulk porosity of 15.5% was obtained for 25%-NaOH in the mixed NaOH-Na2C2O4 electrolyte system.
  - `CLM-PROC-0043` · voltage 8 VAg/AgCl, material 1 μm n-type GaN · grade B · credibility unknown · measured · as of 2026-10-23
  - sources: SRC-00237
  - ⚙ automated extraction (gemini-3.6-flash; 4 quote(s) verified verbatim against the paper)
  - **live contradiction:** CFL-0095 — see the open register
- **59.9 percent** — A bulk porosity of 59.9% was obtained for 50%-NaOH in the mixed NaOH-Na2C2O4 electrolyte system.
  - `CLM-PROC-0044` · voltage 8 VAg/AgCl, material 1 μm n-type GaN · grade B · credibility unknown · measured · as of 2026-10-23
  - sources: SRC-00237
  - ⚙ automated extraction (gemini-3.6-flash; 4 quote(s) verified verbatim against the paper)
  - **live contradiction:** CFL-0095 — see the open register
- **4.7 percent** — For 47 experimental thin-film samples, Unified-FiLM achieved a sample-averaged mean absolute error of 0.047 for refractive index.
  - `CLM-PROC-0070` · model Unified-FiLM, sample_set 47 thin-film samples · grade B · credibility unknown · measured · as of 2026-11-16
  - sources: SRC-00373
  - ⚙ automated extraction (gemini-3.6-flash; 4 quote(s) verified verbatim against the paper)
- **43 percent** — Typed Decision with Cosmos-Reason2 32B achieved a 43% navigation success rate in grain boundary navigation without noise.
  - `CLM-PROC-0072` · decision_method Typed Decision, model Cosmos-Reason2 32B, task grain boundary, noise_condition without noise · grade B · credibility unknown · simulated · as of 2026-11-18
  - sources: SRC-00385
  - ⚙ automated extraction (gemini-3.6-flash; 8 quote(s) verified verbatim against the paper)
- **53.66 percent** — Joint-endpoint watershed selection achieved an instance F1 of 53.66% on the confirmation set of 25 nanoparticle images.
  - `CLM-PROC-0080` · method Joint-endpoint watershed selection (WS / joint), test_set confirmation set of 25 images from 9 additional source papers · grade B · credibility unknown · simulated · as of 2026-11-24
  - sources: SRC-00456
  - ⚙ automated extraction (gemini-3.6-flash; 4 quote(s) verified verbatim against the paper)

### temperature

- **26.85 degC** — The silicon foil in the transmission simulations was thermalized to 300 K.
  - `CLM-PROC-0001` · thermal_model Debye model · grade B · credibility unknown · simulated · as of 2026-09-18
  - sources: SRC-00012
  - ⚙ automated extraction (gemini-3.6-flash; 2 quote(s) verified verbatim against the paper)
- **160 degC** — The nominal chamber temperature during ion-assisted electron-beam physical vapor deposition of the Ta₂O₅ films was 160 °C.
  - `CLM-PROC-0075` · material Ta₂O₅, acceleration_voltage 250 V · grade B · credibility unknown · measured · as of 2026-11-19
  - sources: SRC-00402
  - ⚙ automated extraction (gemini-3.6-flash; 4 quote(s) verified verbatim against the paper)

### time

- **≈270000 ns** — The workflow achieves an online latency of approximately 0.27 ms per probe position.
  - `CLM-PROC-0002` · hardware NVIDIA Tesla T4 GPU · grade B · credibility unknown · measured · as of 2026-09-22
  - sources: SRC-00023
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)
- **5.79e+09 ns** — The full-resolution GPU implementation of drift search took 5.79 s on an NVIDIA RTX PRO 6000 Blackwell GPU for a 2048 x 2048 silicon scan pair.
  - `CLM-PROC-0005` · hardware NVIDIA RTX PRO 6000 Blackwell GPU, implementation_type full-resolution implementation · grade B · credibility unknown · measured · as of 2026-09-25
  - sources: SRC-00037
  - ⚙ automated extraction (gemini-3.6-flash; 4 quote(s) verified verbatim against the paper)
- **4.629e+10 ns** — The median phase-field runtime for an advancement of 750 phase-field Euler steps is 46.29 s.
  - `CLM-PROC-0059` · step_interval 750 phase-field Euler steps · grade B · credibility unknown · simulated · as of 2026-11-03
  - sources: SRC-00293
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)
  - **live contradiction:** CFL-0108, CFL-0109 — see the open register
- **1.11e+08 ns** — The runtime for deterministic U-Net for an advancement of 750 phase-field Euler steps is 0.111 s.
  - `CLM-PROC-0060` · model deterministic U-Net, step_interval 750 phase-field Euler steps, hardware single AMD MI250X Graphics Compute Die (GCD) of LUMI · grade B · credibility unknown · simulated · as of 2026-11-03
  - sources: SRC-00293
  - ⚙ automated extraction (gemini-3.6-flash; 5 quote(s) verified verbatim against the paper)
  - **live contradiction:** CFL-0108 — see the open register
- **6.34e+08 ns** — The runtime for VP-DDBM using five DBIM network evaluations for an advancement of 750 phase-field Euler steps is 0.634 s.
  - `CLM-PROC-0061` · model VP-DDBM using five DBIM network evaluations, step_interval 750 phase-field Euler steps, hardware single AMD MI250X Graphics Compute Die (GCD) of LUMI · grade B · credibility unknown · simulated · as of 2026-11-03
  - sources: SRC-00293
  - ⚙ automated extraction (gemini-3.6-flash; 5 quote(s) verified verbatim against the paper)
  - **live contradiction:** CFL-0109 — see the open register
- **9.166e+10 ns** — The typical reconstruction time for an image size of 2000*2000 pixels with 160 layers is 91.66 s using the iterative SFF algorithm in MATLAB on an AMD Ryzen 5 3600X CPU.
  - `CLM-PROC-0069` · image_size 2000*2000 pixels, layers 160, algorithm iterative SFF algorithm, cpu AMD Ryzen 5 3600X CPU · grade B · credibility unknown · measured · as of 2026-11-09
  - sources: SRC-00326
  - ⚙ automated extraction (gemini-3.6-flash; 6 quote(s) verified verbatim against the paper)
- **≤ 2e+09 ns** — Unified-FiLM completed each experimental thin-film analysis in under 2 s.
  - `CLM-PROC-0071` · model Unified-FiLM, sample_set 47 thin-film samples · grade B · credibility unknown · measured · as of 2026-11-16
  - sources: SRC-00373
  - ⚙ automated extraction (gemini-3.6-flash; 4 quote(s) verified verbatim against the paper)
- **7.682e+10 ns** — On the Au particles dataset, the VR algorithm achieves a time to convergence of 76.82 s.
  - `CLM-PROC-0078` · dataset Au particles, algorithm VR · grade B · credibility unknown · measured · as of 2026-11-18
  - sources: SRC-00425
  - ⚙ automated extraction (gemini-3.6-flash; 4 quote(s) verified verbatim against the paper)

### voltage

- **250 V** — The ion source was operated at an acceleration voltage of 250 V during deposition of the Ta₂O₅ films.
  - `CLM-PROC-0076` · material Ta₂O₅, chamber_temperature 160 °C · grade B · credibility unknown · measured · as of 2026-11-19
  - sources: SRC-00402
  - ⚙ automated extraction (gemini-3.6-flash; 4 quote(s) verified verbatim against the paper)

### wavelength

- **≈0.000388 um** — At a landing energy of 10 eV, the de Broglie wavelength is approximately 3.88 Å.
  - `CLM-PROC-0039` · landing_energy 10 eV · grade B · credibility unknown · measured · as of 2026-10-23
  - sources: SRC-00231
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)
- **1.028 um** — The Yb:YAG Pharos laser operates at a fundamental wavelength of 1028 nm, corresponding to an SHG wavelength of 514 nm.
  - `CLM-PROC-0073` · laser_type femtosecond Yb:YAG Pharos laser, shg_wavelength 514 nm · grade B · credibility unknown · measured · as of 2026-11-19
  - sources: SRC-00402
  - ⚙ automated extraction (gemini-3.6-flash; 4 quote(s) verified verbatim against the paper)

## Live contradictions in this layer

Shown here, not in an appendix: a reader of this page must see the disagreement without navigating elsewhere.

- `CFL-0029` — length_device: _unexamined; classification pending_
  - claims: CLM-PROC-0011, CLM-PROC-0012
  - missing data: `not yet named`
- `CFL-0030` — length_device: _unexamined; classification pending_
  - claims: CLM-PROC-0011, CLM-PROC-0013
  - missing data: `not yet named`
- `CFL-0031` — length_device: _unexamined; classification pending_
  - claims: CLM-PROC-0011, CLM-PROC-0014
  - missing data: `not yet named`
- `CFL-0032` — length_device: _unexamined; classification pending_
  - claims: CLM-PROC-0012, CLM-PROC-0013
  - missing data: `not yet named`
- `CFL-0033` — length_device: _unexamined; classification pending_
  - claims: CLM-PROC-0012, CLM-PROC-0014
  - missing data: `not yet named`
- `CFL-0034` — length_device: _unexamined; classification pending_
  - claims: CLM-PROC-0013, CLM-PROC-0014
  - missing data: `not yet named`
- `CFL-0035` — relative_deviation: _unexamined; classification pending_
  - claims: CLM-PROC-0020, CLM-PROC-0021
  - missing data: `not yet named`
- `CFL-0036` — relative_deviation: _unexamined; classification pending_
  - claims: CLM-PROC-0020, CLM-PROC-0022
  - missing data: `not yet named`
- `CFL-0037` — relative_deviation: _unexamined; classification pending_
  - claims: CLM-PROC-0020, CLM-PROC-0023
  - missing data: `not yet named`
- `CFL-0038` — relative_deviation: _unexamined; classification pending_
  - claims: CLM-PROC-0020, CLM-PROC-0024
  - missing data: `not yet named`
- `CFL-0039` — relative_deviation: _unexamined; classification pending_
  - claims: CLM-PROC-0021, CLM-PROC-0022
  - missing data: `not yet named`
- `CFL-0040` — relative_deviation: _unexamined; classification pending_
  - claims: CLM-PROC-0021, CLM-PROC-0023
  - missing data: `not yet named`
- `CFL-0041` — relative_deviation: _unexamined; classification pending_
  - claims: CLM-PROC-0021, CLM-PROC-0024
  - missing data: `not yet named`
- `CFL-0042` — relative_deviation: _unexamined; classification pending_
  - claims: CLM-PROC-0022, CLM-PROC-0023
  - missing data: `not yet named`
- `CFL-0043` — relative_deviation: _unexamined; classification pending_
  - claims: CLM-PROC-0022, CLM-PROC-0024
  - missing data: `not yet named`
- `CFL-0044` — relative_deviation: _unexamined; classification pending_
  - claims: CLM-PROC-0023, CLM-PROC-0024
  - missing data: `not yet named`
- `CFL-0056` — relative_deviation: _unexamined; classification pending_
  - claims: CLM-PROC-0026, CLM-PROC-0027
  - missing data: `not yet named`
- `CFL-0057` — relative_deviation: _unexamined; classification pending_
  - claims: CLM-PROC-0028, CLM-PROC-0029
  - missing data: `not yet named`
- `CFL-0095` — relative_deviation: _unexamined; classification pending_
  - claims: CLM-PROC-0043, CLM-PROC-0044
  - missing data: `not yet named`
- `CFL-0102` — length_device: _unexamined; classification pending_
  - claims: CLM-PROC-0049, CLM-PROC-0050
  - missing data: `not yet named`
- `CFL-0108` — time: _unexamined; classification pending_
  - claims: CLM-PROC-0059, CLM-PROC-0060
  - missing data: `not yet named`
- `CFL-0109` — time: _unexamined; classification pending_
  - claims: CLM-PROC-0059, CLM-PROC-0061
  - missing data: `not yet named`
- `CFL-0115` — length_device: _unexamined; classification pending_
  - claims: CLM-PROC-0064, CLM-PROC-0065
  - missing data: `not yet named`
- `CFL-0190` — length_device: _unexamined; classification pending_
  - claims: CLM-DEV-0131, CLM-PROC-0065
  - missing data: `not yet named`
- `CFL-0191` — length_device: _unexamined; classification pending_
  - claims: CLM-DEV-0132, CLM-PROC-0065
  - missing data: `not yet named`

## Evidence base

- claims: 80
- grades: {'B': 80}
- distinct sources: 26
