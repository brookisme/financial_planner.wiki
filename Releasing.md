# Releasing

How to publish a new version to [PyPI](https://pypi.org/project/financial-planner/) (and a desktop
app release on GitHub). Every step is a block you can copy and paste. Run them from the
`financial_planner` folder.

## Contents

- [One-time setup](#one-time-setup)
- [1. Set the version](#1-set-the-version)
- [2. Test](#2-test)
- [3. Build and check](#3-build-and-check)
- [4. Try it on TestPyPI](#4-try-it-on-testpypi)
- [5. Publish to PyPI](#5-publish-to-pypi)
- [6. Tag and push](#6-tag-and-push)
- [7. Desktop app release (optional)](#7-desktop-app-release-optional)
- [8. Check the release](#8-check-the-release)
- [Once: point the desktop app at PyPI](#once-point-the-desktop-app-at-pypi)
- [Fixing a bad release](#fixing-a-bad-release)
- [What's in the package](#whats-in-the-package)

## One-time setup

1. Create accounts on [pypi.org](https://pypi.org/account/register/) and
   [test.pypi.org](https://test.pypi.org/account/register/) (separate accounts) and turn on
   two-factor authentication.
2. Create an **API token** on each: Account settings › API tokens › Add API token. For the very
   first upload the scope must be "Entire account"; after the project exists you can replace it
   with a token scoped to `financial-planner`.
3. Save both tokens in `~/.pypirc` (paste your tokens in place of the `pypi-…` placeholders):

```bash
cat > ~/.pypirc <<'EOF'
[distutils]
index-servers =
    pypi
    testpypi

[pypi]
username = __token__
password = pypi-PASTE-YOUR-PYPI-TOKEN-HERE

[testpypi]
repository = https://test.pypi.org/legacy/
username = __token__
password = pypi-PASTE-YOUR-TESTPYPI-TOKEN-HERE
EOF
chmod 600 ~/.pypirc
```

4. Make sure the dev environment is installed (it includes `build` and `twine`):

```bash
pixi install -e dev
```

## 1. Set the version

The version lives in one place, `src/financial_planner/__init__.py`. Set the new one (use
[semantic versioning](https://semver.org): bug fix `0.1.1`, new features `0.2.0`):

```bash
VERSION=0.1.0
sed -i '' "s/^__version__: str = '.*'/__version__: str = '$VERSION'/" src/financial_planner/__init__.py
grep __version__ src/financial_planner/__init__.py
```

(On Linux use `sed -i` without the `''`.)

## 2. Test

```bash
pixi run -e dev test-all
```

Python tests and the forecast-math tests must all pass.

## 3. Build and check

Rebuilds the web app, builds the package into `dist/` and checks it:

```bash
pixi run -e dev dist-check
```

You should see `Successfully built financial_planner-<version>…` and two `PASSED` lines.

## 4. Try it on TestPyPI

Upload to the test server:

```bash
pixi run -e dev publish-test
```

Install it from there in a throwaway environment and open the demo (dependencies come from the real
PyPI):

```bash
rm -rf /tmp/fp-test && python3 -m venv /tmp/fp-test
/tmp/fp-test/bin/pip install --index-url https://test.pypi.org/simple/ \
  --extra-index-url https://pypi.org/simple/ "financial-planner[desktop]==$VERSION"
/tmp/fp-test/bin/financial_plan init /tmp/fp-test/demo --demo
/tmp/fp-test/bin/financial_plan start /tmp/fp-test/demo
```

The demo opens in your browser. Press **Ctrl+C** to stop, then clean up:

```bash
rm -rf /tmp/fp-test
```

TestPyPI never accepts the same version twice; to retry, bump to e.g. `0.1.1rc1` in step 1.

## 5. Publish to PyPI

```bash
pixi run -e dev publish
```

This rebuilds and checks first, then uploads. The project page is
<https://pypi.org/project/financial-planner/>.

## 6. Tag and push

Commit the version change, tag the release and push both:

```bash
git add src/financial_planner/__init__.py pixi.lock
git commit -m "(release) __init__.py: v$VERSION"
git tag -a "v$VERSION" -m "v$VERSION"
git push && git push --tags
```

Create the GitHub release (needs the [GitHub CLI](https://cli.github.com), `gh auth login` once):

```bash
gh release create "v$VERSION" --title "v$VERSION" --generate-notes dist/*
```

## 7. Desktop app release (optional)

Build the no-code Mac apps (Apple Silicon and Intel) and attach them to the release:

```bash
bash installer/macos/make-dist.sh
gh release upload "v$VERSION" installer/dist/FinancialPlanner-macos-arm64.zip installer/dist/FinancialPlanner-macos-x86_64.zip
```

Rebuild your own installed app from the release too:

```bash
bash installer/macos/make-local-app.sh
```

## 8. Check the release

Install from the real PyPI in a fresh environment:

```bash
rm -rf /tmp/fp-check && python3 -m venv /tmp/fp-check
/tmp/fp-check/bin/pip install "financial-planner[desktop]==$VERSION"
/tmp/fp-check/bin/financial_plan --help
rm -rf /tmp/fp-check
```

People can now install it with `pip install financial-planner` (add `[desktop]` for the Mac
menu-bar app), or in a pixi project with:

```toml
[pypi-dependencies]
financial-planner = { version = ">=0.1", extras = ["desktop"] }
```

## Once: point the desktop app at PyPI

The desktop app installs the code from GitHub `main` until this is changed. After the first PyPI
release, switch it to PyPI so updates follow releases (not every push):

```bash
sed -i '' 's#^financial-planner = .*#financial-planner = { version = ">=0.1,<1", extras = ["desktop"] }#' installer/manifest/pixi.toml
grep financial-planner installer/manifest/pixi.toml
git add installer/manifest/pixi.toml
git commit -m "(release) pixi.toml: desktop app installs from PyPI"
```

Apps built after this install from PyPI; their **Check for Updates…** picks up new releases.

## Fixing a bad release

PyPI never lets you re-upload a version number. Fix the problem, bump the version (e.g. `0.1.1`)
and release again. To hide a broken version from installs, **yank** it on its PyPI page
(Manage › Releases › Options › Yank); it stays downloadable only for people who pin it exactly.

## What's in the package

- The Python package with the **built** web app (`src/financial_planner/web/`, so users don't need
  Node), the app icons, the blank plan template and the demo plan (copied into the package at
  build time).
- The `financial_plan` command.
- Optional extras: `desktop` (pystray + Pillow for the menu-bar app) and `dev` (pytest, httpx).

The source package (`.tar.gz`) leaves out `web/node_modules`, built app zips and the README's
`assets/` folder.
