A worked example of a kaon sample selected without any dE/dx information, for studies of the TPC dE/dx of kaons in the ALEPH 1994 EDM4hep ntuples: the kaons of D*⁺ → D⁰π⁺, D⁰ → K⁻π⁺ (and charge conjugates), momentum 1–37 GeV. Two scripts: a producer that writes every D* candidate of the stage1 finder with its legs' wire dE/dx, and a list script that selects the D* candidates and writes **one row per kaon track** with its dE/dx, momentum and, in simulation, its true identity. Purity studies and dE/dx calibration are done on this list; the scripts do no fit. **Every cut below is a PROVISIONAL choice.** Code links point to [aleph-flavour-lab/ntuple-production](https://github.com/aleph-flavour-lab/ntuple-production): at commit [`f20412e`](https://github.com/aleph-flavour-lab/ntuple-production/tree/f20412e283789d17f74eb181471408344d2f1f65) (main, 2026-11-05) for files that exist there, and at commit [`1d8595d`](https://github.com/aleph-flavour-lab/ntuple-production/tree/1d8595d7c7ded29437771a5cecd717d8568f10e0) for the two new scripts (pull request [#42](https://github.com/aleph-flavour-lab/ntuple-production/pull/42), not yet merged).

**Status tags:** **[code]** read in the code at the link · **[measured]** counted on the 1994 data and Z → qq̄ simulation with these scripts · **[literature]** published value · **PROVISIONAL** a choice open to change.
ALPHA = ALEPH analysis package; MC = simulation; RS / WS = right / wrong sign (section 2); pull = (measured dE/dx − expected dE/dx) / σ, with ALPHA's expectation and resolution σ for a given particle hypothesis; βγ = p / m_K for a kaon; wires = the TPC sense-wire dE/dx. How the dE/dx variables are defined: [dE/dx](dEdx); traps in tracks, truth and running the code: [Conventions and pitfalls](Conventions-and-pitfalls).

## In short

- The sample: kaon tracks of D* candidates whose selection never looks at dE/dx, so their dE/dx is not biased by a dE/dx requirement.
- The list is **not pure**: it contains combinatorial background, mostly pions at low momentum. In the MC the kaon purity (fraction of listed tracks that are true kaons) is 0.57 at 1–2 GeV, 0.78 at 2–3 GeV and above 0.85 from 3 GeV (tracks with a wire dE/dx) [measured] (section 5).
- 1994 sample: 3953 kaon tracks in data and 4992 in MC; 13 % (data) and 12 % (MC) have no wire dE/dx [measured].
- The purity comes from MC truth only; on data it has to be estimated (for example from the MC purity, after checking that data and MC agree).

## 1. How to run

Both scripts live in `src/` of the repository; [README section "D* kaon list example"](https://github.com/aleph-flavour-lab/ntuple-production/blob/1d8595d7c7ded29437771a5cecd717d8568f10e0/src/README.md). Their docstrings list every branch, column and cut.

**Producer** — [`Dstar_example.py`](https://github.com/aleph-flavour-lab/ntuple-production/blob/1d8595d7c7ded29437771a5cecd717d8568f10e0/src/Dstar_example.py) (fccanalysis), run from `src/` on each data and MC input file:

```
fccanalysis run Dstar_example.py -i <data.root> -o dstar_data.root -j 16 -- --doData
fccanalysis run Dstar_example.py -i <mc.root>   -o dstar_mc.root   -j 16
```

It runs stage1's event selection, baseline track selection, primary vertex and V0 module, then the D* finder on the baseline tracks minus the tight K⁰_S / Λ daughters, and writes every candidate the finder stores (tree `events`, one row per selected event, one array entry per candidate). Options after `--` are stage1's (`--doData`, `--MCflavour N`, run-list options); the input must come from a converter version that writes ALPHA's dE/dx collections. [code]

**List** — [`Dstar_kaon_list.py`](https://github.com/aleph-flavour-lab/ntuple-production/blob/1d8595d7c7ded29437771a5cecd717d8568f10e0/src/Dstar_kaon_list.py), plain python (uproot, awkward, numpy; the Key4hep stack has them):

```
python3 Dstar_kaon_list.py --data 'dstar_data*.root' --mc 'dstar_mc*.root' --out dstar_lists -j 8
```

`--data` / `--mc` take a file name or a quoted glob (either or both); `-j` is the number of worker processes. Output: `dstar_kaons_data.root` and `dstar_kaons_mc.root`, tree `kaons`. It prints one line per sample: files, events, passing candidates, unique kaon tracks, tracks without wire dE/dx. On the whole 1994 sample (151 data and 70 MC producer files) it takes about 16 seconds with `-j 8` [measured].

## 2. The D* decay

- D*⁺ → D⁰π⁺_slow, D⁰ → K⁻π⁺. The energy released in the D* decay is tiny (Q ≈ 6 MeV [literature]), so the pion is slow and the D⁰ carries almost all of the D* momentum.
- **Δm = m(Kππ_slow) − m(Kπ)** is the key variable: the D⁰ mass resolution largely cancels, so the Δm peak (145.45 MeV, σ = 0.56 MeV in data) is much narrower than the m(Kπ) peak (σ = 9.7 MeV in data) [measured].
- **Right sign (RS)**: the slow pion has the charge of the D⁰'s pion leg. This contains the signal. **Wrong sign (WS)**: the opposite charge; it contains no correctly assigned D*, but it does contain real D* with kaon and pion legs swapped, i.e. pions in the kaon leg. The list uses RS only.

## 3. Selection — no dE/dx anywhere

**Why:** the quantity under study (the kaon dE/dx) must not enter the selection, otherwise the sample is biased. For the same reason do not select on `ds_K_isChargedHad` in a dE/dx study: ALEPH's electron identification uses dE/dx.

The finder stores a deliberately loose sample ([`analyzer_dstar.h`](https://github.com/aleph-flavour-lab/ntuple-production/blob/f20412e283789d17f74eb181471408344d2f1f65/src/analyzer_dstar.h#L47-L70)); the list script then requires, per candidate (constants at the top of the script, PROVISIONAL):

| Cut | Value | Source |
|---|---|---|
| right sign | `ds_rs == 1` | the finder's flags `ds_tight` / `ds_loose` do not require it |
| kaon, pion momentum at the D⁰ vertex | > 1 GeV | `TIGHT_PK`, `TIGHT_PPI` of analyzer_dstar.h |
| D⁰ vertex-fit χ² (one degree of freedom) | < 10 | `TIGHT_CHI2` |
| slow-pion momentum | > 0.3 GeV | `DS_TIGHT_PS` |
| cosine between D⁰ momentum and flight direction | > 0.95 | `DS_TIGHT_COSPOINT` |
| primary-pattern veto | drop: kaon and pion are primary-vertex tracks, slow pion is not | `bad_pattern` |
| \|m(Kπ) − m(D⁰)\| | < 30 MeV, m(D⁰) = 1.86484 GeV | about 3σ of the data peak |
| Δm | 144.0–147.0 MeV | about −2.6σ / +2.8σ of the data peak |

There is no background subtraction: the list holds every track that passes, signal and background alike.

## 4. One row per kaon track

A kaon track can belong to several candidates (another slow pion, another pion leg). The list has **one row per track** (event, `K_idx`): a track is listed once if at least one of its candidates passes, and `n_cand` counts those candidates. In the 1994 sample 15 data tracks and 26 MC tracks have `n_cand` = 2, none more [measured]. `p` and `costheta` are those of the first passing candidate: they are computed at each candidate's D⁰ vertex and differ by less than 0.03 GeV and 0.0005 between candidates of a track [measured].

**Columns** of the tree `kaons` (−999 = not available, for example a track without wire dE/dx; remove these rows before using dE/dx):

| Column | Meaning |
|---|---|
| `run`, `event` | run and event number |
| `K_idx` | index of the track in `Tracks` |
| `q`, `p`, `costheta` | charge, momentum [GeV] and polar-angle cosine at the D⁰ vertex |
| `dEdx_wires_value`, `dEdx_wires_nSamples` | measured wire dE/dx (about 1 for a minimum-ionising pion) and number of samples |
| `dEdx_wires_{expected,sigma,pull}_{kaon,pi}` | ALPHA's expected dE/dx, resolution and pull under the kaon / pion hypothesis |
| `n_cand` | number of passing candidates with this kaon track |
| MC: `truePdg`, `trueMotherPdg` | PDG code of ALPHA's best-match MC particle of the track (±321 = K±, ±211 = π±; 0 = no match) and of its parent |
| MC: `from_true_Dstar` | 1 if at least one passing candidate with this track as the kaon has `ds_trueClass` 1: kaon leg a true K⁻ and pion leg a true π⁺ from the same true D⁰, whose parent is a true D*⁺ that is also the parent of the slow-pion leg (a true π⁺); charge conjugates included. The D⁰ may also have further daughters (e.g. a photon or a π⁰) |

## 5. Purity from MC truth

Purity = fraction of listed tracks with \|`truePdg`\| = 321. Figure 1 shows it versus momentum and versus βγ for the tracks with a wire dE/dx (black), together with the fraction of tracks that are the kaon of a true D* (blue).

![Figure 1: MC kaon purity of the list vs kaon momentum (left) and vs βγ (right), tracks with a wire dE/dx; black = true kaon of any origin, blue = kaon of a true D*.](images/dstar_kaonlist_purity_p_bg.png)

| p [GeV] | 1–2 | 2–3 | 3–4.5 | 4.5–6.5 | 6.5–9 | 9–13 | 13–20 | 20–45 |
|---|---|---|---|---|---|---|---|---|
| MC purity | 0.57 | 0.78 | 0.87 | 0.91 | 0.93 | 0.95 | 0.98 | 0.98 |
| data tracks | 384 | 371 | 483 | 562 | 469 | 522 | 465 | 184 |
| MC tracks, scaled to data | 454 | 385 | 517 | 573 | 564 | 555 | 465 | 158 |
| data / MC | 0.84 ± 0.04 | 0.96 ± 0.05 | 0.94 ± 0.04 | 0.98 ± 0.04 | 0.83 ± 0.04 | 0.94 ± 0.04 | 1.00 ± 0.05 | 1.16 ± 0.09 |

Tracks with a wire dE/dx; MC scaled to data by the number of selected hadronic events (factor 0.8386); data / MC error from the data count only [measured]. In finer bins the purity is 0.44–0.50 at 1–1.5 GeV and 0.67–0.70 at 1.5–2 GeV [measured]. Below 2 GeV the non-kaons are mostly pions (37 % of the listed tracks), then electrons (3 %) and protons (2 %) [measured, MC].

## 6. dE/dx by true species

Figure 2 shows the wire dE/dx of the listed tracks per momentum bin above 3 GeV: MC stacked by true species, data as points, and ALPHA's expected kaon (dashed) and pion (dotted) dE/dx averaged over the MC tracks of the bin.

![Figure 2: wire dE/dx of the listed tracks per kaon-momentum bin above 3 GeV; MC stacked by true species (scaled per selected event), data points, data/MC ratio below each panel.](images/dstar_kaonlist_dedx_by_species.png)

## 7. Caveats

- All cuts are PROVISIONAL named constants at the top of `Dstar_kaon_list.py`; change them there.
- The purity is known only in MC, from truth. Using it for data assumes that the MC describes the background; data and MC differ in the number of listed tracks per bin by up to 17 % (table in section 5), so check that before relying on the MC purity.
- Low momentum: below 2 GeV only about 0.57 of the listed tracks are kaons; there a dE/dx study must model or subtract the pions.
- `truePdg` = 0 means no matched MC particle, not necessarily background.
- Only the TPC wires are written; the pad dE/dx can be added as in [`Kspipi_example.py`](https://github.com/aleph-flavour-lab/ntuple-production/blob/f20412e283789d17f74eb181471408344d2f1f65/src/Kspipi_example.py).
- The numbers and figures of this page come from producer files made with an earlier version of the producer that also wrote the candidates of another finder. Its D* branches are identical, event by event, to those of `Dstar_example.py` on the files compared (one data file, one MC file), and the list made from either producer is the same on those files [measured].
