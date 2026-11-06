# Desktop Shortcut

Start the planner with a double-click, no terminal commands.

## Contents

- [Create it](#create-it)
- [What it does](#what-it-does)
- [Per system](#per-system)
- [Options](#options)
- [Moving or removing it](#moving-or-removing-it)

## Create it

Once, from the `financial_planner` folder:

```bash
pixi run financial_plan launcher
```

A **Financial Planner** shortcut appears on your desktop.

## What it does

Double-click it to:

1. start the planner with the same Python it was created with, and
2. open your browser on the app.

It opens the plan you used last. The very first time (no plan yet) it creates `~/FinancialPlan`
from the blank template. A terminal window stays open while the app runs; **close it to stop the
app**.

## Per system

| System | File | Notes |
|---|---|---|
| macOS | `Financial Planner.command` | If macOS blocks it the first time, right-click › Open. |
| Linux | `financial-planner.desktop` | Some desktops ask you to "Allow launching" first. |
| Windows | `Financial Planner.bat` | |

## Options

```bash
financial_plan launcher --plan-dir ~/MyFinancialPlan   # always open this plan
financial_plan launcher --desktop ~/Applications       # put the shortcut somewhere else
```

## Moving or removing it

It's an ordinary file: move it anywhere or delete it. If you move the `financial_planner` folder or
reinstall pixi, run `financial_plan launcher` again to refresh it.
