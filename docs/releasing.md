# Pull requests and releases

Version 1's app is out of the repository and version 2 has none yet, so nothing is built or released
now. [releasing.md in v1.0.0](https://github.com/Jan-IngenHousz-Institute/tcscp-ambit-flimlab/blob/v1.0.0/docs/releasing.md)
describes the pipeline that built the phi2 GUI for Windows, Linux and macOS.

## Pull requests and checks

Every change reaches `main` through a pull request, and GitHub merges it as one squash commit whose
subject is the PR title. A ruleset on `main` enforces that and lets nobody bypass it. Before the
merge button works, these checks must pass:

| Check | Workflow | What it runs |
| --- | --- | --- |
| `Validate PR title` | `pr-title.yml` | The title is a Conventional Commit, such as `fix(fitting): keep the background positive` |
| `Release standard / Check` | `release-standard.yml` | The release rules match the [org standard](https://github.com/Jan-IngenHousz-Institute/.github/blob/main/RELEASES.md) |
| `lint` | `ci.yml` | `ruff check` and `ruff format --check` |
| `test` | `ci.yml` | `pytest` on Ubuntu |
| `Build (win64)`, `Build (linux-x64)`, `Build (macos-arm64)` | `ci.yml` | `pytest` on each platform. They build nothing until version 2 has an app, and keep their names because the ruleset requires them. |

`uv run ruff check --fix . && uv run ruff format .` fixes most lint findings locally.

## The next version

semantic-release reads the PR titles merged since `v1.0.0` and follows the rules in
`.releaserc.json`. The pull request that removed the version 1 GUIs carries a `!`, so the first
release after it is 2.0.0, whatever the titles after it say.

## Bringing releases back

When version 2 has an app to ship:

1. Restore the workflow with `git checkout v1.0.0 -- .github/workflows/gui-release.yml`, and remove the
   `build` job from `ci.yml`. Two workflows must not report the same check name.
2. Restore what it calls the same way: `packaging/phi2gui.spec`, `phi2gui_entry.py`,
   `stamp_version.py` with its test, and `README-dist.txt`.
3. Change the app's name and paths in those files and in `.releaserc.json`, which still names the
   phi2 GUI's zips.

`packaging/` keeps what does not depend on the app: `check_bundle.py`, `fetch_driver.py`, which takes
TEDIEL's Felix driver installer only at its pinned SHA-256, and `release-tools/`, which pins
semantic-release.

## A new pylibtdc

TEDIEL publishes pylibtdc as a zip of wheels at https://tediel.com/resources, and only for
Windows and Linux. uv cannot read a zip of wheels, so this repository republishes the two
Python 3.13 wheels as assets of a `deps-pylibtdc-<date>` release. That release is a pre-release and
never Latest. To move to a new pylibtdc:

1. Download TEDIEL's new zip and note its SHA-256.
2. Create the release with the two wheels, unchanged:
   `gh release create deps-pylibtdc-<date> <win_amd64 wheel> <manylinux x86_64 wheel> --prerelease --latest=false`.
   Put the zip's URL and hash and each wheel's hash in the notes, as `deps-pylibtdc-2026-09-01` does.
3. Point the two `[tool.uv.sources]` URLs in `pyproject.toml` at the new assets.
4. Run `uv lock` and `uv sync`, then the tests, and open the Felix once with
   `uv run python ambit_gate.py --check` from `scripts/ambit-gate`.
