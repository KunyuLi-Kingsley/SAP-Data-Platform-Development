# 03 · Inventory

> Material documents are an event stream, not a ledger. This section covers rebuilding hundreds of thousands of documents into three ledgers that reconcile and can be audited.
> Objects: `EDW_F_QTY_MAT` / `EDW_F_QTY_PSI_INV|WOO|REP` / `EDW_F_PRI_MAT` / `EDW_F_PSI_RPT` / `EDW_F_PSI_CHK`

---

## 1. The problem

### 1.1 The fundamental gap: ERP has documents, not ledgers

SAP records what happened:

```
2026-09-03  Issue   material A  qty -1,000  order 800123
2026-09-05  Receipt material B  qty   +200   order 800124
...
```

Management wants to know what is left:

```
Material A: opening 5,000 + in 3,000 − out 4,200 = closing 3,800
```

**Between the two lies a rebuild.** And it is not only quantity — amount must be rebuilt too, and amounts depend on order, which depends on business logic.

### 1.2 Goods can be in three places

| State | Where | Why it exists |
|---|---|---|
| **On hand** | Warehouse | Normal stock |
| **In process (WIP)** | On shop-floor orders | Material issued, not yet received into stock; cost incurred but not yet a product |
| **In transit** | Between company codes | A shipped, B has not received; the goods are in neither |

**The three ledgers must cross-tie**: issuing material reduces on-hand and increases WIP; receipt reverses that. Get one wrong and the other two follow.

### 1.3 Negative stock: business reality, not a data error

Issuing before receiving, missing opening balances, cross-month document entry — all produce negatives.

**Finance takes a negative as proof the numbers are wrong**, but the business behind it is real. So it can be neither flattened (that invents stock) nor ignored (the report becomes unusable).

### 1.4 Amount is ten times harder than quantity

Quantity is addition. Amount must be **computed in sequence**:

> Issue amount = issue quantity × **the** weighted average unit price at that moment

"At that moment" means an issue's amount depends on every receipt before it; and a receipt's amount may depend on another order's output cost. **This is a directed acyclic graph, not something one SQL statement computes.**

### 1.5 Intra-group transactions inflate inventory

A sells to B, goods stay inside the group. If both book at their own purchase price, consolidated inventory is overstated — **by exactly A's internal margin**.

### 1.6 When it does not reconcile, nobody knows which step broke

Finance says "your inventory differs from the P&L by 300k". Tracing from "sales issue" to "P&L product cost" crosses five stages; manual comparison takes a full day.

---

## 2. The approach

### 2.1 Split the rebuild into three independent actions

```
① Clean     translate documents into business language  → movement summary
② Build     opening + in − out = closing                  → three quantity ledgers
③ Roll      compute amounts in dependency order           → three amount ledgers
```

**Why split?** Because the three failure modes differ: ① is **data quality** (documents missing fields), ② is **balance** (does not tie), ③ is **ordering** (cannot be computed yet). Written as one block, a failure tells you nothing.

### 2.2 Report semantics via "flow codes", not movement types

SAP has over a hundred movement types (101/102/261/262/301/311/541/543...), unreadable to business users, and **the same type means different things in different contexts** (101 can be a purchase receipt or a production receipt).

So the rebuild translates twice:

```
movement type + reference document + stock nature  →  business flow code  →  report category
```

Report categories use **P/S + two digits**:

| In (P) | Meaning | Out (S) | Meaning |
|---|---|---|---|
| `P10` | Purchase receipt | `S10` | Sales issue |
| `P11` | Purchase receipt (operation outsourced) | `S11` | Sales issue (bare shell) |
| `P12` | Purchase receipt (intercompany, in transit) | `S20` | Production issue |
| `P13` | Purchase receipt (intercompany, no transit) | `S21` | Production issue (intercompany) |
| `P20` | Production receipt | `S30` | Outsourcing shipment |
| `P21` | Production receipt (operation outsourced) | `S40` | Other issue (no transit) |
| `P30` | Outsourcing receipt | `S41` | Other issue (in transit) |
| `P40` | Other receipt | `S50` | Cross-plant transfer out |
| `P50–P55` | Transfers in, split by dimension | `S50–S55` | Transfers out |
| `P98` | Unrecognized in | `S98` | Unrecognized out |

**Key: `P98` / `S98` is an "unrecognized" bucket, not "other".**

Unrecognized amounts should trend to zero. If `S98` jumps in a month, a new business pattern lacks a rule — that is **a signal of business change**, not noise to be buried.

### 2.3 Negative stock: raise a virtual transfer, do not flatten

```
Surplus (dept A, order X)  ──transfer──▶  Negative (dept A, order Y)
        qty −N                                qty +N
                 ↑
        nets to zero, total conserved
```

**Why not simply set it to zero?**

- Set to zero: invents stock, GL will not tie
- Leave it: negative in the report, unusable
- Virtual transfer: GL ties, report usable, and **the transfer document carries its own marker**, so "the pre-balancing reality" can be viewed by filtering it out

Balancing runs in four tiers, ordered by blast radius:

| Tier | Scope | When used |
|---|---|---|
| `A1` | Same dept + cross order, source order blank | Cleanest, first choice |
| `A2` | Same dept + cross order | Within-workshop shift |
| `B1` | Cross dept, source dept blank | Fill goods with missing attribution first |
| `B2` | Cross dept | Last resort |
| `C1` | Manual adjustment | For India uploads |

### 2.4 Amount: compress the dependency graph into "rounds", not recursion

No recursive CTE — **precompute a processing round per movement**, then loop over rounds:

```
round -4 .. -1 : excluded from valuation (in-place transfer, zero qty, unknown direction, empty location)
round  0       : opening carry-forward
round  1..30   : advance per precondition; each round handles movements whose upstream is ready
```

**Why precompute rounds?** Because recursion in SQL means a full scan per level; rounds are computed once, and each loop iteration only touches the current round — memory stays bounded.

### 2.5 Reconciliation: turn "how much off" into "which step broke"

The goal is not "get it right in one pass" but **nine verifiable steps**, one row each, with the variance squeezed into two fixed rows:

```
01 Sales issue (S20 amount)
02 − India amount-ledger issue
03 + India uploaded sales cost
04 = variance ①  (plug: 05 − 01 − 02 − 03)     ← inventory ↔ P&L intermediate
05 P&L intermediate table
06 − Cost of accounts without revenue
07 − Cost of non-core accounts
08 = variance ②  (plug: 09 − 05 − 06 − 07)     ← P&L intermediate ↔ P&L
09 P&L product cost
```

**How to read it is documented in the table itself:**

| Symptom | Diagnosis |
|---|---|
| 04 grows | Inventory sales issue and P&L intermediate are disconnected (amount-ledger carry-forward) |
| 08 grows | P&L intermediate and P&L are disconnected (account filter / allocation) |
| Both normal | Minor residual only (within 0.5%) |

---

## 3. How it was built

### 3.1 Quantity ledger: 11 cleaning stages

```
ODS_F_S_MATDOC (material documents, line by line)
   ↓ 01  order attributes (dept / workshop / leading order / bare shell / closed)
   ↓ 11  system movements
   │   11.00 fetch documents
   │   11.01 clean, determine direction, attach reference documents
   │   11.11 attach order
   │   11.12 classify purchase vs outsourcing
   │   11.13 classify sales
   │   11.14 classify transfers (find the counterpart line)
   │   11.51 price type, brand, currency decimals
   │   11.61 hours / bare-shell / output-value flags
   │   11.99 summarize
   ↓ 12  India manual movements (receipts / BOM backflush / sales / other / location transfers)
EDW_F_QTY_MAT
```

**11.14 transfer detection is the hardest stage.** A transfer document has two lines (one out, one in); you must find the counterpart before you can determine source and destination. Lines without a counterpart are orphaned and flagged separately.

### 3.2 Three ledgers: stages 21 / 22 / 23

```
21 On hand: opening + movements − virtual balancing transfers → EDW_F_QTY_PSI_INV
            grain: material + plant + special stock + dept + leading order

22 WIP: order BOM + output + issues/replenishments + outsourced operation receipts
        → transfer out by output ratio → closed orders to expense → EDW_F_QTY_PSI_WOO
        grain: order + material + issue type

23 In transit: intercompany sales issue records in, purchase receipt records out
        → EDW_F_QTY_PSI_REP
        grain: material + transit location ID
```

**"Transfer out by output ratio" in WIP is the key step:**

An order consumed 100 m of fabric and produced 80 bags. How much fabric do those 80 bags carry?

```
transfer-out qty = input qty × (this output ÷ cumulative output)   ← percentage-of-completion
```

Without this, WIP value sits on the order forever and never transfers out.

### 3.3 Amount ledger: round scheduling + batch loop

```sql
-- Step 1: exclude movements that do not participate (negative rounds)
UPDATE "EDW_F_QTY_MAT" SET "LOOP_TIMES" = -1    -- in-place transfer: location only
 WHERE "TIME_YM" = :YM AND "LOOP_TIMES" IS NULL
   AND "ASSOCIA" = '8' AND "EX_SAME" = 'X';

UPDATE "EDW_F_QTY_MAT" SET "LOOP_TIMES" = -2    -- zero quantity
 WHERE "TIME_YM" = :YM AND "LOOP_TIMES" IS NULL AND "QTY" = 0 AND "SOURCE" <> '3';

UPDATE "EDW_F_QTY_MAT" SET "LOOP_TIMES" = -3    -- unknown direction / no pricing
 WHERE "TIME_YM" = :YM AND "LOOP_TIMES" IS NULL
   AND ("PSI_TYPE" IN ('Z','X') OR "PRICE_TYPE" IN ('0','E'));

UPDATE "EDW_F_QTY_MAT" SET "LOOP_TIMES" = -4    -- empty-location transfer
 WHERE "TIME_YM" = :YM AND "LOOP_TIMES" IS NULL
   AND "ASSOCIA" = '8' AND "EX_MATNR" = '';
```

```sql
-- Step 2: batch by material, 30 rounds per batch
DECLARE CURSOR CUR_SUB_LOOP FOR
    SELECT 0 AS "SUB_LOOP_TIMES" FROM DUMMY
    UNION
    SELECT DISTINCT "SUB_LOOP_TIMES" FROM "EDW_D_MARA"
    ORDER BY "SUB_LOOP_TIMES";
```

**Why batch by material rather than by time?** Because the dependency in amount rolling is "movements of the same material in sequence"; cross-material dependencies are rare. Slicing by material leaves almost no coupling between batches.

### 3.4 Report aggregation: three states merged, flows classified

```
EDW_F_QTY_PSI_* (quantity) + EDW_F_PRI_PSI_* (amount)
   + EDW_F_QTY_MAT / EDW_F_PRI_MAT (flow detail)
        ↓ aggregate by state × plant × special stock × dept × material × currency
        ↓ one row per flow category: opening B00 / in P** / out S** / other Z** / closing E99
EDW_F_PSI_RPT
        ↓
CV_PSI_RPT → SAC "Inventory movement"
```

**Per-row identity**: `closing = opening + Σin − Σout + Σother` (true for both quantity and amount).

**Inventory value is not the book amount**:

```
inventory value AMT_VAL = amount AMT − internal-price component AMT_RP0
```

In-transit stock carries part of the "internal selling price" (the shipper's price to the receiver). That is not the goods' real value — it is unrealized intra-group profit. **The inventory overview uses value, not book amount.**

### 3.5 Data quality: 12 automated checks

| Level | Check | What it tests |
|---|---|---|
| `E` | Opening identity imbalanced | opening + in − out ≠ closing |
| `E` | Cross-month carry-forward mismatch | this month's opening ≠ last month's closing |
| `E` | Flow classification variance / unrecognized type | movement type not mapped |
| `E` | Intra-plant transfer nets non-zero | only one side of a transfer posted |
| `W` | On-hand closing qty = 0, amount ≠ 0 | quantity cleared, money not |
| `W` | Pricing anomaly / round not scheduled | `PRICE_TYPE='E'` or `LOOP_TIMES` null |
| `W` | Currency missing | exchange rate unavailable |

**`E` must be zero before publishing**; `W` is allowed but must be explained.

---

## 4. Deliverables

| Object | Description |
|---|---|
| `EDW_F_QTY_MAT` | Movement summary (quantity); source tag `1` system / `M` manual / `2` virtual transfer / `3` closed-order carry |
| `EDW_F_PRI_MAT` | Movement summary (amount), with cost element |
| `EDW_F_QTY_PSI_INV` / `EDW_F_PRI_PSI_INV` | On-hand quantity / amount ledger |
| `EDW_F_QTY_PSI_WOO` / `EDW_F_PRI_PSI_WOO` | WIP quantity / amount ledger |
| `EDW_F_QTY_PSI_REP` / `EDW_F_PRI_PSI_REP` | In-transit quantity / amount ledger |
| `EDW_F_QTY_WO_OUTPUT` | Order output |
| `EDW_F_PSI_RPT` | Report base table (three states × flow categories) |
| `EDW_F_PSI_CHK` | Data-quality results, including nine-step reconciliation |
| `CV_QTY_PSI_INV` / `CV_PSI_RPT` / `CV_PSI_CHK` | Report views |

---

## 5. Efficiency gains

| Area | Before | After | Gain |
|---|---|---|---|
| Month-end inventory report | Sites report, HQ consolidates, 3–5 days | Available right after the batch run | From monthly to T+1 |
| Negative stock | Manual tracing, often carried across months | Four-tier automatic balancing + filterable marker | From dozens a day to zero manual |
| Amount carry-forward | Finance computes weighted prices by category by hand | 30 automated rounds | Manual arithmetic error eliminated |
| Reconciliation | Two reports compared by eye | Nine-step decomposition, variance in two fixed rows | From a day to reading two rows |
| Data quality | Discovered when things break | 12 checks, `E` blocks publication | From firefighting to pre-emptive |
| Inventory definition | Book amount = inventory value | Book amount / internal-price component / value separated | No consolidation overstatement |
| Re-run | Avoided for fear of duplication | Delete-then-insert per month, idempotent | Re-runnable at any time |

---

## 6. Value

**Inventory has a reconcilable definition for the first time.** Finance, warehouse and cost accounting used to hold three definitions with no way to arbitrate; now every row satisfies an identity and any variance traces to a material and an order.

**Negative stock turns from "data error" into "explainable business fact".** Balancing documents carry a marker, so a clean report and a root-cause investigation coexist. Finance no longer rejects the whole report because of a negative.

**Consolidated inventory is no longer overstated.** Separating the internal-price component means the overview reflects real cost, not intra-group markup.

**Reconciliation turns from argument into reading a table.** Nine-step decomposition turns "300k off" into "step 04 is 300k off", assigning responsibility to a specific stage without a meeting.

---

## 7. Source code

### 7.1 Flow classification: one CASE decides the report semantics

```sql
-- Report flow codes: determine in/out first, then break down by business source
-- P98/S98 is the "unrecognized" bucket — should trend to zero; growth means a new pattern lacks a rule
CASE
    WHEN "MATS"."PSI_TYPE" = 'P' THEN
        CASE
            WHEN "MATS"."ASSOCIA" = '2' AND "MATS"."STEPS" = '18'          THEN 'P11'
            WHEN "MATS"."ASSOCIA" = '2' AND "MATS"."REP_ID" = 'Y'          THEN 'P13'
            WHEN "MATS"."ASSOCIA" = '2' AND "MATS"."REP_ID" NOT IN ('','X','Y') THEN 'P12'
            WHEN "MATS"."ASSOCIA" IN ('2','7')                             THEN 'P10'
            WHEN "MATS"."ASSOCIA" = '1' AND "MATS"."STEPS" = '17'          THEN 'P21'
            WHEN "MATS"."ASSOCIA" IN ('1','A')                             THEN 'P20'
            WHEN "MATS"."ASSOCIA" = '4'                                    THEN 'P30'
            WHEN "MATS"."ASSOCIA" = '9'                                    THEN 'P40'
            WHEN "MATS"."ASSOCIA" = '8' AND "MATS"."EX_WERKS" <> "MATS"."WERKS"  THEN 'P50'
            WHEN "MATS"."ASSOCIA" = '8' AND "MATS"."EX_MATNR" <> "MATS"."MATNR"  THEN 'P51'
            WHEN "MATS"."ASSOCIA" = '8' AND "MATS"."SOBKZ" <> "MATS"."EX_SOBKZ"  THEN 'P53'
            WHEN "MATS"."ASSOCIA" = '8'                                    THEN 'P55'
            ELSE 'P98'
        END
    ELSE
        CASE
            WHEN "MATS"."ASSOCIA" IN ('1','A') AND "MATS"."WOIN_TYPE" = 'B' THEN 'S11'
            WHEN "MATS"."ASSOCIA" IN ('1','A')                             THEN 'S10'
            WHEN "MATS"."ASSOCIA" = '3' AND "MATS"."REP_ID" NOT IN ('','X','Y') THEN 'S21'
            WHEN "MATS"."ASSOCIA" = '3'                                    THEN 'S20'
            WHEN "MATS"."ASSOCIA" = '4'                                    THEN 'S30'
            WHEN "MATS"."ASSOCIA" = '9' AND "MATS"."REP_ID" = 'X'          THEN 'S40'
            WHEN "MATS"."ASSOCIA" = '9'                                    THEN 'S41'
            ELSE 'S98'
        END
END                                                       AS "FLOW_CD"
```

### 7.2 Negative-stock balancing: transfer quantity = MIN(available, gap)

```sql
-- Transfer from a surplus (dept, order) to a negative one
-- MIN in both directions: never drive the source negative, never overfill the target
CASE
    WHEN "TRAS"."QTY_TRANS_ADD" <= "NEGA"."QTY_NEGA_ADD"
        THEN "TRAS"."QTY_TRANS_ADD"
    ELSE "NEGA"."QTY_NEGA_ADD"
END
-
CASE                                                -- subtract what has already been transferred
    WHEN "TRAS"."QTY_TRANS_ADD" - "TRAS"."QTY_TRANS"
       >= "NEGA"."QTY_NEGA_ADD" - "NEGA"."QTY_NEGA"
        THEN "TRAS"."QTY_TRANS_ADD" - "TRAS"."QTY_TRANS"
    ELSE "NEGA"."QTY_NEGA_ADD" - "NEGA"."QTY_NEGA"
END                                                   AS "QTY"
```

### 7.3 Round scheduling: negatives mean "excluded from valuation"

```sql
-- Four movement classes that need no valuation get negative rounds
UPDATE "EDW_F_QTY_MAT" SET "LOOP_TIMES" = -1         -- in-place transfer: location only, not value
 WHERE "TIME_YM" = :YM AND "LOOP_TIMES" IS NULL
   AND "ASSOCIA" = '8' AND "EX_SAME" = 'X';

UPDATE "EDW_F_QTY_MAT" SET "LOOP_TIMES" = -2         -- zero quantity: no amount impact
 WHERE "TIME_YM" = :YM AND "LOOP_TIMES" IS NULL
   AND "QTY" = 0 AND "SOURCE" <> '3';                -- except closed-order carry rows

UPDATE "EDW_F_QTY_MAT" SET "LOOP_TIMES" = -3         -- unknown direction / no pricing
 WHERE "TIME_YM" = :YM AND "LOOP_TIMES" IS NULL
   AND ("PSI_TYPE" IN ('Z','X') OR "PRICE_TYPE" IN ('0','E'));

UPDATE "EDW_F_QTY_MAT" SET "LOOP_TIMES" = -4         -- empty-location transfer: no counterpart
 WHERE "TIME_YM" = :YM AND "LOOP_TIMES" IS NULL
   AND "ASSOCIA" = '8' AND "EX_MATNR" = '';
```

### 7.4 Inventory value: removing unrealized internal profit

```sql
-- In-transit stock carries an "internal selling price" (P0 component) that is not
-- the goods' real value; the overview must use value, or consolidation is overstated
"AMT" - IFNULL("AMT_RP0", 0)                        AS "AMT_VAL"
```

### 7.5 Closing identity: verifying a whole ledger with one statement

```sql
-- Must hold for every state × plant × special stock × dept × material × currency
-- Otherwise it lands in EDW_F_PSI_CHK as an E-level "opening identity imbalanced"
SELECT "TIME_YM", "WERKS", "SOBKZ", "PRODE", "MATNR", "WAERS",
       SUM(CASE WHEN "FLOW_CD" = 'E99' THEN "QTY" ELSE 0 END)
     - SUM(CASE WHEN "FLOW_CD" = 'B00' THEN "QTY" ELSE 0 END)
     - SUM(CASE WHEN "FLOW_CD" LIKE 'P%' THEN "QTY" ELSE 0 END)
     + SUM(CASE WHEN "FLOW_CD" LIKE 'S%' THEN "QTY" ELSE 0 END)
     - SUM(CASE WHEN "FLOW_CD" LIKE 'Z%' THEN "QTY" ELSE 0 END)   AS "DIF_QTY"
FROM "EDW_F_PSI_RPT"
WHERE "TIME_YM" = :IN_YEARMONTH
GROUP BY "TIME_YM", "WERKS", "SOBKZ", "PRODE", "MATNR", "WAERS"
HAVING SUM(CASE WHEN "FLOW_CD" = 'E99' THEN "QTY" ELSE 0 END)
     - SUM(CASE WHEN "FLOW_CD" = 'B00' THEN "QTY" ELSE 0 END)
     - SUM(CASE WHEN "FLOW_CD" LIKE 'P%' THEN "QTY" ELSE 0 END)
     + SUM(CASE WHEN "FLOW_CD" LIKE 'S%' THEN "QTY" ELSE 0 END)
     - SUM(CASE WHEN "FLOW_CD" LIKE 'Z%' THEN "QTY" ELSE 0 END) <> 0;
```

---

*Upstream: see [02 Production & Cost](02-Production-and-Cost.md); downstream: see [01 Profit & Loss](01-Profit-and-Loss.md), [05 Sales & Revenue](05-Sales-and-Revenue.md)*
