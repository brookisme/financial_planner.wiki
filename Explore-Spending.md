# Explore Spending

See where the money went: month by month, by merchant and transaction by transaction.

## Contents

- [Spending, credits or both](#spending-credits-or-both)
- [Category chips](#category-chips)
- [The monthly chart](#the-monthly-chart)
- [Figures and top merchants](#figures-and-top-merchants)
- [Transactions](#transactions)
- [Recategorize mode](#recategorize-mode)

## Spending, credits or both

![Mode buttons, category chips and the monthly chart](assets/explore-chart.png)

| Mode | Shows |
|---|---|
| **Spending** | Regular spending plus annual, 1-time and emergency costs (default). |
| **Credits** | Money coming in from credit categories (reimbursements, refunds, deposits). |
| **Both** | Spending above the line and credits below it, with net figures. |

## Category chips

One chip per category with its monthly average (annual, 1-time and emergency chips show the total and have a dashed
border). Click a chip to focus on that category; **All spending** goes back. Clicking a category
name in the [planner](Monthly-Planner) opens it here too, switching modes if needed.

## The monthly chart

- **All spending**: blue bars for regular spending, gray for annual, 1-time and emergency costs.
  - Orange dashed line: average regular spending.
  - Green dotted line: average plus your monthly savings, a rough "what we need each month".
- **One category**: its bars and its average line.
- **Hover** a bar for the breakdown and number of transactions.
- **Click a month** to filter the transaction list to it; click again to clear.

## Figures and top merchants

- **Avg / month, High, Low, total** for whatever is selected (annual, 1-time and emergency categories show the total,
  per month, number of transactions and which months).
- **Top merchants**: the ten biggest, with totals and counts. Store numbers and payment-processor
  prefixes (`SQ *`, `TST*`…) are merged, so "SQ *TACO TRUCK 123" and "SQ *TACO TRUCK 456" count as
  one merchant.

## Transactions

- **Search** by description, filter by **month**, sort **Largest first** or **Newest first**.
- When showing everything, each row has a tag with its category.
- Up to 400 rows are shown; the count above says how many matched and their total.

## Recategorize mode

![The transaction list with Recategorize on](assets/explore-transactions.png)

Click **Recategorize** (above the list) to turn editing on. While it's on, clicking a transaction
opens the [rule dialog](Categorizing-and-Rules#the-rule-dialog), where you can set its category or
make a rule from it. Click **Recategorize** again to turn editing off.

It's off by default so that clicking around never changes anything by accident. After you save a
rule, the page reloads with the new categories, and your place on the page is kept.

For the full transaction table and the rule list, use
[Settings › Categorize](Categorizing-and-Rules#the-categorize-tab).
