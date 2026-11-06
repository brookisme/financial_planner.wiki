# College 529s

One card per child projecting their 529 to high-school graduation and comparing it with the cost of
college. The section is hidden if the plan has no children.

## Contents

- [The card](#the-card)
- [Presets](#presets)
- [Reading the results](#reading-the-results)
- [Graduation dates](#graduation-dates)
- [Changing schools and presets](#changing-schools-and-presets)
- [Limitations](#limitations)

## The card

![A child's 529 card](assets/college-card.png)

| Control | Meaning |
|---|---|
| **Monthly contribution** | Same number as the child's 529 line in the [planner](Monthly-Planner#savings); change either. |
| **School** | School type buttons (e.g. Public in-state, Private). Picking one sets the cost. |
| **Cost per year today** | Full cost of attendance (tuition, housing, food) in today's dollars. Edit it to fine-tune. |
| **Investment return** | Expected yearly return of the 529. |
| **College cost inflation** | How fast college costs grow each year (historically faster than general inflation). |

## Presets

Tick a preset to set both sliders at once, then fine-tune. Defaults:

| Preset | Return | College cost growth |
|---|---|---|
| Pessimistic | 4% | 5% |
| Mid (starting point) | 6% | 4% |
| Optimistic | 8% | 3% |

A preset stays ticked only while both sliders match it.

## Reading the results

| Figure | Meaning |
|---|---|
| **Covered** | 529 at graduation ÷ total cost of college, with a bar (green at 100%+). |
| **529 at graduation** | Today's balance plus contributions, grown monthly at the return rate. |
| **N-year cost** | The yearly cost grown to each college year and added up. |
| **Surplus / shortfall** | The difference, in future dollars… |
| **…in today's dollars** | …and converted back at the college-cost growth rate. |
| **Monthly needed to fully fund** | The contribution that would make the shortfall zero. |

Formulas: [How the Numbers Work](How-the-Numbers-Work#college-529s).

## Graduation dates

Each card shows when the child finishes high school. It's the `hs_graduation` month you set, or, if
empty, June of the year they reach the graduation age (18 by default). Contributions stop then, and
[Spending Over Time](Spending-Over-Time) counts the child as "out" from then.

## Changing schools and presets

The school types, their costs, the presets, the graduation age and the number of college years are
all in [Settings › Assumptions](Settings-Editor#assumptions) (or `assumptions.college` in the
[config](Config-Reference#assumptionscollege)).

## Limitations

- Costs are full cost of attendance with no financial aid or scholarships.
- The comparison uses the balance on graduation day and ignores growth while the money is spent
  during college.
- Some schools lock tuition per entering class, so real costs may come in a little lower.
