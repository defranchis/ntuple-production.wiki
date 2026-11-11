How to read the TPC dE/dx of a track or a PF candidate from the ALEPH EDM4hep files and the ntuple-production code. Code links point to [aleph-flavour-lab/ntuple-production](https://github.com/aleph-flavour-lab/ntuple-production) at commit `f20412e` (main, 2026-11-05). Conventions and traps that concern dE/dx are also collected in [Conventions and pitfalls](Conventions-and-pitfalls#dedx).

**Status tags:** **[code]** read in the code at the link · **[docs]** from the cited document · **[measured]** counted on files.
ALPHA = ALEPH analysis package; KBESTM = ALPHA's best track → MC-particle match; wires / pads = the two TPC dE/dx measurements (sense wires, cathode pads); MIP = minimum-ionising particle; h = mass hypothesis, one of e, μ, π, K, p (branch suffixes `ele`, `mu`, `pi`, `kaon`, `proton`).

## In short

- Use the **ALPHA hypothesis collections** `dEdxWiresPID` / `dEdxPadsPID` (one entry per track): measured value, number of samples, track length, and for each hypothesis the expected value and resolution.
- In stage1 ntuples these are the per-track branches **`trk_dEdx_*`**; a PF candidate reads them at `pfcand_trackIdx`, a finder leg at `<leg>_origIdx`.
- The older `pfcand_dEdx_*`, `pfcand_PID_pval_*` and `<leg>_dEdx_*` branches come from a different source (below).

## Collections in the files

| Collection | Type, indexing | Content |
|---|---|---|
| `dEdxWiresPID`, `dEdxPadsPID` | `ParticleID`, entry i belongs to `Tracks[i]` | ALPHA's QDEDX (wires) / QPADX (pads). `type` = ALPHA error code. 13 parameters: dEdx, nSamples, trackLength, then (expected_h, sigma_h) for h = e, μ, π, K, p |
| `dEdxWiresQDEDXMPID` (simulation) | `ParticleID`, entry i belongs to `Tracks[i]` | ALPHA's QDEDXM (section *Simulation*): the 13 parameters + mcMass, mcCharge, expected_mc, sigma_mc of the best-matching MC particle |
| `dEdxWiresQDEDXMMCLink` (simulation) | link Track → MCParticle | the KBESTM best match used by QDEDXM |
| `dEdxWires`, `dEdxPads` | `RecDqdx`, one per track | value, error and error code of the measurement with a **dummy 1 GeV mass hypothesis** |

[code: parameter layout](https://github.com/aleph-flavour-lab/ntuple-production/blob/f20412e283789d17f74eb181471408344d2f1f65/src/analyzer_alephvars.h#L37-L45)

- The value is normalised to ≈ 1 for a MIP; trackLength is in cm. [docs: [src/README.md](https://github.com/aleph-flavour-lab/ntuple-production/blob/f20412e283789d17f74eb181471408344d2f1f65/src/README.md)]
- sigma_h includes the momentum-error term, so ((dEdx − expected_h)/sigma_h)² follows a χ² with one degree of freedom for the right hypothesis. [docs: converter README]
- The expected value is one Bethe–Bloch curve in βγ for all species, with constants from ALEPH's per-run calibration (separate constants for the simulation); there is no per-species term. Species-by-species residuals have to be measured on clean samples (K⁰_S → ππ, Λ → pπ, D* → Kππ, φ → KK). [code: ALEPHLIB `TBTBLP`, called by the converter]
- Error codes (`type`): 0 measured; 2 no pad bank in the event; 3 no usable samples; 4 no calibration for the run (runs 26420, 27750, 29667, vetoed by the run list); 5 expectation below 0 for a hypothesis, stored as expected_h = 0 (low-momentum K and p, mostly pads). [docs: ALEPHLIB `TPDHYP`; measured]
- The converter stores no probabilities or likelihoods. [docs: converter README]

## Variables in the ntuples

**stage1, per track** — arrays over the whole `Tracks` collection, filled from the hypothesis collections by [`AlephVars::trackDedx`](https://github.com/aleph-flavour-lab/ntuple-production/blob/f20412e283789d17f74eb181471408344d2f1f65/src/analyzer_alephvars.h#L62-L106) ([stage1 code](https://github.com/aleph-flavour-lab/ntuple-production/blob/f20412e283789d17f74eb181471408344d2f1f65/src/stage1.py#L140-L160)):

| Branch | Meaning | −999 when |
|---|---|---|
| `trk_dEdx_{wires,pads}_value` | measured dE/dx (≈ 1 for a MIP) | error code ≠ 0 or value ≤ 0 (then in all branches of that track and detector except `_errorCode`) |
| `trk_dEdx_{wires,pads}_nSamples` | number of wire / pad samples used | as above |
| `trk_dEdx_{wires,pads}_trackLength` | track length the measurement uses [cm] | as above |
| `trk_dEdx_{wires,pads}_errorCode` | ALPHA error code, 0 = measured | never (if the collection exists) |
| `trk_dEdx_{wires,pads}_expected_<h>`, `_sigma_<h>` | ALPHA's expectation and resolution for hypothesis h | also for a hypothesis with error code 5 |
| `trk_dEdx_{wires,pads}_pull_<h>` | (value − expected_h) / sigma_h | value or expected −999, or sigma ≤ 0 |
| `trk_dEdx_wiresQDEDXM_{value,errorCode,expected_<h>,sigma_<h>,pull_<h>}` | simulation: ALPHA's QDEDXM value and its hypotheses | always on data |

Reading them for a PF candidate or a finder leg: `trk_dEdx_*[pfcand_trackIdx]`, `trk_dEdx_*[v0n_trk1_origIdx]`, …; index −1 means no track (neutral). In RDataFrame, `ROOT::VecOps::Take(perTrack, ROOT::VecOps::RVec<size_t>(idx), -999.f)` turns −1 into the default. [code: [Kspipi_example.py](https://github.com/aleph-flavour-lab/ntuple-production/blob/f20412e283789d17f74eb181471408344d2f1f65/src/Kspipi_example.py#L337-L378)]

**K⁰_S example, per daughter** — `ks_trk{1,2}_dEdx_{wires,pads}_*` and `ks_trk{1,2}_dEdx_wiresQDEDXM_*`, the same members as `trk_dEdx_*`. [docs: [Kspipi_example.py docstring](https://github.com/aleph-flavour-lab/ntuple-production/blob/f20412e283789d17f74eb181471408344d2f1f65/src/Kspipi_example.py#L56-L111)]

**Z → ττ example, per prong** — [`Ztautau_example.py`](https://github.com/defranchis/ntuple-production/blob/31404cc9e58a8be882bf49f174836dd0d838cec9/src/Ztautau_example.py) (fork branch `ztautau_example`) writes `trk_dEdx_{wires,pads}_*` and, in simulation, `trk_dEdx_wiresQDEDXM_*` with the members of stage1's `trk_dEdx_*`, as arrays of size 2: one entry for the prong of each thrust hemisphere. [docs: its docstring] See [Ztautau one prong](Ztautau-one-prong#6-getting-started).

**Older branches on main (dummy 1 GeV hypothesis)** [code]:

| Branches | Source | Caveat |
|---|---|---|
| `pfcand_dEdx_{wires,pads}_{value,error,type}` | `dEdxWires` / `dEdxPads` | the error is ALPHA's resolution for mass 1 GeV (close to sigma_proton); −9 when not valid or neutral; `_type` is not a validity mask |
| `pfcand_PID_pval_{wires,pads}_{ele,mu,pi,kaon,proton}` | Bethe–Bloch fits inside the repository, evaluated with that error | not ALPHA's hypotheses |
| `{v0n_trk1,v0n_trk2,phikk_trk1,phikk_trk2,dstar_trkK,dstar_trkPi,dstar_trkPis}_dEdx_{wires,pads}_{value,error}` | `dEdxWires` / `dEdxPads` joined at `origIdx` | −1 when missing; value equals `trk_dEdx_*_value` where both are valid, but pad values below about 0.15–0.2 GeV are lost |

[code: PF candidates](https://github.com/aleph-flavour-lab/ntuple-production/blob/f20412e283789d17f74eb181471408344d2f1f65/src/analyzer.h#L770-L872) · [code: legs](https://github.com/aleph-flavour-lab/ntuple-production/blob/f20412e283789d17f74eb181471408344d2f1f65/src/stage1.py#L15-L25)

Draft [PR #36](https://github.com/aleph-flavour-lab/ntuple-production/pull/36) replaces all of these with copies of `trk_dEdx_*`: per PF candidate and per leg `_dEdx_{wires,pads}_{value,nSamples,pull_<h>}` (−999 when missing); `pfcand_dEdx_*_{type,error}` and `pfcand_PID_pval_*` disappear.

## In your own script

```python
AV = "FCCAnalyses::AlephVars"
for name, coll in (("wires", "dEdxWiresPID"), ("pads", "dEdxPadsPID")):
    df = df.Define(f"trkDedx_{name}",
                   f'{AV}::trackDedx({coll}, _{coll}_parameters, Tracks.size(), {AV}::kNParDedx, "{coll}", false)')
# members: value, nSamples, trackLength, errorCode, expected[h], sigma[h], pull[h]; h = 0..4 = e, mu, pi, K, p
df = df.Define("dEdx_wires_pull_ele", "trkDedx_wires.pull[0]")   # per Tracks entry
```

Simulation adds `trackDedx(dEdxWiresQDEDXMPID, _dEdxWiresQDEDXMPID_parameters, Tracks.size(), AV::kNParQDEDXM, "dEdxWiresQDEDXMPID", true)` (an empty collection reads −999). The full pattern, including the join to selected tracks, is in [Kspipi_example.py](https://github.com/aleph-flavour-lab/ntuple-production/blob/f20412e283789d17f74eb181471408344d2f1f65/src/Kspipi_example.py#L337-L378).

## Simulation: QDEDXM and detector simulation

- QDEDXM (simulation only) is ALPHA's parametrised dE/dx. For simulated runs ≤ 2000 it draws a Gaussian around the expected value of the KBESTM particle (constants of data run 16001, no momentum-error term); above run 2000 it returns the measured value. Error code 5 in QDEDXM means nothing was simulated. [docs: [Kspipi_example.py docstring](https://github.com/aleph-flavour-lab/ntuple-production/blob/f20412e283789d17f74eb181471408344d2f1f65/src/Kspipi_example.py#L99-L106)]
- For simulation with TPC simulation version ≥ 216, ALPHA itself uses the detector-simulation dE/dx, i.e. `dEdxWiresPID`; the Z → qq simulation has version 300. [docs: same]
- The lepton-pair simulation has run numbers 10–1860, so QDEDXM simulates there; which of the two ALPHA would use depends on the TPC simulation version of each tape, not yet checked for the τ tapes. [docs]

## The energy-flow electron type and dE/dx

The energy-flow electron type (`ParticleID.type` = 1) uses no dE/dx, only ECAL shower shapes; the wire dE/dx cut R_I > −2.5 of NIM A 360 (1995) 481, Sec. 6, belongs to ALPHA's lepton selection QSELEP. [code] Selecting on energy-flow types reshapes the momentum spectrum and leaves only small dE/dx correlations at fixed momentum. [measured] Details and figures: [Ztautau one prong, section 1](Ztautau-one-prong#1-what-the-ef-types-use-no-dedx).

## Data and simulation

[measured, 1994 data versus the Z → qq simulation]
- Wire dE/dx of pions agrees with ALPHA's expectation within ±0.02 σ at 0.4–2 GeV, integrated over the polar angle; differentially (polar angle, number of samples) up to 0.2 σ.
- The simulation's expected resolution is smaller than the data's: by 3–5 % for wires, 12–16 % for pads.
- In data, the pad dE/dx of protons lies +0.7 to +1.1 σ off the expectation.
- The simulated pads have 2–3 times more entries above 10 × MIP than the data.
- Pions from Z → ττ: data above simulation from about 2 GeV ([CERN summer-student report on the dE/dx calibration](https://repository.cern/records/smjdr-yya06)).
- Lepton tracks in two-track events: pull widths and the electron pull offset differ between data and simulation, see [Conventions and pitfalls](Conventions-and-pitfalls#dedx).
- The ALEPH lepton-pair Mini-DST tapes Y14268 carry no pad bank (pad error code 2 for every track; wires fine). [measured]
