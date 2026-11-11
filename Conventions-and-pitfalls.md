Everything in the ALEPH EDM4hep files and the ntuple-production code that is easy to get wrong, in one place. Code links point to [aleph-flavour-lab/ntuple-production](https://github.com/aleph-flavour-lab/ntuple-production) at commit `f20412e` (main, 2026-11-05).

**Status tags:** **[code]** read in the code at the link · **[docs]** from the cited document · **[measured]** counted on files · **[inferred]** our conclusion, not verified.
EF = ALEPH energy flow (`RecoParticles`, type in `ParticleID.type`); RP = RecoParticle; KBESTM = ALPHA's best track → MC-particle match; MINI = ALEPH Mini-DST.

## Indices and links

- **`RecoParticle.tracks_begin` is not a `Tracks` index.** It indexes the relation `_RecoParticles_tracks`, whose `.index` is the `Tracks` index; the converter does not write the relation in track order. Use `reindexByRPLink` / `trackStatesByRPLink`, or the stored `pfcand_trackIdx`. [code](https://github.com/aleph-flavour-lab/ntuple-production/blob/f20412e283789d17f74eb181471408344d2f1f65/src/analyzer.h#L925-L960)
- **"Has a track" = `tracks_begin != tracks_end`.** A neutral's `tracks_begin` is in range but meaningless; a `< size` test reads another particle's track. [code](https://github.com/aleph-flavour-lab/ntuple-production/blob/f20412e283789d17f74eb181471408344d2f1f65/src/analyzer.h#L1135-L1138)
- **`Tracks` holds every reconstructed track**, including those the energy flow rejects (39 % of the tracks in Z → qq simulation, mostly |d0| > 2 cm or |z0| > 10 cm, or fewer than 4 TPC hits). [measured] Apply a track selection (`select_tracks_baseline`).
- **Filtered particle collections** (`filterParticles`, e.g. stage1's `AnalysisParticles`) have their own relation and their own `ParticleID` copy (index it with the subset's `.pid`, not the file's `ParticleID`), and their cluster ranges are emptied. [code](https://github.com/aleph-flavour-lab/ntuple-production/blob/f20412e283789d17f74eb181471408344d2f1f65/src/analyzer.h#L555-L642)
- **Charged EF objects never point to a calorimeter cluster** (types 0–3, all files checked); only photons, LCAL and SiCAL objects do. [measured]
- **No RP → MC link exists**: the truth of a PF candidate goes through its track (`trk_true*[pfcand_trackIdx]`). [measured]
- **ALEPH's V0 list (`--alephV0s`):** `yv0_trk{Pos,Neg}_origIdx` reach the track through the daughter's EF object, so a daughter without one reads −1; `V0Particles.tracks` is empty. [docs: [src/README.md](https://github.com/aleph-flavour-lab/ntuple-production/blob/f20412e283789d17f74eb181471408344d2f1f65/src/README.md); measured] On MINI input, when ALPHA's V0 recomputation fails, some `yv0_*` values keep those of the previous candidate, possibly of an earlier event, without a flag; the MINI keeps at most 29 V0s per event in 1994 data (version 202), 50 in simulation. [docs: same]
- **`trk_trueIdx`, `trk_trueMotherIdx`** index `MCParticles`, which stage1 does not write: meaningful only for comparisons within one event. [docs: same]

## Track parameters: signs, units, reference points

- **Units:** cm, GeV, T. pT = 0.0029979 · B / |ω| with ω in 1/cm. `trackLength` in cm. `Beamspot_x/y/z` are in units of 10 µm, `Beamspot_*_cm` in cm. [code](https://github.com/aleph-flavour-lab/ntuple-production/blob/f20412e283789d17f74eb181471408344d2f1f65/src/aleph_units.h#L1-L13)
- **Sign convention:** the stored track states carry ALEPH's signs of d0 and ω. [`flipD0_copy`](https://github.com/aleph-flavour-lab/ntuple-production/blob/f20412e283789d17f74eb181471408344d2f1f65/src/analyzer.h#L965-L989) flips d0, ω and the matching covariance terms to the LCIO convention the vertex fitters expect; after the flip the charge is +sign(ω). `pfcand_d0/z0` are in the LCIO convention. [code; docs]
- **Reference point:** the stored states are perigees at x = y = 0. The data beam spot is not at the origin (≈ 0.65 mm away in 1994) [measured], while the simulation has it at the origin: reference impact parameters to the per-run beam spot (`get_beamspot`) in data. `pfcand_d0/z0` are origin-referenced; `pfcand_dxy/dz` are referenced to the primary vertex. [code; docs]
- **EF momentum of a V0-daughter object (type 3) is not the perigee momentum:** it is the track's momentum at the point of closest approach to the V0 decay vertex (same helix, rotated direction). Ordinary charged EF objects carry the perigee momentum. [measured; docs: ALEPH ENFLW] For track kinematics use the track state.
- **Field:** the code uses the constant 1.5 T; the per-event `EVT_Bz` is available. Run 28125 (field +1.1 %) is vetoed in the run list. [code; docs]
- **Beam energy:** `EVT_Ebeam` from `RunInformation` (45.572 GeV in data, 45.600 GeV in simulation); the xE branches use the fixed 45.6 GeV. The `RunInformation` words sit at different positions in data (8 values) and simulation (4 values); read them with `alephRunInfo`. [code; measured]
- **PDG signs:** +11 = e⁻, +211 = π⁺.

## Sentinel values

| Value | Where |
|---|---|
| −999 | `trk_dEdx_*`, `trk_true*`, other `AlephVars` outputs: not available |
| −9 | `pfcand_d0/z0`, covariances, `pfcand_dEdx_*` for neutrals or invalid dE/dx — **inside the physical d0/z0 range**: test the track link, not a range |
| −1 | `pfcand_trackIdx`, `*_origIdx`, `<leg>_dEdx_*`, track χ² and hit numbers: no track / missing |
| 0 | `trk_truePdg`: no KBESTM match |

## Energy-flow types

- 0 charged hadron, 1 electron, 2 muon, 3 track of an ALEPH V0, 4 photon, 5 neutral hadron, 7 LCAL, 8 SiCAL; 6 never occurs. [code](https://github.com/aleph-flavour-lab/ntuple-production/blob/f20412e283789d17f74eb181471408344d2f1f65/src/analyzer.h#L549-L553)
- Type 3 is neither hadron nor lepton (it includes conversion electrons); a "charged hadron" requirement (type 0) drops it.
- The electron (1) and muon (2) types appear only above about 1 GeV. [measured] **The electron type uses no dE/dx**, only ECAL shower shapes [code]; selecting on EF types reshapes the momentum spectrum and leaves only small dE/dx correlations at fixed momentum [measured]: [Ztautau one prong, section 1](Ztautau-one-prong#1-what-the-ef-types-use-no-dedx).
- LCAL and SiCAL objects (7, 8) are poorly simulated and noisy in some data runs; stage1 leaves them out of its analysis particles. [code]

## Photons and other neutral objects

Relevant for any π⁰ reconstruction. [measured unless tagged]
- **π⁰ → γγ peak, data below simulation:** in the barrel (|cos θ| < 0.70) the peak in data is 3–5 % below the simulation at 1–5 GeV (Y15224 data / simulation: 0.950 ± 0.004 at 1.2 GeV, 0.970 ± 0.005 at 4.6 GeV); endcap (0.80–0.95) 0–3.5 % below; η → γγ 2–4 % below.
- **Cause, on the simulation side:** the simulation's cluster → EF-photon energy correction overshoots the true photon energy (EF / true: 1.10 at 1–1.4 GeV, 1.05 at 2–3 GeV, 1.02 at 8–11 GeV, barrel), while the raw cluster energy is 2–4 % below the truth.
- **Two photon calibrations in data:** Y15224 (MINI 202) uses the same photon-correction parametrisation as the simulation (ALEPH bank EGOZ, with data constants); ZD (MINI 205) applies an extra data-only photon rescaling (−4 % at 0.5 GeV to +1.6 % at 30–45 GeV) and puts the π⁰ peak further from the simulation below about 6 GeV. [measured; docs: ALEPHLIB `CORAD94`]
- **Neutral-object multiplicity is poorly simulated:** in hadronic events data have more EF neutral objects than the simulation (mean 19.7 against 18.5; data/simulation 0.75 at 8 objects rising to 1.4 at 30).
- **Spurious neutral hadrons:** in τ → 3-prong hemispheres there are 0.34–0.41 EF neutral hadrons regardless of the true π⁰ or K⁰ content, so most of them are not real particles [measured rate; inferred: calorimeter fluctuations]. EF photons do follow the true π⁰ count (0.29 / 1.64 / 2.92 photons for 0 / 1 / ≥ 2 true π⁰).
- **Low-energy neutrals:** stage1's analysis particles drop EF photons and neutral hadrons below 1 GeV. [code]
- **No clusters in high-multiplicity Y15224 events:** events with class 6 (≥ 8 good tracks) and without class 15 or 24 have no ECAL or HCAL clusters in 98.5–98.8 % of cases; the EF photons are there, without a cluster. ZD data and simulation are fine. [measured; cause inferred: the MINI 202 lacks the compressed calorimeter banks there]
- **Clusters carry only energy, θ and φ** (no position, error or shape). In ZD data and in the l2e-prod-v1 KK2F lepton files the ECAL cluster angles are computed from the origin, not the event vertex. [measured; code]

## dE/dx

Details on the [dE/dx](dEdx) page.
- Two families: `dEdxWiresPID`/`dEdxPadsPID` (ALPHA hypotheses, use these) and `dEdxWires`/`dEdxPads` (dummy 1 GeV hypothesis; its error is not a per-hypothesis resolution). stage1's `pfcand_dEdx_*`, `pfcand_PID_pval_*` and `<leg>_dEdx_*` on main come from the second family.
- Error code 5 (expected value 0) for low-momentum K and p; 3 runs without calibration (error code 4), vetoed by the run list.
- The ALEPH lepton-pair MINI tapes Y14268 have no pad dE/dx.
- In simulation, check whether ALPHA would use QDEDXM or the detector simulation for your tapes (TPC simulation version).
- **Pull calibration differs between data and simulation** for lepton tracks in two-track events (data: Bhabha, μ-pair and τ-like events; simulation: τ pairs): robust width of the wire pulls (half the 16–84 % range) 0.86–0.94 in data, 1.16–1.20 in simulation; median electron pull_e (wire pull for the electron hypothesis, `trk_dEdx_wires_pull_ele`) about 0 in data, +0.4 to +0.7 in simulation. A fraction beyond a fixed pull cut is therefore not comparable between data and simulation. [measured; cause not studied]
- **Unphysical very low dE/dx in data:** 0.1–0.6 % of the tracks above 2 GeV (depending on EF type; events with ≤ 4 charged particles) have a wire dE/dx of about 0.15 MIP (pull_e < −10), spread over 124 runs; the simulation has none. [measured; cause not studied]

## Truth (simulation)

- **`generatorStatus` is ALEPH's history code**, 10000 · KS + (row of the mother + 1) for generator particles, < 10000 for detector-simulation secondaries; never select `generatorStatus == 1`. Walk decay chains with the parents/daughters relations. [measured]
- The truth helpers follow only the first parent; `trk_trueMotherPdg` is a quark for a hadron from the string. [code; docs]
- `trk_truePdg = 0` is "no KBESTM match", not a fake track: real low-momentum pions fail the hit requirement. [docs]
- `trackMCLink` weights are coordinate fractions and can exceed 1; the links are ordered by the first coordinate met, not by quality; the highest-weight link is not a safe general label. [docs]
- The a₀(980) has PDG code 9000211 in one converter version and 10211 in another. [measured]

## Event level

- **Class word:** `ClassBitset`, class N = bit N − 1. [code](https://github.com/aleph-flavour-lab/ntuple-production/blob/f20412e283789d17f74eb181471408344d2f1f65/src/analyzer.h#L131-L154)
- **Classes 11 and 14** (ECAL / LCAL high voltage on) are never set in the simulation (73–98 % of data events): never require them in a selection applied to simulation. [measured]
- stage1 keeps class 16 (hadronic) in data and Z → qq of one flavour in simulation, and clusters every event into exactly two jets. [code]
- The run list applies to data only; the luminosity it returns covers all selected runs and does not follow `--fraction`, file subsets or failed jobs. [docs: [src/README.md](https://github.com/aleph-flavour-lab/ntuple-production/blob/f20412e283789d17f74eb181471408344d2f1f65/src/README.md)]

## Samples

- **(run, event) is not unique across simulated files** (e.g. run 10, events 1–100000, in several τ and μμ files): key events by (file, run, event). [measured]
- **Re-simulated tapes:** the τ files ZM4020.937 and ZM4021.95 and the μμ files ZM4020_924, ZM4021_17 re-simulate generated events of other files; l2e-prod-v1's `ZM4211_*` μμ files repeat others; `QQB/HQQZ94AC0/AC1` are model variants that share generated events with part of `QQB/NOMINAL`. They are not extra statistics. [measured]
- **ALEPH tape Y14268 is a mixed lepton-pair tape** (μμ, ττ, Bhabha segments). [docs: ALEPH run database]
- **`/eos/experiment/aleph/EDM4HEP/MC/1994/`** holds an older conversion without the dE/dx hypothesis collections; stage1 and the examples stop on it with an error. [measured; code]

## Running the code

- Arguments of the analysis script go after `--`: `fccanalysis run stage1.py -- --tag T --doData`; an unknown option is an error. [code]
- Build and run with the key4hep stack the build used (2025-05-29 recommended); without `FCCAnalyses/.fccana/stack_pin`, `source setup.sh` takes the latest release and the libraries mismatch. A changed stack needs a new shell and `fccanalysis build --clean-build`. [docs: [README.md](https://github.com/aleph-flavour-lab/ntuple-production/blob/f20412e283789d17f74eb181471408344d2f1f65/README.md)]
- Outputs written with the 2026-04-08 stack are zstd-compressed and unreadable by the uproot of 2025-05-29. [docs: same]
- The podio Python reader needs the 2026-04-08 stack for these files (`bad_function_call` on 2025-05-29); RDataFrame and uproot work on both. [measured]
- `$ALEPH_RUN_LIST_<year>` and `$ALEPH_BEAMSPOT_JSON` overrides are not passed to batch jobs. [docs: [src/README.md](https://github.com/aleph-flavour-lab/ntuple-production/blob/f20412e283789d17f74eb181471408344d2f1f65/src/README.md)]
