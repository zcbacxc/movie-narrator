[![English](https://img.shields.io/badge/English-Release_Checklist-blue)](RELEASE_CHECKLIST.md)
[![简体中文](https://img.shields.io/badge/简体中文-发布清单-green)](RELEASE_CHECKLIST.zh-CN.md)

# v1.8.0 Release Checklist

> **Definition of Done for the v1.8.0 release.** Every item on this list
> must be verified and checked off before the v1.8.0 tag is created and the
> release is published to PyPI. Items are grouped by category; each has a
> verification command or method.

---

## Release Gates (hard blockers)

- [ ] **CI is green on the tagged commit**
  - Command: `gh run list --workflow=ci.yml --branch main --limit 1`
  - Expected: `completed` / `success` for the commit about to be tagged
  - Note: `publish.yml` re-checks the tagged commit's `test` check and aborts when it is missing, running, or failed

- [ ] **Tag is SemVer**
  - Format: `vMAJOR.MINOR.PATCH`, optional `-prerelease` (e.g. `v1.8.0`, `v1.8.0-test`)
  - Rejected: `1.8.0` (no `v`), `v1.8` (no patch), `v1.8.0.1` (four parts), `v1.8.0-` (empty prerelease)
  - Note: `publish.yml` validates the tag before building

- [ ] **CHANGELOG section exists for the tag**
  - Verification: a dated `## [1.8.0]` heading is present in `CHANGELOG.md`
  - Expected: the section exists; `publish.yml` fails when it is missing instead of publishing placeholder notes

- [ ] **Wheel installs with plain pip**
  - Command (Linux/macOS): `python -m build && python -m venv .ic && .ic/bin/pip install dist/*.whl`
  - Command (Windows): `python -m build && python -m venv .ic && .ic\Scripts\pip install dist\*.whl`
  - Expected: dependency resolution succeeds and `python -c "import movie_narrator, PIL"` works
  - Note: build first — there is no `dist/` before `python -m build`. CI installs through `uv --overrides`; PyPI users use plain pip, so this gate is the authoritative installability check

---

## Code Quality

- [ ] **mypy: zero errors**
  - Command: `mypy src/movie_narrator`
  - Expected: `Success: no issues found in ... source files`
  - Note: Must pass on the Python 3.11 target configured in `pyproject.toml`; must match the CI `mypy` invocation exactly

- [ ] **ruff: zero errors**
  - Command: `ruff check src/`
  - Expected: No output (exit code 0)
  - Note: All `E`, `F`, `W`, `BLE`, `A` rules must pass (see `pyproject.toml`); CI lints `src/` only

> **Code formatting (non-blocking)**: `ruff format` is not enforced by CI or pre-commit (no `.pre-commit-config.yaml`). Track it as a separate `chore/ruff-format` cleanup so the diff stays isolated from release changes.

- [ ] **Test coverage meets threshold**
  - Command: `pytest --cov=movie_narrator --cov-report=term-missing --cov-fail-under=90`
  - Expected: `Required test coverage of 90% reached. Total coverage: XX%`
  - Note: Threshold is defined by `.coveragerc` + `ci.yml`; must not regress

---

## Testing

- [ ] **Unit tests: all pass**
  - Command: `pytest -v -m "not integration"`
  - Expected: `XX passed` (0 failed, 0 errors)

- [ ] **Integration tests: all pass**
  - Command: `pytest -v -m integration`
  - Expected: all pass (may skip when scenedetect/ffmpeg is unavailable in a local environment; CI runs them with both installed)

- [ ] **E2E smoke test passes**
  - Command: `pytest -v tests/test_e2e_smoke.py`
  - Expected: passes with no errors

- [ ] **Contract tests pass**
  - Command: `pytest -v tests/test_contract.py`
  - Expected: re-export, protocol, and `CONTRACT_VERSION` tests pass

---

## Security

- [ ] **SAST (bandit) passes with zero high-confidence findings**
  - Command: `bandit -r src/movie_narrator -c pyproject.toml`
  - Expected: no issues, or only documented low/medium exceptions

- [ ] **Dependency audit (pip-audit) matches the CI policy**
  - Command: `pip-audit`
  - Expected: `No known vulnerabilities found` in the environment CI actually installs
  - Note: Any remaining `--ignore-vuln` entry must be justified in `ci.yml`; stale suppressions must be removed in the release PR

- [ ] **No hardcoded secrets in code**
  - Method: manual review + GitHub secret scanning
  - Expected: no credentials committed

- [ ] **ADR-011 forbidden dependency check passes**
  - Command: `python scripts/check_forbidden_deps.py`
  - Expected: no forbidden pip-installable packages

- [ ] **FFmpeg bundle check passes**
  - Command: `python scripts/check_no_ffmpeg_bundle.py`
  - Expected: no `ffmpeg` / `ffprobe` binary in the wheel; also runs in `publish.yml`

---

## Documentation

- [ ] **CHANGELOG.md is finalized**
  - Verification: review `CHANGELOG.md`
  - Expected:
    - New dated `## [1.8.0]` heading (was `[Unreleased]`)
    - `CONTRACT_VERSION` line uses the mandated format: ``- `CONTRACT_VERSION` remains (1, 4, 0). All NNN tests pass (N skipped in CI, 0 failures). +M new tests vs v1.7.0.``
    - Version comparison links updated (`[Unreleased]` → `.../compare/v1.8.0...HEAD`, new `[1.8.0]` link)
    - Historical entries unchanged

- [ ] **ROADMAP reflects v1.8.0**
  - Verification: `docs/ROADMAP.md` (+ `.zh-CN.md`)
  - Expected: the v1.8.0 row is added to the Completed table **in the release commit** — it is not expected to be there before that commit

- [ ] **Current-version alignment**
  - Method: scan **all** public docs (`docs/**/*.md` + `README.md`) for the previous version (`v1.7.0`) used as a current-version claim — do not rely on a fixed file list
  - Expected: every stale stamp updated to **v1.8.0**; legitimate historical references left intact; re-run until only legitimate references remain
  - Note: also update the local `CLAUDE.md` "Current version" line (gitignored)

- [ ] **mkdocs build succeeds**
  - Command: `mkdocs build`
  - Expected: build completes; known `--strict` warnings (cross-tree `../` links, griffe docstring notes) are expected per `.claude/rules/documentation.md`

---

## Release Preparation

- [ ] **Version numbers are aligned**
  - Verification:
    - `pyproject.toml` → `version = "1.8.0"`
    - `src/movie_narrator/contract.py` → `CONTRACT_VERSION` bumped only if the API surface changed (otherwise keep `(1, 4, 0)`)
    - `docs/ROADMAP.md` → same `CONTRACT_VERSION` shown
    - `docs/MIGRATION.md` → current-version note updated
  - Expected: package version 1.8.0; contract version consistent with the API surface

- [ ] **Tag naming follows SemVer**
  - Format: `v1.8.0` (lowercase `v`, `MAJOR.MINOR.PATCH`, no build metadata)
  - Command: `git tag -a v1.8.0 -m "v1.8.0 — <theme>"`
  - Note: annotated tag; tag push MUST be separate from branch push

- [ ] **CI gate before tagging**
  - Command: `gh run list --workflow=ci.yml --branch main --limit 1`
  - Expected: the latest run for `main` is `completed` / `success`
  - Note: never tag while CI is running or red — `publish.yml` will refuse anyway

- [ ] **PyPI publish workflow is ready**
  - Verification: `.github/workflows/publish.yml` validates the SemVer tag, the tagged commit's `test` check, the CHANGELOG section, and the clean-`pip` install
  - Manual verification:
    ```bash
    python -m venv /tmp/ic
    /tmp/ic/bin/pip install dist/movie_narrator-1.8.0-py3-none-any.whl
    /tmp/ic/bin/mn version  # should show 1.8.0
    ```

- [ ] **GitHub Release follows the release.md spec**
  - Title: `v1.8.0 — <theme>`
  - Body: the `## [1.8.0]` section of `CHANGELOG.md` copied verbatim, plus a link to the full CHANGELOG
  - Exactly one **non-draft** release per tag

- [ ] **Git tag pushed**
  - Command: `git push origin v1.8.0`
  - Expected: tag appears on GitHub, publish workflow starts, `movie-narrator==1.8.0` is published

---

## Post-Release

- [ ] **PyPI release verified**
  - Verification:
    ```bash
    pip install movie-narrator==1.8.0
    python -c "from movie_narrator.contract import CONTRACT_VERSION; print(CONTRACT_VERSION)"
    ```
  - Expected: installs cleanly with plain pip, imports work, version is 1.8.0

- [ ] **Maintenance branch (by convention, not created)**
  - Verification: n/a — backports land on `main` per project convention

---

*Use this checklist for each release candidate (RC). The final RC that passes
all items becomes the v1.8.0 release.*
