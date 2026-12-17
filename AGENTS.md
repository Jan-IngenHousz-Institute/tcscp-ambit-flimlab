# Agent context

A lab repository. An AMBIT fluorimeter and a TEDIEL Felix TDC measure the PSII quantum yield of a
leaf, phi2, from fluorescence intensity and lifetime. The code drives real instruments, and an agent
almost never has them. Know which checks you can run, listed below, and say plainly in your handoff
what only the set-up can test.

## Where things live

| Path | What it is | Read first |
| --- | --- | --- |
| `scripts/ambit-gate/` | Measurement and analysis library, one module per experiment, and the numbered notebooks | [architecture.md in v1.0.0](https://github.com/Jan-IngenHousz-Institute/tcscp-ambit-flimlab/blob/v1.0.0/docs/architecture.md) |
| `flimcore/` | Decay fitting and stored IRFs, without Qt. `ambit_gate` imports its `fitting.py`. | The module docstrings |
| `packaging/`, `.releaserc.json` | The parts of the release pipeline that version 2 will reuse. Nothing runs them now. | `docs/releasing.md` |
| `CAD/` | The light-tight leaf jig in FreeCAD | `CAD/README.md` |
| `docs/` | Developer pages and the vendor manuals | `docs/README.md` |

`README.md` is for the people who use the set-up. Developer detail goes in `docs/`.

The repository is between versions. Version 1, with the phi2 GUI and flimgui, stays in the tag
`v1.0.0`. Version 2 has no app yet. Its optics are in `docs/optical-jig-v2`, and a Raspberry Pi Pico
will gate the laser.

## Setup and checks

uv manages Python 3.13 and every package, pinned in `uv.lock`. From the repository root:

```bash
uv sync                       # every package into .venv, TEDIEL's pylibtdc included
uv run nbstripout --install   # once per clone, so notebook outputs stay out of commits
uv run ruff check --fix . && uv run ruff format .
uv run pytest -q
```

pylibtdc is not on PyPI. `pyproject.toml` points uv at TEDIEL's wheels on this repository's
`deps-pylibtdc-*` release. TEDIEL makes them for Windows and Linux x64 only, so on a Mac the `felix`
group installs nothing.

These checks work without instruments, on Linux and macOS too:

- `uv run ruff check .` and `uv run ruff format --check .` are the `lint` check CI runs.
- `uv run pytest -q` covers fitting, the bundle check and the driver download.
- `chop_sim.simulate_run(out_dir, ambit_chop.phi2_protocol(100))` writes a synthetic chopped run
  with its known truth for `ambit_chop.analyse`. It is a library without a CLI, and its docstring
  has the example.
- From `scripts/ambit-gate`, `ambit_pause.analyse_pauses(run_dir, irf)` re-analyses a saved run. Run
  folders are not in git, so ask the person for one.

A measurement, the driver install and anything that talks to the AMBIT or the Felix need the set-up.
Hand those to the person as steps to try.

## Conventions

- **Sibling imports.** The modules in `scripts/ambit-gate` import each other by name, with that
  folder on `sys.path`. uv does not install the repository as a package. Run scripts from that folder.
- **Docstrings carry the physics.** Module and function docstrings explain the measurement, the
  timing and the reason for each choice in full sentences. Inline comments are short and state a
  constraint. Match that, and keep units in names, such as `t_s`, `bin_ps`, `window_s`, `laser_hz`.
- **Notebooks** go through nbstripout, set in `.gitattributes`, so their outputs never reach a commit.
- **Dependencies** change with `uv add` and `uv remove`. Commit `pyproject.toml` and `uv.lock` together.
- **PR titles are Conventional Commits**, such as `feat(pico): ...`, `fix(fitting): ...`, `ci: ...` or
  `docs: ...`. GitHub squash-merges every PR with its title as the commit subject, and
  semantic-release turns those subjects into the next version: `feat` releases a minor, `fix`,
  `perf` and `revert` a patch, `!` a major, and the other types nothing. Pick the type for what the
  change does for the people using the app, because it decides whether they get a release. No release
  job runs until version 2 has an app, and the first one will publish 2.0.0.
- **Pull requests** are the only way into `main`, and a ruleset lets nobody bypass that. The
  required checks are `Validate PR title`, `Release standard / Check`, `lint`, `test` and the three
  `Build (...)` jobs, as `docs/releasing.md` lists. Nobody edits a version by hand.
- **Ruff** lints and formats everything, with a line length of 120 and the rules in
  `pyproject.toml`.
- **Plain prose.** Docs follow openJII's unslop rules: no em dashes and no parentheses in prose,
  active voice, sentence-case headings.

## Gotchas

- A Felix opens in one program at a time, so close TDC-Software first. The AMBIT takes at most 16
  `arrun` lines, `ambit_gate.MAX_SEGMENTS`.
- What version 1 learned about Qt threads, conda's DLLs and openJII uploads is in
  [AGENTS.md in v1.0.0](https://github.com/Jan-IngenHousz-Institute/tcscp-ambit-flimlab/blob/v1.0.0/AGENTS.md).
  Read it before building version 2's app.

## Releases

Releases follow the org standard in [RELEASES.md](https://github.com/Jan-IngenHousz-Institute/.github/blob/main/RELEASES.md), and the `Release standard` check enforces it. Change that page before adding a release pin, gate or mechanism here.
