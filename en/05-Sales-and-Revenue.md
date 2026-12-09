# 05 · Sales & Revenue

> Revenue sits in the general ledger, issues in the material ledger, the customer on the invoice — and nobody knows the production department. This section welds four datasets into one revenue table by customer, brand and department.
> Objects: `EDW_F_INC_DAILY` / `EDW_F_PROFIT_SAL` / `EDW_F_RECEIVABLE` / `CV_PROFIT_SAL` / `CV_RECEIVABLE`

---

## 1. The problem

### 1.1 Two revenue sources with different definitions

| Source | Has | Missing |
|---|---|---|
| **Sales invoice** (VBRK/VBRP) | quantity, unit price, customer, material | accounting period, cost |
| **General ledger** (ACDOCA) | period, account, amount | quantity, unit price, material detail |

The two must agree, but **they disagree daily**: price adjustments, debit-credit notes, void-and-reissue, cross-month reversal, manual revenue entries.

### 1.2 Revenue lines carry no production department

Finance asks "which production department contributed the most revenue", but a revenue document line only has:

```
material + plant + customer + amount
```

**The department lives on the production order, not on the document.** Accounting does not know which workshop built the batch; the warehouse knows but never recorded it against the document.

### 1.3 Trading companies have revenue but no goods

The group includes pure trading entities: buy in, sell out — **no production, no inventory, no orders**.

Should their revenue carry a production department? If not, total revenue disagrees with the P&L; if yes, on what basis?

### 1.4 Sales profit is not "revenue minus cost"

The sales-side cost structure differs entirely from production:

```
Revenue
− Product cost      (rolled forward)
− Logistics         (by trade terms)
− Marketing         (by brand / customer)
− Taxes and surcharges
− Selling / admin / impairment / finance cost
= Sales profit
```

**Every line has its own capture rule.** "Minus expenses" is not a definition.

### 1.5 Receivables aging: ERP gives the balance, not the age

Finance wants "how much receivable is over 3 months"; ERP can only say "this customer owes this much".

Aging must be **derived from the balance**: walk back month by month through the movements until the balance is used up.

### 1.6 India: sales cost is uploaded, not computed

India does not maintain a material ledger in SAP; sales issues and cost are submitted monthly in Excel. **In one P&L, China's cost is rolled and India's cost is filled in.**

---

## 2. The approach

### 2.1 Recover the department using an "amount ratio", not a "quantity ratio"

```
Current-month sales issue (department known)
    material M + plant F + special stock S  →  issue amount by department
                    ↓
Revenue document line (same material / plant / special stock)
    amount × (this department's issue amount ÷ total issue amount)
                    ↓
    split into several rows, each with a department
```

**Why amount rather than quantity?**

Unit prices vary tenfold. A 5-yuan canvas bag and a 500-yuan functional bag, 1,000 units each, split 50:50 by quantity and 1:100 by amount. **Revenue is an amount concept and must be split by amount.**

### 2.2 Fallback: a four-level waterfall, every level traceable

| Level | Trigger | Basis |
|---|---|---|
| 1 | Dummy / blank material (debit-credit notes etc.) | Current-year Jan–Dec output mix |
| 2 | India (cost fully manual) | Prior-year Jan to current month output mix |
| 3 | Normal material but no issue this month (price variance, void-and-reissue, cross-month reversal) | Prior-year Jan–Dec output mix |
| 4 | Still unmatched | The "other" node of the selling plant's site |

**Why four levels rather than one generic fallback?**

Because the four cases mean **completely different things**:

- Level 1: "the document has no material" (debit-credit note) — only output can infer it
- Level 2: "this country does not upload issue detail" — only historical output works
- Level 3: "material is fine, but nothing shipped this month" (late invoicing, reversal) — only look backwards
- Level 4: "genuinely untraceable" — must be exposed

**A single fallback would hide the problem**: level 3 goods do have a definite owner, just not this month; routing them all to level 4 would dump them into "other" and abandon them.

### 2.3 Trading companies: allocate by revenue line share

Trading entities (two pure trading company codes) have no physical issue, so no issue amount to match.

The method: **allocate by that company's revenue line share**, not by issue. Because a trading company's revenue is itself a pass-through with no production step, only revenue scale can allocate it.

### 2.4 Sales profit: three segments, not one calculation

```
Segment 1  Revenue and volume   ← invoice + GL
Segment 2  Product cost         ← rolled amount ledger + India upload + advanced overhead
Segment 3  Logistics / marketing / tax ← GL by account + functional area
```

**Why segments?** Because the three have **different verification methods**:

- Segment 1 must agree with the invoicing system
- Segment 2 must agree with the inventory sales issue (nine-step reconciliation)
- Segment 3 must agree with GL account balances

Computed in one pass, a failure cannot be localized.

### 2.5 Aging: derive from "balance + 12 months of movements"

```
Balance this month
   ↓ offset against the most recent month's movements first
Prior month 1 movements
   ↓ then further back if insufficient
Prior month 2 movements
   ...
Prior month 11 movements
   ↓ anything remaining
is "over 1 year"
```

**Why not match invoice by invoice?** Because receipts are frequently **lump-sum payments** not tied to invoices. ERP holds no invoice-to-receipt relationship, so per-invoice matching is impossible. Deriving from monthly movements is **the only reproducible method under missing information**.

---

## 3. How it was built

### 3.1 Daily revenue: three sources merged

```
① Completed / standard-outsourced quantity (daily)  → volume base
② Sales invoice + GL revenue lines                  → amount
③ Current-month sales issues (with department)      → base for department recovery
        ↓ 02.01 insert sales data
        ↓ 02.01.01 dummy-material fallback
        ↓ 02.01.02 India fallback
        ↓ 02.01.03 normal material with no issue
        ↓ 02.01.04 still unmatched → site "other"
        ↓ 02.02 trading-company allocation by revenue share
        ↓ 02.03 profit-center P&L adjustment (manual upload)
EDW_F_INC_DAILY (daily revenue)
```

**Why daily?** Management wants daily tracking. Monthly granularity means seeing it once at month end, while revenue and output value occur every day.

### 3.2 Sales profit: four sources of cost

| Source | Applies to | Logic |
|---|---|---|
| **Rolled amount ledger** | China, Indonesia | Sales issue amount from `EDW_F_PRI_MAT` |
| **India upload** | India | Sales cost taken directly from the 0505 tab |
| **Advanced overhead** | Indonesia, India | China-advanced overhead allocated by output value, merged into sales cost |
| **Targeted capture** | Outsourced departments | One row, material left blank (e.g. department 8 in Indonesia) |

**What is "one row, material blank"?**

Some costs **by definition must not be spread across materials** — e.g. overhead of an outsourced production department, incurred for the outsourcing business as a whole; allocating it to individual materials is false precision. Such items get their own row with a blank material, shown as "other cost" in the report.

### 3.3 Logistics / marketing / tax: by account + functional area

```sql
CASE
    WHEN "ACCT"."SALE_ACCOUNT" = '04'                 THEN 'INC_02020000'  -- logistics
    WHEN "ACCT"."SALE_ACCOUNT" = '05'
     AND "ACDO"."RACCT" LIKE '6601%'                  THEN 'INC_03010002'  -- selling expense – other
    WHEN "ACDO"."RACCT" LIKE '6601%'                  THEN 'INC_02030001'  -- marketing
    WHEN "ACCT"."SALE_ACCOUNT" = '02'                 THEN 'INC_02030002'  -- taxes and surcharges
    WHEN "ACCT"."SALE_ACCOUNT" = '01'                 THEN 'INC_03010001'  -- selling expense – labour
    WHEN "ACCT"."SALE_ACCOUNT" = '03'                 THEN 'INC_03010002'  -- selling expense – other
    WHEN "ACCT"."SALE_ACCOUNT" = '06'                 THEN 'INC_03020001'  -- admin – pattern room
    WHEN "ACCT"."SALE_ACCOUNT" = '07'                 THEN 'INC_03020002'  -- admin – plant
    WHEN "ACCT"."SALE_ACCOUNT" = '08'                 THEN 'INC_03020003'  -- admin – 2B support
    WHEN "ACDO"."RACCT" IN ('<scrap>','<count variance>') THEN 'INC_04010000'  -- impairment
    WHEN "ACDO"."RACCT" LIKE '6711%'                  THEN 'INC_05010000'  -- group support
    WHEN "ACDO"."RACCT" LIKE '6118%'                  THEN 'INC_05020000'  -- finance cost
END                                                    AS "ACCOUNT"
```

**Mapping uses two dimensions — account plus sales category** — not the account alone. The same account maps differently under different sales categories: marketing expense moved to a different report line in April 2025.

### 3.4 Receivables aging: a rolling 12-month window

```sql
-- Balance plus 12 monthly movement columns, one per month
-- The report walks back: balance offset against HSL_00, HSL_01 ... HSL_11
-- Whatever remains after HSL_11 is "over 1 year"
SUM(CASE WHEN "DRCRK" = 'S' AND "TIME_YM" = this month   THEN "HSL" ELSE 0 END) AS "HSL_00"
SUM(CASE WHEN "DRCRK" = 'S' AND "TIME_YM" = month − 1    THEN "HSL" ELSE 0 END) AS "HSL_01"
...
SUM(CASE WHEN "DRCRK" = 'S' AND "TIME_YM" = month − 11   THEN "HSL" ELSE 0 END) AS "HSL_11"
```

**Why store 12 columns instead of a computed aging?** Because the aging algorithm changes (30/60/90 days versus 1/3/6/12 months). Storing movements means a change touches only the view, with no historical re-run.

---

## 4. Deliverables

| Object | Description |
|---|---|
| `EDW_F_INC_DAILY` | Daily revenue: by day × customer × brand × material × department |
| `EDW_F_PROFIT_SAL` | Sales profit: revenue − cost − logistics − marketing − tax |
| `EDW_F_RECEIVABLE` | Receivable balance + 12 months of movements |
| `CV_INC_DAILY` | Daily revenue view |
| `CV_PROFIT_SAL` | Sales profit view (with measure mapping) |
| `CV_RECEIVABLE` | Receivables aging view |
| `SF_PROFIT_SAL` | Structured filter (department **and** brand, intersection of two dimensions) |

---

## 5. Efficiency gains

| Area | Before | After | Gain |
|---|---|---|---|
| Revenue attribution | Company / customer only | Department × brand × customer | A new analysis dimension |
| Daily revenue | Monthly aggregate | Daily granularity | From monthly to daily tracking |
| Late invoicing / reversal | Dumped into "other", monthly disputes | Three-level fallback, logged | Attribution failures quantified |
| Trading companies | Manual split | Automatic allocation by revenue line share | Manual work removed |
| Cost definitions | Two algorithms (China, India), inconsistent | Four sources unified in one table | Comparable in one table |
| Aging | Manual ledger rebuilt monthly | Balance + 12 months of movements derived | From a day to on demand |
| Customer profitability | Revenue ranking only | Revenue − cost − expense | From "sells a lot" to "earns a lot" |

---

## 6. Value

**Customer profitability becomes computable for the first time.** Sales used to be appraised on revenue alone; now you can see "this customer ranks third in revenue and last in profit". That conclusion changes commercial strategy — and it only appears once revenue, cost and expense chains are all connected.

**Revenue stops being a company-level number.** Split by production department, the production director can see where their output went and how well it sold, instead of only how much was built.

**Fallbacks move from black box to explainable.** Each of the four levels has a clear trigger and business meaning. Amounts in "other" can be diagnosed as a missing issue document, a late invoice, or genuinely unattributed.

**Aging moves from estimate to derivation.** No manual aging table at month end, and the definition is uniform — the same customer yields the same number regardless of who computes it.

---

## 7. Source code

### 7.1 Recovering the department by amount ratio

```sql
-- Split the revenue line across departments using the current-month sales issue amount share
-- Partition key = material + plant + special stock (matching the issue detail key)
"INC"."AMT"
  * "OUT"."AMT"
  / SUM("OUT"."AMT") OVER (
        PARTITION BY "OUT"."MATNR", "OUT"."WERKS", "OUT"."SOBKZ")
                                                     AS "AMT_SPLIT"
FROM "EDW_F_INC_DAILY" AS "INC"
INNER JOIN "EDW_F_PRI_MAT" AS "OUT"
        ON "OUT"."MATNR"   = "INC"."MATNR"
       AND "OUT"."WERKS"   = "INC"."WERKS"
       AND "OUT"."SOBKZ"   = "INC"."SOBKZ"
       AND "OUT"."TIME_YM" = "INC"."TIME_YM"
       AND "OUT"."ASSOCIA" = '3'                     -- 3 = sales issue
       AND "OUT"."ELEM_GP" = 'Z2'
```

### 7.2 Fallback: two different rulers, material and output

```sql
-- Normal material but no sales issue this month (price variance, void-and-reissue,
-- cross-month reversal, manual revenue entry): split by the prior year's Jan–Dec output mix
SELECT
    "INC"."BELNR", "INC"."DOCLN",
    "QTY"."PRODE",
    "INC"."AMT" * "QTY"."QTY" / SUM("QTY"."QTY") OVER (
        PARTITION BY "INC"."BELNR", "INC"."DOCLN")   AS "AMT_SPLIT"
FROM "EDW_F_INC_DAILY" AS "INC"
INNER JOIN (
    -- output base: system daily output value + production-side outsourcing adjustments
    SELECT "TIME_YM", "MATNR", "PRO_PRODE" AS "PRODE", SUM("QTY") AS "QTY"
      FROM "EDW_F_PRO_DAILY"
     WHERE "TIME_YM" BETWEEN :LY_BEGIN_YM AND :LY_END_YM
       AND "QTY" > 0
     GROUP BY "TIME_YM", "MATNR", "PRO_PRODE"
) AS "QTY"
        ON "QTY"."MATNR" = "INC"."MATNR"
WHERE "INC"."TIME_YM" = :IN_YEARMONTH
  AND "INC"."SAL_PRODE" = ''                          -- not yet attributed
  AND "INC"."MATERIAL_TAG" = 'X';                     -- has a material ledger
```

### 7.3 Daily revenue: storing at day granularity

```sql
-- Why daily: management wants daily tracking; monthly granularity surfaces problems too late
-- Date taken from the document date (TIME_YMD), not the posting date — business cares about "sold on which day"
"ACDO"."TIME_YMD"                                      AS "TIME_YMD",
IN_YEARMONTH                                           AS "TIME_YM"
```

### 7.4 Sales profit: merging the four cost sources

```sql
-- Four sources UNION ALL, distinguished by SOURCE so each can be verified separately
-- C = rolled amount ledger | I = India upload | A = advanced overhead | D = targeted capture
SELECT 'C' AS "SOURCE", ... FROM "EDW_F_PRI_MAT"      WHERE "ASSOCIA" = '3'
UNION ALL
SELECT 'I' AS "SOURCE", ... FROM "ODS_F_M_MATD"       WHERE "COUNTRY" = 'IN'  -- India 0505 upload
UNION ALL
SELECT 'A' AS "SOURCE", ... FROM "EDW_F_CO_ALLO_AFT"  WHERE "DESP_TYPE" = '2C'
UNION ALL
SELECT 'D' AS "SOURCE", ... FROM "EDW_F_CO_ALLO_AFT"  WHERE "DESP_TYPE" = '2D'
```

### 7.5 Aging: a rolling 12-month window

```sql
-- One column per month; the report offsets from the current month backwards
-- The remaining balance is "over 1 year", so no extra column is needed
SUM(CASE WHEN "ACDO"."DRCRK" = 'S'
          AND "ACDO"."TIME_YM" = :IN_YEARMONTH
         THEN "ACDO"."HSL" ELSE 0 END)                 AS "HSL_00",   -- current month

SUM(CASE WHEN "ACDO"."DRCRK" = 'S'
          AND "ACDO"."TIME_YM" = TO_CHAR(ADD_MONTHS(TO_DATE(:IN_YEARMONTH || '01'), -1), 'YYYYMM')
         THEN "ACDO"."HSL" ELSE 0 END)                 AS "HSL_01"    -- month − 1
-- ... HSL_02 through HSL_11
```

### 7.6 Sales-side authorization: intersection of two dimensions

```sql
-- Department AND brand — not OR
-- Meaning: "the workshops I manage" and "the brands I own" must both match for revenue to be visible
STRUCTURED FILTER "SF_PROFIT_SAL"
FOR SELECT ON "CV_PROFIT_SAL"
    WHERE ( "SAL_PRODE" IN (SELECT "VALUES" FROM "ODS_PERMISSION_PRORG"
                             WHERE "USER_NAME" = CURRENT_USER)
            OR EXISTS (SELECT 1 FROM "ODS_PERMISSION_PRORG"
                        WHERE "USER_NAME" = CURRENT_USER AND "VALUES" = 'ALL') )
      AND ( "PP_CODE"   IN (SELECT "VALUES" FROM "ODS_PERMISSION_PPCOD"
                             WHERE "USER_NAME" = CURRENT_USER)
            OR EXISTS (SELECT 1 FROM "ODS_PERMISSION_PPCOD"
                        WHERE "USER_NAME" = CURRENT_USER AND "VALUES" = 'ALL') );
```

> **Why intersection rather than union?**
> Because sales responsibility is "these brands in these workshops". With a union, a salesperson managing only brand A would see all of brand B's revenue in the same workshop — an authorization breach.
> Production uses a single dimension (department only); sales uses two. That difference comes from business responsibility, not from a technical choice.

---

*Upstream: see [01 Profit & Loss](01-Profit-and-Loss.md), [03 Inventory](03-Inventory.md); related: see [04 Expense Allocation](04-Expense-Allocation.md) (advanced overhead entering sales cost)*
