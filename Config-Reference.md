# Config Reference

Every section and field of a plan's config. All amounts are **per month** unless noted. Fields with
a default can be left out. Unknown fields are reported as errors. See [Plan Folder](Plan-Folder)
for how the files are organized.

## Contents

- [Sections at a glance](#sections-at-a-glance)
- [plan](#plan)
- [household.partners](#householdpartners)
  - [social_security](#social_security)
  - [pensions](#pensions)
  - [accounts](#accounts)
- [household.children](#householdchildren)
- [other_income_monthly](#other_income_monthly)
- [savings](#savings)
- [investments](#investments)
- [properties](#properties)
- [assumptions.retirement](#assumptionsretirement)
- [assumptions.college](#assumptionscollege)
- [sources](#sources)
- [categories](#categories)
- [rules](#rules)
- [default_category and default_credit_category](#default_category-and-default_credit_category)
- [Complete example](#complete-example)

## Sections at a glance

| Section | Usually in | What |
|---|---|---|
| `plan` | config.yaml | Titles and time window |
| `household` | config.yaml | Partners and children |
| `other_income_monthly` | config.yaml | Other take-home income |
| `savings` | config.yaml | Savings accounts and emergency funds |
| `investments` | config.yaml | Stock and bond accounts |
| `properties` | config.yaml | Homes, cars, rentals and their loans |
| `assumptions` | config.yaml | Retirement and college assumptions |
| `sources` | sources.yaml | CSV layouts |
| `categories` | categories.yaml | Categories |
| `rules` | rules.yaml | Categorization rules |
| `default_category`, `default_credit_category` | config.yaml | Fallback categories |

## plan

| Field | Default | Meaning |
|---|---|---|
| `title` | `Household Budget` | Page title. |
| `subtitle` | generated | Line under the title. Empty: generated from your data, e.g. "Built from Visa card and Checking (1,204 transactions, Jan 25 – Dec 25). Take-home pay: Partner A (pay stub)." |
| `months` | `12` | Average over N months of transactions (1–120). |
| `last_month` | month of the newest transaction | Last month of the averaging window, `YYYY-MM`. Set it to leave out a partial month at the end of an export. |
| `today` | month after the window | The plan's "now", `YYYY-MM`. Drives ages, graduation timing and projections. |
| `currency_symbol` | `$` | Shown before amounts. |

## household.partners

One or more. The **first** is the primary partner: the big retirement slider and chart follow their
age. Others retire in the same calendar year unless they have their own `retirement_age`.

| Field | Default | Meaning |
|---|---|---|
| `name` | (required) | Display name. Prefer generic (Partner A). |
| `id` | slug of name | Stable key used by saved state; set it if you'll rename people. |
| `age` | (required) | Age today. |
| `take_home_monthly` | `0` | Net pay per month. |
| `take_home_note` | `''` | Shown next to the income input in Budgeting. |
| `raise_pct` | `0` | Yearly raise above inflation, until retirement. |
| `social_security` | | See below. |
| `retirement_age` | none | Starting retirement age (40–80). First partner: empty uses `default_age`. Others: empty = same year as the first partner. |
| `pensions` | `[]` | See below. |
| `accounts` | `[]` | See below. |

### social_security

| Field | Default | Meaning |
|---|---|---|
| `at_67` | `0` | Monthly benefit at full retirement age, today's dollars. |
| `claim_age` | none | 62–70. Empty = claim when retiring, not before 62. |

### pensions

| Field | Default | Meaning |
|---|---|---|
| `name` | `Pension` | Label. |
| `estimates` | `{}` | Monthly benefit by retirement age, e.g. `{55: 900, 60: 2800, 65: 5800}`. |
| `monthly` | none | A flat monthly amount instead of estimates. |
| `service_years_now` | none | Years of service today; after the last estimate age the benefit grows in proportion to service. Without it, it stays flat. |
| `grows_with_raises` | `true` | Scale with the partner's real raises (final-pay formulas). |

### accounts

Plus the [contribution fields](#contributions). Contributions stop when that partner retires, and
are set per budget in [Budgeting › Savings](Budgeting#savings).

| Field | Default | Meaning |
|---|---|---|
| `name` | `Retirement account` | Label. |
| `balance` | `0` | Balance today. |
| `pre_tax` | `true` | Contributions come out of pay before take-home (a 401k / 403b): a fixed `monthly` doesn't change what's left over each month. With `left_pct` or `rest` it takes its share of the left-over like any other line. `false` (a Roth IRA from take-home): a savings line like the others, counted in the left-over. |
| `employer_monthly` | `0` | What the employer adds each month (a match), on top. |

```yaml
household:
  partners:
    - name: Partner A
      age: 46
      take_home_monthly: 7200
      take_home_note: pay stub
      social_security: {at_67: 3100}
      pensions:
        - {name: Pension, estimates: {55: 800, 60: 1900, 65: 3400}, service_years_now: 9}
      accounts:
        - {name: Old 401(k), balance: 148000}
        - {name: Roth IRA, balance: 12000, pre_tax: false, monthly: 250}
    - name: Partner B
      age: 44
      take_home_monthly: 4100
      social_security: {at_67: 2400, claim_age: 67}
      accounts:
        - {name: 403(b), balance: 61000, monthly: 600}
```

## household.children

| Field | Default | Meaning |
|---|---|---|
| `name` | `Child 1`, `Child 2`… | By position when empty. Prefer generic names. |
| `id` | slug of name | Stable key. |
| `age` | (required) | Age today. |
| `hs_graduation` | estimated | High-school graduation `YYYY-MM`. If empty: June of the year they reach `graduation_age` (counting from `plan.today`). |
| `college_529` | `{balance: 0, monthly: 0}` | `balance` today plus the [contribution fields](#contributions). Contributions stop at graduation. |
| `school` | `public` | A key in `assumptions.college.schools`. |
| `note` | `''` | Extra text on the 529 card. |

```yaml
  children:
    - {age: 12, college_529: {balance: 38500, monthly: 500}, school: public}       # "Child 1"
    - {name: Casey, age: 7, college_529: {balance: 12400, left_pct: 10, max_monthly: 600}}
```

## other_income_monthly

A number (default `0`): other take-home income per month.

## contributions

Every 529, savings account and investment uses the same contribution fields:

| Field | Default | Meaning |
|---|---|---|
| `monthly` | `0` | A fixed amount per month (used when `left_pct` is empty). |
| `left_pct` | none | Instead of a fixed amount: this % of what is left each month after spending, annual expenses and every fixed contribution. Each % line takes its share of the same amount. |
| `min_monthly` | none | With `left_pct`: put in at least this much, even when nothing is left. |
| `max_monthly` | none | With `left_pct`: put in at most this much. |
| `rest` | `false` | Instead: an even share of whatever is left after the fixed and `left_pct` contributions (split between every contribution with `rest: true`). Not with `left_pct`. |

## savings

Savings accounts and emergency funds, plus the [contribution fields](#contributions).

| Field | Default | Meaning |
|---|---|---|
| `name` | (required) | Label in Budgeting. |
| `id` | slug of name | Stable key. |
| `type` | `savings` | `savings` or `emergency`. Costs in `emergency` categories are paid from emergency funds. |
| `balance` | `0` | Balance today. |
| `max_balance` | none | Once the balance reaches it, contributions go to `overflow_to` instead. |
| `overflow_to` | the first investment | Investment `id` that gets contributions past the max. |
| `return_pct` | `0` | Yearly interest. |
| `stops_at_retirement` | `true` | Stop contributions at retirement. |

## investments

Stock and bond accounts, plus the [contribution fields](#contributions). Contributions stop at
retirement.

| Field | Default | Meaning |
|---|---|---|
| `name` | `Investments` | Label. |
| `id` | slug of name | Stable key. |
| `type` | `stocks` | `stocks` or `bonds`. |
| `balance` | `0` | Balance today. |
| `return_pct` | `0` | Its own yearly return; 0 = off until you choose one. |

```yaml
savings:
  - {name: Savings account, balance: 6000, monthly: 300}
  - {name: Emergency fund, type: emergency, balance: 9000, max_balance: 20000, overflow_to: bonds,
     left_pct: 20, min_monthly: 200, max_monthly: 1000}
investments:
  - {name: Stocks, id: stocks, balance: 22000, return_pct: 6, monthly: 300}
  - {name: Bonds, id: bonds, type: bonds, balance: 8000, return_pct: 4}
```

## properties

Homes, cars, rentals and other things you own. See [Property](Property).

| Field | Default | Meaning |
|---|---|---|
| `name` | (required) | Label. |
| `id` | slug of name | Stable key. |
| `type` | `home` | `home`, `car`, `rental` or `other`. |
| `value` | `0` | What it's worth today. |
| `change_pct` | `0` | Yearly change in value (3 for a home; negative loses value). Not used with `life_years`. |
| `loan` | none | `balance`, `rate_pct` (yearly), `payment_monthly` and an optional `category`: the spending or annual category the payment is in. From the payoff the projections drop the payment from it. The payment must be more than the monthly interest. |
| `life_years` | none | Lifetime in years (a car). Its value goes down to `end_value` over the years it has left. |
| `age_years` | `0` | How old it is today; less than `life_years`. |
| `end_value` | `0` | What it's worth at the end of its life. |
| `replace` | `true` | Replace it at the end of its life: Budgeting gets a "Replace …" annual expense of (`replace_cost` − `end_value`) ÷ `life_years` a year. |
| `replace_cost` | `value` | What a replacement costs. |
| `replace_in_todays_dollars` | `true` | `replace_cost` is today's price and grows with inflation until it's bought. `false`: it's the actual price you expect to pay then (later replacements grow from there). |
| `rent_monthly` | `0` | Rent per month after its costs (a rental). Income, before and after retiring. |

```yaml
properties:
  - name: Home
    value: 540000
    change_pct: 3
    loan: {balance: 286000, rate_pct: 3.25, payment_monthly: 2650, category: Housing}
  - {name: Minivan, type: car, value: 21000, life_years: 12, age_years: 5, end_value: 4000,
     replace_cost: 42000}
  - {name: Rental, type: rental, value: 300000, rent_monthly: 1200}
```

## assumptions.retirement

| Field | Default | Meaning |
|---|---|---|
| `return_pct` | `5.5` | Yearly investment return. |
| `inflation_pct` | `3` | Yearly inflation. |
| `withdrawal_pct` | `4` | Yearly withdrawal rate in retirement. |
| `tax_pct` | `12` | Overall income tax rate in retirement. |
| `health_insurance_monthly` | `0` | Health insurance after retiring. |
| `default_age` | `65` | Starting retirement age of the primary partner (40–80), unless they set `retirement_age`. |
| `presets` | see below | Named return / inflation pairs. |

Default presets:

```yaml
presets:
  pessimistic: {name: Pessimistic, return_pct: 4.5, inflation_pct: 3.5}
  mid: {name: Mid, return_pct: 5.5, inflation_pct: 3}
  optimistic: {name: Optimistic, return_pct: 7, inflation_pct: 2.5}
```

## assumptions.college

| Field | Default | Meaning |
|---|---|---|
| `schools` | see below | School types and yearly cost of attendance today. |
| `presets` | see below | Return / college-cost-growth pairs. |
| `default_preset` | `mid` | Preset each child starts on. |
| `graduation_age` | `18` | Used when `hs_graduation` is empty. |
| `years` | `4` | Years of college (1–8). |

```yaml
schools:
  public: {name: Public in-state, cost: 30000}
  flagship: {name: Flagship in-state, cost: 45000}
  private: {name: Private, cost: 65000}
presets:
  pessimistic: {name: Pessimistic, return_pct: 4, inflation_pct: 5}
  mid: {name: Mid, return_pct: 6, inflation_pct: 4}
  optimistic: {name: Optimistic, return_pct: 8, inflation_pct: 3}
```

For college presets, `inflation_pct` means college-cost growth.

## sources

| Field | Default | Meaning |
|---|---|---|
| `name` | (required) | Label. |
| `kind` | `csv` | `csv` (a bank or card export) or `amazon` (an Amazon data export, see [Amazon orders](Data-Sources#amazon-orders)). |
| `files` | (required) | File name(s) or glob(s), relative to the plan folder. String or list. For `amazon`: the export folder(s), e.g. `data/amazon`. |
| `cards` | `[]` | `amazon` only: card endings whose statements are in the plan; orders on other cards are left out. Empty: every card. |
| `date.column` | (required for `csv`) | Date column. |
| `date.format` | detected | `strptime` format, e.g. `'%m/%d/%Y'`. |
| `description` | (required for `csv`) | Column or list of columns (joined with a space). |
| `amount.column` | | A single signed amount column… |
| `amount.outflow` | `negative` | …where money out is `negative` or `positive`. |
| `amount.debit` / `amount.credit` | | …or separate money-out / money-in columns. |
| `category_column` | none | The bank's own category column. |
| `category_map` | `{}` | Bank category → plan category, used when no rule matches. |
| `skip_rows` | `0` | Lines before the header row. |
| `encoding` | `utf-8-sig` | File encoding. |
| `delimiter` | `,` | Field separator. |

Details and examples: [Data Sources](Data-Sources).

## categories

| Field | Default | Meaning |
|---|---|---|
| `name` | (required) | Unique. |
| `kind` | `spending` | `spending`, `annual`, `one_time`, `emergency`, `credit` or `ignore`. |
| `group` | `Other` | Heading in Spending and Budgeting. |
| `flexible` | `false` | Trimmed by "Try 10% less". |
| `kids_gone_pct` | `0` | % change once all children are out. |
| `retired_pct` | `0` | % change after retiring. |
| `default_on` | `false` | Credit only: ticked (subtracted) by default. |
| `in_retirement` | `false` | Credit only: continues after retiring. |
| `offsets` | none | Credit only: a spending or cost category it reduces. |
| `label` | none | Credit only: text shown for it. |
| `note` | none | Credit only: small print. |

Details: [Categories](Categories).

## rules

Exactly one of:

| Field | Meaning |
|---|---|
| `row` | A transaction id: "this transaction is X". |
| `equals` | Field equals the text. |
| `contains` | Field contains the text. |
| `matches` | Field matches the regular expression. |
| `similar_to` | Field is similar to the text. |

Plus:

| Field | Default | Meaning |
|---|---|---|
| `category` | (required) | Category to assign. |
| `field` | `description` | `description`, `category`, `source`, `date`, `amount`, any CSV column, or `*`. |
| `threshold` | `0.85` | For `similar_to` (0–1). |
| `case_sensitive` | `false` | |
| `source` | none | Only rows from this source. |
| `direction` | none | `debit` (money out) or `credit` (money in). |
| `min_amount` / `max_amount` | none | Absolute amount limits. |
| `note` | none | Free text. |

Details: [Categorizing and Rules](Categorizing-and-Rules).

## default_category and default_credit_category

| Field | Default | Meaning |
|---|---|---|
| `default_category` | `Other` | Category for money out that nothing matched. |
| `default_credit_category` | `Other credits` | Category for money in that nothing matched (a credit). |

## Complete example

The demo plan in the repository is a complete, working example:
[examples/demo/config](https://github.com/brookisme/financial_planner/tree/main/examples/demo/config).
