# Writing the spec

The spec is one project doc. It is what the person approves, what the tasks are
cut from, and what a colleague reads to learn what the app does. Keep it to what
will be built in this version.

## From brief to requirements

1. Read every source page to its end. List what each one asks for.
2. Turn each ask into one requirement that someone could check by using the app.
   "Customers can see today's menu with prices" can be checked. "A great menu
   experience" cannot: ask, or state the plainest reading as an assumption.
3. Number them `R1`, `R2` and so on, and name the page each came from. The
   numbers are how tasks and the final summary refer back.
4. Where the brief is silent and the app cannot work without an answer (who can
   sign in, what happens to a cancelled order), decide the simplest thing and
   write it under Assumptions.
5. Where two pages disagree, do not choose. Put both under Open questions and
   ask.
6. Leave out anything nobody asked for. An admin panel, analytics or a mobile
   app that the brief does not mention is not in scope.

Smallest version that satisfies the brief: one kind of user unless more are
named, one language, no payments unless asked.

## The template

Workspace Docs show headings, paragraphs, lists, check lists, quotes and code
blocks. They do not show tables, so the template uses lists. A link to another
doc works only on a line of its own.

```markdown
# <Product> spec

Version 0.1 for <client>, written <date>. Sources:

[<source page title>](page:<id>)

[<second source page title>](page:<id>)

## Summary

Two or three sentences: who it is for and what they can do with it.

## Users

- **Customer**: orders from the menu on a phone.
- **Staff**: sees new orders and marks them ready.

## Requirements

- **R1** Customers can see today's menu with prices. (Brief)
- **R2** Customers can place an order with their name and phone number. (Brief)
- **R3** Staff can mark an order ready. (Call notes, 12 May)

## Out of scope for this version

- Online payment
- Customer accounts

## Screens

- `/` Menu: every item with its price, and an Add button on each.
- `/order` Order: the chosen items, a name and phone field, and Place order.

## Data

- **orders**: one row per order. id, customer_name, phone, status, created_at.
- **order_items**: one row per item in an order. order_id, item_id, quantity.

## API

- `GET /api/menu` lists today's items. (R1)
- `POST /api/orders` saves an order and returns its number. (R2)

## How it runs

Services on Infrasutra, stage dev: `shop-web` (public, serves the frontend and
forwards `/api/`), `shop-api` (private), `shop-db` (PostgreSQL with a volume).
Stack: Vite and React, Node, PostgreSQL, because the brief names none.

## How we will know it works

One check per requirement, written so someone can do it by hand.

- **R1** Open `/`, see at least one item with a price.
- **R2** Place an order, get a number, and find it in the staff list.

## Assumptions

Each one is a decision made for the client because the brief did not say.

- **A1** Orders need no sign-in. Nothing in the brief mentions accounts.

## Open questions

- **Q1** The brief says cash only, the call notes mention eSewa. Which one?

## Decisions

Added during the build, newest last, each with its date.
```

## Asking for approval

Send the link and three things: how many requirements, the assumptions that
matter most, and the open questions. Say what you will do if they just answer
"go": build with the assumptions as written and leave the open questions out
of scope.

## After approval

The requirements table is fixed for this version. A change the person asks for
mid-build is a new requirement with the next number, a line under Decisions, and
a task. Do not silently rewrite a requirement that tasks already point at.
