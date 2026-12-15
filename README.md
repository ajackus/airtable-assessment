# Airtable Developer Take-Home Assignment

**Ajackus** | Issued 15 December 2026

## About this assignment

You will turn a messy spreadsheet export into a working Airtable system for a fictional client. Plan for **6 to 8 hours** of focused work. Submit within **3 calendar days** of receiving this brief.

This is the same kind of work our Airtable team does for real clients every week: take what the business runs on today (usually Excel), design a clean data model, and add the logic, interfaces and automations that remove manual work.

We care most about:

- **How you model data.** Clean tables and relationships matter more than visual polish.
- **Whether it works.** Formulas give correct numbers, and automations fire and have been tested.
- **How you think.** Your README should explain why you built it this way, not only what you built.

Experience on other no-code or low-code platforms (Make, Zapier, Softr, Glide, Bubble, SmartSuite, Notion and similar) is welcome. Use it where it helps, but the core build must be in Airtable.

## Repository contents

| Path | What it is |
| --- | --- |
| `README.md` | This brief |
| `data/kestrel_orders_export.csv` | The starter data you will import and clean |

## The scenario

Kestrel Marine & Industrial Supplies (a fictional company) sells welding consumables, safety gear, marine paints, bearings, valves and hoses to offshore and port companies on India's west and south coasts.

Today the whole business runs on one shared Excel sheet. Four sales reps type orders into it, the warehouse updates stock in it, and accounts chases payments from it. The founder says:

> "Every month-end we spend two days fixing the sheet. The same customer is spelt five ways, nobody knows real stock levels, big orders go out without my approval, and I only find out we are out of antifouling paint when a vessel is waiting at the jetty. I want this in Airtable: one clean system, a simple screen for my sales team, and a dashboard for me."

The users are:

| User | What they need |
| --- | --- |
| Sales rep (4 people) | Create orders quickly and see only their own customers and orders |
| Founder / manager | Approve large orders, see revenue, overdue payments and low stock at a glance |
| Warehouse | See what to dispatch and keep stock accurate |
| Accounts | Track what is unpaid or overdue |

## Starter data

The file [`data/kestrel_orders_export.csv`](data/kestrel_orders_export.csv) has **141 rows and 19 columns** covering about two months of orders. It is a raw export of the client's sheet, and it is messy on purpose.

Columns: Order No, Order Date, Customer, Contact Person, Contact Email, City, Sales Rep, Product, Qty, Unit Price, GST %, Supplier, Supplier Lead Time (days), Stock On Hand, Reorder Level, Order Status, Payment Status, Payment Due, Notes.

Expect the problems real client data has: inconsistent spellings and formats, values packed into one cell, missing values, duplicates and contradictions. Finding and fixing these is part of the assignment. List every problem you found, and how you handled it, in your README.

Where the data is ambiguous, make a sensible assumption, write it down, and move on. We do not answer questions about the data, because judging ambiguous data is one of the skills we are testing.

## Tasks

Complete all core tasks. Bonus tasks are optional and only add points: a strong core build with no bonus beats a weak core build with every bonus.

### Core tasks (required)

1. **Design the data model.** Turn the flat sheet into properly linked tables. At minimum, cover customers, products, suppliers, sales reps, orders, the individual lines of each order, and stock movements. Each fact should live in one place only. Use the right field type for every field (currency, date, email, single select, linked record and so on).

2. **Import and clean the data.** Load all of the starter data into your model. Merge duplicate customers, suppliers and reps; split packed cells into proper order lines; standardise dates, prices, quantities and statuses; remove duplicate rows. Every real order and order line in the file must end up in your base.

3. **Build the business logic.** Use formulas, lookups and rollups (not typed-in numbers) for:
   - line total, GST amount and line total including GST
   - order subtotal, total GST and grand total
   - stock on hand for each product, calculated from stock movements (opening stock plus stock in minus stock out)
   - a low-stock flag when stock on hand is at or below the reorder level
   - a payment-overdue flag and days overdue
   - total business per customer, excluding cancelled orders

4. **Model the order workflow.** Define clear order statuses from draft to delivered (plus cancelled). Any order with a subtotal above ₹1,00,000 (before GST) needs the founder's approval before it can be confirmed. Make that rule hard to bypass, and explain how you did it.

5. **Build three automations, and test each one:**
   - **Approval request.** When an order needs approval, notify the founder. An email to your own address is fine.
   - **Stock out on dispatch.** When an order is marked Dispatched, create one stock-out movement for each of its lines, so stock on hand updates by itself.
   - **Low-stock alert.** When a product goes to or below its reorder level, alert the warehouse with the product, current stock and supplier.

6. **Build two interfaces:**
   - **Sales rep interface:** a rep can see only their own customers and orders, create a new order with several lines, and track its status.
   - **Manager dashboard:** revenue by month and by rep, orders awaiting approval (with a way to approve or reject), overdue payments and low-stock products.

7. **Set up order intake.** Give reps a clean way to enter a new multi-line order, using a form, an interface or both. Entering several lines per order is a known challenge in Airtable, so explain your approach in the README.

8. **Write a README.** Put it in a long-text field in a "README" table inside your base, or in a linked Google Doc. Include:
   - your data model and why you chose it
   - every data problem you found and how you fixed it
   - your assumptions
   - how each automation works and how you tested it
   - what you would change if the business grew to 50,000 orders a year

### Bonus tasks (optional)

1. **Scripting.** A script (Scripting extension or a "Run script" automation step) that does something useful, such as generating sequential invoice numbers or finding duplicate customers. Paste the code into the README table as well.
2. **External integration.** Connect Make, Zapier or a webhook, for example to post approval requests to Slack or to generate a PDF invoice.
3. **Permissions plan.** Explain how you would restrict editing for each user group on a paid plan.
4. **Anything else** you think the founder would value. Tell us why in the README.

## How to submit

1. Name your base **Kestrel - Your Full Name**.
2. Invite [assessment@ajackus.com](mailto:assessment@ajackus.com) to the base with **Creator** permission. We need Creator access to see your automations, interfaces and scripts. A public share link alone is not accepted.
3. Reply to the assignment email with:
   - the link to your base
   - where your README is (README table or Google Doc link)
   - roughly how many hours you spent
   - optionally, a walkthrough video of up to 5 minutes (Loom or similar)
4. Do not change the base after you submit. We take a copy as soon as your access invite arrives, and we review that copy.

Before you send it, check:

- [ ] Every real order and order line from the CSV is in the base
- [ ] All three core automations are switched on and have at least one successful test run
- [ ] Both interfaces are published
- [ ] The README covers every point in core task 8
- [ ] The reviewer has Creator access

## How you will be evaluated

Your submission is scored out of 100.

| Area | Points | What good looks like |
| --- | --- | --- |
| Data model | 25 | Linked tables with no repeated facts, a proper table for order lines, correct field types |
| Data cleaning | 10 | All real orders and lines imported; duplicates merged; formats standardised; problems documented |
| Business logic | 15 | Formulas, lookups and rollups give correct totals, stock and flags; numbers are never typed in |
| Automations | 20 | All three work, have been tested, use sensible triggers and conditions, and handle edge cases |
| Interfaces and intake | 15 | Each user sees what they need, multi-line orders are easy to enter, approvals work from the dashboard |
| README and reasoning | 10 | Clear design decisions, honest assumptions, sensible scaling plan |
| Bonus | 5 | Useful scripting, integration or permissions thinking |

A flat or spreadsheet-style data model (for example, one row per order with products in text columns) scores very low overall, however polished the rest is.

## Ground rules

- **Airtable plan.** The core tasks fit in the Free plan (1,000 records per base and 100 automation runs a month). Keep your test runs sensible. Scripting and extensions need a paid plan, so use a free trial of a paid plan if you attempt that bonus.
- **AI tools.** You may use AI assistants, including Airtable's own AI features. You must understand every table, formula and automation, and be ready to explain and change any part of your base. Your README must be your own explanation.
- **Original work.** Build the base yourself, from scratch. Do not use a template from the Airtable Universe or a marketplace.
- **Fictional data.** All names, companies and emails in the starter file are made up. Do not email them.
- **Questions.** You may ask about the process (access, deadline, submission). We do not answer questions about the data or the design, because those judgement calls are part of the test.
- **Confidentiality.** Please do not publish your solution.
