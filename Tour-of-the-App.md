# Tour of the App

A one-page map of the screen. Each section has its own page with the details.

## Contents

- [Layout](#layout)
- [The header](#the-header)
- [The summary strip](#the-summary-strip)
- [The sections](#the-sections)
- [How changes are saved](#how-changes-are-saved)
- [Colors and conventions](#colors-and-conventions)

## Layout

![Header, scenarios bar and summary strip](assets/header-strip.png)

From top to bottom:

1. **Header**: title, the data window (e.g. "Jan 25 – Dec 25 data"), section links, **Help**, the
   **Auto / Light / Dark** switch and the **gear (Settings)**.
2. **Scenarios bar**: save, switch, compare and share named sets of settings.
3. **Summary strip**: one month on paper.
4. **Monthly planner**, **Explore spending**, **College 529s** (only if you have children),
   **Retirement**, **Spending over time**.

## The header

| Item | What it does |
|---|---|
| Section links | Jump to a section. |
| **Help** | Short in-app help (this wiki is the full version). |
| **Auto / Light / Dark** | Appearance. Auto follows your computer's light/dark setting; a choice is remembered in that browser. |
| **Settings** (gear) | The [Settings Editor](Settings-Editor) for everything in your config. |

Banners under the header warn about problems: a CSV that couldn't be read, no transactions yet, or
a config error (with a link to fix it).

## The summary strip

| Figure | Meaning |
|---|---|
| **Take-home income** | Everyone's take-home pay plus other income, per month. |
| **Spending** | Planned regular spending, minus credits you've ticked, plus annual and 1-time costs you've ticked (not taxes). Emergency costs are paid from the emergency fund. |
| **Savings** | 529s, savings accounts, emergency funds and investing. |
| **Tax set-aside** | Tax costs you've ticked (e.g. income tax), net of nested refunds. Shows "off" if none are ticked. |
| **Left over each month** | Income − spending − savings − tax set-aside, with the yearly figure below. Green if positive, red if short. |

## The sections

| Section | Page |
|---|---|
| Scenarios bar | [Scenarios and Sharing](Scenarios-and-Sharing) |
| Monthly planner | [Monthly Planner](Monthly-Planner) |
| Explore spending | [Explore Spending](Explore-Spending) |
| College 529s | [College 529s](College-529s) |
| Retirement | [Retirement](Retirement) |
| Spending over time | [Spending Over Time](Spending-Over-Time) |

## How changes are saved

- **Numbers you change on the page** (planner amounts, sliders, toggles) are saved automatically in
  the plan folder (`.financial_planner/state.json`). They're there next time, in any browser.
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
