# Scenarios and Sharing

A **scenario** is a named snapshot of every adjustable number on the page: the planner, the 529
cards, retirement and spending over time. Save several, switch between them, compare them and send
them to someone else.

## Contents

- [The scenarios bar](#the-scenarios-bar)
- [Compare](#compare)
- [Share](#share)
- [Share the whole plan](#share-the-whole-plan)
- [Backups](#backups)
- [How scenarios follow your settings](#how-scenarios-follow-your-settings)

## The scenarios bar

![The scenarios bar with two saved scenarios](assets/scenarios-bar.png)

| Control | What it does |
|---|---|
| **Name box + Save as new** | Saves the current numbers under that name (Enter works too). It becomes a tab. |
| **Tabs** | Click to load a scenario. A **•** after the name means unsaved changes. If you'd lose changes by switching, you're asked to click again. |
| **Update "…"** | Saves your changes into the scenario that's showing. |
| **Delete** | Removes the scenario that's showing. Click twice to confirm. |
| **Reset everything** | Every number back to its starting value. Click twice. Saved scenarios are kept. |
| **Compare** / **Share** | Open the panels below. Only one is open at a time. |

The line under the buttons says what you're looking at ("Showing…", "Unsaved changes to…", or
"Current settings").

Scenarios are stored in the plan folder (`.financial_planner/state.json`).

## Compare

![Comparing two scenarios](assets/compare.png)

Pick two scenarios (or **Current settings**) in **Compare … with …**. The second is compared with
the first; **green is better, red is worse**.

You get three cards (two without children):

| Card | Summary | Headline numbers |
|---|---|---|
| **Monthly budget** | e.g. "3 spending categories changed: $400/mo less spending", "$500/mo more invested" | Left over / month, Spending / month, Saved + invested |
| **College 529s** | The first changed settings, e.g. "Child 1: school: Public → Private" | Each child's % covered (and shortfall change in today's dollars) |
| **Retirement** | The first changed settings, e.g. "Retirement age: 65 → 62" | Gap or surplus at retirement, long run, and retirement age or income |

Each card shows **N changes**. Its **Details** button opens a full-width table underneath with every
result and every changed setting for that section. Open as many as you like.

![Compare details for the retirement card](assets/compare-details.png)

## Share

![The share panel](assets/share.png)

Each partner (or computer) can keep their own copy of the plan and pass scenarios back and forth.

**Send**
- **Copy share code**: a line of text starting `FP1:`. Paste it into a message or email.
- **Save as file**: a small `scenario-….json` file to attach.
- It sends the scenario that's showing, or your current settings (with "(edited)" in the name if
  you changed a saved scenario).

**Receive**
- Paste a code and click **Add scenario**, or **Open file…**.
- If you already have that scenario (same id) and the incoming one is newer, yours is updated rather
  than duplicated, so a scenario can go back and forth. Otherwise it's added (with "(2)" if the name
  is taken).

Codes only contain values that differ from the starting values, so they're short. They contain no
transactions, but anyone with a code can read the amounts. See
[Privacy and Safety](Privacy-and-Safety#sharing-scenarios).

## Share the whole plan

Scenario codes carry only the numbers. To give someone **everything** (settings, categories and
rules, the CSV files, your planner edits and scenarios) so they see exactly what you see:

1. **Send:** Settings › **Share plan** › **Save plan as a file** (or, in the Mac app, menu-bar icon
   › **Save Plan as File…**). You get one file like `Household Budget 2026-11-06.zip`. Send it by
   AirDrop or Messages.
2. **Open:** in the Mac app, menu-bar icon › **Open Plan File…** and pick the file (a new user
   gets the same option on the first launch). If they already have a plan, they choose **Keep
   Both** or **Replace** (the old plan is kept as a backup folder next to it). On the command
   line: `financial_plan import FILE`.

![Settings › Share plan](assets/settings-share.png)

The file contains your real transactions: share it privately. Untick "Include my planner edits and
saved scenarios" to send only the settings and data. Double-clicking the `.zip` in Finder also
works: the folder it makes is a plan you can open with **Change Plan Folder…**.

## Backups

**Save all scenarios to a file** downloads every scenario. Open that file under **Receive** to
restore them.

## How scenarios follow your settings

A scenario remembers the starting values it was saved against. If you later change a setting (say,
a partner's take-home pay), scenarios that never changed that number follow the new setting;
scenarios where you changed it keep your number. Settings for people or categories that no longer
exist are dropped.
