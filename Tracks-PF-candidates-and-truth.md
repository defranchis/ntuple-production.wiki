How tracks, energy-flow objects (PF candidates) and simulation truth are connected in the ALEPH EDM4hep files and in the ntuple-production code. Code links point to [aleph-flavour-lab/ntuple-production](https://github.com/aleph-flavour-lab/ntuple-production) at commit `f20412e` (main, 2026-11-05).

**Status tags:** **[code]** read in the code at the link · **[docs]** from the cited document · **[measured]** counted on files.
EF = ALEPH energy flow; ALPHA = ALEPH analysis package; KBESTM = ALPHA's best track → MC-particle match.

## Collections

| Collection | Content |
|---|---|
| `Tracks` | every reconstructed track, poor ones included; one TrackState each (ALEPH sign convention, below); `subdetectorHitNumbers` = [VDET (0–2), ITC (0–8), TPC (0–21)] |
| `RecoParticles` | EF objects. PDG is always 0; the charge comes from the track; for charged objects the energy is the track momentum with the EF mass, not calorimetric |
| `ParticleID` | one per RecoParticle (same index); `type` = EF type (0 charged hadron, 1 e, 2 μ, 3 V0 track, 4 photon, 5 neutral hadron, 7 LCAL, 8 SiCAL); nothing else is filled |
| `_RecoParticles_tracks` | the RecoParticle → Track relation |
| `trackMCLink`, `dEdxWiresQDEDXMMCLink` | simulation: Track → MCParticle links (below) |
| `MCParticles` | simulation: generator particles and detector-simulation secondaries |

There is no RecoParticle → MCParticle link: truth of a PF candidate goes through its track. [measured]

## PF candidate ↔ track

- `RecoParticle.tracks_begin/end` index the relation `_RecoParticles_tracks`, whose `.index` is the `Tracks` index. The converter does not write the relation in track order, so **`tracks_begin` is not a `Tracks` index**. [code](https://github.com/aleph-flavour-lab/ntuple-production/blob/f20412e283789d17f74eb181471408344d2f1f65/src/analyzer.h#L925-L931)
- "Has a track" = `tracks_begin != tracks_end`; a neutral's `tracks_begin` is in range but meaningless. [code: `hasOwnTrack`](https://github.com/aleph-flavour-lab/ntuple-production/blob/f20412e283789d17f74eb181471408344d2f1f65/src/analyzer.h#L1135-L1138)
- Helpers [code]:

| Helper | Gives |
|---|---|
| [`reindexByRPLink`, `trackStatesByRPLink`](https://github.com/aleph-flavour-lab/ntuple-production/blob/f20412e283789d17f74eb181471408344d2f1f65/src/analyzer.h#L925-L960) | tracks / track states in relation order, read with `rp.tracks_begin` (stage1: `TracksByRP`, `TrackStateByRP`) |
| [`get_constituent_trackIdx`](https://github.com/aleph-flavour-lab/ntuple-production/blob/f20412e283789d17f74eb181471408344d2f1f65/src/analyzer.h#L1338-L1356) | `Tracks` index of each jet constituent → branch `pfcand_trackIdx` (−1 = no track) |
| [`AlephTrkAux::rpIndexByTrack`](https://github.com/aleph-flavour-lab/ntuple-production/blob/f20412e283789d17f74eb181471408344d2f1f65/src/analyzer_trkaux.h#L158-L174) | for each track, its RecoParticle (−1 = none) |
| [`AlephTrkAux::legIsChargedHad`](https://github.com/aleph-flavour-lab/ntuple-production/blob/f20412e283789d17f74eb181471408344d2f1f65/src/analyzer_trkaux.h#L177-L194) | 1 = EF type 0, 0 = another type, −1 = no EF object |

- Not every track has an EF object: 77.6 % of all tracks do in the Z → ττ simulation (poor tracks included). [measured] The others are mostly very soft or poor tracks. [docs: [README.md](https://github.com/aleph-flavour-lab/ntuple-production/blob/f20412e283789d17f74eb181471408344d2f1f65/README.md)]
- Filtered particle collections (`AlephSelection::filterParticles`, e.g. stage1's `AnalysisParticles`) carry their own `ParticleID` copy (`.pid`) and relation, and their cluster ranges are emptied. [code](https://github.com/aleph-flavour-lab/ntuple-production/blob/f20412e283789d17f74eb181471408344d2f1f65/src/analyzer.h#L555-L642)
- stage1 writes no per-track kinematics (no `trk_p`, `trk_d0`): its per-track arrays are `trk_member`, `trk_nCand`, `trk_dEdx_*`, `trk_true*`, `trk_mcNLinks`. Track kinematics reach the ntuple through `pfcand_*` and the finder legs only. [code]

## Track conventions and preselection

- Units: cm, GeV, T; pT = 0.0029979 · B / |ω| (ω in 1/cm). The code uses the constant B = 1.5 T; the per-event field `EVT_Bz` is available. [code](https://github.com/aleph-flavour-lab/ntuple-production/blob/f20412e283789d17f74eb181471408344d2f1f65/src/aleph_units.h#L3-L12)
- The stored track states have ALEPH's signs of d0 and ω. [`flipD0_copy`](https://github.com/aleph-flavour-lab/ntuple-production/blob/f20412e283789d17f74eb181471408344d2f1f65/src/analyzer.h#L965-L989) converts them to the convention of the vertex fitters; after the flip the charge is +sign(ω). [code]
- Baseline track selection [`select_tracks_baseline`](https://github.com/aleph-flavour-lab/ntuple-production/blob/f20412e283789d17f74eb181471408344d2f1f65/src/analyzer.h#L282-L374): χ²/ndf ≤ 10, ≥ 4 TPC hits, |z0| ≤ 50 cm, finite parameters, positive-definite covariance; no cut on d0, polar angle or momentum. It returns the selected tracks, their states and their `Tracks` indices (`origIdx`). [code]
- The primary-vertex track selection adds |d0| < 0.75 cm and |z0| < 5 cm with respect to the beam spot. [code](https://github.com/aleph-flavour-lab/ntuple-production/blob/f20412e283789d17f74eb181471408344d2f1f65/src/analyzer_pvnew.h#L47-L48)

## Truth

- **`trackMCLink`** (Track → MCParticle): one entry per MC particle that left at least one ITC or TPC coordinate on the track. The weight is the number of coordinates attributed to that particle divided by the track's ITC + TPC hits, and can exceed 1. The entries are ordered by the first coordinate met, not by quality. [docs: [Kspipi_example.py](https://github.com/aleph-flavour-lab/ntuple-production/blob/f20412e283789d17f74eb181471408344d2f1f65/src/Kspipi_example.py#L86-L94)]
- **KBESTM best match** (`dEdxWiresQDEDXMMCLink`): ALPHA's choice of the charged MC particle with the most hits, accepted only if it owns ≥ 4 hits and at least half of them. [`AlephVars::trackBestMatchTruth`](https://github.com/aleph-flavour-lab/ntuple-production/blob/f20412e283789d17f74eb181471408344d2f1f65/src/analyzer_alephvars.h#L127-L181) → stage1 branches `trk_truePdg`, `trk_trueMotherPdg`, `trk_trueIdx`, `trk_trueMotherIdx`, `trk_trueP`, `trk_trueVtx_r`, `trk_trueVtx_z`, `trk_mcNLinks`, `trk_trueSharedFrac`. [code]
- `truePdg = 0` means no KBESTM match, not a fake track: real low-momentum pions can fail the hit rule. [docs: [Kspipi_example.py](https://github.com/aleph-flavour-lab/ntuple-production/blob/f20412e283789d17f74eb181471408344d2f1f65/src/Kspipi_example.py#L80-L83)]
- **Highest-weight link** [`AlephVars::trackBestLink`](https://github.com/aleph-flavour-lab/ntuple-production/blob/f20412e283789d17f74eb181471408344d2f1f65/src/analyzer_alephvars.h#L186-L222): not a safe truth label for tracks in general. [docs]
- **PF candidates:** `trk_true*[pfcand_trackIdx]`; neutrals have no truth.
- **MCParticles:** parents and daughters are filled in the converted simulation; generatorStatus = 10000 · KS + (row of the mother + 1) for generator particles, < 10000 for detector-simulation secondaries; never select `generatorStatus == 1`. The helpers above follow only the first parent. [measured on Z → ττ simulation; code]
- PDG signs: +11 = e⁻, +211 = π⁺.
- (run, event) is not unique across simulated files: key events by (file, run, event). [measured]

## Sentinel values

| Value | Where |
|---|---|
| −999 | `trk_dEdx_*`, `trk_true*`, other `AlephVars` outputs: not available |
| −9 | `pfcand_d0/z0`, covariances, `pfcand_dEdx_*` for neutrals (inside the physical d0/z0 range) |
| −1 | `pfcand_trackIdx`, leg dE/dx, χ², hit numbers, `*_origIdx`: no track / missing |
| 0 | `trk_truePdg`: no KBESTM match |
