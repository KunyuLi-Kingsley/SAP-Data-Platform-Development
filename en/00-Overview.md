# Management Accounting Data Warehouse on SAP HANA

> Turning ERP documents, manual ledgers and finance definitions into a **reconcilable** P&L and inventory ledger.
> Scale: 94 stored procedures / ~35k lines of SQLScript / 189 tables / 30 calculation views.

---

## What this system does

A global luggage manufacturer with plants across China, Southeast Asia and South Asia — multiple currencies, multiple legal entities, mixed domestic and export sales.

SAP S/4HANA holds the documents, but it has **no management-accounting layer**:

- Cost has to be **computed**, not read — ERP will not give you cost by site, by workshop, by product
- Manual ledgers have to be merged with ERP into a single report — the India plant keeps BOM, standard hours and inventory entirely in Excel
- Finance and operations disagree on the same number — because there is no traceable definition behind it

This warehouse does exactly that: rebuild data scattered across accounting documents, invoices and spreadsheets into a management ledger that is **traceable, reconcilable and re-runnable**.

---

## Five domains

The five are not parallel — they form a dependency chain:

```
                    ┌──────────────────────┐
                    │  ② Production & Cost │  how output value and cost are built
                    └──────────┬───────────┘
                               │ output value + cost
                    ┌──────────▼───────────┐
                    │  ③ Inventory         │  how quantity and amount roll forward
                    └──────────┬───────────┘
                               │ inventory value + COGS
        ┌──────────────────────┼──────────────────────┐
        │                      │                      │
┌───────▼───────┐      ┌───────▼───────┐      ┌───────▼───────┐
│  ④ Expense    │      │  ⑤ Sales &    │      │  ① P&L        │
│  allocation   │      │  Revenue      │      │  the two meet │
└───────┬───────┘      └───────┬───────┘      └───────▲───────┘
        │                      │                      │
        └──────────────────────┴──────────────────────┘
              overhead into cost, expenses into P&L
```

| # | Document | In one line | Core difficulty |
|---|---|---|---|
| ① | [Profit & Loss](01-Profit-and-Loss.md) | One report answering both "how much did the site earn" and "how much did the customer earn" | Output value and cost come from different sources |
| ② | [Production & Cost](02-Production-and-Cost.md) | What a bag is worth, what it cost, and whose book it lands on | Get the org dimension wrong and everything downstream is wrong |
| ③ | [Inventory](03-Inventory.md) | Rebuild the event stream into three reconcilable ledgers | Amounts depend on order — not solvable in one SQL statement |
| ④ | [Expense Allocation](04-Expense-Allocation.md) | Push cost-center expenses down to products | Allocation drivers change every month |
| ⑤ | [Sales & Revenue](05-Sales-and-Revenue.md) | Revenue lines carry no production department — find it back | Four sources, four different definitions |
| ⑥ | [Tech Stack](06-Tech-Stack.md) | What was used, where, and what lies outside scope | Every claim tied to actual code |

---

## How to read

**For business logic**, read ② → ③ → ④ → ⑤ → ① — that is the actual data flow and the dependency order.

**For technical approach**, every document follows the same structure:

```
1. The problem      ← business pain, down to "what finance actually said"
2. The approach     ← why designed this way, what breaks otherwise
3. How it was built ← data flow + key steps
4. Deliverables     ← tables / views / reports
5. Efficiency gains ← before vs after
6. Value            ← what it means for the business
7. Source code      ← adapted illustrations
```

**For code**, jump to section 7 in each document. Snippets are rewritten: company names, plant codes, account numbers and customer IDs removed, while **window-function structure, dependency order and fallback-chain design are preserved** — those are the reusable parts.

---

## Tech stack

| Category | Technology |
|---|---|
| Database | SAP HANA Cloud, HDI container (hdbtable / hdbprocedure / hdbcalculationview) |
| Language | SQLScript (stored procedures, window functions, cursors, dynamic SQL, temp tables) |
| Semantic layer | Calculation View (Star Join / calculated columns / measures) |
| Authorization | hdbrole / hdbgrants / hdbstructuredfilter / row-level authorization tables |
| Scheduling | hdbschedulerjob + unified ETL wrapper (logging / status / error capture) |
| Sources | SAP S/4HANA (virtual tables) · IONE manual Excel · Kingdee K3 |
| Consumers | SAP Analytics Cloud + Feishu alerting |
| Tooling | VS Code · Git · SAP Business Application Studio · GitLab |

---

## Shared design principles

Five domains, one underlying methodology:

**1. Put what changes into configuration; keep only what is stable in code.**
Allocation rules, account routing, production-department mapping, permission lists — all CSV. Code computes; configuration decides *what to compute over*. Business changes do not require a release.

**2. Show the anomaly; never smooth it away.**
Rounding residuals get their own row, unattributed amounts are not force-fitted, unrecognized categories stay in their own bucket, missing table data is not defaulted. **Hiding a problem is how you create one** — finance will ask about a line reading "unallocated 1.2M"; a zero reads as "no problem".

**3. Re-runnability is a baseline, not a bonus.**
Every fact table deletes-then-inserts for the month, rules are snapshotted monthly, exceptions carry effective dates. Any definition change must support historical re-runs, or audit will not pass.

**4. When it does not reconcile, be able to say which step it broke at.**
Nine-step inventory reconciliation, cost-element decomposition of the P&L, before/after allocation comparison — **the variance itself must be structured**, not left for someone to hunt down.

---

## About these documents

This is a **summary of approach and implementation**, not a source repository.

- All code snippets are **adapted illustrations**, with company, plant, account and customer codes removed
- No real amounts, customer names, supplier names or employee information
- No complete business rule tables (allocation rules, account routing, permission lists) — those are corporate assets

**If the question is "can this person take something complicated and definitionally messy, explain it clearly and ship it"**, these documents are the answer:

1. Translate the business question into a **computable model** (three-state ledger, two-rule allocation, dual P&L)
2. Then handle where the model does not run (**residuals, negative stock, dependency graphs, memory**)
3. Finally make the result **explainable, auditable and reversible** (round ordering, residual isolation, alerting, historical re-runs)

---

*Stack: SAP HANA Cloud · SQLScript · SAP Analytics Cloud · SAP BTP*
