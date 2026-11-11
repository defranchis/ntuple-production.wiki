Instructions for a 1994 Z → ττ selection in which **both taus decay to one charged particle**, with electrons, muons and charged pions told apart **without the energy-flow particle types**, and for a study of what selecting on those types does to the dE/dx and momentum distributions (section 1).

Code links point to [aleph-flavour-lab/ntuple-production](https://github.com/aleph-flavour-lab/ntuple-production) at commit [`f20412e`](https://github.com/aleph-flavour-lab/ntuple-production/tree/f20412e283789d17f74eb181471408344d2f1f65) (main, 2026-11-05). General material is on two companion pages: [Tracks, PF candidates and truth](Tracks-PF-candidates-and-truth) and [dE/dx](dEdx).

**Status tags:** **[code]** read in the code at the link · **[docs]** from the cited document · **[measured]** counted on the named files · **[preliminary]** measured once with approximate methods.

| Term | Meaning |
|---|---|
| EF | ALEPH energy flow (ALPHA package ENFLW); every reconstructed particle (`RecoParticles`) carries an EF type in `ParticleID.type` (section 1) |
| PF candidate | an EF object as written by stage1 (`pfcand_*` branches) |
| ALPHA | ALEPH analysis package; the converter calls its routines for dE/dx and truth matching |
| KBESTM | ALPHA's best track → MC-particle match |
| MINI / POT | ALEPH Mini-DST / full reconstruction output, the converter inputs |
| R_I, R_T, R_L | ALEPH electron estimators: wire dE/dx (R_I), transverse and longitudinal ECAL shower shape (R_T, R_L) |
| JULIA, QSELEP | ALEPH reconstruction program; ALPHA's lepton-selection routine (the cuts of NIM A 360 Sec. 6) |
| pull_h | (measured wire dE/dx − expectation for hypothesis h) / resolution, h = e, μ, π, K, p (ALPHA) |
| NIM A 360 | ALEPH performance paper, Nucl. Instrum. Meth. A 360 (1995) 481 (preprint CERN-PPE/94-170) |

## 1. What the EF types use (no dE/dx)

- Each charged EF object is labelled charged hadron (type 0), electron (1), muon (2) or track of an ALEPH V0 (3). [code](https://github.com/aleph-flavour-lab/ntuple-production/blob/f20412e283789d17f74eb181471408344d2f1f65/src/analyzer.h#L549-L553)
- **Electron (type 1):** a track with p ≥ 0.8 GeV (in practice about 1 GeV [measured]), not taken by the muon identification, whose ECAL shower passes JULIA's tight electron hypothesis, built from R_T and R_L only. **No dE/dx enters**, neither wires nor pads. [code: ALPHA `enfl/partid.F`, `enfl/crefol.F`; JULIA `eident.F`; MINI `mineit.F`] The type is read from the Mini-DST; in the simulation ALPHA recomputes it for some events during the conversion, with the same code. [code: ALPHA `pack/qfill.F`]
- **Muon (type 2):** ALPHA's muon identification QMUIDO (HCAL tube pattern, muon-chamber hits), applied before the electron hypothesis. [code: `enfl/partid.F`; docs: NIM A 360 Sec. 7]
- NIM A 360 Sec. 10 says the energy-flow electrons are identified "as described in Section 6"; the code uses only the shower-shape estimators. The wire dE/dx cut R_I > −2.5 of Sec. 6 belongs to QSELEP. [docs; code: ALPHA `qlep/qselep.F`]
- **What selecting on EF types does:** it selects on the calorimeter response, and since the fraction of pions labelled electron depends on momentum (Figure 1a), it reshapes the momentum spectrum of a pion sample. At fixed momentum the dE/dx of type-1 and type-0 pions differs only slightly: type-1 pions sit about 0.2 σ lower and have about three times the tail above +6 σ (Figure 1b, c). [measured, τ simulation]
- Data behave like the simulation: in hadronic events the share of pion-like tracks labelled electron agrees with the simulation within about 0.2 percentage points where the statistics allow, and it does not collapse when the pion selection moves deeper below the electron band, as it would with a dE/dx cut (Figure 2, left). [measured]

![EF type 1 and wire dE/dx in the τ simulation](images/ef_electron_type_tau_mc.png)
*Figure 1. τ simulation (ZM4000.86–88), true charged pions of EF type 0 or 1. (a) Fraction of EF type 1 vs momentum; (b) fraction with pull_e < −2.5, type 0 vs type 1, momentum bins 0.8–2–3–5–8–12–20–46 GeV; (c) pull_e at 5–12 GeV.* [measured]

![EF type 1 and wire dE/dx in hadronic events, data and simulation](images/ef_electron_type_hadronic_data_mc.png)
*Figure 2. 1994 data (Y15224.10–19) and Z → qq simulation (ZM4212.39–44), events with ≥ 5 charged particles. Left: share of EF type 1 among pion-like tracks (|pull_π| < 2.5, pull_e < X) for three values of X; bins with fewer than 50 tracks omitted. Right: pull_e of all EF type-1 tracks above 2 GeV. The data pulls are narrower than the simulated ones ([dE/dx calibration](Conventions-and-pitfalls#dedx)).* [measured]

- ALEPH's own 1-prong τ identification (likelihood from dE/dx, shower shapes, HCAL, muon chambers): NIM A 360 Sec. 7.3 and Table 2.

## 2. What the files offer to identify e, μ, π without EF types

| Handle | In the files? | Notes |
|---|---|---|
| Wire and pad dE/dx with e/μ/π/K/p hypotheses | yes | see [dE/dx](dEdx) |
| ECAL and HCAL clusters (`ElectromagneticClusters`, `HadronicClusters`) | energy, θ, φ only | charged EF objects (types 0–3) **never** point to a cluster [measured]: match tracks to clusters geometrically |
| R_T, R_L (ALEPH bank EIDT) | no | read by the converter, not written [code: L2E converter] |
| HCAL tube pattern, muon-chamber hits, ALPHA muon flag (QMUIDO) | no | not converted; present on the MINI input tapes [docs: ALPHA User's Guide App. D] |
| Event-level lepton classes 9, 10, 19, 27, 28 | yes | per event, not per track (section 4) |
| Energy of a charged EF object | = track momentum with the EF mass | not calorimetric [measured] |

**Geometric track → cluster matching works** [preliminary]: helix extrapolated with B = 1.5 T to R ≈ 1.85 m (ECAL) and ≈ 3.0 m (HCAL), nearest cluster in angle within 0.03 rad (ECAL) / 0.08 rad (HCAL), median angular residual 4–7 mrad. Tau MC (ZM4000.86), tracks with p > 2 GeV, truth = highest-weight charged MC link:

| Truth | ECAL match | E_ECAL/p (10 / 50 / 90 % quantiles) | HCAL match |
|---|---|---|---|
| e | 88 % | 0.88 / 1.02 / 1.38 | 13 % |
| μ | 93 % | 0.015 / 0.033 / 0.095 | 98 % |
| π | 78 % | 0.03 / 0.31 / 1.00 | 64 % |

Radii and windows are approximate and the endcaps get no special treatment: this shows feasibility, not a selection. The cluster energy can include nearby photons (ρ → ππ⁰) and bremsstrahlung. Data class-15 tracks, split by EF type, behave the same way.

Writing R_T/R_L and the muon information into the files would need a converter change.

## 3. Samples (1994)

**Data**

| Path | Content |
|---|---|
| `/eos/experiment/aleph/EDM4HEP/l2e-prod-v1/DATA/1994_old/` | Y15224_1–63 (MINI version 202), the data used so far by the ntuple-production analyses |
| `/eos/experiment/aleph/EDM4HEP/l2e-prod-v1/DATA/1994/` | ZD4005–4007 (MINI 205): same runs and events, different photon calibration |

Apply the good-run list (section 4) to either.

**Simulation**

| Process | Location | Files × events | Independent events |
|---|---|---|---|
| ττ, KK2F (KK2F02) | `/eos/user/m/mdefranc/aleph_edm4hep_1994/mc_tautau/` (not in l2e-prod-v1; read access on request) | 5 × 100k: ZM4000.86, .87, .88, ZM4020.937, ZM4021.95 | 300k: ZM4020.937 and ZM4021.95 re-simulate the generated events of ZM4000.86 [measured] |
| μμ, KK2F | `l2e-prod-v1/MC/1994/ZMUMU/KK2F02/` | 10 × 100k | 300k (ZM4000_83–85). ZM4020_924 and ZM4021_17 re-simulate ZM4000_83; the five ZM4211_* files repeat ZM4000_83–85, ZM4020_924 and ZM4021_17 (identical except calorimeter energies at the 10⁻³ level) [measured] |
| μμ, KORALZ (KORL07) | `l2e-prod-v1/MC/1994/ZMUMU/KORL07/` | 6 files, 481k | all |
| qq | `l2e-prod-v1/MC/1994/QQB/NOMINAL/` | 70 × 25k | all (the `HQQZ94AC0/AC1` directories are model variants that share generated events with NOMINAL) |
| Bhabha, γγ, four-fermion | not converted | | ALEPH MINIs exist for Bhabha (BHWI01, UBAB02) and γγ → hadrons (PYTH05) [docs: ALEPH run database] |

- **Converter versions:** l2e-prod-v1 was converted with L2E commit `d60ff2d` (stored in each file's metadata). The τ MC was converted with a later development version that adds two fixes: ECAL cluster angles taken from the event vertex instead of the origin on inputs that hold both versions of the ALEPH cluster bank PECO (ZD data and the KK2F lepton tapes ZM4000/4020/4021), and the PDG code of the a₀(980). [code] So in l2e-prod-v1 the ECAL cluster angles of the ZD data (θ shifted by 2.3 mrad rms [measured]) and of the KK2F μμ files are taken from the origin; Y15224 data and the qq simulation are not affected.
- **(run, event) is not unique across MC files**: the τ files ZM4000.86, ZM4020.937, ZM4021.95 and six of the KK2F μμ files are all run 10, events 1–100000; runs 20 and 30 are likewise shared between τ and μμ files. Key MC events by (file, run, event). [measured]
- **Normalisation:** the files hold no cross section (`GeneratorInfo` empty in the lepton MC, `EventHeader.weight` = 0) [measured], and [`normalisation.json`](https://github.com/aleph-flavour-lab/ntuple-production/blob/f20412e283789d17f74eb181471408344d2f1f65/Data_MC_plotting/normalisation.json) covers Z → qq only [code]. An external σ(e⁺e⁻ → ττ) at the generated √s = 91.2 GeV [docs: run database] and N = 100,000 per independent file are needed; the data luminosity comes from the run list (section 4).
- **Avoid:** `/eos/experiment/aleph/EDM4HEP/MC/1994/` (older conversion without the dE/dx hypothesis collections) and the ALEPH lepton-pair MINI tapes Y14268 (mixed μμ / ττ / Bhabha, no pad dE/dx). [measured]
- **Reading the files:** they were written with podio 1.7 / EDM4hep 1.0. `fccanalysis` (RDataFrame) on the 2025-05-29 stack and `uproot` read them; the podio Python reader fails on the 2025-05-29 stack (`bad_function_call`) and works on 2026-04-08. [measured]

## 4. Event-level ingredients

- **Class word:** collection `ClassBitset`, class N = bit N − 1; helpers [`sel_class_filter`, `bitsetToIndices`](https://github.com/aleph-flavour-lab/ntuple-production/blob/f20412e283789d17f74eb181471408344d2f1f65/src/analyzer.h#L131-L154) [code]. Definitions: ALPHA User's Guide App. G; class 15/16 cuts: [arXiv:2603.15493](https://arxiv.org/abs/2603.15493) App. A. Fraction of events with the class set [measured; τ MC ZM4000.86 and μμ ZM4000_83, 100k events each; data Y15224_10, 160,801 events; the class 11/14 fraction in data varies from file to file, 73–98 %]:

| Class | Meaning | ττ MC | μμ MC | data |
|---|---|---|---|---|
| 15 | dilepton (tracks only) | 90.4 % | 93.1 % | 3.8 % |
| 24 | extended dilepton (tracks + photons) | 92.0 % | 93.3 % | 4.8 % |
| 16 | hadronic (≥ 5 good tracks) | 6.6 % | 0.01 % | 18.6 % |
| 9 / 19 | muon candidate (E > 3 GeV / all energies) | 22.2 / 32.3 % | 86.8 / 96.7 % | 5.8 / 10.2 % |
| 10 | electron candidate, calorimeter estimators only | 36.7 % | 0.9 % | 11.5 % |
| 27 / 28 | ALPHA lepton selection: electron (R_T, R_L) / muon (QMUIDO) | 3.1 / 0.6 % | 0.007 / 0.013 % | 8.2 / 1.8 % |
| 11 / 14 | ECAL / LCAL high voltage on | **never set** | **never set** | 76.2 % |

  Do not require classes 11 or 14 in a selection that is also applied to the simulation.
- **Good runs:** [`run_list.filter_runs(df, year, exclude, all_runs)`](https://github.com/aleph-flavour-lab/ntuple-production/blob/f20412e283789d17f74eb181471408344d2f1f65/src/run_list.py#L99-L140), data only; list [`data/lumi/run_list_1994.csv`](https://github.com/aleph-flavour-lab/ntuple-production/blob/f20412e283789d17f74eb181471408344d2f1f65/data/lumi/run_list_1994.csv) with per-run detector flags and luminosity; baseline 2056 of 2691 runs, 47.93 pb⁻¹; `run_list.luminosity_pb(year)` returns the luminosity [code]. The veto list includes the three runs without dE/dx calibration (26420, 27750, 29667) [code: `data/lumi/build_run_list.py`].
- **Beam energy, field:** `AlephVars::alephRunInfo` → `EVT_Ebeam` [GeV], `EVT_Bz` [T] from `RunInformation` [code](https://github.com/aleph-flavour-lab/ntuple-production/blob/f20412e283789d17f74eb181471408344d2f1f65/src/analyzer_alephvars.h#L393-L426); the reconstruction code uses the constant 1.5 T [code](https://github.com/aleph-flavour-lab/ntuple-production/blob/f20412e283789d17f74eb181471408344d2f1f65/src/aleph_units.h#L9-L10).
- **Beam spot (data):** per-run JSON `/eos/experiment/fcc/ee/analyses/case-studies/aleph/utils/beamspot_position_data/beamspot.json`, read by `get_beamspot`; simulation at the origin. [code](https://github.com/aleph-flavour-lab/ntuple-production/blob/f20412e283789d17f74eb181471408344d2f1f65/src/analyzer.h#L1018-L1066)
- **Hemispheres:** stage1 computes the exact thrust of the analysis particles [code](https://github.com/aleph-flavour-lab/ntuple-production/blob/f20412e283789d17f74eb181471408344d2f1f65/src/stage1.py#L584-L593); its exclusive 2-jet clustering does not guarantee one prong per jet. Splitting by the plane perpendicular to the thrust axis is the natural choice for 1 + 1 prongs.
- **Photon conversions** add an e⁺e⁻ pair to a hemisphere. ALEPH's own V0 candidates, with their e⁺e⁻ mass (`yv0_mGamma`), are written by stage1 with `--alephV0s`; their tracks have EF type 3 [code, docs: [src/README.md](https://github.com/aleph-flavour-lab/ntuple-production/blob/f20412e283789d17f74eb181471408344d2f1f65/src/README.md)]. There is no standalone conversion finder.

## 5. Truth (simulation)

- **Tracks:** KBESTM best match, see [Tracks, PF candidates and truth](Tracks-PF-candidates-and-truth#truth).
- **τ decay mode:** no helper exists yet. In the τ MC the `MCParticles` parents and daughters are filled; the two taus are `MCParticles[0]` and `[1]`; generatorStatus = 10000·KS + (row of the mother + 1) for generator particles and < 10000 for detector-simulation secondaries [measured]. The daughter lists contain intermediate ρ, a₁, K* and W* entries, so count the charged final-state descendants recursively.
- **Truth topology** (ZM4000.86, 100k events; K⁰_S daughters not counted as prongs) [measured]: per τ 1-prong 85.4 %, 3-prong 14.5 %, 5-prong 0.1 %; events 1 + 1 72.9 %, 1 + 3 24.8 %, 3 + 3 2.1 %.

## 6. Getting started

- **Setup:** [README, Setup](https://github.com/aleph-flavour-lab/ntuple-production/blob/f20412e283789d17f74eb181471408344d2f1f65/README.md); key4hep stack 2025-05-29.
- **stage1.py cannot process τ MC:** its MC mode requires `--MCflavour 1-5` and keeps only Z → qq events (class 16 and a quark among the MC particles) from the QQB directory [code](https://github.com/aleph-flavour-lab/ntuple-production/blob/f20412e283789d17f74eb181471408344d2f1f65/src/stage1.py#L524-L536). Start from the 1 + 1-prong example below, or write a file-mode script modelled on [`src/Kspipi_example.py`](https://github.com/aleph-flavour-lab/ntuple-production/blob/f20412e283789d17f74eb181471408344d2f1f65/src/Kspipi_example.py), run as `fccanalysis run <script>.py -i <files> -o <out.root> -j <threads> [-- --doData]` from `src/`. `Kspipi_example.py` already does the converter-collection check, the run list on data, the baseline track selection, per-track dE/dx with hypotheses and pulls, and KBESTM truth per track; its docstring explains each quantity.
- **Helpers to reuse** [code]:

| Need | Helper |
|---|---|
| Track preselection | [`AlephSelection::select_tracks_baseline`](https://github.com/aleph-flavour-lab/ntuple-production/blob/f20412e283789d17f74eb181471408344d2f1f65/src/analyzer.h#L307-L374) |
| Track sign convention for vertex fits | [`flipD0_copy`](https://github.com/aleph-flavour-lab/ntuple-production/blob/f20412e283789d17f74eb181471408344d2f1f65/src/analyzer.h#L965-L989) |
| dE/dx per track | [`AlephVars::trackDedx`](https://github.com/aleph-flavour-lab/ntuple-production/blob/f20412e283789d17f74eb181471408344d2f1f65/src/analyzer_alephvars.h#L62-L106) |
| Truth per track | [`AlephVars::trackBestMatchTruth`](https://github.com/aleph-flavour-lab/ntuple-production/blob/f20412e283789d17f74eb181471408344d2f1f65/src/analyzer_alephvars.h#L127-L181) |
| Track → EF object (to compare with the EF types) | [`AlephTrkAux::rpIndexByTrack`](https://github.com/aleph-flavour-lab/ntuple-production/blob/f20412e283789d17f74eb181471408344d2f1f65/src/analyzer_trkaux.h#L158-L174) |
| Run selection | [`run_list.filter_runs`](https://github.com/aleph-flavour-lab/ntuple-production/blob/f20412e283789d17f74eb181471408344d2f1f65/src/run_list.py#L99-L140) |
| Class bits | [`sel_class_filter`, `bitsetToIndices`](https://github.com/aleph-flavour-lab/ntuple-production/blob/f20412e283789d17f74eb181471408344d2f1f65/src/analyzer.h#L131-L154) |

- **1 + 1-prong example:** [`src/Ztautau_example.py`](https://github.com/defranchis/ntuple-production/blob/31404cc9e58a8be882bf49f174836dd0d838cec9/src/Ztautau_example.py), helpers in [`src/analyzer_ztautau_example.h`](https://github.com/defranchis/ntuple-production/blob/31404cc9e58a8be882bf49f174836dd0d838cec9/src/analyzer_ztautau_example.h), [README section](https://github.com/defranchis/ntuple-production/blob/31404cc9e58a8be882bf49f174836dd0d838cec9/src/README.md#z--ττ-one-prong-example-ztautau_examplepy) (fork branch `ztautau_example`, not yet on main). Selection: good-run list (data), event class 15 or 24, baseline tracks, thrust hemispheres, exactly one track per hemisphere. Output per prong: kinematics, d0/z0 w.r.t. the beam spot, all wire and pad dE/dx variables (as stage1's `trk_dEdx_*`), EF type, truth; per hemisphere the EF neutral energy and, in simulation, the τ decay mode. Run from `src/`: `fccanalysis run Ztautau_example.py -i <in.root> -o <out.root> -j 8 [-- --doData]`. [code]
- In the τ simulation (ZM4000.86) 70.5 % of the true 1 + 1 events (section 5) pass this selection; 8.5 % fail the class requirement and 21.0 % the one-track-per-hemisphere requirement, almost all through extra tracks, mostly electrons from photon conversions. [measured]
- **A 3-prong Z → ττ script** (`src/stage1_Ztautau.py`, `src/analyzer_ztautau.h`) is on the fork branch [`ztautau_vtx3`](https://github.com/defranchis/ntuple-production/tree/ztautau_vtx3/src). Reusable: file-mode input/output, run list, the cut on visible energy relative to 2·`EVT_Ebeam`, per-constituent dE/dx and truth through `pfcand_trackIdx`. Caveats [code]: it calls `AlephSelection::jet_has_ee_pair`, which is not defined, so it does not compile as pushed; several helpers define "charged" through EF types 0–2; it applies no class filter.

## 7. Known data/simulation differences that matter here

Traps of every kind (indices, signs, units, sentinels, truth) are collected in [Conventions and pitfalls](Conventions-and-pitfalls).

- dE/dx: see [dE/dx, Data and simulation](dEdx#data-and-simulation).
- **Photons and π⁰ (for ρ → ππ⁰ and other modes with π⁰):** the reconstructed π⁰ → γγ peak in data sits 3–5 % below the simulation in the barrel, because the simulation's photon energy correction overshoots the true energy; EF neutral hadrons are mostly spurious (about 0.4 per τ → 3-prong hemisphere whatever the true content); the neutral multiplicity is poorly simulated. Details and numbers: [Conventions and pitfalls, Photons](Conventions-and-pitfalls#photons-and-other-neutral-objects). [measured]
- Track χ²/ndf is about 17 % higher in data than in the simulation (the simulated TPC coordinates are more precise than the assigned errors assume); the baseline cut χ²/ndf ≤ 10 removes 0.44 % of data and 0.34 % of simulated tracks. [measured]
- **No calorimeter clusters in high-multiplicity events of the Y15224 data:** in events with class 6 (≥ 8 good tracks) and without class 15 or 24, 98.5–98.8 % have no ECAL and no HCAL clusters; the photons are still there, without a cluster. ZD data (MINI 205) and the simulation are not affected. This concerns only 0.27 % of the τ MC events, but any cluster-based variable in hadronic or high-multiplicity control samples. [measured] Probably the Mini-DST version 202 lacks the compressed calorimeter banks in those events [inferred from the converter source].

## 8. Open before relying on the simulation

- Which dE/dx ALPHA uses for the τ MC: the detector simulation (`dEdxWiresPID`) if the TPC simulation version is ≥ 216, otherwise QDEDXM ([dE/dx](dEdx#simulation-qdedxm-and-detector-simulation)). Not yet checked for these tapes.
- The cross section used for the normalisation.
- Bhabha and γγ simulation for the ee and eμ channels: not converted.
