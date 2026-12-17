# PSII quantum yield from fluorescence intensity and lifetime

Photosystem II quantum yield, phi2, comes from chlorophyll fluorescence measured before and during a
flash of light that saturates photosynthesis. A fluorimeter usually measures the fluorescence
intensity during a short pulse of light. Fluorescence lifetime gives the same quantity, and it does
not change when chloroplasts move or the leaf's absorbance shifts.

This repository runs an AMBIT fluorimeter and a FLIM LABS TCSPC set-up together, so one
measurement gives phi2 from both the intensity and the lifetime.

## Versions

Version 1 is the set-up this page describes. The laser and the SPAD reach the leaf through separate
ports of the jig, and the laser runs freely at 80 MHz. Releases numbered 1.x belong to it. Its
architecture page and adapter picture stay in
[v1.0.0](https://github.com/Jan-IngenHousz-Institute/tcscp-ambit-flimlab/tree/v1.0.0).

Version 2 is in preparation. One bifurcated fibre replaces the two ports, and a Raspberry Pi Pico
gates the laser in short bursts. [docs/optical-jig-v2](docs/optical-jig-v2) describes the optics.

## Wiring

- The Felix runs on a 5 V supply. The SPAD and the laser run on 9 V or on USB-C.
- Laser SYNC OUT 1 goes to Felix SYNC, channel 0. The laser runs at 80 MHz and 50 % intensity.
- The SPAD's SMA output goes to Felix CH1, channel 1.
- The AMBIT sits on a USB-serial adapter at 115200 8N1. The code holds DTR and RTS low, so opening
  the port does not reset the board.

## Measurement approach

The SPAD saturates during the actinic light, above about 3 Mcps. So during the saturating flash the
AMBIT stops its light for about 10 ms, and the Felix records the decay histogram in that gap.

## Version 1 app

Version 1's phi2 GUI ran the actinic-pauses measurement of notebook 4 and uploaded each run to
openJII. It is no longer on `main`. Download it from
[v1.0.0](https://github.com/Jan-IngenHousz-Institute/tcscp-ambit-flimlab/releases/tag/v1.0.0). The
[v1.0.0 README](https://github.com/Jan-IngenHousz-Institute/tcscp-ambit-flimlab/blob/v1.0.0/README.md)
explains how to install it and how to upload. Version 2 gets a new app.

## Run from source

[uv](https://docs.astral.sh/uv/) manages Python 3.13 and every package. On Windows, install it with
`winget install astral-sh.uv`. Then, in the repository folder:

```
uv sync                       # Python 3.13 and every package, pylibtdc included, into .venv/
uv run nbstripout --install   # once per clone, so notebook outputs stay out of commits
```

`pyproject.toml` lists the packages and `uv.lock` pins them. `pylibtdc`, the Felix bindings, is not
on PyPI, so uv takes TEDIEL's wheels from this repository's `deps-pylibtdc-*` release. Run anything
with `uv run`, for example `uv run pytest` or `uv run python scripts/ambit-gate/ambit_gate.py`, and
pick `.venv` as the notebook kernel. `uv add <package>` adds a package and updates `uv.lock`. Commit
both files.

Close TDC-Software before measuring. Only one program can open the Felix at a time.

## Files

All in `scripts/ambit-gate/`.

| File | Purpose |
| --- | --- |
| `ambit_gate.py` | Library and command line that detect the AMBIT and the Felix, run, align, analyse, save and plot |
| `1_ambit_gate.ipynb` | Step-by-step notebook that calls the library |
| `ambit_chop.py` | Chopped AMBIT light with Felix time tags, gap finding, micro-times and fits |
| `chop_sim.py` | Synthetic chopped runs in the Felix TTM format, to test `ambit_chop` without hardware |
| `2_ambit_chop.ipynb` | Step-by-step notebook for the chopped-light measurement. `SIMULATE = True` runs it offline. |
| `blank_dose.py` | Blank and laser-dose tests, with Felix histogram recordings, the AMBIT blank correction and the laser-on transient |
| `3_blank_laser_dose.ipynb` | Step-by-step notebook for the blank test without a leaf and the laser-dose test |
| `ambit_pause.py` | Actinic pauses, with ordinary arrun lines and dark pauses, 5 ms Felix histograms, SPAD recovery and decays per pause |
| `4_ambit_gate_2.ipynb` | Step-by-step notebook for the actinic-pause run |
| `reconv.py` | IRF reconvolution fit with 2 exponentials over the whole decay and its rise, Poisson likelihood, and its plot |
| `runs/<timestamp>/` | Output of each run, not in git |

## Command line

```
cd scripts/ambit-gate
uv run python ambit_gate.py --check     # detect both instruments, print count rates
uv run python ambit_gate.py             # default protocol, plot, save under runs/
uv run python ambit_gate.py --port COM5 --window 0.05 --threshold 1.0 --out C:\data\flash01
```

The default protocol lives in `DEFAULT_PROTOCOL` and in the notebook cell:

| Segment | Line | Meaning |
| --- | --- | --- |
| 1 | `2,0,0,10,0,10,0,0` | 10 samples at 10 Hz with the LED off, 1 s dark |
| 2 | `2,0,0,10,0,10,250,0` | 10 samples at 10 Hz with the LED at 250 mA, a 1 s flash |
| 3 | `2,0,0,30,0,10,0,0` | 30 samples at 10 Hz with the LED off, 3 s of relaxation |

Type 2 lines do not fire the 730 nm reference LED. In the dark phases only the 625 nm measuring
pulses, about 70 µs each, reach the SPAD, and they add a flat background too small to matter.

### Output

- `ambit.csv` holds the time since sample 0, `s_630`, `r_630`, their ratio and the actinic current.
- `felix_windows.csv` has one row per window with its phase, total counts, the model-free mean
  arrival time after the peak in `tau_mean_ns`, and a one-exponential tail fit in `tau_fit_ns`.
- `felix_windows.npz` holds the full bins matrix for your own analysis.
- `decay_pre.csv` and `decay_post.csv` hold the summed decays before and after the flash.
- `run.json` records the protocol, the alignment mode and latency, count rates and the instruments.
- `summary.png` is the four-panel figure.

## Developing

[docs/](docs/README.md) lists the developer pages and the vendor manuals.
Agents start at [AGENTS.md](AGENTS.md).

Changes reach `main` only through a pull request whose title is a Conventional Commit, such as
`fix(upload): keep each record with its run`. The title decides the next release, and lint, tests
and the tests on three platforms must pass first. [docs/releasing.md](docs/releasing.md) has the details.
