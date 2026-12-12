# Packaging — state of the art

Topic code `PKG`. Last reviewed 2026-12-12.

> Derived from the claim ledger. Every statement traces to a claim; nothing here is composed freehand.

## Current position

### power

- **6.71e-12 W** — The CMOS inverter on flexible PI substrate exhibits an average static power consumption of 6.71 pW at VDD = 5 V.
  - `CLM-PKG-0014` · circuit inverter, vdd 5 V · grade B · credibility unknown · measured · as of 2026-12-03
  - sources: SRC-00516
  - ⚙ automated extraction (gemini-3.6-flash; 4 quote(s) verified verbatim against the paper)

### qualitative

- HBF-Sim achieves 139.285 GB/s of array-service bandwidth when scaled to 16 channels.
  - `CLM-PKG-0001` · channel_count 16 channels, subarrays_per_channel 32 subarrays, read_latency 15 µs · grade B · credibility unknown · simulated · as of 2026-09-24
  - sources: SRC-00034
  - ⚙ automated extraction (gemini-3.6-flash; 5 quote(s) verified verbatim against the paper)
- At kb=2.33, the final optimized crosstalk reached -24.3 dB.
  - `CLM-PKG-0005` · grade B · credibility unknown · measured · as of 2026-10-22
  - sources: SRC-00208
  - ⚙ automated extraction (gemini-3.6-flash; 2 quote(s) verified verbatim against the paper)
- At kb=3.09, the final optimized crosstalk reached -24.5 dB.
  - `CLM-PKG-0006` · grade B · credibility unknown · measured · as of 2026-10-22
  - sources: SRC-00208
  - ⚙ automated extraction (gemini-3.6-flash; 2 quote(s) verified verbatim against the paper)
- Under simultaneous illumination, the average OFF/ON ratio was optimized from -8.33 dB to -17.02 dB.
  - `CLM-PKG-0007` · kb 2, illumination simultaneous illumination · grade B · credibility unknown · measured · as of 2026-10-22
  - sources: SRC-00208
  - ⚙ automated extraction (gemini-3.6-flash; 4 quote(s) verified verbatim against the paper)
- The average loss due to pixel optimization was -1.24 dB.
  - `CLM-PKG-0008` · optimization_type pixel-by-pixel optimization · grade B · credibility unknown · measured · as of 2026-10-22
  - sources: SRC-00208
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)
- For multi-output pattern A, the optimized worst-case crosstalk reached -18.3 dB.
  - `CLM-PKG-0009` · grade B · credibility unknown · measured · as of 2026-10-22
  - sources: SRC-00208
  - ⚙ automated extraction (gemini-3.6-flash; 2 quote(s) verified verbatim against the paper)
- For multi-output pattern B, the optimized worst-case crosstalk reached -19.4 dB.
  - `CLM-PKG-0010` · grade B · credibility unknown · measured · as of 2026-10-22
  - sources: SRC-00208
  - ⚙ automated extraction (gemini-3.6-flash; 2 quote(s) verified verbatim against the paper)
- For multi-output pattern D, the optimized worst-case crosstalk reached -19.6 dB.
  - `CLM-PKG-0011` · grade B · credibility unknown · measured · as of 2026-10-22
  - sources: SRC-00208
  - ⚙ automated extraction (gemini-3.6-flash; 2 quote(s) verified verbatim against the paper)
- Under split-port OBM (DP-attn. + EP) with equal KV capacity on DeepSeek-V4-Pro, cluster weight HBM is reduced by 8.44 PB (82%) relative to the HBM baseline.
  - `CLM-PKG-0012` · system OBM (DP-attn. + EP), model DeepSeek-V4-Pro · grade B · credibility unknown · simulated · as of 2026-11-12
  - sources: SRC-00352
  - ⚙ automated extraction (gemini-3.6-flash; 5 quote(s) verified verbatim against the paper)
- An addition of 1% Zr to Cu results in a grain size of 57 nm.
  - `CLM-PKG-0018` · grade B · credibility unknown · measured · as of 2026-12-09
  - sources: SRC-00554
  - ⚙ automated extraction (gemini-3.6-flash; 2 quote(s) verified verbatim against the paper)
- An addition of 1% Ta to Cu results in a grain size of 109 nm.
  - `CLM-PKG-0019` · grade B · credibility unknown · measured · as of 2026-12-09
  - sources: SRC-00554
  - ⚙ automated extraction (gemini-3.6-flash; 2 quote(s) verified verbatim against the paper)
- An addition of 1% W to Cu leads to a grain size of 117 nm.
  - `CLM-PKG-0020` · grade B · credibility unknown · measured · as of 2026-12-09
  - sources: SRC-00554
  - ⚙ automated extraction (gemini-3.6-flash; 2 quote(s) verified verbatim against the paper)

### relative deviation

- **≤ ≈35 percent** — The brightness and EQE of the transferred chips undergo a maximum decrease of approximately 35% after the D-DLAT process.
  - `CLM-PKG-0004` · process D-DLAT, device transferred chips · grade B · credibility unknown · measured · as of 2026-10-15
  - sources: SRC-00160
  - ⚙ automated extraction (gemini-3.6-flash; 4 quote(s) verified verbatim against the paper)
- **8.84 percent** — The generated gem5 models show a mean absolute relative error of 8.84% in cycle counts compared to Verilator RTL simulation across 45 workload configurations.
  - `CLM-PKG-0013` · workload_configurations_count 45 · grade B · credibility unknown · simulated · as of 2026-12-02
  - sources: SRC-00502
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)

### throughput tool

- **1.18656e+15 wph** — ASU achieves 41.2 GB/s of sequential read bandwidth.
  - `CLM-PKG-0015` · system ASU, access_pattern sequential read · grade B · credibility unknown · measured · as of 2026-12-09
  - sources: SRC-00550
  - ⚙ automated extraction (gemini-3.6-flash; 4 quote(s) verified verbatim against the paper)
  - **live contradiction:** CFL-0202 — see the open register
- **1.16064e+15 wph** — ASU achieves 40.3 GB/s of sequential write bandwidth without replication.
  - `CLM-PKG-0016` · system ASU, replication without replication, access_pattern sequential write · grade B · credibility unknown · measured · as of 2026-12-09
  - sources: SRC-00550
  - ⚙ automated extraction (gemini-3.6-flash; 5 quote(s) verified verbatim against the paper)
  - **live contradiction:** CFL-0203 — see the open register
- **5.7024e+14 wph** — ASU achieves 19.8 GB/s of sequential write bandwidth with replication enabled.
  - `CLM-PKG-0017` · system ASU · grade B · credibility unknown · measured · as of 2026-12-09
  - sources: SRC-00550
  - ⚙ automated extraction (gemini-3.6-flash; 3 quote(s) verified verbatim against the paper)
  - **live contradiction:** CFL-0202, CFL-0203 — see the open register

### time

- **2.4995e+08 ns** — The captured Qwen3-1.7B decode sequence completes in 249.95 ms during execution in HBF-Sim.
  - `CLM-PKG-0002` · model Qwen3-1.7B, channels 16 channels, erase_latency 2000 µs · grade B · credibility unknown · simulated · as of 2026-09-24
  - sources: SRC-00034
  - ⚙ automated extraction (gemini-3.6-flash; 5 quote(s) verified verbatim against the paper)

### wavelength

- **0.001 um** — The EL emission peak of the D-DLAT sample is red-shifted by 1 nm under an injection current of 9 mA.
  - `CLM-PKG-0003` · injection_current 9 mA, sample_type D-DLAT sample · grade B · credibility unknown · measured · as of 2026-10-15
  - sources: SRC-00160
  - ⚙ automated extraction (gemini-3.6-flash; 4 quote(s) verified verbatim against the paper)

## Live contradictions in this layer

Shown here, not in an appendix: a reader of this page must see the disagreement without navigating elsewhere.

- `CFL-0202` — throughput_tool: _unexamined; classification pending_
  - claims: CLM-PKG-0015, CLM-PKG-0017
  - missing data: `not yet named`
- `CFL-0203` — throughput_tool: _unexamined; classification pending_
  - claims: CLM-PKG-0016, CLM-PKG-0017
  - missing data: `not yet named`

## Evidence base

- claims: 20
- grades: {'B': 20}
- distinct sources: 8
