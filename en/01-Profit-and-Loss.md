# 01 · Profit & Loss

> One report must answer both "how much did this site earn" and "how much did this customer earn" — but those two answers have different owners.
> Objects: `EDW_F_PROFIT_PRO` / `EDW_F_PROFIT_SAL` / `EDW_F_PROFIT_PRO_MAT` / `EDW_F_PI` / `CV_PROFIT_PRO` / `CV_PROFIT_SAL`

---

## 1. The problem

### 1.1 Business side: profit is calculable but not decomposable

ERP produces a legal-entity P&L, but cannot answer what management asks:

| Who asks | What they ask | ERP's answer |
|---|---|---|
| GM | Which is more profitable, China or Indonesia? | Company code only, not site |
| Production director | Which plant has the higher margin? | Expenses stop at cost center, not production department |
| Brand owner | Did brand A make or lose money this month? | Revenue is booked by customer; brand is a material attribute |
| Sales director | Is this key account worth renewing? | Revenue yes, corresponding cost no |

**Root cause**: ERP's accounting dimensions are **legal entity + account**. Management accounting needs **organization + product + customer**. There is no mapping between the two, so it gets assembled in Excel every month — and the versions never agree.

### 1.2 Technical side: three hard problems

**Problem one: output value and cost come from different sources.**

- Output value = quantity × unit price, where the price must be derived through a three-tier fallback
- Cost = rolled-forward amounts under moving weighted average

Two independent pipelines that must meet and subtract on the same P&L row. **If either side fails to compute, gross margin is wrong — and wrong invisibly.**

**Problem two: one production order's output value belongs to several workshops.**

A semi-finished (bare shell) workshop produces and books stock tagged `Z2`; the finished-goods workshop consumes it. Output value sits on the finished-goods order, but two workshops did the work. **It must be split back by the bare-shell input ratio**, otherwise the bare-shell workshop shows negative margin forever.

**Problem three: cost contains money that should not be counted.**

Intra-group sales mean the buyer's cost includes the seller's internal margin. Under consolidation that must be eliminated — but the seller's genuine external purchase cost must not be.

---

## 2. The approach

### 2.1 Two models, not one big table

```
Production side PRO                 Sales side SAL
─────────────────────               ─────────────────────
Output value (qty × price)          Revenue (invoice + GL)
− Material cost (8 elements)        − Product cost (rolled)
− Direct labour                     − Logistics
− Own / public overhead             − Marketing
− Processing fee (outsourced)       − Taxes and surcharges
─────────────────────               ─────────────────────
= Gross margin (production)         = Sales profit

Answers: was it worth building      Answers: was it worth selling
Owner: production dept / order      Owner: customer / brand / sales dept
```

**Why not merge them?** Because the **quantity basis already differs**: production uses "completion into stock", sales uses "issue to customer", with inventory in between. Merging would count goods sitting in the warehouse as sold.

### 2.2 A shared cost-element dictionary

Every amount carries an `ELEM_GP` tag, used consistently across production, sales, inventory and allocation:

| Code | Meaning | Code | Meaning |
|---|---|---|---|
| `A1` | Output value | `L1` | Direct labour |
| `M0 / M1 / M2` | Material / input / replenishment | `C2 / C3` | Own / public overhead (local) |
| `QM` | Processing fee – material cost | `C5 / C6` | Own / public overhead (advanced) |
| `QP / QC` | Processing fee / manufacturing expense | `C4` | Inbound logistics |
| `P0 / PB / PG / PS` | Intercompany: opening / standard outsource / operation outsource / sales | `C7` | Inspection fee |
| `Z1 / Z2` | Quantity: finished / bare shell | `W1 / W2 / W3` | Hours / efficiency-adjusted / excluded |

**Benefit**: a new expense class needs one dictionary row plus one `CASE` in the view — no schema change, no impact on other reports.

### 2.3 Make "does not reconcile" a row of data, not an error

When output value and cost disagree, the system neither raises an exception nor silently corrects. It inserts a **residual row**, labelled by type:

| Type | Meaning | Why it exists |
|---|---|---|
| `D` | Rounding residual | Allocation rounded to 4 decimals |
| `L` | Post-completion material issue | Order already closed, material issued this month |
| `U` | No material issue detail | Non-SAP orders (e.g. India uploads), no BOM consumption |
| `K` | Intercompany elimination unmatched | `KR00` layer cannot find a valuation row |

These four are visible separately. **Finance can see "30k of replenishment this month" instead of a vague "your numbers are wrong".**

---

## 3. How it was built

### 3.1 Production side: merging output value and cost

```
EDW_F_PRO_DAILY (daily output value)     EDW_F_PRI_MAT (amount ledger)
   │ quantity Z1 + value A1                │ material / labour / overhead / processing
   │                                       │ only TO_INV='X' (completed and transferred)
   └────────────┬──────────────────────────┘
                ▼  key: order + material + plant + special stock + prod. dept + leading order
        EDW_F_PROFIT_PRO
                ▼
        CV_PROFIT_PRO   →  SAC "Soft luggage P&L"
```

**The join key is not the order number — it is a combination of ten fields.**

One order may cover several materials (co-products), one material may sit in several special-stock categories (own / customer-supplied / outsourced), and the same material may move between production departments. Keying on order number alone mixes stock of different natures together.

### 3.2 Measure mapping: collapsing detail into report rows

The view uses `CASE WHEN ELEM_GP IN (...)` to collapse detail into report measures, with no recomputation:

| Report row | Measure code | Composition |
|---|---|---|
| Quantity | `PRO_00000000` | `Z1` |
| Output value | `PRO_01000000` | `A1` × −1 (negative on the ledger, flipped positive) |
| Material cost | `PRO_02010000` | `M0 M1 M2 QM C4 P0 PG PS` |
| ├ Input | `PRO_02010001` | `M0 M1` |
| ├ Replenishment | `PRO_02010002` | `M2` |
| ├ Processing fee | `PRO_02010003` | `QM` |
| └ Freight allocation | `PRO_02010004` | `C4` |
| Direct labour | `PRO_02020000` | `L1` |
| Processing fee | `PRO_02030000` | `QP PB` |
| Own overhead | `PRO_02040000` | `C2 C5` |
| Public overhead | `PRO_02050000` | `C3 C6 QC C7` |
| **Gross margin** | `PRO_03000000` | Output value − all cost elements |

```sql
-- Gross margin is not an independently computed field; it is the negation of all elements
-- As long as no cost element is missing, margin is identically output value − cost
CASE WHEN "ELEM_GP" NOT LIKE 'Z%' AND "ELEM_GP" NOT LIKE 'W%'
     THEN "AMT" * -1 ELSE 0
END AS "PRO_03000000"
```

> **Design intent**: margin is a **derived** value, not a separately computed one. If a cost element is dropped, margin breaks with it — and that is easier to notice. Computing margin independently would leave you with two numbers and no way to know which to trust.

### 3.3 Material cost detail: expanding layer by layer

When management asks "why did material cost for this bag go up by 8 yuan", they need the **component level**.

```
Finished-goods order (top)
  └─ Bare shell / cut parts consumed (middle)  ← this row carries no value; children do
       └─ Components of the bare shell (bottom)
```

Two cases, handled differently:

| Case | Treatment |
|---|---|
| **In-set** (same leading order) | Take the child order's cumulative transfer, scaled by the take-up ratio<br>`K = bare-shell issued qty ÷ producing order cumulative output`<br>`child amount = child cumulative transfer × K` |
| **Out-of-set** (bare shell drawn from stock) | Expand at the weighted average of producing orders for the same material and currency<br>priority: `last 3 months` → `last 12 months` → `all order types, 3 months` → `all, 12 months` |

```sql
-- After expansion, scale proportionally to the consumed amount
-- otherwise the sum of all layers ≠ the P&L material cost, and drill-down is challenged
"ROW"."AMT" * "HEAD"."AMT" / NULLIF("HEAD"."AMT_SUM", 0)
```

**Expansion stops at 8 levels.** Beyond that the share is below the error threshold — not worth another pass.

### 3.4 Sales side: recovering the production department

Revenue lines carry **material + plant + customer + amount** — no production department. To appraise sales by production department, you must reconstruct "which workshop built this batch".

The method: **split by amount ratio**, not quantity.

```sql
-- Use the current month's sales issue (ASSOCIA='3') amount share of Z2
-- to split the revenue line across production departments
-- Why amount, not quantity: unit prices vary 10x across models;
-- splitting by quantity would severely understate high-value products
"INC"."AMT" * "OUT"."AMT" / SUM("OUT"."AMT") OVER (
    PARTITION BY "INC"."MATNR", "INC"."WERKS", "INC"."SOBKZ")
```

When nothing matches, a **four-level fallback chain** applies, each level traceable:

| Level | Trigger | Falls back to |
|---|---|---|
| 1 | Dummy / blank material (debit-credit notes) | Current-year Jan–Dec output mix |
| 2 | India (cost fully uploaded) | Prior-year Jan to current month output mix |
| 3 | Normal material but no issue this month (price variance, void-and-reissue, cross-month reversal) | Prior-year Jan–Dec output mix |
| 4 | Still unmatched | The "other" node of the selling plant's site |

> **Level 4 is deliberately left looking ugly.** Force-fitting into some department makes the report complete but **false**; leaving it on the "other" node lets finance see "X of revenue unattributed this month" and go find the missing issue document or material master.

### 3.5 KPI layer: one dataset, four versions

The P&L answers "how much this month"; the KPI layer answers "versus last month, last year, budget":

| Sub-version | Meaning | Source |
|---|---|---|
| `MTD` | Actual this month | Current fact table |
| `PP` | Prior period | Last month's MTD remapped |
| `SPLY` | Same period last year | Same month last year MTD |
| `BUD` | Budget | Uploaded budget table |

Codes: `INC_01000000` revenue, `INC_02010000` product cost, `INC_02020000` logistics, `INC_0301xxxx` selling expenses, `INC_0302xxxx` admin expenses, `INC_0401/0402` impairment / other, `INC_0501/0502` group support / finance cost.

---

## 4. Deliverables

| Object | Type | Description |
|---|---|---|
| `EDW_F_PROFIT_PRO` | Fact | Production-side P&L, grain: order × material × output-value dept |
| `EDW_F_PROFIT_PRO_SUM` | Summary | Aggregated layer |
| `EDW_F_PROFIT_PRO_MAT` | Detail | Material cost expanded layer by layer (max 8 levels) |
| `EDW_F_PROFIT_PRO_CUS01` | Analysis | Unit price variance (current month vs 3-month average, ±10% flagged) |
| `EDW_F_PROFIT_SAL` | Fact | Sales-side P&L, grain: material × sales dept × customer |
| `EDW_F_PI` | KPI | Four versions × all accounts |
| `CV_PROFIT_PRO` / `CV_PROFIT_SAL` | Calc views | Report semantic layer with measure mapping |
| `SF_PROFIT_PRO` / `SF_PROFIT_SAL` | Structured filters | Row-level authorization |

---

## 5. Efficiency gains

| Area | Before | After | Gain |
|---|---|---|---|
| Monthly reporting | Each site submits Excel, HQ consolidates, definitions agreed verbally | T+1 automated run, one definition | Eliminates version mismatch |
| Cost drill-down | Total only; component lookup back in ERP by hand | Expanded to components, 8 levels, in the report | Anomaly triage from days to minutes |
| Margin definition | Each function computes its own; freight in or out varies | Cost-element dictionary; margin is derived | Definition debates become "which code" |
| Dept attribution | Human judgement, monthly disputes | Rule-based four-level fallback, failures logged | Attribution failures quantified and traceable |
| Definition change | View edit + full-chain regression | One `CASE` + re-run P&L segment | Order-of-magnitude cheaper |
| Budget comparison | Separate Excel exercise | `SUB_VERSION='BUD'` in the same table | Actual and budget share a source |

---

## 6. Value

**For management**: for the first time profit is visible simultaneously by site × production department × brand × customer, and those four dimensions drill through freely — from group level down to one order for one customer in one workshop.

**For finance**: no more manual month-end assembly, but more importantly **variance is explainable**. When output value and cost disagree, the system says whether it is a residual, a late material issue, or missing detail — no more tracing vouchers one by one.

**For production**: the bare-shell workshop's output value is no longer absorbed by the finished-goods workshop. After ratio-based splitting, semi-finished workshops have their own margin definition and can be appraised separately.

**For sales**: customer profitability moves from "revenue only" to "revenue minus cost minus expense". The same customer can rank top five in revenue and bottom in profit — a conclusion only visible once both models exist.

---

## 7. Source code

### 7.1 Gross margin: negate all elements rather than compute separately

```sql
-- CV_PROFIT_PRO calculated column (excerpt)
-- Intent: margin = -(sum of every element that is neither quantity nor hours)
-- As long as the cost-element dictionary is complete, margin ≡ output value − material − labour − overhead
CASE
    WHEN "ELEM_GP" NOT LIKE 'Z%'      -- exclude quantities
     AND "ELEM_GP" NOT LIKE 'W%'      -- exclude hours
        THEN "AMT" * -1
    ELSE 0
END                                        AS "PRO_03000000"
```

### 7.2 Layered expansion: the scaling factor

```sql
-- After expansion, every child row under the same semi-finished item must be
-- scaled proportionally to the parent's consumed amount; otherwise the layer sum
-- ≠ the P&L material cost, and drill-down will not tie out
SELECT
    "ROW"."AUFNR", "ROW"."MATNR", "ROW"."LEVEL_NO",
    "ROW"."QTY",                                                  -- quantity unchanged
    "ROW"."AMT" * "HEAD"."AMT" / NULLIF("HEAD"."AMT_SUM", 0)      -- amount scaled
                                                  AS "AMT_SCALED"
FROM "TMP_F_PRO_MAT_ROW"  AS "ROW"
INNER JOIN
    (SELECT "AUFNR", "MATNR",
            SUM("AMT")   AS "AMT_SUM",                            -- child total
            MAX("AMT_H") AS "AMT"                                 -- parent amount (P&L basis)
       FROM "TMP_F_PRO_MAT_ROW"
      WHERE "LEVEL_NO" = :LV
      GROUP BY "AUFNR", "MATNR") AS "HEAD"
        ON "HEAD"."AUFNR" = "ROW"."AUFNR"
       AND "HEAD"."MATNR" = "ROW"."MATNR"
WHERE "ROW"."LEVEL_NO" = :LV + 1;
```

### 7.3 Splitting output value by production department

```sql
-- One finished-goods order's output value is split by each bare-shell workshop's
-- actual input quantity; the order then appears as several rows with different PRO_PRODE
"PROD"."AMT"
  * SUM("CMP"."QTY") OVER (PARTITION BY "CMP"."AUFNR", "CMP"."PRODE")
  / SUM("CMP"."QTY") OVER (PARTITION BY "CMP"."AUFNR")
                                                  AS "AMT_SPLIT"
FROM "EDW_F_PRO_DAILY" AS "PROD"
INNER JOIN "TMP_F_QTY_MAT_D" AS "CMP"             -- bare-shell issues (COUNT_CZ='X')
        ON "CMP"."LEAD_AUFNR" = "PROD"."LEAD_AUFNR"
       AND "CMP"."TIME_YM"    = "PROD"."TIME_YM"
WHERE "PROD"."TIME_YM" = :IN_YEARMONTH
  AND "CMP"."PRO_TYPE" = 'B';                     -- B = bare shell
```

### 7.4 Intercompany elimination: only the internal markup

```sql
-- For intra-group sales, consolidation eliminates only the internal margin;
-- the buyer's genuine external purchase cost must stay
-- markup = 1 − seller's external weighted unit price ÷ buyer's intercompany weighted unit price
-- clamped to 0–50% against outliers; falls back when unmatched
GREATEST(LEAST(
    1 - ("SELL"."AMT" / NULLIF("SELL"."QTY", 0))
      / ("BUY"."AMT"  / NULLIF("BUY"."QTY",  0))
, 0.5), 0)                                        AS "MARKUP"
```

> This one was rewritten, and the lesson is worth recording: the "buyer" side was originally keyed on a **fallback value** rather than the main value, so the logic only applied to 2.6% of the amount — **the change had no effect**.
> To judge whether a definition change actually took effect, look at the **amount distribution**, not row counts or a few spot checks.

---

*Upstream: see [02 Production & Cost](02-Production-and-Cost.md), [03 Inventory](03-Inventory.md), [04 Expense Allocation](04-Expense-Allocation.md), [05 Sales & Revenue](05-Sales-and-Revenue.md)*
