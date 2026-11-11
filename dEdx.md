How to read the TPC dE/dx of a track or a PF candidate from the ALEPH EDM4hep files and the ntuple-production code. Code links point to [aleph-flavour-lab/ntuple-production](https://github.com/aleph-flavour-lab/ntuple-production) at commit `f20412e` (main, 2026-11-05).

**Status tags:** **[code]** read in the code at the link · **[docs]** from the cited document · **[measured]** counted on files.
ALPHA = ALEPH analysis package; KBESTM = ALPHA's best track → MC-particle match; wires / pads = the two TPC dE/dx measurements (sense wires, cathode pads); MIP = minimum-ionising particle.

## Collections

| Collection | Type, indexing | Content |
|---|---|---|
| `dEdxWiresPID`, `dEdxPadsPID` | `ParticleID`, entry i belongs to `Tracks[i]` | ALPHA's QDEDX (wires) / QPADX (pads). `type` = ALPHA error code. 13 parameters: dEdx, nSamples, trackLength, then (expected_h, sigma_h) for h = e, μ, π, K, p. **Use these.** |
| `dEdxWiresQDEDXMPID` (simulation) | `ParticleID`, entry i belongs to `Tracks[i]` | ALPHA's QDEDXM (below): the 13 parameters + mcMass, mcCharge, expected_mc, sigma_mc |
| `dEdxWires`, `dEdxPads` | `RecDqdx`, linked to `Tracks` | measurement with a dummy 1 GeV mass hypothesis; its error is the resolution for that hypothesis. Older stage1 branches are built on these. |

[code: parameter layout](https://github.com/aleph-flavour-lab/ntuple-production/blob/f20412e283789d17f74eb181471408344d2f1f65/src/analyzer_alephvars.h#L37-L45)

- The value is normalised to 1 for a MIP; trackLength is in cm. [docs: [src/README.md](https://github.com/aleph-flavour-lab/ntuple-production/blob/f20412e283789d17f74eb181471408344d2f1f65/src/README.md)]
- sigma_h includes the momentum-error term; pull_h = (dEdx − expected_h) / sigma_h. [code: `trackDedx`]
- The expected value is one Bethe–Bloch curve in βγ for all species, with constants from ALEPH's per-run calibration (separate constants for the simulation); there is no per-species term. Species-by-species residuals have to be measured on clean samples (K⁰_S → ππ, Λ → pπ, D* → Kππ, φ → KK). [code: ALEPHLIB `TBTBLP`, called by the converter]
- Error codes (`type`): 0 measured; 2 no pad bank in the event; 3 no usable samples; 4 no calibration for the run (runs 26420, 27750, 29667; vetoed by the run list); 5 expectation below 0 for a hypothesis, stored as expected_h = 0 (low-momentum K and p, mostly pads). [docs: ALEPHLIB `TPDHYP`; measured]

## Access

**From a track** — [`AlephVars::trackDedx(coll, _coll_parameters, Tracks.size(), kNParDedx, name, emptyIsMissing)`](https://github.com/aleph-flavour-lab/ntuple-production/blob/f20412e283789d17f74eb181471408344d2f1f65/src/analyzer_alephvars.h#L62-L106) returns per track: value, nSamples, trackLength, errorCode, expected/sigma/pull per hypothesis. It throws unless the collection has exactly one entry per track; −999 marks "not measured" (error code ≠ 0 or value ≤ 0) and a hypothesis with expected_h = 0. [code]

stage1 branches ([code](https://github.com/aleph-flavour-lab/ntuple-production/blob/f20412e283789d17f74eb181471408344d2f1f65/src/stage1.py#L459-L468)), indexed by the `Tracks` index, h ∈ {ele, mu, pi, kaon, proton}:
- `trk_dEdx_{wires,pads}_{value,nSamples,trackLength,errorCode,expected_<h>,sigma_<h>,pull_<h>}`
- `trk_dEdx_wiresQDEDXM_{value,errorCode,expected_<h>,sigma_<h>,pull_<h>}` (simulation)

**From a PF candidate** — `trk_dEdx_*[pfcand_trackIdx]`, where `pfcand_trackIdx` = −1 means no track (neutrals). In RDataFrame, `ROOT::VecOps::Take(perTrack, ROOT::VecOps::RVec<size_t>(idx), -999.f)` turns −1 into the default. [code: [Kspipi_example.py](https://github.com/aleph-flavour-lab/ntuple-production/blob/f20412e283789d17f74eb181471408344d2f1f65/src/Kspipi_example.py)]

**Caution, stage1 on main:** `pfcand_dEdx_{wires,pads}_{value,error,type}` and `pfcand_PID_pval_*` come from `dEdxWires`/`dEdxPads` (dummy 1 GeV hypothesis) and from Bethe–Bloch fits inside the repository, not from ALPHA's hypotheses. [code](https://github.com/aleph-flavour-lab/ntuple-production/blob/f20412e283789d17f74eb181471408344d2f1f65/src/analyzer.h#L770-L872) Draft [PR #36](https://github.com/aleph-flavour-lab/ntuple-production/pull/36) replaces them with copies of `trk_dEdx_*` (value, nSamples, pull_h). Use `trk_dEdx_*`.

Worked example: [`src/Kspipi_example.py`](https://github.com/aleph-flavour-lab/ntuple-production/blob/f20412e283789d17f74eb181471408344d2f1f65/src/Kspipi_example.py) writes every quantity above for the K⁰_S daughters; its docstring explains each one.

## Simulation: QDEDXM and detector simulation

- QDEDXM (simulation only) is ALPHA's parametrised dE/dx. For simulated runs ≤ 2000 it draws a Gaussian around the expected value of the KBESTM particle (constants of data run 16001, no momentum-error term); above run 2000 it returns the measured value. Error code 5 in QDEDXM means nothing was simulated. [docs: [Kspipi_example.py docstring](https://github.com/aleph-flavour-lab/ntuple-production/blob/f20412e283789d17f74eb181471408344d2f1f65/src/Kspipi_example.py#L99-L106)]
- For simulation with TPC simulation version ≥ 216, ALPHA itself uses the detector-simulation dE/dx, i.e. `dEdxWiresPID`; the Z → qq simulation has version 300. [docs: same]
- The lepton-pair simulation has run numbers 10–1860, so QDEDXM simulates there; which of the two ALPHA would use depends on the TPC simulation version of each tape. [docs, not checked per tape]

## Inputs without pad dE/dx

The ALEPH lepton-pair MINI tapes Y14268 carry no pad bank: pad error code 2 for every track, wires fine. [measured]

## The energy-flow electron flag uses wire dE/dx

The energy-flow electron type (`ParticleID.type` = 1) is the ALEPH electron ID with a wire dE/dx cut, R_I > −2.5 (NIM A 360 (1995) 481, Sec. 6). Requiring or vetoing it biases the wire dE/dx of the selected tracks; the pads are not used by that cut. Details: [Ztautau one prong](Ztautau-one-prong#1-why-the-ef-types-bias-dedx).

## Data and simulation

[measured, 1994 data versus the Z → qq simulation]
- Wire dE/dx of pions agrees with ALPHA's expectation within ±0.02 σ at 0.4–2 GeV, integrated over the polar angle; differentially (polar angle, number of samples) up to 0.2 σ.
- The simulation's expected resolution is smaller than the data's: by 3–5 % for wires, 12–16 % for pads.
- In data, the pad dE/dx of protons lies +0.7 to +1.1 σ off the expectation.
- The simulated pads have 2–3 times more entries above 10 × MIP than the data.
- Pions from Z → ττ: data above simulation from about 2 GeV ([CERN summer-student report on the dE/dx calibration](https://repository.cern/records/smjdr-yya06)).
