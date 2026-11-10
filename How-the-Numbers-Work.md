# How the Numbers Work

Every formula the app uses, in plain language with the math. The code is in
[`web/src/model.ts`](https://github.com/brookisme/financial_planner/blob/main/web/src/model.ts) (projections)
and [`src/financial_planner/summary.py`](https://github.com/brookisme/financial_planner/blob/main/src/financial_planner/summary.py)
(averages), and is covered by tests.

## Contents

- [Signs and the data window](#signs-and-the-data-window)
- [Averages](#averages)
- [The monthly budget](#the-monthly-budget)
- [Balances over time](#balances-over-time)
- [Spending: periods and vs budget](#spending-periods-and-vs-budget)
- [Compound growth](#compound-growth)
- [College 529s](#college-529s)
- [Retirement income](#retirement-income)
  - [Accounts and investments](#accounts-and-investments)
  - [Pensions](#pensions)
  - [Social Security](#social-security)
  - [Saved by retirement](#saved-by-retirement)
  - [Totals and the gap](#totals-and-the-gap)
- [Property](#property)
- [Spending over time](#spending-over-time)
- [Income over time](#income-over-time)
- [Today's dollars vs. with inflation](#todays-dollars-vs-with-inflation)

## Signs and the data window

- Internally, money **out** is positive and money **in** is negative.
- The **window** is `plan.months` calendar months (12 by default) ending at `plan.last_month`, or at
  the newest counted transaction if that isn't set. `ignore` categories don't move the window.
- **Today** is `plan.today`, or the month after the window.
- Budgeting's starting averages use the window. [Spending](Spending) can also show every month in
  your CSVs (All data, Typical year).

## Averages

For each category: **average = total over the window ÷ number of months**. Refunds inside a
spending category reduce it. Credit averages are shown as positive amounts to subtract. Annual,
1-time and emergency categories use the same formula for their "per month" amount.

## The monthly budget

```
spending   = Σ planned regular categories
           − Σ planned credits that are ticked (not nested under a cost)
           + emergency fund costs, only if there is no emergency fund
annual     = Σ the budget's annual expenses ÷ 12
free       = take-home income − spending − annual
fixed      = Σ contributions set as $/mo
base       = free − fixed
each % row = clamp(max(base, 0) × its %, min, max)
rest       = max(base − Σ % rows, 0) ÷ number of "rest" rows      (each "rest" row gets this)
left over  = base − Σ % rows − Σ rest rows
```

Fixed amounts always come off first; every % row takes its share of the same base; "rest" rows split
whatever is still left. Emergency fund costs, when empty, equal what goes into the emergency funds.

A savings account already at its max counts as investing (its contribution goes to its overflow
investment).

## Balances over time

From today, month by month, every 529, savings account, emergency fund and investment:

1. grows at its own rate (529s: the college return; savings: `return_pct`; investments: their
   return in Retirement);
2. pays that month's emergency costs from the emergency funds, in order; what they can't cover is
   taken out of the month (shown as "can't cover" in Spending over time);
3. gets its contribution, worked out as above from **that year's** income and spending (so % rows
   follow raises, children leaving and retirement);
4. a savings account with a max takes only what fits under the max; the rest goes to its overflow
   investment (or stays in the left-over when there are no investments).

529s stop at graduation; investments, and savings marked `stops_at_retirement`, stop once everyone
has retired.

## Spending: periods and vs budget

For the months in the period shown (all data, a year, a selection, or each calendar month's
average for Typical year):

```
average  = total ÷ number of months          min / max = lowest / highest month
vs budget (a category)   = (average − planned) ÷ planned
vs budget (spending)     = (Σ regular + Σ annual-kind categories − ticked planner credits)
                           vs (Σ planned regular + annual ÷ 12 − planned ticked credits)
```

1-time and emergency categories and savings transfers are left out of "vs budget": a budget has no
line for them. The daily view compares that month's total with the budget for one month. The
summary rows' over / under compares the Actuals' spending + annual expenses (over the period
selected on the chart) with the budget's. Property "Replace …" set-asides are left out of
the budget side (money put aside, not spent).

## Compound growth

Yearly rates are applied monthly with the equivalent monthly rate so a year of growth is exactly the
yearly rate:

```
i = (1 + r)^(1/12) − 1
balance after n months = P·(1+i)^n + m·((1+i)^n − 1)/i      (P = start, m = monthly addition)
```

## College 529s

For each child, with return `r`, college-cost growth `g`, `n` = months until high-school graduation,
`Y` = whole years until then, `C` = cost per year today, `N` = years of college:

```
529 at graduation = growth(P = balance today, m = monthly contribution, n, r)
cost of college   = Σ_{j=0..N−1} C·(1+g)^(Y+j)
covered           = 529 at graduation ÷ cost of college
surplus/shortfall = 529 at graduation − cost of college
…in today's $     = surplus/shortfall ÷ (1+g)^(n/12)
monthly needed    = (cost − balance·(1+i)^n)·i ÷ ((1+i)^n − 1)       (0 if already covered)
```

## Retirement income

All in today's dollars. Let `a` be the primary partner's retirement age, `r` the return, `f`
inflation, `w` an account's yearly withdrawal rate (its own, or the default). Each other partner retires at their own age if one is
set, otherwise in the same year as the primary partner (their age today plus `a − primary age
today`). For each partner, `yrs = their retirement age − their age today`; for investments, `yrs`
is the time until the last partner retires.

### Accounts and investments

```
balance at retirement = growth(balance today, monthly addition, round(yrs·12), rate)
monthly income        = balance at retirement ÷ (1+f)^yrs × w ÷ 12
```

Retirement accounts use the general return `r`. Investments and the savings account (not the
emergency fund) take their balance at retirement from the
[month-by-month balances](#balances-over-time) (their own return or interest, budget contributions
and any overflow from full savings accounts). With fixed contributions this equals the growth
formula above.

### Saved by retirement

```
put in by retirement  = Σ (balance today + every contribution until retirement)
total at retirement   = Σ balance at retirement
…in today's $         = Σ balance at retirement ÷ (1+f)^yrs
```

over the retirement accounts, investments and savings account.

### Pensions

From the estimates (age → monthly):

```
before the first age        → 0
between two ages            → straight-line interpolation
after the last age L        → flat, or, with years of service S today:
                              estimate(L) × (S + age − age today) ÷ (S + L − age today)
grows_with_raises           → × (1 + raise)^max(0, age − age today − 1.5)
```

The 1.5 years reflects pensions based on the highest three-year average pay. A flat `monthly`
pension is paid as is.

### Social Security

```
claim age = claim_age set ? min(70, max(claim_age, age at retirement))
                          : max(62, age at retirement)
benefit   = amount at 67 × factor(round(claim age))
factor    = 62: 70% · 63: 75% · 64: 80% · 65: 86.67% · 66: 93.33% · 67: 100% · 68: 108% · 69: 116% · 70: 124%
starts    = the year the partner reaches the claim age
```

A benefit that starts after retiring isn't in "income at retirement", but is in "once all Social
Security starts".

### Totals and the gap

```
after tax                     = (pensions + accounts + investments + savings + Social Security started) × (1 − tax rate)
once all Social Security starts = the same with every benefit included
gap / surplus                 = after-tax income − projected spending in the first retired year
```

A partner's first full retired year is `today's year − their age today + 1 + their retirement age`
(for "same year" partners, the primary partner's year). The household's retired year, when
spending switches to retirement, is the **latest** of these; the breakdown and the gap are for that
year.

Year by year (Spending Over Time), each partner's pay stops in their own first retired year and
their pensions, accounts and (once claimed) Social Security start; investments, the savings account
and "other income" switch over when everyone has retired.

## Property

Values are in dollars of each year; `t` is years from today.

```
loan: r = rate ÷ 12, P = payment, B = balance today
  months to pay off  = ⌈ −ln(1 − r·B ÷ P) ÷ ln(1 + r) ⌉        (B ÷ P at 0%)
  owed after m months = B·(1 + r)^m − P·((1 + r)^m − 1) ÷ r
  interest still to pay = all remaining payments − B
value, no lifetime:  value × (1 + change)^t
value, lifetime:     value × (end value ÷ value)^(t ÷ years left)   (straight line to 0 if the
                     end value is 0), then each replacement starts at its cost:
                     today's price × (1 + inflation)^t, or the actual price given (later ones
                     grow by inflation from there)
equity = value − owed
replacement set-aside (an annual expense) = (cost in today's dollars − end value) ÷ lifetime,
                     per year (an actual price is divided by (1 + inflation)^years left)
```

A loan with a category: in the payoff year that category drops by the payment × the share of the
year after the payoff, and by the whole payment after that (in Spending over time and Retirement's
projected spending). Rent counts as take-home income before retiring and as retirement income
(taxed at the retirement rate) after.

## Spending over time

For calendar year `y` (using mid-year, `y + 0.5`):

```
children home  = children whose graduation (year + month/12) is later than y + 0.5
share gone     = (all children − children home) ÷ all children      (0 with no children)
category       = max(0, planned − loan payments already paid off) × max(0, 1 + share gone × kids-gone %)
                 × max(0, 1 + retired %)          (once retired)
living         = Σ categories − ticked credits (only those marked in_retirement once retired)
spending       = living + annual expenses + health insurance (once retired)
                 + emergency costs the emergency funds can't cover
savings        = that year's contributions from the month-by-month balances (529s for children
                 still home, savings unless stopped by retirement, investments until retirement)
```

## Income over time

```
before retirement: Σ take-home × (1 + raise)^(y − today's year) + other income + rent
after retirement:  retirement income after tax, adding each Social Security benefit from its start year
```

## Today's dollars vs. with inflation

The yearly view can show amounts "with inflation": each year's figure × `(1 + inflation)^(y − today's year)`.
Everything else on the page is in today's dollars.
