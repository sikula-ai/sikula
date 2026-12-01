# Release checklist

Steps to follow before every release. Replace `X.Y.Z` with the release version.
Shell examples use POSIX syntax; on Windows, use the equivalent virtualenv
activation and executables under `Scripts` instead of `bin`.

## 1. Update version

In `pyproject.toml`, bump `version` according to what changed:
- Bug fixes only → PATCH (`0.1.0` → `0.1.1`)
- New features, backward compatible → MINOR (`0.1.0` → `0.2.0`)
- Breaking changes to CLI or config format → MAJOR (`0.x.y` → `1.0.0`)

## 2. Update changelog

In `CHANGELOG.md`, move release-ready entries from `[Unreleased]` into a
`[X.Y.Z] - YYYY-MM-DD` section. Keep the notes user-facing and leave an
`[Unreleased]` section for subsequent changes.

Confirm that runtime, build and development dependencies in `pyproject.toml`
match the release requirements, and that `THIRD_PARTY_NOTICES.md` reflects the
runtime dependencies. Check that Python, Git, provider CLI and project build-tool
requirements are documented in the relevant setup/provider guides.

## 3. Run tests

```bash
python3 -m pytest tests/
```

## 4. Check code style

```bash
ruff check .
ruff format --check .
```

## 5. Commit release metadata

Commit the version and changelog changes through the normal review process.
After merging, use a clean checkout of the intended release commit on `main`.
Require successful full-suite and quality CI checks for that exact commit,
including the configured Python and Windows jobs. Record its commit ID; build
and tag that same revision. If it changes, repeat the relevant checks.

## 6. Build and verify the distribution

Build into a fresh directory so earlier release artifacts cannot be uploaded
accidentally. The default build creates an sdist and builds the wheel from it.

```bash
release_version=X.Y.Z
release_commit=$(git rev-parse HEAD)
release_dir=$(mktemp -d)
python3 -m pip install build twine
python3 -m build --outdir "$release_dir"
python3 -m twine check "$release_dir/sikula-$release_version.tar.gz" "$release_dir/sikula-$release_version-py3-none-any.whl"
```

Inspect the archives for expected modules, license/notice files and version
metadata, and ensure they contain no local secrets or runtime artifacts.
Verify the wheel in a new virtualenv, outside the source checkout, without
changing an existing Sikula installation:

```bash
python3 -m venv "$release_dir/wheel-check"
"$release_dir/wheel-check/bin/python" -m pip install "$release_dir/sikula-$release_version-py3-none-any.whl"
"$release_dir/wheel-check/bin/python" -m pip check
(
  cd "$release_dir"
  unset PYTHONPATH
  "$release_dir/wheel-check/bin/sikula" --version
  "$release_dir/wheel-check/bin/sikula" version --json
  "$release_dir/wheel-check/bin/sikula" --help
)
```

Both version outputs must report `X.Y.Z` without a development suffix. Also
check `sikula init` in a disposable project using the installed CLI.

## 7. Tag and publish (when ready)

After the checks pass, tag the recorded release commit and push only that tag.
Upload the exact artifacts verified above; do not rebuild between verification
and upload.

```bash
git tag -a "v$release_version" "$release_commit" -m "Release v$release_version"
git push origin "v$release_version"
python3 -m twine upload "$release_dir/sikula-$release_version.tar.gz" "$release_dir/sikula-$release_version-py3-none-any.whl"
```

## 8. Verify install from PyPI

Use another new virtualenv to verify the exact published version:

```bash
python3 -m venv "$release_dir/pypi-check"
"$release_dir/pypi-check/bin/python" -m pip install --no-cache-dir --index-url https://pypi.org/simple "sikula==$release_version"
"$release_dir/pypi-check/bin/python" -m pip check
(
  cd "$release_dir"
  unset PYTHONPATH
  "$release_dir/pypi-check/bin/sikula" --version
  "$release_dir/pypi-check/bin/sikula" version --json
)
```

Confirm that the installed version matches the release tag and changelog.
