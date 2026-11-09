# Tour of the App

A one-page map of the screen. Each section has its own page with the details.

## Contents

- [Layout](#layout)
- [The header](#the-header)
- [The summary rows](#the-summary-rows)
- [The sections](#the-sections)
- [How changes are saved](#how-changes-are-saved)
- [Colors and conventions](#colors-and-conventions)

## Layout

From top to bottom:

1. **Header**: title, the data window (e.g. "Jan 25 – Dec 25 data"), section links, **Help**, the
   **Auto / Light / Dark** switch and the **gear (Settings)**.
2. **Summary rows**: the last 12 months as they actually were, plus any budgets you choose to show.
3. **Spending**: what your transactions show (actuals).
4. A divider, then **Budgeting**: your plan, saved as budgets.
5. **College 529s** (only if you have children), **Retirement**, **Spending over time**.

## The header

| Item | What it does |
|---|---|
| Section links | Jump to a section. |
| **Help** | Short in-app help (this wiki is the full version). |
| **Auto / Light / Dark** | Appearance. Auto follows your computer's light/dark setting; a choice is remembered in that browser. |
| **Settings** (gear) | The [Settings Editor](Settings-Editor) for everything in your config. |

Banners under the header warn about problems: a CSV that couldn't be read, no transactions yet, or
a config error (with a link to fix it).

## The summary rows

![The summary rows: actual last 12 months and a budget](assets/header-strip.png)

The first row is always **the last 12 months, actual**: your category averages, ticked credits and
annual costs from the data. Each row has five figures:

| Figure | Meaning |
|---|---|
| **Take-home income** | Everyone's take-home pay plus other income, per month. |
| **Spending** | Regular spending minus ticked credits. Emergency costs are paid from the emergency fund. |
| **Savings** | 529s, savings accounts, emergency funds and investing (from your contributions in Budgeting; the data can't reliably tell a savings transfer from other transfers). |
| **Annual expenses** | The annual list ÷ 12 (yearly figure below). |
| **Left over each month** | Income − spending − savings − annual expenses, with the yearly figure below. |

- **Compare with** (right of the actual row): pick **12-mo avg** or a saved budget to see whether
  the last 12 months were **over** (red) or **under** (green) it, in $ and %, on spending plus annual
  expenses.
- **+ Show a budget** adds a row for any saved budget (or your current, unsaved edits). Budget rows
  have a dashed outline and say **planned**; each shows how the actual months compare with it. **×**
  hides a row. Your choices are remembered.

## The sections

| Section | Page |
|---|---|
| Spending | [Spending](Spending) |
| Budgeting (and budgets) | [Budgeting](Budgeting) |
| College 529s | [College 529s](College-529s) |
| Retirement | [Retirement](Retirement) |
| Spending over time | [Spending Over Time](Spending-Over-Time) |

## How changes are saved

- **Numbers you change on the page** (budget amounts, sliders, toggles), saved budgets and presets
  are saved automatically in the plan folder (`.financial_planner/state.json`). They're there next
  time, in any browser. (Which retirement cards are folded is remembered per browser.)
- **Settings** (gear) are saved to the YAML files in `config/`. They become the *starting values*;
  "Reset" buttons return to them.
- If you change a setting that you never edited on the page, the page follows the new setting.
  Values you did edit stay as you left them.

## Colors and conventions

- A **blue box** is a value you changed from its starting value.
- **Green** is better (less spending, more left over); **red** is worse.
- Amounts in **parentheses** are negative, e.g. `($113)`.
- **Gray bars** in spending charts are annual, 1-time and emergency costs.
- "Today's dollars" means adjusted for inflation so years compare directly.
