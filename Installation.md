# Installation

> **On a Mac and don't use the terminal?** Install the [Desktop App](Desktop-App) instead: download,
> drag to Applications, double-click.

## Contents

- [What you need](#what-you-need)
- [Install pixi](#install-pixi)
- [Get the code](#get-the-code)
- [Try the demo](#try-the-demo)
- [Option: a pixi environment inside your plan folder](#option-a-pixi-environment-inside-your-plan-folder)
- [Without pixi](#without-pixi)
- [Updating](#updating)

## What you need

- macOS, Linux or Windows.
- [pixi](https://pixi.sh), which installs Python and every dependency for you. Node is **not** needed
  to run the app (only to develop it).
- A web browser.

## Install pixi

Follow the instructions at <https://pixi.sh>. On macOS and Linux it's one line:

```bash
curl -fsSL https://pixi.sh/install.sh | bash
```

Open a new terminal afterwards so the `pixi` command is found.

## Get the code

```bash
git clone https://github.com/brookisme/financial_planner.git
cd financial_planner
```

## Try the demo

```bash
pixi run demo
```

The first run downloads Python and the dependencies (a minute or two). Then your browser opens at
<http://127.0.0.1:8765> with a fictional two-partner, two-child household. Press **Ctrl+C** in the
terminal to stop.

Next: [Quick Start](Quick-Start) to make your own plan.

## Option: a pixi environment inside your plan folder

You can always run commands from the `financial_planner` folder and pass your plan's path
(`pixi run financial_plan start ~/MyFinancialPlan`). If you'd rather run from inside the plan folder,
give it its own `pixi.toml`:

```toml
[workspace]
name = "my-financial-plan"
channels = ["conda-forge"]
platforms = ["osx-arm64", "osx-64", "linux-64", "win-64"]

[dependencies]
python = ">=3.11,<3.14"

[pypi-dependencies]
financial-planner = { path = "/path/to/financial_planner", editable = true }
# or straight from GitHub:
# financial-planner = { git = "https://github.com/brookisme/financial_planner.git" }
```

```bash
cd ~/MyFinancialPlan
pixi run financial_plan start
```

## Without pixi

Any Python 3.11+ works:

```bash
pip install /path/to/financial_planner        # or: pip install git+https://github.com/brookisme/financial_planner.git
financial_plan start ~/MyFinancialPlan
```

## Updating

```bash
cd financial_planner
git pull
```

Your plan folder lives elsewhere and isn't touched. Reload the app (or restart `financial_plan start`)
to pick up the new version.
