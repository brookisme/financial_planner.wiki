# Categories

Every transaction ends up in exactly one category. A category's **kind** decides how it's counted.

## Contents

- [Kinds](#kinds)
- [All the fields](#all-the-fields)
- [Credits and what they offset](#credits-and-what-they-offset)
- [Taxes](#taxes)
- [Groups and flexible spending](#groups-and-flexible-spending)
- [Kids-gone and retired changes](#kids-gone-and-retired-changes)
- [Defaults and automatic categories](#defaults-and-automatic-categories)
- [A good starting set](#a-good-starting-set)

## Kinds

| Kind | Use for | How it's counted |
|---|---|---|
| `spending` (default) | Regular monthly spending: groceries, dining, utilities… | Averaged; a row in the [planner](Budgeting). |
| `annual` | Yearly bills: property tax, income-tax payments, a yearly insurance premium | Kept out of averages; an on/off toggle under "Annual expenses". |
| `one_time` | 1-time purchases: furniture, a new appliance | Kept out of averages; an on/off toggle under "1-time purchases". |
| `emergency` | Unplanned costs: car or home repairs, a vet emergency | Kept out of averages; a toggle under "Emergency fund costs". Paid from the [emergency fund](Budgeting#savings) instead of the monthly budget (counted as spending if there is no emergency fund). |
| `credit` | Money in that offsets spending: work reimbursements, refunds, deposits | An on/off line you can subtract. |
| `ignore` | Not spending at all: paychecks, card payments, transfers between your accounts, 529 or savings transfers | Never counted (but still visible in Settings › Categorize). |

Refunds of ordinary purchases (e.g. a store return) are best left in the **spending** category of
the purchase; they reduce it.

## All the fields

![The categories table in Settings](assets/settings-categories.png)

| Field | Default | Applies to | Meaning |
|---|---|---|---|
| `name` | (required) | all | Unique name. |
| `kind` | `spending` | all | See [Kinds](#kinds). |
| `group` | `Other` | spending | Planner heading (Essentials, Flexible…). Groups appear in the order they first occur. |
| `flexible` | `false` | spending | Trimmed by "Try 10% less on flexible spending". |
| `kids_gone_pct` | `0` | spending | % change once all children have left home. |
| `retired_pct` | `0` | spending | % change after retiring (on top of kids-gone). |
| `default_on` | `false` | annual, one_time, emergency, credit | Ticked by default. |
| `in_retirement` | `false` | annual, one_time, emergency, credit | Continues after retiring. |
| `tax` | `false` | annual, one_time | Accepted for older plans; no longer used. |
| `offsets` | none | credit | The category this credit reduces (see below). |
| `label` | | costs, credit | Text for the toggle, e.g. "Set aside for property tax". |
| `note` | | costs, credit | Small print next to the toggle. |

## Credits and what they offset

Where a credit appears depends on `offsets`:

| `offsets` | Appears | Example |
|---|---|---|
| a **spending** category | Indented under it in Spending (Both) and Budgeting, with a "net" line in Budgeting | Work reimbursements under Shopping & Household |
| an **annual**, **one_time** or **emergency** category | Nested under it in Spending (Both) | Federal tax refund under Income tax |
| nothing | Below the total, as "Other credits" | Other credits (mobile deposits, cash-outs) |

```yaml
- {name: Reimbursements, kind: credit, default_on: true, offsets: Shopping & Household}
- {name: Federal tax refund, kind: credit, default_on: true, offsets: Income tax}
- {name: Other credits, kind: credit}
```

Credits stop at retirement unless `in_retirement: true`.

## Taxes

Make tax payments `annual`. Their yearly totals become the starting entries of each budget's
[annual expenses list](Budgeting#annual-expenses), and Spending shows them under "Annual, 1-time &
emergency". (`tax: true` is still accepted but no longer changes anything.)

```yaml
- {name: Income tax, kind: annual, tax: true, default_on: true}            # stops at retirement
- {name: Property tax, kind: annual, tax: true, in_retirement: true}       # continues
```

## Groups and flexible spending

`group` is just a heading; use any names. Mark discretionary categories `flexible: true` to include
them in Budgeting's "Try 10% less" button.

## Kids-gone and retired changes

Starting guesses for [Spending Over Time](Spending-Over-Time#category-changes), editable there too:

```yaml
- {name: Kids' school, kids_gone_pct: -100}
- {name: Groceries, kids_gone_pct: -35}
- {name: Travel, retired_pct: 25}
- {name: Transportation, kids_gone_pct: -15, retired_pct: -20}
```

## Defaults and automatic categories

- Money out that no rule matches goes to `default_category` (`Other`); money in goes to
  `default_credit_category` (`Other credits`, a credit).
- A category named in a rule or mapping but not listed is created automatically as regular
  spending. Add it to the list to set its kind and group.

## A good starting set

`financial_plan init` writes one: Housing, Utilities, Groceries, Kids' school, Kids' activities,
Health & Wellness, Insurance, Transportation (Essentials); Shopping & Household, Dining, Travel,
Entertainment, Subscriptions & Phone (Flexible); Other; Income tax and Property tax (annual);
Other credits; Paychecks and Transfers & payments (ignore). The demo adds Coffee, Pets, Venmo,
Cash & checks, Furniture and reimbursement examples.
