# Documentation

The repository's [README](../README.md) covers using the set-up: wiring, the measurement and
running the code. The pages here cover changing it.

| Page | Read it when |
| --- | --- |
| [optical-jig-v2](optical-jig-v2) | You work on version 2 and need its optics: one bifurcated fibre for the laser and the SPAD |
| [architecture.md in v1.0.0](https://github.com/Jan-IngenHousz-Institute/tcscp-ambit-flimlab/blob/v1.0.0/docs/architecture.md) | You change the library in `scripts/ambit-gate`, or want to know how the version 1 GUIs worked |
| [openjii-upload.md in v1.0.0](https://github.com/Jan-IngenHousz-Institute/tcscp-ambit-flimlab/blob/v1.0.0/docs/openjii-upload.md) | You design version 2's upload and want the platform's rules and how version 1 met them |
| [releasing.md](releasing.md) | You open a pull request, bring the release pipeline back, or move to a new pylibtdc |

Agents start at [AGENTS.md](../AGENTS.md).

## Vendor manuals

| File | What it is |
| --- | --- |
| `TDC-SW_manual.pdf` | TEDIEL's user guide for TDC Software, which drives the Felix |
| `Histogram_FastTimeTrigger.pdf` | The Felix hardware histogram, which `pylibtdc`'s histogram module computes |
| `binaryFormatGuide.pdf` | libTDC's TTM binary format for time tags, which `ambit_chop` reads and `chop_sim` writes |
| `PLD-manual.pdf` | The FLIM LABS picosecond pulsed fibre-coupled laser |
| `SPAD-manual.pdf` | The FLIM LABS SPAD-050-C-B-FC single-photon detector |

TEDIEL's installers stay out of git. `packaging/fetch_driver.py` downloads
`Felix_WinUSB_driver.exe` into this folder and checks its SHA-256.
