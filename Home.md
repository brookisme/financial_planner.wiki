# Financial Planner

A private, local household budget and long-term planner. It reads the CSV exports from your bank
and credit cards, and everything else (people, children, savings, retirement, categories) comes from
a few settings you enter in the app or in YAML files.

> **Built with Claude.** This project was developed heavily with
> [Claude](https://www.anthropic.com/claude) (Anthropic's AI assistant) using Claude Code.

## Contents

- [What it does](#what-it-does)
- [How it works](#how-it-works)
- [Where to start](#where-to-start)
- [All pages](#all-pages)

## What it does

![The app header and the monthly summary strip](assets/header-strip.png)

| Section | Answers |
|---|---|
| [Monthly Planner](Monthly-Planner) | What do we spend each month, and what's left over if we change things? |
| [Explore Spending](Explore-Spending) | Where does the money actually go, month by month and merchant by merchant? |
| [College 529s](College-529s) | Will each child's 529 cover college, and what would? |
| [Retirement](Retirement) | What income will we have at each retirement age, and is it enough? |
| [Spending Over Time](Spending-Over-Time) | How do costs change as the kids leave home and after we retire? |
| [Scenarios and Sharing](Scenarios-and-Sharing) | What's the difference between plan A and plan B? |

## How it works

```
your bank / card CSVs ──┐
                         ├──► financial_plan start ──► the app in your browser (127.0.0.1)
your plan's YAML config ─┘          (local only)
```

1. You keep a **plan folder** on your computer with a `data/` folder of CSV exports and a `config/`
   folder of settings ([Plan Folder](Plan-Folder)).
2. Each CSV layout is described once as a **source** ([Data Sources](Data-Sources)).
3. **Rules** put each transaction in a **category** ([Categorizing and Rules](Categorizing-and-Rules)).
4. The app averages each category and runs the projections ([How the Numbers Work](How-the-Numbers-Work)).

Nothing is ever uploaded. See [Privacy and Safety](Privacy-and-Safety).

## Where to start

- **On a Mac and don't code?** Install the [Desktop App](Desktop-App) and choose "Try the Demo".
- **Just looking?** [Installation](Installation), then `pixi run demo` for a fictional household.
- **Setting up your own plan?** Follow the [Quick Start](Quick-Start).
- **Prefer to be guided?** [Setup with an AI Assistant](Setup-with-an-AI-Assistant).
- **Something not working?** [FAQ and Troubleshooting](FAQ-and-Troubleshooting).

## All pages

**Getting started:** [Installation](Installation) · [Quick Start](Quick-Start) ·
[Privacy and Safety](Privacy-and-Safety)

**Using the app:** [Tour of the App](Tour-of-the-App) · [Monthly Planner](Monthly-Planner) ·
[Explore Spending](Explore-Spending) · [College 529s](College-529s) · [Retirement](Retirement) ·
[Spending Over Time](Spending-Over-Time) · [Scenarios and Sharing](Scenarios-and-Sharing)

**Setting up your plan:** [Plan Folder](Plan-Folder) · [Settings Editor](Settings-Editor) ·
[Data Sources](Data-Sources) · [Categories](Categories) ·
[Categorizing and Rules](Categorizing-and-Rules) ·
[Setup with an AI Assistant](Setup-with-an-AI-Assistant)

**Reference:** [Config Reference](Config-Reference) · [How the Numbers Work](How-the-Numbers-Work) ·
[Command Line](Command-Line) · [Desktop App](Desktop-App) ·
[FAQ and Troubleshooting](FAQ-and-Troubleshooting) · [Development](Development)
