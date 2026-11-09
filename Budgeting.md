# Monthly Planner

Every spending category at its monthly average, ready to edit. Change a number and the summary strip
updates immediately.

## Contents

- [The category table](#the-category-table)
- [Credits and reimbursements](#credits-and-reimbursements)
- [Income](#income)
- [Savings](#savings)
- [Annual, 1-time and emergency costs](#annual-1-time-and-emergency-costs)
- [Buttons](#buttons)
- [Tips](#tips)

## The category table

![The monthly planner](assets/planner.png)

| Column | Meaning |
|---|---|
| **Category** | Click the name to open it in [Explore Spending](Explore-Spending). |
| **N-mo avg** | Average per month over the data window (usually 12 months). |
| **Low – high month** | The cheapest and most expensive month. |
| **Planned / mo** | Your number. Starts at the average; type to change it. |
| **Change** | Planned minus average. Green = less, red = more. |

Categories are grouped under headings (e.g. Essentials, Flexible) set by each category's `group`
([Categories](Categories)). Within a group they're sorted by size. **Total regular spending** is at
the bottom.

Only **regular** categories appear here. Annual, 1-time and emergency costs, credits and ignored categories are handled
below or not at all ([Categories](Categories#kinds)).

## Credits and reimbursements

Money coming in that offsets spending (work reimbursements, refunds) is a **credit** category. Each
has a checkbox: ticked means "subtract it from spending".

- A credit that **offsets** a spending category (e.g. reimbursements for Shopping & Household)
  appears as an indented line under that category, followed by a **net** line.
- A credit with no `offsets` appears **below the total**, followed by **Net spending**.
- A credit that offsets a **one-time** category (e.g. a federal refund against income tax) appears
  under that toggle instead (see below).

Credits are amounts you can edit too. Whether each one is on by default comes from `default_on`.

## Income

One row per partner (with the note you gave, e.g. "pay stub") plus **Other income**. Starts at the
take-home pay in [Settings › Household](Settings-Editor#household).

## Savings

One row per:
- child's **529** contribution (also editable on that child's [529 card](College-529s)),
- **savings account** and **emergency fund** ([Settings › Savings & income](Settings-Editor#savings--income)),
- **stocks** and **bonds** account (feeds the investment's balance in [Retirement](Retirement#investments)).

Each row has a **$/mo | % left** switch:

- **$/mo**: a fixed amount every month.
- **% left**: a share of what is left each month after spending, taxes and all the fixed amounts,
  kept between an optional **min** and **max**. The amount it works out to today is shown beside
  it. In [Spending over time](Spending-Over-Time) it is worked out again each year, so it grows
  when the kids leave home or pay goes up. Several % rows each take their share of the same
  amount.

Savings accounts and emergency funds show their balance today. With a **max balance**, the note
says the year it is reached (or that it won't be at this rate) and which investment gets the
contributions after that.

## Annual, 1-time and emergency costs

![Yearly and one-time cost toggles](assets/planner-one-time.png)

Irregular costs are kept out of the averages so they don't distort the regular budget. Each gets a
toggle showing its monthly equivalent (total over the window ÷ months), in one of three boxes:

- **Annual expenses** (`annual`): yearly bills such as income and property tax.
- **1-time purchases** (`one_time`): furniture, appliances.
- **Emergency fund costs** (`emergency`): repairs and other surprises. These are paid from the
  emergency fund, not the monthly budget. Only what the fund can't cover comes out of the month
  ([Spending over time](Spending-Over-Time) shows when). With no emergency fund they count as
  spending.

- Tick one to count it.
- **Tax** annual expenses and purchases count in the strip's **Tax set-aside**; the others count
  in **Spending**.
- A credit nested under a cost (e.g. "Subtract the federal refund") reduces it; the line
  shows the **Net** result. It's disabled while its parent is off.

## Buttons

| Button | What it does |
|---|---|
| **Reset to averages** | Planner amounts, income, savings and toggles back to their starting values. |
| **Try 10% less on flexible spending** | Sets every category marked `flexible` to 90% of its average. |

## Tips

- Planned amounts drive the long-range projections too: [Spending Over Time](Spending-Over-Time)
  and the retirement comparison start from them.
- Want to keep a version? Save it as a [scenario](Scenarios-and-Sharing).
