# 02 · Production & Cost

> Output value is *computed*; cost is *rolled*. This section covers how much a bag is worth, what it cost, and whose book it lands on.
> Objects: `EDW_F_PRO_DAILY` / `EDW_F_CO_WO_HOUR` / `EDW_F_QTY_WO_OUTPUT` / `EDW_F_PRI_MAT` / `EDW_F_PROFIT_PRO_MAT`

---

## 1. The problem

### 1.1 "Which production department does this workshop belong to?" — the org dimension has to hold up first

The group's unit of appraisal is the **production department** (roughly a plant area or a business unit), but ERP only has **plant + work center**. The relationship is not one-to-one:

- One plant may host five production departments
- One production department may span two plants
- The "plant" of an outsourced operation is actually at the supplier
- Packaging work centers are placeholders (`#NA01` / `#NA02`), not real departments

**If the department is wrong, every downstream allocation and margin is wrong.** This is the first problem that must be solved.

### 1.2 "Whose output value is the semi-finished goods?" — bare shell vs finished

Luggage manufacturing is **staged**:

```
Cut parts (X) → Bare shell (B, sewn only) → Finished goods (hardware, lining, packing)
```

Bare shells are booked into stock tagged `Z2`, then consumed by the finished-goods workshop. But **output value is recorded only on the finished-goods order**, so the bare-shell workshop has no output value and its margin comes out negative.

### 1.3 "Where does the unit price come from?" — there is no standard price

SAP has no concept of "output value"; it only records cost. Computing output value requires a unit price, and the reality is:

- Most SKUs have no standard cost
- Those with sales orders can use the order price
- Legacy products, samples, internal orders have none
- The India plant is not in SAP at all

**One pricing rule cannot cover all cases.** Pricing must be layered.

### 1.4 "How much of the cost is material and how much is labour?"

When asked "why did this bag's cost go up", answering "material went up" is useless. The answer must be "one component's purchase price rose by 0.8 yuan".

But cost is rolled into a single total; decomposing it to components requires **layer-by-layer BOM reconstruction**.

### 1.5 "On what basis are these hours?" — the allocation driver for overhead

Overhead is allocated by hours, so where do hours come from? Shop-floor reporting is incomplete, so they must be derived:

```
hours = output qty × standard hours per unit × headcount on line ÷ efficiency
```

Four parameters, any of which may be missing.

---

## 2. The approach

### 2.1 Make the org dimension a "coded rule", not a mapping table

Every production department uses an **8-digit code** where each block carries meaning:

```
1 1 0 1 0 2 0 3
─ ─ ─ ─ ─ ─ ─ ─
│ │ └─┬─┘ └─┬─┘
│ │   │     └── workshop (2)
│ │   └──────── production department (2)
│ └──────────── country (2)
└────────────── business segment (2)
```

**Three benefits:**

1. **Outsourcing is detected by position** — digits 5–6 = `08` means outsourced, no extra flag needed
2. **Hierarchy aggregation by `LIKE` prefix** — `11%` segment, `1102%` country, `110102%` department
3. **New departments need no code change** — number it per the rule and add a CSV row

One iron rule: **reports only accept leaf nodes**. Parent nodes exist for aggregation and must not carry data, otherwise the same amount is counted twice.

### 2.2 Order attribution: rank by strength of evidence, not if-else

One order may yield several clues pointing at different departments. Take them from strongest to weakest:

| Priority | Basis | Why |
|---|---|---|
| 1 | Operation's work center → department mapping | Most direct — the machine it ran on |
| 2 | Supplier → attached workshop | Outsourced operations; six internal suppliers each map to a workshop |
| 3 | Plant → country / site | Fallback, site-level precision only |
| 4 | Segment fallback node | Undeterminable — goes to "other" |

**A trap in priority 1**: one order has multiple operations that may belong to different workshops. **Prefer the in-house operation**, never the outsourced one — otherwise the whole order is classified as outsourced.

Placeholders like `#NA01` / `#NA02` must be excluded at step 1; they are not departments.

### 2.3 Output-value pricing: three-tier waterfall + validity filtering

```
① Sales order price (latest valid mass-production price)
      ↓ not available
② Manual output-value ledger (IONE upload)
      ↓ not available
③ Current-month sales invoice average
      ↓ not available
④ Output value = 0, triggers monitoring alert
```

**Four classes of "dirty price" must be removed before taking an order price**, otherwise output value is badly distorted:

| Dirty price | Detection | Why exclude |
|---|---|---|
| Sample order | Amount = 0 | No commercial price |
| Pre-production placeholder | USD and unit price = 1 / 0.1 / 0.01 | System placeholder, not a real price |
| Intercompany order | Customer ID starts with `C` | Transfer price with policy pricing |
| Trial / small order | First order quantity ≤ 2000 | Prototype price, not mass production |

```sql
CASE
    WHEN "KWMENG" <= 2000            THEN 'N'     -- trial order
    WHEN "KUNNR" LIKE 'C%'          THEN 'N'     -- intercompany
    WHEN "NETWR" = 0                THEN 'N'     -- sample
    WHEN "WAERK" = 'USD'
     AND ROUND("NETWR" * 100 * POWER(0.1, "CURRDEC"), 2) = ROUND("KWMENG" * 100, 2)
                                    THEN 'N'     -- placeholder price
    ELSE 'Y'
END                                                AS "IS_VALID"
```

### 2.4 Hours: derive from "output × standard × headcount ÷ efficiency", not from reporting

```
Hours before efficiency VGW_BEF = qty × standard hours per unit × headcount on line
Hours after efficiency  VGW_TOT = VGW_BEF ÷ production efficiency
```

- **Standard hours per unit** (`AFVV.VGW01`) comes from the routing — the IE department's theoretical value
- **Headcount on line** comes from shop-floor submission (IONE upload), reflecting actual staffing
- **Production efficiency** comes from the efficiency ledger, reflecting actual skill level

**Why two hour figures?** The first is "what it should have taken", the second is "what it actually took". Overhead allocation uses the second, because expense follows actual input; efficiency analysis uses the first, because it compares against the theoretical.

**Cut-part materials (type X) are fixed at efficiency = 1** — cutting is machine work where operator skill barely matters.

### 2.5 Cost: eight elements plus layer-by-layer reconstruction

Material cost is composed of exactly eight cost elements:

```
M0 material + M1 input + M2 replenishment + QM processing (material)
+ C4 inbound logistics + PS/P0/PG intercompany
```

**Why is inbound logistics part of material cost?** Because it occurs at procurement — the cost of getting material into the plant. It should travel with the material into product cost, not be expensed in one period.

**Why are intercompany items (P0/PB/PG/PS) also in material cost?** Because they are elimination counterparts to material cost and must appear paired with it; listed separately they would break the comparability of the material cost subtotal.

---

## 3. How it was built

### 3.1 Order attributes (inventory ledger, section 01)

```
AFKO / AUFK (order header)
   + AFVC (operations)  + CRHD (work centers)
   + RESB (reservations) + JEST/JCDS (status: closed?)
   + EKKO/EKPO (purchase orders, to detect outsourcing)
        ↓
   order attributes: department / workshop / leading order / bare-shell flag / closed status / outsourced flag
        ↓
   TMP_F_QTY_DWO (order attribute staging, retained monthly)
```

### 3.2 Output value (daily)

```
Completed / standard-outsourced quantity (by day)
   × unit price (three-tier waterfall)
   × exchange rate (plant local currency → CNY)
        ↓
EDW_F_PRO_DAILY (daily output value)
        ↓
EDW_F_PRO_DAILY_ADJ (adjustment layer: outsourcing adjustments, virtual orders, source-outsource offsets)
```

**Why daily granularity?** Because management wants daily profit. Monthly granularity means you see the problem at month end, too late.

**Why an adjustment layer?** Because outsourced output value belongs elsewhere: it must land on the **actually manufacturing department**, not the supplier on the purchase order. Keeping adjustments in a separate table means "system-computed" and "manually adjusted" never blur together.

### 3.3 Hours (BOM explosion × operation standard hours)

```
Finished-goods order
   ↓ BOM explosion (STKO/STPO/STAS/MAST + MKAL production version)
Components + quantities
   ↓ × operation standard hours (AFVV.VGW01)
Standard hours total
   ↓ × output qty × headcount ÷ efficiency
EDW_F_CO_WO_HOUR
```

**The hard part of BOM explosion is validity.** SAP keeps multiple BOM versions; the same material uses different BOMs at different dates. Getting the validity boundary wrong breaks everything:

```sql
-- Valid-to = the next version's valid-from date; 99991231 if none
IFNULL((SELECT MIN("STXX"."DATUV")
          FROM "ODS_F_S_STAS" AS "STXX"
         WHERE "STXX"."STLNR" = "STAS"."STLNR"
           AND "STXX"."STVKN" = "STAS"."STVKN"
           AND "STXX"."LKENZ" = 'X')       -- deleted version acts as the boundary marker
      , '99991231')                        AS "DATUB"
```

> This relies on a SAP behaviour: **deleting a BOM version does not physically delete it, it inserts a row with `LKENZ='X'`**. If a future release changes that, this breaks silently — which is why a dedicated monitor watches for "orders with no hours".

### 3.4 Layer-by-layer material cost

```
Top:    finished-goods order
  ├─ Middle: bare shells / cut parts consumed (no value on this row)
  └─ Bottom: components of the bare shell (actual value carrier)
```

| Case | Expansion | Precision |
|---|---|---|
| **In-set** (same leading order) | Take the child order's cumulative transfer × take-up ratio | Exact at order level |
| **Out-of-set** (drawn from stock) | Weighted average across producing orders of the same material | Approximate |

**Why is out-of-set limited to an average?** Because at issue time it is no longer knowable which order produced the stock — SAP holds no FIFO batch assignment. The weighted average is **the least-bad choice under missing information**, with a predictable bias direction (neither systematically over- nor under-stated).

### 3.5 Outsourcing cost capture

Three forms, each captured differently:

| Form | Flag | Cost composition |
|---|---|---|
| **Standard outsourcing** | `ELEM_GP='PB'` | Material + processing fee (whole order outsourced) |
| **Operation outsourcing** | `ELEM_GP='PG'` | Material + processing fee for that operation |
| **Operation outsourcing (fee in material)** | `ELEM_GP='QM'` | Included in material cost, not in processing fee |

One special case: **certain external plants take only the Kingdee direct-labour figure and not the SAP processing fee** — because that cost was already recorded in Kingdee and would otherwise be double counted. Such business exceptions are not hard-coded; they live on the supplier-to-workshop table (`SHOPNU`), so adding a new external plant is one configuration row.

---

## 4. Deliverables

| Object | Description |
|---|---|
| `EDW_F_PRO_DAILY` | Daily output value: qty × three-tier price × FX, by day |
| `EDW_F_PRO_DAILY_ADJ` | Adjustment layer: outsourcing / virtual orders / source-outsource offsets |
| `EDW_F_CO_WO_HOUR` | Order hours: before efficiency / after efficiency / excluded hours |
| `EDW_F_QTY_WO_OUTPUT` | Order output: completed quantity by order × material |
| `EDW_F_PRI_MAT` | Amount ledger: amount per movement, with the 8 material elements |
| `EDW_F_PROFIT_PRO_MAT` | Material cost detail: expanded to components, max 8 levels |
| `TMP_F_QTY_DWO` | Order attributes: department / workshop / outsourced flag / closed status |

---

## 5. Efficiency gains

| Area | Before | After | Gain |
|---|---|---|---|
| Output value | Sites report quantity, HQ multiplies price, price by asking around | T+1 automated, three-tier pricing + dirty-price filter | From monthly to daily |
| Order attribution | Human judgement, monthly disputes | Four-level evidence chain + rule-based fallback | Disputes become "which level hit" |
| Hours | Shop-floor reporting, heavily incomplete | Derived from qty × standard × headcount ÷ efficiency | Coverage from partial to full |
| Material drill-down | Layer by layer in ERP, 20 minutes per bag | Expanded to 8 levels in the report | Triage from days to minutes |
| Outsourcing cost | Buried in overhead, indistinguishable | Separated into QP/QC/QM/PB/PG | Outsourcing margin appraisable separately |
| New department | Code change + view change | 8-digit numbering + one CSV row | From release to configuration |

---

## 6. Value

**"Output value" exists in the system for the first time.** Previously finance estimated it in Excel with monthly definition drift; now it is traceable — every figure traces to an order, a price and a rate on a specific date.

**Bare-shell workshops have an independent basis for appraisal.** With ratio-based value splitting, semi-finished workshops are no longer pure cost centers but margin-bearing units — a substantive change in a multi-workshop industry like luggage.

**Cost drills down to components, so quality problems become money.** A bad hardware batch causing rework used to be measured in "rework hours"; now it can be measured as "how much this batch raised material cost for this SKU".

**Hours change from reported data to derived data.** Reporting is never complete, but output is, BOM is, and standard hours are. Deriving the incomplete from the complete is more reliable than waiting for submissions.

---

## 7. Source code

### 7.1 Three-tier pricing: filter dirty prices first, then take the latest

```sql
-- Find the "latest valid mass-production price" among sales orders
-- Flag validity first, then rank and take the first row — the order must not be reversed
SELECT
    "VBAP"."MATNR", "VBAP"."PRODE",
    "VBAP"."NETWR" / NULLIF("VBAP"."KWMENG", 0)          AS "UNIT_PRICE",
    ROW_NUMBER() OVER (
        PARTITION BY "VBAP"."MATNR", "VBAP"."PRODE", "VBAP"."IS_MASS"
        ORDER BY "VBAP"."ERDAT" DESC)                    AS "ROWNUM"
FROM (
    SELECT
        "VBAP".*,
        CASE
            WHEN "VBAP"."KWMENG" <= 2000                 THEN 'N'   -- trial / prototype
            WHEN "VBAK"."KUNNR" LIKE 'C%'                THEN 'N'   -- intercompany
            WHEN "VBAP"."NETWR" = 0                      THEN 'N'   -- sample
            WHEN "VBAP"."WAERK" = 'USD'
             AND ROUND("VBAP"."NETWR" * 100
                       * POWER(0.1, IFNULL("CURX"."CURRDEC", 2)), 2)
               = ROUND("VBAP"."KWMENG" * 100, 2)         THEN 'N'   -- placeholder 1 / 0.1 / 0.01
            ELSE 'Y'
        END                                              AS "IS_VALID"
    FROM "ODS_F_S_VBAP" AS "VBAP"
    INNER JOIN "ODS_F_S_VBAK" AS "VBAK"
            ON "VBAK"."VBELN" = "VBAP"."VBELN"
    LEFT  JOIN "ODS_D_S_TCURX" AS "CURX"
            ON "CURX"."CURRKEY" = "VBAP"."WAERK"
) AS "VBAP"
WHERE "VBAP"."IS_VALID" = 'Y';
```

### 7.2 Hours: dual basis

```sql
-- Before efficiency: theoretical hours (for efficiency analysis)
CASE WHEN "MARA"."PRO_TYPE" <> 'X' AND IFNULL("EFFI"."EFFIC", 0) = 0
     THEN 0                                          -- non-cut-part with no efficiency data → exclude
     ELSE "MATD"."QTY" * "AFVV"."VGW01" * IFNULL("ONLI"."ONNUM", 0)
END                                                   AS "VGW_BEF"

-- After efficiency: actual hours (for overhead allocation)
CASE WHEN "MARA"."PRO_TYPE" <> 'X' AND IFNULL("EFFI"."EFFIC", 0) = 0
     THEN 0
     ELSE "MATD"."QTY" * "AFVV"."VGW01" * IFNULL("ONLI"."ONNUM", 0)
        / IFNULL("EFFI"."EFFIC", 1)                   -- divide by efficiency; cut parts fixed at 1
END                                                   AS "VGW_TOT"
```

> When headcount is missing, `ONNUM=0` makes hours zero — **deliberate, not a bug**.
> "No headcount" means "this workshop did not submit". Zero makes overhead fail to allocate and the residual exposes it; a default value would hide the error.

### 7.3 BOM validity: deletion flag as the end boundary

```sql
-- SAP marks a deleted BOM version with a LKENZ='X' row; that row's valid-from date
-- is the previous version's valid-to date
IFNULL((SELECT MIN("STXX"."DATUV")
          FROM "ODS_F_S_STAS" AS "STXX"
         WHERE "STXX"."MANDT" = "STAS"."MANDT"
           AND "STXX"."STLNR" = "STAS"."STLNR"
           AND "STXX"."STLAL" = "STAS"."STLAL"
           AND "STXX"."STVKN" = "STAS"."STVKN"
           AND "STXX"."STLKN" = "STAS"."STLKN"
           AND "STXX"."LKENZ" = 'X'), '99991231')     AS "DATUB"
```

### 7.4 Material cost scaling: keeping drill-down tied to the GL

```sql
-- After layered expansion, child rows must be scaled proportionally to the
-- parent's consumed amount; otherwise the layer sum ≠ P&L material cost
"ROW"."AMT" * "HEAD"."AMT_H" / NULLIF("HEAD"."AMT_SUM", 0)   AS "AMT_SCALED"
```

---

*Upstream: see [03 Inventory](03-Inventory.md) (where quantity and amount originate); downstream: see [01 Profit & Loss](01-Profit-and-Loss.md)*
