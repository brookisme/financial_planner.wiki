# Spending Over Time

How monthly spending changes year by year as children leave home and after you retire, against
income each year.

## Contents

- [The yearly chart](#the-yearly-chart)
- [Today's dollars or with inflation](#todays-dollars-or-with-inflation)
- [The stages table](#the-stages-table)
- [Category changes](#category-changes)
- [Retirement costs](#retirement-costs)
- [What's built in](#whats-built-in)

## The yearly chart

![Monthly money in and out, by year](assets/future-chart.png)

35 years starting this year. Each year shows:

- **Blue bar**: spending (living costs, annual expenses, retiree health insurance).
- **Green bar** on top: savings and investing.
- **Dark line**: take-home income (pay, then retirement income after tax).
- **Dashed markers**: when each child finishes high school and when you retire.

Hover a year for the breakdown, everyone's ages and what's left over.

## Today's dollars or with inflation

- **Today's dollars** (default): adjusted for inflation so years compare directly.
- **With inflation**: the actual amounts in each year's money, at the inflation rate set in
  [Retirement assumptions](Retirement#assumptions).

## The stages table

![The life-stages table](assets/future-stages.png)

One row per life stage: today, each child out of the house (the year after graduating), retired,
and "all Social Security started" if that's later. Columns: year, ages, living costs, annual expenses,
health insurance, savings, total out, income and what's left over.

## Savings balances

The balance of every 529, savings account, emergency fund and investment at the start of each
stage (529s until college starts), and the year each savings account with a max reaches it. See
[How the numbers work](How-the-Numbers-Work#balances-over-time).

## Category changes

![Kids-gone and retired changes by category](assets/future-categories.png)

Every regular category with two editable percentages:

| Column | Meaning |
|---|---|
| **Kids gone** | Change once **all** children have left home. While some are still home, a proportional share applies (half the change when one of two has left). |
| **Retired** | Change after retiring, applied **on top of** the kids-gone change. |
| **In retirement** | The resulting monthly amount in your first year of retirement. |

The starting values come from each category's `kids_gone_pct` and `retired_pct`
([Categories](Categories)). Typical ideas: kids' school −100%, groceries −35%, travel +25% in
retirement, transportation −20%. **Reset these guesses** returns to the starting values.

## Retirement costs

| Setting | Meaning |
|---|---|
| **Health insurance after retiring** | Monthly premium once employer coverage ends. Added from retirement on. |
| **Income tax rate in retirement** | One overall rate applied to retirement income (10–15% is a common rough figure). |

## What's built in

- Each child's 529 contribution stops at their high-school graduation.
- Savings accounts marked `stops_at_retirement`, investment contributions, and credits **not** marked
  `in_retirement` stop when you retire.
- Contributions set as "% left" or "rest" are worked out again each year from that year's left-over.
- Emergency costs come out of the emergency fund; the tooltip shows any part it can't cover, which
  counts as spending that year.
- The budget's annual expenses continue in retirement.
- Income before retirement is today's take-home pay, keeping pace with inflation plus each
  partner's yearly raise.

Formulas: [How the Numbers Work](How-the-Numbers-Work#spending-over-time).
