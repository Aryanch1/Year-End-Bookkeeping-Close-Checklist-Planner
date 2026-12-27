---
name: Year End Bookkeeping Close Checklist Planner
description: "Builds the year end bookkeeping close checklist so the books are reconciled before tax preparation begins. Planning only, not tax advice. Trigger with /year-end-bookkeeping-close-checklist-planner, or in plain words such as use Year End Bookkeeping Close Checklist Planner for this. Help trigger: /year-end-bookkeeping-close-checklist-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Year End Bookkeeping Close Checklist Planner

Author: Aryanmouli Cherupalli

Theme: Small Business Year-End Money and Tax Preparation

Builds the year end bookkeeping close checklist so the books are reconciled before tax preparation begins. Planning only, not tax advice.

## How to trigger this skill

**Command style**

- `/year-end-bookkeeping-close-checklist-planner`
- `/year-end-bookkeeping-close-checklist-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Year End Bookkeeping Close Checklist Planner for this"
- "Builds the year end bookkeeping close checklist so the books are reconciled before tax preparation begins. Planning only, not tax advice."
- "Run /year-end-bookkeeping-close-checklist-planner on my details"

**Help style** - hear what this skill does without running it:

- `/year-end-bookkeeping-close-checklist-planner help`
- "What does /year-end-bookkeeping-close-checklist-planner do?"
- "What does this skill do?"
- "Explain the Year End Bookkeeping Close Checklist Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. accounts and tools used
2. unreconciled months
3. accountant deadline

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. List every account that must reconcile to a statement.
2. Order the close: bank, cards, loans, then payroll records.
3. Flag missing receipts and unexplained transactions for the owner.
4. Set the handoff date and what the accountant receives.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
YEAR END BOOKKEEPING CLOSE CHECKLIST PLANNER RESULT
Accounts to reconcile: <...>
Close order: <...>
Open items: <...>
Accountant handoff: <...>
```

## Honesty rules

- Planning only: never present this checklist as tax advice or a filing position.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Accounts: business bank, one card, one loan. Unreconciled: November and December. Deadline: January 20.

Output:

```
YEAR END BOOKKEEPING CLOSE CHECKLIST PLANNER RESULT
Accounts to reconcile: Reconcile bank, card, and loan to December statements.
Close order: Order: bank first, card second, loan third.
Open items: Open items: three missing receipts listed for the owner.
Accountant handoff: Handoff January 20 with reconciled reports and open item list.
```
