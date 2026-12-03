# Devices — state of the art

Topic code `DEV`. Last reviewed 2026-12-03.

> Derived from the claim ledger. Every statement traces to a claim; nothing here is composed freehand.

## Current position

### area die

- **8 mm^2** — The active area of the fabricate Se/ZnMgO photodiode stack is 8 mm2.
  - `CLM-DEV-0071` · device_stack ITO (150 nm) / ZnMgO (300 nm) / Se (500 nm) / MoO 3 (20 nm) / Au (80 nm) · grade B · credibility unknown · measured · as of 2026-10-15
  - sources: SRC-00157
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)

### current

- **≈0.6 mA** — Below a critical holding current of approximately 0.6 mA, the metallic channel abruptly pinches off, triggering a reset.
  - `CLM-DEV-0028` · process_step current ramp-down · grade B · credibility unknown · measured · as of 2026-10-01
  - sources: SRC-00061
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)
- **≈0.558 mA** — In the SCO/NbSe2 vdWH device, light irradiation increases the critical current Ic from approximately 0.290 mA to approximately 0.558 mA at 2 K.
  - `CLM-DEV-0036` · temperature 2 K, state after light irradiation · grade B · credibility unknown · measured · as of 2026-10-06
  - sources: SRC-00094
  - ⚙ automated extraction (gemini-3.6-flash; 4 quote(s) verified verbatim against the paper)
- **≈30 mA** — The small SOT switching current appears at approximately 30 mA.
  - `CLM-DEV-0057` · switching_regime small switching current · grade B · credibility unknown · measured · as of 2026-10-07
  - sources: SRC-00124
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)
- **≈40 mA** — The large SOT switching current appears at approximately 40 mA.
  - `CLM-DEV-0058` · switching_regime large switching current · grade B · credibility unknown · measured · as of 2026-10-07
  - sources: SRC-00124
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)
- **≈1.5 mA** — At 4.5 K, the NbN/FePt heterostructure with stripes perpendicular to the current achieves a larger critical current of approximately 1.5 mA.
  - `CLM-DEV-0075` · sample NbN/FePt, temperature 4.5 K, stripe_orientation_angle 90° · grade B · credibility unknown · measured · as of 2026-10-22
  - sources: SRC-00204
  - ⚙ automated extraction (gemini-3.6-flash; 5 quote(s) verified verbatim against the paper)
- **≈4 mA** — At 4.5 K, the larger critical current for NbN/AlN/FePt reaches approximately 4 mA for stripes perpendicular to the current.
  - `CLM-DEV-0077` · sample NbN/AlN/FePt, temperature 4.5 K, stripe_orientation θ = 90° · grade B · credibility unknown · measured · as of 2026-10-22
  - sources: SRC-00204
  - ⚙ automated extraction (gemini-3.6-flash; 5 quote(s) verified verbatim against the paper)

### energy

- **0.000245133 fJ** — The emitted photoluminescence peak energy for monolayer MoSe2 on the Ta(1.5 nm)/Py(3 nm)/Au(2 nm) heterostructure (flake 1, M1) is 1.53(7) eV.
  - `CLM-DEV-0099` · heterostructure Ta(1.5 nm)/Py(3 nm)/Au(2 nm) · grade B · credibility unknown · measured · as of 2026-11-12
  - sources: SRC-00350
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)
- **0.000251542 fJ** — The photoluminescence peak energy for monolayer MoSe2 on the Ta(1.5 nm)/Py(3 nm)/Au(2 nm) heterostructure (flake 2, M2) is 1.57(8) eV.
  - `CLM-DEV-0100` · heterostructure Ta(1.5 nm)/Py(3 nm)/Au(2 nm) · grade B · credibility unknown · measured · as of 2026-11-12
  - sources: SRC-00350
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)
- **0.000241929 fJ** — The photoluminescence peak energy for monolayer MoSe2 on the Ta(1.5 nm)/Py(3 nm)/Au(2 nm) heterostructure (flake 3, M3) is 1.51(2) eV.
  - `CLM-DEV-0101` · heterostructure Ta(1.5 nm)/Py(3 nm)/Au(2 nm) · grade B · credibility unknown · measured · as of 2026-11-12
  - sources: SRC-00350
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)

### frequency

- **370 GHz** — For square patch arrays, a minimum mode separation of 0.37 THz for Ω R/π is measured at the anti-crossing point.
  - `CLM-DEV-0012` · magnetic_field 8.1 T, frequency 1.9 THz · grade B · credibility unknown · measured · as of 2026-09-23
  - sources: SRC-00033
  - ⚙ automated extraction (gemini-3.6-flash; 4 quote(s) verified verbatim against the paper)
- **180 GHz** — For rectangular patch arrays, a Rabi frequency Ω R/π of 0.18 THz is measured at the anti-crossing point.
  - `CLM-DEV-0013` · magnetic_field 7.5 T, frequency 2.2 THz · grade B · credibility unknown · measured · as of 2026-09-23
  - sources: SRC-00033
  - ⚙ automated extraction (gemini-3.6-flash; 4 quote(s) verified verbatim against the paper)
- **≈7 GHz** — BLS measurements on top of the Pt bar under DC gate currents detect a dominant mode near 7 GHz.
  - `CLM-DEV-0072` · measurement_method BLS spectra · grade B · credibility unknown · measured · as of 2026-10-16
  - sources: SRC-00183
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)
- **3.04e-05 GHz** — The FEA simulation predicts a resonance frequency of 30.4 kHz for the thin-film TFE P3F LN transducer.
  - `CLM-DEV-0102` · device_type TFE P3F LN transducer · grade B · credibility unknown · simulated · as of 2026-11-09
  - sources: SRC-00356
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)

### length device

- **≈1.61 nm** — The fitting parameter ts for characteristic length of strain build-up is approximately 1.61 nm.
  - `CLM-DEV-0053` · parameter ts · grade B · credibility unknown · simulated · as of 2026-10-08
  - sources: SRC-00119
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)
- **≈100 nm** — The spin-coated PEDOT:PSS layer thickness is approximately 100 nm.
  - `CLM-DEV-0068` · material PEDOT:PSS · grade B · credibility unknown · measured · as of 2026-10-15
  - sources: SRC-00155
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)
- **22.17 nm** — For an iDMI value of 3.7 mJ/m² with RKKY exchange coupling fixed at -0.2 mJ/m², the skyrmion radius in the upper ferromagnetic layer reaches 22.17 nm.
  - `CLM-DEV-0084` · rkky_coupling -0.2 mJ/m² · grade B · credibility unknown · simulated · as of 2026-10-27
  - sources: SRC-00247
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)
- **22.21 nm** — For an iDMI value of 3.7 mJ/m² with RKKY exchange coupling fixed at -0.2 mJ/m², the skyrmion radius in the lower ferromagnetic layer reaches 22.21 nm.
  - `CLM-DEV-0085` · rkky_coupling -0.2 mJ/m² · grade B · credibility unknown · simulated · as of 2026-10-27
  - sources: SRC-00247
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)
- **280.6 nm** — The smallest filament-segment width in the final inverse-designed 1 µm-cell heater layout is 280.6 nm.
  - `CLM-DEV-0092` · cell_size 1 µm · grade B · credibility unknown · simulated · as of 2026-11-05
  - sources: SRC-00313
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)
  - **live contradiction:** CFL-0116 — see the open register
- **502.3 nm** — The smallest edge-to-edge spacing between neighboring filaments in the complete inverse-designed 1 µm-cell heater layout is 502.3 nm.
  - `CLM-DEV-0093` · cell_size 1 µm · grade B · credibility unknown · simulated · as of 2026-11-05
  - sources: SRC-00313
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)
  - **live contradiction:** CFL-0116 — see the open register
- **0.3158 nm** — The vdWH-IV configuration of the MoTe2/HfS2 heterostructure has an interlayer distance of 3.158 Å.
  - `CLM-DEV-0112` · stacking_configuration vdWH-IV · grade B · credibility unknown · simulated · as of 2026-11-16
  - sources: SRC-00370
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)
  - **live contradiction:** CFL-0136 — see the open register
- **0.6427 nm** — The vdWH-IV configuration of the MoTe2/HfS2 heterostructure has a Mo-Hf separation distance of 6.427 Å.
  - `CLM-DEV-0113` · stacking_configuration vdWH-IV · grade B · credibility unknown · simulated · as of 2026-11-16
  - sources: SRC-00370
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)
  - **live contradiction:** CFL-0136 — see the open register
- **23.27 nm** — The phase-coherence length extracted using the ILP model is 23.27 nm at 20 K.
  - `CLM-DEV-0130` · temperature 20 K, model ILP · grade B · credibility unknown · measured · as of 2026-11-27
  - sources: SRC-00493
  - ⚙ automated extraction (gemini-3.6-flash; 4 quote(s) verified verbatim against the paper)

### power

- **1 W** — For a gate drive EMF of 1.50 V, the simulated output power is 30.0 dBm.
  - `CLM-DEV-0025` · gate_bias_vgs -2.7 V · grade B · credibility unknown · simulated · as of 2026-09-30
  - sources: SRC-00054
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)
- **7.76 W** — In DC-AC conversion, the peak output power reaches 7.76 W.
  - `CLM-DEV-0030` · mode DC-AC conversion, vin 24-V DC input · grade B · credibility unknown · measured · as of 2026-10-02
  - sources: SRC-00077
  - ⚙ automated extraction (gemini-3.6-flash; 4 quote(s) verified verbatim against the paper)
- **0.002 W** — In BLS measurements, the laser power was 2 mW.
  - `CLM-DEV-0073` · wavelength 488 nm · grade B · credibility unknown · measured · as of 2026-10-16
  - sources: SRC-00183
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)

### power density

- **3.1e-05 W/mm^2** — In the long-base p+-n device with a 300 µm n-base width under 0.05 A/cm2 current density, the ohmic power dissipation in the base is 0.0031 W/cm2 according to the extended theory.
  - `CLM-DEV-0079` · structure long-base p+-n device, n_base_width 300 𝜇𝜇m, framework extended theory · grade B · credibility unknown · simulated · as of 2026-10-23
  - sources: SRC-00222
  - ⚙ automated extraction (gemini-3.6-flash; 5 quote(s) verified verbatim against the paper)

### pressure

- **0.00600049 mTorr** — Measurements were performed in a vacuum chamber at an ambient pressure of 8×10−6 mbar.
  - `CLM-DEV-0064` · temperature room temperature · grade B · credibility unknown · measured · as of 2026-10-14
  - sources: SRC-00149
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)

### qualitative

- An N-polar GaN/AlGaN MOSHEMT was fabricated on a Si(100) substrate by transferring Ga-polar epilayers using surface activated bonding.
  - `CLM-DEV-0001` · grade B · credibility unknown · measured · as of 2026-09-16
  - sources: SRC-00003
- Data transfer over the signatureless thermoradiative channel achieved a rate of up to 92.16 kbps with an error rate below 10^-6.
  - `CLM-DEV-0005` · channel_type signatureless thermoradiative channel · grade B · credibility unknown · measured · as of 2026-09-18
  - sources: SRC-00008
  - ⚙ automated extraction (gemini-3.6-flash; 2 quote(s) verified verbatim against the paper)
- In a 6.7-nm-wide ribbon, the edge spectral suppression is approximately 19 meV.
  - `CLM-DEV-0007` · grade B · credibility unknown · measured · as of 2026-09-22
  - sources: SRC-00024
  - ⚙ automated extraction (gemini-3.6-flash; 2 quote(s) verified verbatim against the paper)
- In a 23-nm-wide ribbon, the edge spectral suppression is approximately 10 meV.
  - `CLM-DEV-0008` · grade B · credibility unknown · measured · as of 2026-09-22
  - sources: SRC-00024
  - ⚙ automated extraction (gemini-3.6-flash; 2 quote(s) verified verbatim against the paper)
- In a ribbon model without periodic spin-orbit coupling modulation, the calculated central gap decreases from approximately 19.5 meV at a ribbon width of 5.52 nm.
  - `CLM-DEV-0009` · grade B · credibility unknown · simulated · as of 2026-09-22
  - sources: SRC-00024
  - ⚙ automated extraction (gemini-3.6-flash; 2 quote(s) verified verbatim against the paper)
- In a ribbon model without periodic spin-orbit coupling modulation, the calculated central gap decreases to approximately 0.3 meV at a ribbon width of 17.94 nm.
  - `CLM-DEV-0010` · grade B · credibility unknown · simulated · as of 2026-09-22
  - sources: SRC-00024
  - ⚙ automated extraction (gemini-3.6-flash; 2 quote(s) verified verbatim against the paper)
- With periodic spin-orbit coupling modulation, the calculated central spectral scale remains approximately 9.4 meV for ribbon widths above approximately 11 nm.
  - `CLM-DEV-0011` · model periodic SOC modulation, ribbon_width above approximately 11 nm · grade B · credibility unknown · simulated · as of 2026-09-22
  - sources: SRC-00024
  - ⚙ automated extraction (gemini-3.6-flash; 4 quote(s) verified verbatim against the paper)
- The phase-only SIM-D 2NN with phase uncertainty standard deviation sigma_p = 0.05 rad achieves a simulated accuracy of 87.58% +/- 0.7% in the binary task.
  - `CLM-DEV-0014` · grade B · credibility unknown · simulated · as of 2026-09-28
  - sources: SRC-00041
  - ⚙ automated extraction (gemini-3.6-flash; 2 quote(s) verified verbatim against the paper)
- The phase-only SIM-D 2NN with phase uncertainty standard deviation sigma_p = 0.1 rad achieves a simulated accuracy of 86.32% +/- 1.2% in the binary task.
  - `CLM-DEV-0015` · grade B · credibility unknown · simulated · as of 2026-09-28
  - sources: SRC-00041
  - ⚙ automated extraction (gemini-3.6-flash; 2 quote(s) verified verbatim against the paper)
- A phase and amplitude SIM-D 2NN variant achieves 90.70% accuracy on the binary terrain classification task.
  - `CLM-DEV-0016` · model SIM-D2NN(Phase & Amplitude) · grade B · credibility unknown · simulated · as of 2026-09-28
  - sources: SRC-00041
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)
- For devices containing 320 to 480 atoms, HamGNN-NEGF achieves speedups of approximately 1,000-fold to 2,000-fold over conventional Full-NEGF.
  - `CLM-DEV-0018` · framework HamGNN-NEGF, baseline Full-NEGF · grade B · credibility unknown · simulated · as of 2026-09-29
  - sources: SRC-00049
  - ⚙ automated extraction (gemini-3.6-flash; 4 quote(s) verified verbatim against the paper)
- Relative to the Full-NEGF baseline, DFTH-NEGF reduces total computational time by 18.3% for the Au-benzenedithiol-Au junction.
  - `CLM-DEV-0019` · method DFTH-NEGF, baseline Full-NEGF, device Au–benzenedithiol–Au junction · grade B · credibility unknown · simulated · as of 2026-09-29
  - sources: SRC-00049
  - ⚙ automated extraction (gemini-3.6-flash; 5 quote(s) verified verbatim against the paper)
- Relative to the Full-NEGF baseline, DFTH-NEGF reduces total computational time by 27.4% for the carbon nanotube.
  - `CLM-DEV-0020` · method DFTH-NEGF, baseline Full-NEGF, device carbon nanotube · grade B · credibility unknown · simulated · as of 2026-09-29
  - sources: SRC-00049
  - ⚙ automated extraction (gemini-3.6-flash; 5 quote(s) verified verbatim against the paper)
- The photoluminescence intensity asymmetry ratio reaches 27.
  - `CLM-DEV-0029` · detection_wavelength 819 nm, temperature 10 K · grade B · credibility unknown · measured · as of 2026-09-30
  - sources: SRC-00072
  - ⚙ automated extraction (gemini-3.6-flash; 4 quote(s) verified verbatim against the paper)
- Using core loss data from CPES instead of DMEGC results in an E core design having 35% larger core volume to achieve a 300 mW/cm3 loss density target.
  - `CLM-DEV-0031` · material DMR51W, frequency 2 MHz, core_geometry E core · grade B · credibility unknown · projected · as of 2026-10-06
  - sources: SRC-00088
  - ⚙ automated extraction (gemini-3.6-flash; 5 quote(s) verified verbatim against the paper)
- At a Cr concentration of beta = 4.17% in the VCA model, the calculated anomalous Hall conductivity at the Fermi level reaches 603 S cm-1.
  - `CLM-DEV-0037` · model VCA · grade B · credibility unknown · simulated · as of 2026-10-07
  - sources: SRC-00102
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)
- The zero-field Hall resistivity of the [Mn 3Sn(2.4)/Cr(0.15)]30 sample is 3.35 uOhm cm at 300 K.
  - `CLM-DEV-0038` · grade B · credibility unknown · measured · as of 2026-10-07
  - sources: SRC-00102
  - ⚙ automated extraction (gemini-3.6-flash; 2 quote(s) verified verbatim against the paper)
- The zero-field Hall resistivity of the [Mn 3Sn(2.4)/Cr(0.15)]30 sample is 5.56 uOhm cm at 50 K.
  - `CLM-DEV-0039` · grade B · credibility unknown · measured · as of 2026-10-07
  - sources: SRC-00102
  - ⚙ automated extraction (gemini-3.6-flash; 2 quote(s) verified verbatim against the paper)
- At 300 K, the anomalous Hall conductivity of [Mn 3Sn(2.4)/Cr(0.15)]30 is 57.8 Ohm-1 cm-1.
  - `CLM-DEV-0040` · sample [Mn 3Sn(2.4)/Cr(0.15)]30 · grade B · credibility unknown · measured · as of 2026-10-07
  - sources: SRC-00102
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)
- At 300 K, the anomalous Hall conductivity of undoped MS is 39.5 Ohm-1 cm-1.
  - `CLM-DEV-0041` · grade B · credibility unknown · measured · as of 2026-10-07
  - sources: SRC-00102
  - ⚙ automated extraction (gemini-3.6-flash; 2 quote(s) verified verbatim against the paper)
- At 50 K, the anomalous Hall conductivity of [Mn 3Sn(2.4)/Cr(0.15)]30 is 184.8 Ohm-1 cm-1.
  - `CLM-DEV-0042` · sample [Mn 3Sn(2.4)/Cr(0.15)]30, temperature 50 K · grade B · credibility unknown · measured · as of 2026-10-07
  - sources: SRC-00102
  - ⚙ automated extraction (gemini-3.6-flash; 4 quote(s) verified verbatim against the paper)
- The saturation magnetization of the Co2MnGa layer in the decoupled Co2MnGa(5 nm)/Al(2 nm)/MnGa(3 nm) multilayer is 762 emu/cm3 at 300 K.
  - `CLM-DEV-0043` · structure CMG(5 nm)/Al(2 nm)/MnGa(3 nm) multilayer · grade B · credibility unknown · measured · as of 2026-10-07
  - sources: SRC-00104
  - ⚙ automated extraction (gemini-3.6-flash; 4 quote(s) verified verbatim against the paper)
- The Co2MnGa single layer exhibits an in-plane fourfold anisotropy constant Hk4 of 130.6 Oe.
  - `CLM-DEV-0044` · grade B · credibility unknown · measured · as of 2026-10-07
  - sources: SRC-00104
  - ⚙ automated extraction (gemini-3.6-flash; 2 quote(s) verified verbatim against the paper)
- The optical absorption exceeds 95% for circular nanomagnet arrays with a diameter of 205 nm in FTIR experiment.
  - `CLM-DEV-0045` · nanomagnet_geometry circular-disk metasurface, diameter 205 nm, fill_factor 25.5% · grade B · credibility unknown · measured · as of 2026-10-07
  - sources: SRC-00105
  - ⚙ automated extraction (gemini-3.6-flash; 5 quote(s) verified verbatim against the paper)
- The optical absorption exceeds 95% for circular nanomagnet arrays with a diameter of 205 nm in FDTD simulation.
  - `CLM-DEV-0046` · nanomagnet_geometry circular-disk metasurface, diameter 205 nm, fill_factor 25.5% · grade B · credibility unknown · simulated · as of 2026-10-07
  - sources: SRC-00105
  - ⚙ automated extraction (gemini-3.6-flash; 5 quote(s) verified verbatim against the paper)
- The measured absorption of the artificial spin ice nanobar array peaks at over 80%.
  - `CLM-DEV-0047` · nanomagnet_geometry ASI nanobar array · grade B · credibility unknown · measured · as of 2026-10-07
  - sources: SRC-00105
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)
- The simulated peak absorption of the artificial spin ice nanobar array exceeds 95%.
  - `CLM-DEV-0048` · nanomagnet_geometry ASI nanobar array · grade B · credibility unknown · simulated · as of 2026-10-07
  - sources: SRC-00105
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)
- The experimental peak absorption reaches approximately 80% for the rectangular bar configuration with a fill factor of 19.9%.
  - `CLM-DEV-0049` · nanomagnet_geometry rectangular bar configuration, fill_factor 19.9% · grade B · credibility unknown · measured · as of 2026-10-07
  - sources: SRC-00105
  - ⚙ automated extraction (gemini-3.6-flash; 4 quote(s) verified verbatim against the paper)
- The Kerr rotation of a continuous 20 nm permalloy reference film on the same sample is 12.5 mdeg.
  - `CLM-DEV-0050` · sample_type continuous permalloy reference region, permalloy_thickness 20 nm · grade B · credibility unknown · measured · as of 2026-10-07
  - sources: SRC-00105
  - ⚙ automated extraction (gemini-3.6-flash; 4 quote(s) verified verbatim against the paper)
- The effective field Hy between Fe and MCA is estimated to be approximately 10 Oe.
  - `CLM-DEV-0059` · field_direction y-direction · grade B · credibility unknown · measured · as of 2026-10-07
  - sources: SRC-00124
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)
- Adding an auxiliary Ag reflector and microlens-array film to the green phosphorescent OLED increased its maximum external quantum efficiency from 20% for the planar reference to 55.8%.
  - `CLM-DEV-0054` · device_structure ITO (150 nm)/HA TCN (5 nm)/TAPC (55 nm)/HATCN (5 nm)/TAPC (55 nm)/HA TCN (5 nm)/TAPC (55 nm)/TCTA (10 nm)/TCTA:B3PyMPM:Ir(ppy)2acac (25 nm, 4 wt%, co-evaporation)/B3PyMPM (50 nm)/B3PyMPM:Cs₂CO₃ (5 nm, 20 wt%)/Ag (100 nm), outcoupling_structure microlens-array film (MAF02, Lumtec), auxiliary_reflector MoO x/Ag reflector (5/100 nm) · grade B · credibility unknown · measured · as of 2026-10-08
  - sources: SRC-00122
  - ⚙ automated extraction (gemini-3.6-flash; 5 quote(s) verified verbatim against the paper)
- An orange phosphorescent OLED on a high-index microlens substrate reached a maximum external quantum efficiency of 77% when equipped with a ZnS/LiF DBR auxiliary reflector.
  - `CLM-DEV-0055` · device_stack HATCN (5 nm)/TAPC (95 nm)/HATCN (5 nm)/TAPC (95 nm)/TCTA (10 nm)/TCTA:B3PyMPM:Ir(dmppy-ph)2tmd (25 nm, 4 wt%, co-evaporation)/B3PyMPM (55 nm)/Liq (1 nm)/Al (100 nm), auxiliary_reflector 4.5 alternating ZnS (70 nm)/LiF (115 nm) pairs · grade B · credibility unknown · measured · as of 2026-10-08
  - sources: SRC-00122
  - ⚙ automated extraction (gemini-3.6-flash; 4 quote(s) verified verbatim against the paper)
- An orange phosphorescent OLED on a high-index microlens substrate reached a maximum external quantum efficiency of 61% with an Al auxiliary reflector.
  - `CLM-DEV-0056` · device_stack HATCN (5 nm)/TAPC (95 nm)/HATCN (5 nm)/TAPC (95 nm)/TCTA (10 nm)/TCTA:B3PyMPM:Ir(dmppy-ph)2tmd (25 nm, 4 wt%, co-evaporation)/B3PyMPM (55 nm)/Liq (1 nm)/Al (100 nm) · grade B · credibility unknown · measured · as of 2026-10-08
  - sources: SRC-00122
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)
- The two-state synapse under Variant A with phase-based updates achieves a test error of 2.01% on MNIST.
  - `CLM-DEV-0060` · dataset MNIST, variant Variant A, update_scheme phase-based · grade B · credibility unknown · simulated · as of 2026-10-13
  - sources: SRC-00142
  - ⚙ automated extraction (gemini-3.6-flash; 5 quote(s) verified verbatim against the paper)
- The two-state synapse under Variant B with phase-based updates achieves a test error of 1.98% on MNIST.
  - `CLM-DEV-0061` · dataset MNIST, variant Variant B, update_scheme phase-based · grade B · credibility unknown · simulated · as of 2026-10-13
  - sources: SRC-00142
  - ⚙ automated extraction (gemini-3.6-flash; 5 quote(s) verified verbatim against the paper)
- The two-state synapse under Variant A with continual updates achieves a test error of 2.24% on MNIST.
  - `CLM-DEV-0062` · dataset MNIST, variant Variant A, update_scheme continual · grade B · credibility unknown · simulated · as of 2026-10-13
  - sources: SRC-00142
  - ⚙ automated extraction (gemini-3.6-flash; 5 quote(s) verified verbatim against the paper)
- The two-state synapse under Variant B with continual updates achieves a test error of 2.30% on MNIST.
  - `CLM-DEV-0063` · dataset MNIST, variant Variant B, update_scheme continual · grade B · credibility unknown · simulated · as of 2026-10-13
  - sources: SRC-00142
  - ⚙ automated extraction (gemini-3.6-flash; 5 quote(s) verified verbatim against the paper)
- For linear amplification in the CP-OFDM ambiguity function analysis, the sidelobe floor reaches -88 dB.
  - `CLM-DEV-0065` · grade B · credibility unknown · simulated · as of 2026-10-14
  - sources: SRC-00151
  - ⚙ automated extraction (gemini-3.6-flash; 2 quote(s) verified verbatim against the paper)
- For components assigned to n = 7 and n = 8 in Device B, the FWHM-normalized peak separation RFWHM7,8 is 2.15 ± 0.03.
  - `CLM-DEV-0080` · device Device B, photon_number_pair n = 7 and n = 8 · grade B · credibility unknown · measured · as of 2026-10-23
  - sources: SRC-00223
  - ⚙ automated extraction (gemini-3.6-flash; 5 quote(s) verified verbatim against the paper)
- The longitudinal amplitude mode has a gap frequency corresponding to a gap of sqrt(2*|alpha|/mp).
  - `CLM-DEV-0083` · mode longitudinal amplitude mode · grade B · credibility unknown · simulated · as of 2026-10-27
  - sources: SRC-00242
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)
- The FEA simulation yields a peak out-of-plane displacement of 19.5 µm/V at 30.4 kHz.
  - `CLM-DEV-0103` · grade B · credibility unknown · simulated · as of 2026-11-09
  - sources: SRC-00356
  - ⚙ automated extraction (gemini-3.6-flash; 2 quote(s) verified verbatim against the paper)
- The measured static capacitance C0 of the fabricated device is 17 pF.
  - `CLM-DEV-0104` · setup on an elevated, grounded metallic pedestal · grade B · credibility unknown · measured · as of 2026-11-09
  - sources: SRC-00356
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)
- LDV measurements demonstrate a peak out-of-plane displacement of 8.5 µm/V at resonance.
  - `CLM-DEV-0105` · grade B · credibility unknown · measured · as of 2026-11-09
  - sources: SRC-00356
  - ⚙ automated extraction (gemini-3.6-flash; 2 quote(s) verified verbatim against the paper)
- The quasi-static peak out-of-plane displacement measured at 5 kHz is 145 nm/V.
  - `CLM-DEV-0106` · frequency 5 kHz · grade B · credibility unknown · measured · as of 2026-11-09
  - sources: SRC-00356
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)
- The open-circuit sensitivity (SOC) at 5 kHz is 1.4 mV/Pa.
  - `CLM-DEV-0107` · grade B · credibility unknown · measured · as of 2026-11-09
  - sources: SRC-00356
  - ⚙ automated extraction (gemini-3.6-flash; 2 quote(s) verified verbatim against the paper)
- With the back-cavity effect present, the open-circuit sensitivity (SOC) at 5 kHz is 0.78 mV/Pa.
  - `CLM-DEV-0108` · grade B · credibility unknown · measured · as of 2026-11-09
  - sources: SRC-00356
  - ⚙ automated extraction (gemini-3.6-flash; 2 quote(s) verified verbatim against the paper)
- Omitting the charge neutrality constraint distorts the electrostatic potential near the central region of tested device structures by 0.68 eV to 1.88 eV.
  - `CLM-DEV-0109` · grade B · credibility unknown · simulated · as of 2026-11-13
  - sources: SRC-00359
  - ⚙ automated extraction (gemini-3.6-flash; 2 quote(s) verified verbatim against the paper)
- The residual compensation model corrects a potential mismatch of 0.16 eV to 0.46 eV in the central region of tested device structures.
  - `CLM-DEV-0110` · grade B · credibility unknown · simulated · as of 2026-11-13
  - sources: SRC-00359
  - ⚙ automated extraction (gemini-3.6-flash; 2 quote(s) verified verbatim against the paper)
- Precision measurements of the C3-symmetric QHARS device were conducted under an applied magnetic flux density of 9 T.
  - `CLM-DEV-0118` · grade B · credibility unknown · measured · as of 2026-11-19
  - sources: SRC-00412
  - ⚙ automated extraction (gemini-3.6-flash; 2 quote(s) verified verbatim against the paper)
- Single lines are located with a mean absolute wavelength error of 0.40 nm across the band when using the combined representations.
  - `CLM-DEV-0121` · device unmodified InGaAs PIN photodiode · grade B · credibility unknown · measured · as of 2026-11-19
  - sources: SRC-00419
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)
- Two simultaneous lines are located with a mean absolute wavelength error of 0.32 nm when using combined representations.
  - `CLM-DEV-0122` · device unmodified InGaAs PIN photodiode · grade B · credibility unknown · measured · as of 2026-11-19
  - sources: SRC-00419
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)
- Averaging eight acquisitions of the same single line improves its wavelength accuracy to 0.23 nm.
  - `CLM-DEV-0123` · device unmodified InGaAs PIN photodiode · grade B · credibility unknown · measured · as of 2026-11-19
  - sources: SRC-00419
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)
- Without prior knowledge of line count, the three-slot model correctly identifies the number of lines in 98.0% of single-line spectra.
  - `CLM-DEV-0124` · grade B · credibility unknown · measured · as of 2026-11-19
  - sources: SRC-00419
  - ⚙ automated extraction (gemini-3.6-flash; 2 quote(s) verified verbatim against the paper)
- Without prior knowledge of line count, the three-slot model identifies the number of lines in 99.9% of two-line and three-line spectra.
  - `CLM-DEV-0125` · grade B · credibility unknown · measured · as of 2026-11-19
  - sources: SRC-00419
  - ⚙ automated extraction (gemini-3.6-flash; 2 quote(s) verified verbatim against the paper)

### relative deviation

- **38 percent** — At equal photon flux under 365 nm light pulses, the photocurrent increases by 38 % (potentiation).
  - `CLM-DEV-0069` · wavelength 365 nm, batch batch A, operating_voltage 0 V · grade B · credibility unknown · measured · as of 2026-10-15
  - sources: SRC-00157
  - ⚙ automated extraction (gemini-3.6-flash; 5 quote(s) verified verbatim against the paper)
- **30 percent** — Under 455 nm light pulses at higher flux, depression of the photocurrent reaches 30 %.
  - `CLM-DEV-0070` · wavelength 455 nm · grade B · credibility unknown · measured · as of 2026-10-15
  - sources: SRC-00157
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)
- **≤ 7 percent** — At equal delivered throughput, TDD-DVM with POLITE consumes up to 7% less power than full drain voltage under POLITE.
  - `CLM-DEV-0081` · link_adaptation POLITE · grade B · credibility unknown · simulated · as of 2026-10-23
  - sources: SRC-00238
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)
- **0.66 percent** — An anisotropic magnetoresistance signal ∆ρ/ρ⊥ of 0.66% was measured on the full-film NiFe/Co/Gd stack with a current of 10 mA applied along the hard axis.
  - `CLM-DEV-0082` · current 10 mA · grade B · credibility unknown · measured · as of 2026-10-27
  - sources: SRC-00241
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)
- **0.11 percent** — For the one-dimensional symmetric junction surrogate, the median relative L1 error on the electrostatic potential is 0.11%.
  - `CLM-DEV-0086` · surrogate_type one-dimensional symmetric junction surrogate · grade B · credibility unknown · simulated · as of 2026-10-29
  - sources: SRC-00269
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)
  - **live contradiction:** CFL-0096, CFL-0097 — see the open register
- **1.5 percent** — For the one-dimensional symmetric junction surrogate, the median relative L1 error on the electron density is 1.5%.
  - `CLM-DEV-0087` · surrogate_type one-dimensional symmetric junction surrogate · grade B · credibility unknown · simulated · as of 2026-10-29
  - sources: SRC-00269
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)
  - **live contradiction:** CFL-0096, CFL-0098 — see the open register
- **0.61 percent** — For the one-dimensional symmetric junction surrogate, the median relative L1 error on the hole density is 0.61%.
  - `CLM-DEV-0088` · surrogate_type one-dimensional symmetric junction surrogate · grade B · credibility unknown · simulated · as of 2026-10-29
  - sources: SRC-00269
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)
  - **live contradiction:** CFL-0097, CFL-0098 — see the open register
- **83 percent** — The optical coupling efficiency to the hollow-core ARF remains 83% throughout the optical delay line scan range.
  - `CLM-DEV-0114` · component hollow-core ARF · grade B · credibility unknown · measured · as of 2026-11-16
  - sources: SRC-00371
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)
- **3.1 percent** — NanoStack CFFET results in 3.1% higher RO frequency than FFET at iso-power at Vdd = 0.7 V without BEOL loading.
  - `CLM-DEV-0115` · architecture NanoStack CFFET, baseline FFET, vdd 0.7 V, loading without BEOL loading, circuit INVD2 based RO · grade B · credibility unknown · simulated · as of 2026-11-18
  - sources: SRC-00387
  - ⚙ automated extraction (gemini-3.6-flash; 7 quote(s) verified verbatim against the paper)

### resistance

- **≈8604 ohm** — The full-array output value of the C3-symmetric experimental device is approximately 8604 Ω.
  - `CLM-DEV-0119` · device experimental device · grade B · credibility unknown · measured · as of 2026-11-19
  - sources: SRC-00412
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)

### temperature

- **25.35 degC** — All experiments were performed at a temperature of 298.5 K.
  - `CLM-DEV-0017` · temperature_control_system VAHEAT system · grade B · credibility unknown · measured · as of 2026-09-29
  - sources: SRC-00046
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)
- **81.85 degC** — At 10 s after the onset of cooling, the temperature of the Cu plate on the metasurface device is 355 K.
  - `CLM-DEV-0032` · time_after_cooling_onset 10 s · grade B · credibility unknown · measured · as of 2026-10-06
  - sources: SRC-00089
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)
- **84.85 degC** — At 10 s after the onset of cooling, the temperature of the Cu plate on the control device is 358 K.
  - `CLM-DEV-0033` · time_after_cooling_onset 10 s · grade B · credibility unknown · measured · as of 2026-10-06
  - sources: SRC-00089
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)
- **≈-204.15 degC** — The SCO metastable HS* state relaxes back to LS at TLIESST ≈ 69 K upon heating in the dark.
  - `CLM-DEV-0035` · relaxation_temperature TLIESST · grade B · credibility unknown · measured · as of 2026-10-06
  - sources: SRC-00094
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)
- **≈-257.65 degC** — The critical temperature Tc of NbN/I/FePt is approximately 15.5 K.
  - `CLM-DEV-0076` · sample NbN/I/FePt · grade B · credibility unknown · measured · as of 2026-10-22
  - sources: SRC-00204
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)
- **-271.65 degC** — The experimental QHARS device was tested at a cryogenic temperature of 1.5 K.
  - `CLM-DEV-0117` · device QHARS device · grade B · credibility unknown · measured · as of 2026-11-19
  - sources: SRC-00412
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)

### temperature delta

- **30.4 K** — At a gate drive EMF of 1.50 V, the memory-on ASM-HEMT simulation yields a junction temperature rise of 30.4 K.
  - `CLM-DEV-0024` · gate_bias_vgs -2.7 V · grade B · credibility unknown · simulated · as of 2026-09-30
  - sources: SRC-00054
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)
- **3 K** — The temperature difference between the Cu plates on the metasurface and control devices at 10 s after the onset of cooling is 3.0 K.
  - `CLM-DEV-0034` · time_after_cooling_onset 10 s · grade B · credibility unknown · measured · as of 2026-10-06
  - sources: SRC-00089
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)
- **1.35 K** — The temperature rise caused by applying the AC current to the Pt injector at 2 K was estimated to be 1.35 K.
  - `CLM-DEV-0095` · component Pt injector · grade B · credibility unknown · simulated · as of 2026-11-09
  - sources: SRC-00325
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)
  - **live contradiction:** CFL-0118, CFL-0119, CFL-0120 — see the open register
- **0.96 K** — The temperature rise caused by applying the AC current to the Pt injector at 3 K was estimated to be 0.96 K.
  - `CLM-DEV-0096` · component Pt injector · grade B · credibility unknown · simulated · as of 2026-11-09
  - sources: SRC-00325
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)
  - **live contradiction:** CFL-0118, CFL-0121, CFL-0122 — see the open register
- **0.75 K** — The temperature rise caused by applying the AC current to the Pt injector at 4 K was estimated to be 0.75 K.
  - `CLM-DEV-0097` · component Pt injector · grade B · credibility unknown · simulated · as of 2026-11-09
  - sources: SRC-00325
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)
  - **live contradiction:** CFL-0119, CFL-0121, CFL-0123 — see the open register
- **0.71 K** — The temperature rise caused by applying the AC current to the Pt injector at 5 K was estimated to be 0.71 K.
  - `CLM-DEV-0098` · component Pt injector · grade B · credibility unknown · simulated · as of 2026-11-09
  - sources: SRC-00325
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)
  - **live contradiction:** CFL-0120, CFL-0122, CFL-0123 — see the open register

### time

- **1.504e+06 ns** — Under the memory-on ASM-HEMT simulation, mode 1 has a time constant of 1504 µs.
  - `CLM-DEV-0021` · mode 1, character thermal (mount), operating_point Memory-on ASM-HEMT at A2 = 0.3 + 0.1j , gate drive 1.5 V · grade B · credibility unknown · simulated · as of 2026-09-30
  - sources: SRC-00054
  - ⚙ automated extraction (gemini-3.6-flash; 5 quote(s) verified verbatim against the paper)
- **14600 ns** — In the memory-on ASM-HEMT model simulation at gate drive 1.5 V, mode 3 (the linearized trap mode) has a time constant of 14.6 µs.
  - `CLM-DEV-0022` · mode 3, character trap, linearized, operating_point Memory-on ASM-HEMT at A2 = 0.3 + 0.1j , gate drive 1.5 V · grade B · credibility unknown · simulated · as of 2026-09-30
  - sources: SRC-00054
  - ⚙ automated extraction (gemini-3.6-flash; 5 quote(s) verified verbatim against the paper)
- **6010 ns** — For the memory-on ASM-HEMT simulation, the channel thermal mode (mode 4) has a time constant of 6.01 µs.
  - `CLM-DEV-0023` · mode 4, character thermal (channel), operating_point Memory-on ASM-HEMT at A2 = 0.3 + 0.1j , gate drive 1.5 V · grade B · credibility unknown · simulated · as of 2026-09-30
  - sources: SRC-00054
  - ⚙ automated extraction (gemini-3.6-flash; 5 quote(s) verified verbatim against the paper)
- **1321 ns** — At an operating frequency of 146 MHz, the simulated delay time of the SAW sensor is 1.321 µs.
  - `CLM-DEV-0051` · frequency 146 MHz · grade B · credibility unknown · simulated · as of 2026-10-08
  - sources: SRC-00110
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)
- **1357 ns** — At an operating frequency of 146 MHz, the measured delay time of the SAW sensor is 1.357 µs.
  - `CLM-DEV-0052` · frequency 146 MHz · grade B · credibility unknown · measured · as of 2026-10-08
  - sources: SRC-00110
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)
- **≈6e+10 ns** — Training the MLP surrogate model takes approximately 1 minute on a laptop with an Intel Core i5-13600H CPU using the MATLAB Deep Learning Toolbox.
  - `CLM-DEV-0066` · software MATLAB Deep Learning Toolbox · grade B · credibility unknown · simulated · as of 2026-10-15
  - sources: SRC-00154
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)
- **2260 ns** — For the n-type base with an excess carrier boundary concentration of 1016 cm-3, the extended theory calculates a minority-carrier base transit time of 2.26 µs when the n-base width is 500 µm.
  - `CLM-DEV-0078` · injection_level high injection (𝛿𝛿0 = 1016 cm-3) · grade B · credibility unknown · simulated · as of 2026-10-23
  - sources: SRC-00222
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)
- **0.007 ns** — The instrument response time constant (full-width at half maximum) of the time-resolved quantum infrared spectroscopy system is 7.0 ± 0.4 ps.
  - `CLM-DEV-0089` · sample SESAM · grade B · credibility unknown · measured · as of 2026-11-04
  - sources: SRC-00296
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)
  - **live contradiction:** CFL-0113, CFL-0114 — see the open register
- **0.0081 ns** — The fast recovery time of carrier dynamics in the SESAM is 8.1 ± 1.3 ps.
  - `CLM-DEV-0090` · sample SESAM, decay_component fast recovery time 𝜏1 · grade B · credibility unknown · measured · as of 2026-11-04
  - sources: SRC-00296
  - ⚙ automated extraction (gemini-3.6-flash; 4 quote(s) verified verbatim against the paper)
  - **live contradiction:** CFL-0113 — see the open register
- **0.0779 ns** — The slow recovery time of carrier dynamics in the SESAM is 77.9 ± 8.3 ps.
  - `CLM-DEV-0091` · sample SESAM, decay_component slow recovery time 𝜏2 · grade B · credibility unknown · measured · as of 2026-11-04
  - sources: SRC-00296
  - ⚙ automated extraction (gemini-3.6-flash; 4 quote(s) verified verbatim against the paper)
  - **live contradiction:** CFL-0114 — see the open register
- **≤ 8e+08 ns** — At 168 MHz, a complete signing operation took under 0.8 s.
  - `CLM-DEV-0094` · operation complete signing operation · grade B · credibility unknown · measured · as of 2026-11-05
  - sources: SRC-00316
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)
- **4.16e+12 ns** — DeltaChargeNet requires an inference time of 4160 seconds on a structure containing 10648 atoms using an NVIDIA RTX 3090 Ti GPU.
  - `CLM-DEV-0111` · atom_count 10648 atoms, gpu NVIDIA RTX 3090 Ti GPU (24 GB), system Hg0.5Cd0.5Te cubic supercells · grade B · credibility unknown · simulated · as of 2026-11-13
  - sources: SRC-00359
  - ⚙ automated extraction (gemini-3.6-flash; 5 quote(s) verified verbatim against the paper)
- **≈1.2e+10 ns** — Using an AI surrogate model to perform 5000 Monte Carlo fittings takes approximately 12 seconds on a personal computer without parallelization.
  - `CLM-DEV-0116` · method AI surrogate to perform 5000 MC fittings, parallelization without any parallelization · grade B · credibility unknown · simulated · as of 2026-11-19
  - sources: SRC-00404
  - ⚙ automated extraction (gemini-3.6-flash; 4 quote(s) verified verbatim against the paper)
- **≈0.15 ns** — With 50% PDE, the system timing jitter is approximately 150 ps full width at half maximum (FWHM).
  - `CLM-DEV-0129` · measurement_type full width at half maximum (FWHM) · grade B · credibility unknown · measured · as of 2026-11-27
  - sources: SRC-00484
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)

### voltage

- **≈85 V** — In the flat state of the nanogap metasurface, the peak gap voltage reaches approximately 85 V at an incident peak electric field of 150 kV/cm.
  - `CLM-DEV-0006` · incident_peak_electric_field 150 kV/cm · grade B · credibility unknown · measured · as of 2026-09-18
  - sources: SRC-00010
  - ⚙ automated extraction (gemini-3.6-flash; 2 quote(s) verified verbatim against the paper)
- **12.65 V** — The two-probe VO2 thin film device at 330 K undergoes an abrupt insulator-metal transition (set) at a threshold voltage of 12.65 V.
  - `CLM-DEV-0026` · device_type VO2 thin film device, temperature 330 K, transition_type set · grade B · credibility unknown · measured · as of 2026-10-01
  - sources: SRC-00061
  - ⚙ automated extraction (gemini-3.6-flash; 5 quote(s) verified verbatim against the paper)
- **1.53 V** — The VO2 thin film device resets back to a homogeneous insulator at a voltage of 1.53 V.
  - `CLM-DEV-0027` · device_type VO2 thin film device, temperature 330 K, transition_type reset · grade B · credibility unknown · measured · as of 2026-10-01
  - sources: SRC-00061
  - ⚙ automated extraction (gemini-3.6-flash; 5 quote(s) verified verbatim against the paper)
- **0.47 V** — The open-circuit voltage of the pristine Gr/n-Si solar cell under illumination is 0.47 V.
  - `CLM-DEV-0067` · device_architecture Gr/n-Si, illumination AM 1.5G, 100 mW cm⁻² · grade B · credibility unknown · measured · as of 2026-10-15
  - sources: SRC-00155
  - ⚙ automated extraction (gemini-3.6-flash; 4 quote(s) verified verbatim against the paper)
- **≈0.069 V** — The interlayer potential P in bilayer R-WSe2 is estimated to be 69 mV.
  - `CLM-DEV-0120` · interlayer_distance 0.6 nm · grade B · credibility unknown · measured · as of 2026-11-19
  - sources: SRC-00414
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)
- **≈42 V** — The simulated device exhibits a punch-through voltage of approximately 42 V.
  - `CLM-DEV-0128` · voltage_type punch-through voltage (Vpt) · grade B · credibility unknown · simulated · as of 2026-11-27
  - sources: SRC-00484
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)

### wavelength

- **0.488 um** — The laser wavelength used in the BLS measurements was 488 nm.
  - `CLM-DEV-0074` · power 2 mW · grade B · credibility unknown · measured · as of 2026-10-16
  - sources: SRC-00183
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)
- **0.167 um** — At a spin-wave frequency of 5.2 GHz, micromagnetic simulations show a spin-wave wavelength of 167 nm.
  - `CLM-DEV-0126` · frequency 5.2 GHz · grade B · credibility unknown · simulated · as of 2026-11-20
  - sources: SRC-00426
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)
- **0.1 um** — At a spin-wave frequency of 7.845 GHz, micromagnetic simulations confirm a spin-wave wavelength of 100 nm.
  - `CLM-DEV-0127` · frequency 7.845 GHz · grade B · credibility unknown · simulated · as of 2026-11-20
  - sources: SRC-00426
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)

## Live contradictions in this layer

Shown here, not in an appendix: a reader of this page must see the disagreement without navigating elsewhere.

- `CFL-0096` — relative_deviation: _unexamined; classification pending_
  - claims: CLM-DEV-0086, CLM-DEV-0087
  - missing data: `not yet named`
- `CFL-0097` — relative_deviation: _unexamined; classification pending_
  - claims: CLM-DEV-0086, CLM-DEV-0088
  - missing data: `not yet named`
- `CFL-0098` — relative_deviation: _unexamined; classification pending_
  - claims: CLM-DEV-0087, CLM-DEV-0088
  - missing data: `not yet named`
- `CFL-0113` — time: _unexamined; classification pending_
  - claims: CLM-DEV-0089, CLM-DEV-0090
  - missing data: `not yet named`
- `CFL-0114` — time: _unexamined; classification pending_
  - claims: CLM-DEV-0089, CLM-DEV-0091
  - missing data: `not yet named`
- `CFL-0116` — length_device: _unexamined; classification pending_
  - claims: CLM-DEV-0092, CLM-DEV-0093
  - missing data: `not yet named`
- `CFL-0118` — temperature_delta: _unexamined; classification pending_
  - claims: CLM-DEV-0095, CLM-DEV-0096
  - missing data: `not yet named`
- `CFL-0119` — temperature_delta: _unexamined; classification pending_
  - claims: CLM-DEV-0095, CLM-DEV-0097
  - missing data: `not yet named`
- `CFL-0120` — temperature_delta: _unexamined; classification pending_
  - claims: CLM-DEV-0095, CLM-DEV-0098
  - missing data: `not yet named`
- `CFL-0121` — temperature_delta: _unexamined; classification pending_
  - claims: CLM-DEV-0096, CLM-DEV-0097
  - missing data: `not yet named`
- `CFL-0122` — temperature_delta: _unexamined; classification pending_
  - claims: CLM-DEV-0096, CLM-DEV-0098
  - missing data: `not yet named`
- `CFL-0123` — temperature_delta: _unexamined; classification pending_
  - claims: CLM-DEV-0097, CLM-DEV-0098
  - missing data: `not yet named`
- `CFL-0136` — length_device: _unexamined; classification pending_
  - claims: CLM-DEV-0112, CLM-DEV-0113
  - missing data: `not yet named`

## Evidence base

- claims: 127
- grades: {'B': 127}
- distinct sources: 54
