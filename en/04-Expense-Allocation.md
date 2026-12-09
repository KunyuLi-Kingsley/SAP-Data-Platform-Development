# 04 · Expense Allocation

> Finance books expenses on cost centers; management wants "how much overhead is in this product". The gap between them is allocation.
> Objects: `EDW_F_CO_ALLO_BEF` / `EDW_F_CO_ALLO_AFT` / `ODS_F_M_CO_ALLO_RULE_A|B` / `SP_EDW_F_CO_ALLO_A|M|N|Z`

---

## 1. The problem

### 1.1 Expenses stop at cost centers and never reach products

An expense document in SAP looks like this:

```
Dr  Manufacturing overhead – utilities  12,000   Cost center: a workshop
```

What management wants:

```
Overhead allocated to this bag model = 3.2 yuan per unit
```

**The missing link is the allocation driver**: on what basis is 12,000 given to this order rather than that one?

### 1.2 The driver changes every month

- A new site starts production → one more allocation target
- Two departments merge → the scope changes
- A cost category changes definition → from hours to output value
- A cost center is retired → it must exit allocation

Hard-coding the rules means **editing code monthly and regression-testing the whole chain**. That does not survive business tempo.

### 1.3 Four expense natures, four different treatments

| Nature | Example | Capture |
|---|---|---|
| **Manufacturing overhead** | Workshop utilities, depreciation, consumables | Allocate by hours to orders, into product cost |
| **Inbound logistics** | Import freight, customs clearance | Allocate by purchase amount to materials, into material cost |
| **Period expenses** | Admin salaries, selling expenses, marketing | Allocate by output value / revenue to products; stay in expenses, not cost |
| **Pattern-room expenses** | Prototyping, pattern-maker salaries | First by hours to brand, then by output value to product |

**Handled in one block, at least one of them is wrong.** So they are separated into segments.

### 1.4 Advanced payments: China pays, Indonesia/India does the work

There are intra-group arrangements where a Chinese entity pays certain expenses on behalf of plants in Indonesia and India, but those expenses **belong in the recipient's product cost**.

The discriminator is on the cost element:

| Cost element | Context | Lands in |
|---|---|---|
| `F0401` | Own overhead | Advanced `C5` / local `C2` |
| `F0402` | Public overhead | Advanced `C6` / local `C3` |

**Advanced payments exist only for Indonesia and India** — China is the paying side, so it has none.

### 1.5 Where does unallocatable money go?

Some expenses **cannot be allocated by definition**:

- Logistics, but no purchase receipt this month (base = 0)
- Overhead, but the workshop had no hours (base = 0)
- Period expense, but no output value and no revenue
- Pattern room, but no pattern-room hours

**This money can neither vanish nor be force-fitted.** Force-fitting distorts product margin; vanishing breaks the GL.

---

## 2. The approach

### 2.1 Two stages: first "whose", then "how"

```
Stage 1: Rule A — attribution
    cost center + account  →  segment / functional area / allocation method
    (e.g. a workshop cost center + utilities → segment 11 / functional area F0401 / by hours)

Stage 2: Rule B — driver
    functional area  →  production department group + method + base type
    (e.g. F0401 → department group <group code> / by hours / base = WO_SHOPNU hours)
```

**Why split in two?**

- Rule A asks "which part of the business does this expense belong to" — an **accounting judgement**
- Rule B asks "how should this segment's expense be split" — a **management judgement**

Different people maintain them, at different frequencies. Split, and changing the driver no longer touches attribution.

### 2.2 Matching priority: exact → ALL fallback → residual

```
cost center + account, exact match
      ↓ none
cost center + RACCT='ALL', fallback
      ↓ none
residual (unallocated)
```

**Key design: adding one exact rule overrides an older ALL fallback without deleting it.**

Because matching is exact-first, a newly added exact row wins. The rule table can therefore be **append-only**, and historical rules remain available to explain "why it was allocated that way last year".

### 2.3 Rules snapshotted monthly, not "latest version"

The rule table carries three date fields:

```sql
"TIME_YM"                                -- snapshot month
"BEGIN_YM" / "END_YM"                    -- effective range
```

```sql
AND "RUL"."TIME_YM" = :IN_YEARMONTH                          -- take this month's snapshot
AND :IN_YEARMONTH BETWEEN "RUL"."BEGIN_YM" AND "RUL"."END_YM" -- and within its validity
```

**Why not the latest version?** Because historical re-runs must work. Re-running August 2025 must use August 2025's rules — otherwise the re-run disagrees with the report issued at the time, and audit fails.

### 2.4 Residuals: four classes, listed separately, never flattened

| Residual | Expense | Why it cannot be allocated |
|---|---|---|
| `1Z` | Inbound logistics | No purchase receipt this month |
| `2Z` | Overhead / labour | No hours this month (or order scope not configured) |
| `3Z` | Period expenses | No output value and no revenue |
| `4Z` | Pattern room | No pattern-room hours |

**Residuals land on their own row in `EDW_F_CO_ALLO_AFT`, `DESP_TYPE='xZ'`, with no cost element.**

So they neither enter product cost (margin unaffected) nor disappear (GL ties), and they remain separately visible in the report.

### 2.5 Allocation algorithm: share + residual to the first row

```
allocated amount = total to allocate × this row's base ÷ group base total
```

Rounding to 4 decimals leaves a remainder; **the remainder is given to the row with the largest base in one go**:

```sql
"SUB_VAL"
  + CASE WHEN "ROWNUM" <> 1 THEN 0
         ELSE - SUM("SUB_VAL") OVER (PARTITION BY allocation group) + "TOT_VAL"
    END
```

**Why the largest base?** Smallest relative error. Given to the smallest row, the result can go from 0.0001 to −3000 — visibly absurd.

---

## 3. How it was built

### 3.1 Before allocation: build the expense pool (segment A)

```
ODS_F_S_ACDOCA (GL documents)
   ↓ expense accounts only (starting with 5/6/8)
   ↓ remove special items (see below)
   ↓ Rule A tags: segment / functional area / method
   ↓ Rule B tags: department group / base type
EDW_F_CO_ALLO_BEF (pre-allocation)
```

**"Removing special items" is the most laborious part**, because every line was confirmed with the business:

| Removed | Reason |
|---|---|
| From 2026, specific supplier offsets within one company's logistics | Cleared to other operating cost at month-end; previously deducted manually |
| From 2026, consumables on internal orders at one company | Pattern-room sampling, already in product cost |
| From 2026, mould fees for a specific functional area and supplier | Business confirmed exclusion from this definition |
| Inventory scrap / count variance (production cost centers) | Reclassified to impairment; not overhead allocated by hours |

**These are not hard-coded, but written as conditional `NOT (...)` blocks, each with a date and a comment.** Business exceptions expire — not applicable in 2025, effective in 2026 — and hard-coding them would corrupt historical re-runs.

```sql
-- Every exception carries an effective month, so it lapses automatically on historical re-runs
AND NOT (:IN_YEARMONTH >= '202601'
     AND "ACDO"."RBUKRS" IN ('<company A>', '<company B>')
     AND "ACDO"."RACCT" LIKE '8005%'
     AND IFNULL("ACDO"."GKONT", '') IN ('<supplier>'))
```

### 3.2 Overhead allocation (segment M): by hours / purchase amount

```
01 Inbound logistics (functional area F0801)
    To allocate : EDW_F_CO_ALLO_BEF where DESP_TYPE_A='G'
    Base        : TMP_F_CO_ALLO_RATIO_PUR purchase amount × current-month FX
    Matching    : same company + the purchase's trade terms belong to this expense's logistics band
    Lands on    : material / dept / leading order / brand, cost element C4

02 Own overhead / public overhead / direct labour (F0401 / F0402 / F0403 / F05)
    To allocate : expenses in those functional areas
    Base        : EDW_F_CO_WO_HOUR hours
    Lands on    : order / material, cost elements C2/C3/C5/C6/L1
```

**A 22 GB memory trap was hit here.**

Segment 02 originally used `OR … IN (subquery)` for scope matching; HANA materialized the whole block and the single statement hit 22 GB before being killed. Rewritten as **build a mapping table first, then equi-join** — same result, memory bounded.

> Lesson: **HANA's materialization strategy for nested subqueries cannot be judged by "looks equivalent"**. After any rewrite, check actual memory and elapsed time.

### 3.3 Period expense allocation (segment N): by output value / revenue

```
03 Plant support / 2B support / group support / BU expenses
    03.09.01 by output value
    03.09.02 by revenue (no revenue this month → other months of the year → designated customer)
    03.09.99 unallocated to 3Z

04 Pattern-room expenses
    04.09.01 first by pattern-room hours to brand, then by output value to product
    04.09.02 by output value
    04.09.03 by revenue (same fallback chain)
    04.09.99 unallocated to 4Z
```

**The three-level revenue fallback chain is the essence of this segment:**

```
current-month revenue share
   ↓ no revenue at all this month (e.g. plant shutdown)
revenue share of the other months of the year
   ↓ none this year either
designated customer (configured)
   ↓ still none
residual 3Z
```

**Why the middle level?** Because "no revenue this month" and "no revenue for this product" are different things. The former is timing (use other months); the latter is a business issue (only a residual will do).

### 3.4 Allocation close-out (segment Z): land what cannot be allocated

```sql
-- residual = pre-allocation total − already allocated total
-- implemented as UNION ALL + negation + GROUP BY + HAVING <> 0
SELECT ... SUM("HSL") FROM (
    SELECT ... "HSL"       FROM "EDW_F_CO_ALLO_BEF" WHERE "SAC_FUNCTION" = 'F0801'
    UNION ALL
    SELECT ... "HSL" * -1  FROM "EDW_F_CO_ALLO_AFT" WHERE "SAC_FUNCTION" = 'F0801'
) GROUP BY ... HAVING SUM("HSL") <> 0
```

**Four residual classes run separately** (`1Z` / `2Z` / `3Z` / `4Z`), each mapped to a functional-area group. So the report can show "how much logistics went unallocated" and "how much overhead went unallocated" separately.

### 3.5 Allocation anomaly monitoring (M13)

A residual is not automatically wrong; the question is **whether it should exist**. So a dedicated monitor exists:

| Alert type | What it checks |
|---|---|
| `UNALLOC` | Segment-11 expenses not allocated: one row per residual class |
| `SECTION_00` | Segment-11 cost center landed in segment 00 (Rule A not configured, or Rule B missing) |
| `WRONG_BASE` | Wrong site after allocation (a China site's expense allocated to Indonesia) |

**Several business-confirmed whitelist cases:**

- India's `1Z` is not alerted — India's inbound logistics is already inside the manually uploaded material cost, there is no purchase receipt in SAP, and a full `1Z` every month is **the expected result**
- Only `F0101 / F0401 / F0402 / F0403 / F05` are checked for site correctness; `F0102` and others are allowed to cross sites

**`2Z` is further split by cause:**

```
Order scope not configured  → Rule A allocates by hours, but the order scope is blank, so no hour can ever match
Workshop has no hours       → rule configured, but the workshop genuinely had no output
```

The two require completely different handling: the first is a **configuration** problem (add one row), the second a **business** problem (ask the workshop why there was no output).

---

## 4. Deliverables

| Object | Description |
|---|---|
| `EDW_F_CO_ALLO_BEF` | Pre-allocation: expense pool + attribution tags |
| `EDW_F_CO_ALLO_AFT` | Post-allocation: split to material / order / brand / customer, with cost element |
| `ODS_F_M_CO_ALLO_RULE_A` | Rule A: cost center + account → segment / functional area |
| `ODS_F_M_CO_ALLO_RULE_B` | Rule B: functional area → department group / method |
| `ODS_F_M_CO_ALLO_RATIO_B/C` | Allocation ratios (manually maintained fixed shares) |
| `CV_CO_ALLO_BEF` / `CV_CO_ALLO_AFT` | Expense detail views (before / after allocation) |
| `EDW_F_MON_ALERT` | Allocation anomaly alerts |

---

## 5. Efficiency gains

| Area | Before | After | Gain |
|---|---|---|---|
| Rule maintenance | Inside SQL, one release per change | Rule table + monthly snapshot, add a row and it applies | From code change to configuration |
| Definition traceability | Result only, no rationale | Rules A and B both queryable | Every figure traces to a rule row |
| Historical re-run | Avoided, rules already overwritten | Monthly snapshots, re-run uses period rules | Audit reproducible |
| Residual handling | Manual difference hunting and journal entries | Four automated classes, listed separately | From a day to zero manual |
| Anomaly detection | Discovered at month-end when numbers look wrong | M13 monthly automated sweep + push notification | From after-the-fact to pre-emptive |
| Advanced-payment detection | Manual flagging | Cost element `F0401/F0402` decides automatically | Human omission removed |
| Expense drill-down | Total only | Before/after allocation tables comparable | Allocation process transparent |

---

## 6. Value

**Expenses can explain "why this much was allocated to me".** Business used to ask why their workshop got 300k and finance could only say "the system computed it"; now it traces to the rule, the method, the base, and what other workshops in the same group received.

**Rule changes no longer need a release.** This was the most tangible improvement in the whole system — the first version hard-coded rules in SQL and was changed three times in a month; rule-table-driven, a business-confirmed change is one configuration row and **historical months are unaffected**.

**Advanced payments move from human judgement to code.** Indonesia and India advanced overhead used to be picked out by hand; now the cost element `F0401/F0402` decides `C5/C6` versus `C2/C3` automatically. One manual step fewer, one class of dispute fewer.

**Residuals move from "must be zero" to "must be explained".** Residuals are allowed but must be caught by monitoring and explained by business. India's full `1Z` is whitelisted as expected; a workshop's `2Z` is an alert. **Same residual, completely different treatment — that is what makes the design useful.**

---

## 7. Source code

### 7.1 Rule matching: exact first, ALL as fallback

```sql
-- RUL1 = exact match (cost center + account)
-- RUL2 = fallback (cost center + RACCT='ALL'), effective only when RUL1 missed
-- Effect: adding one exact rule overrides the old fallback without deleting it
FROM "ODS_F_S_ACDOCA" AS "ACDO"
LEFT JOIN "ODS_F_M_CO_ALLO_RULE_A" AS "RUL1"
       ON "RUL1"."RCNTR"    = "SF_EDW_TRIMZERO"("ACDO"."RCNTR")   -- trim leading zeros before matching
      AND "RUL1"."RACCT"    = "ACDO"."RACCT"
      AND "RUL1"."TIME_YM"  = :IN_YEARMONTH                        -- this month's snapshot
      AND :IN_YEARMONTH BETWEEN "RUL1"."BEGIN_YM" AND "RUL1"."END_YM"
LEFT JOIN "ODS_F_M_CO_ALLO_RULE_A" AS "RUL2"
       ON "RUL2"."RCNTR"    = "SF_EDW_TRIMZERO"("ACDO"."RCNTR")
      AND "RUL2"."RACCT"    = IFNULL("RUL1"."RACCT", 'ALL')        -- ★ fall back to ALL when RUL1 missed
      AND "RUL2"."TIME_YM"  = :IN_YEARMONTH
      AND :IN_YEARMONTH BETWEEN "RUL2"."BEGIN_YM" AND "RUL2"."END_YM"
```

### 7.2 Allocation: share + residual to the first row

```sql
-- Step 1: allocate by base share, ROUND to 4 decimals; rank each row at the same time
SELECT
    "ABEF"."RBUKRS", "ABEF"."RCNTR", "ABEF"."RACCT", "ABEF"."SAC_FUNCTION",
    "ABEF"."TOT_VAL",
    IFNULL(ROUND("ABEF"."TOT_VAL" * "RATI"."DSP_VAL"
                 / SUM("RATI"."DSP_VAL") OVER (
                       PARTITION BY "ABEF"."RBUKRS", "ABEF"."RCNTR",
                                    "ABEF"."RACCT", "ABEF"."SAC_FUNCTION"), 4), 0)
                                                              AS "SUB_VAL",
    ROW_NUMBER() OVER (
        PARTITION BY "ABEF"."RBUKRS", "ABEF"."RCNTR",
                     "ABEF"."RACCT", "ABEF"."SAC_FUNCTION"
        ORDER BY "RATI"."DSP_VAL" DESC)                       AS "ROWNUM"   -- largest base = 1
FROM "EDW_F_CO_ALLO_BEF" AS "ABEF"
INNER JOIN ( /* allocation base: hours / purchase amount / output value / revenue */ ) AS "RATI"
        ON /* same company + same driver dimension */
WHERE "ABEF"."TIME_YM" = :IN_YEARMONTH
```

```sql
-- Step 2: the first row absorbs the whole remainder, so each group sums exactly to TOT_VAL
"ABEF"."SUB_VAL"
  + CASE WHEN "ABEF"."ROWNUM" <> 1 THEN 0
         ELSE - SUM("ABEF"."SUB_VAL") OVER (
                    PARTITION BY "ABEF"."RBUKRS", "ABEF"."RCNTR",
                                 "ABEF"."RACCT", "ABEF"."SAC_FUNCTION")
              + "ABEF"."TOT_VAL"
    END                                                       AS "SUB_VAL_FIXED"
```

> The partition columns must match step 1 **exactly**; one missing column mixes groups. Such a bug never raises an error — it just makes the total slightly off, and is extremely hard to spot.

### 7.3 Residual: plug from BEF minus AFT

```sql
-- residual = pre-allocation total − already allocated total (negated and summed)
-- four classes, distinguished by IN_DESP_TYPE over functional areas
SELECT "TAIL".*, SUM("TAIL"."HSL") AS "HSL"
FROM (
    SELECT ..., "HSL"       -- pre-allocation: positive
      FROM "EDW_F_CO_ALLO_BEF"
     WHERE "TIME_YM" = :IN_YEARMONTH
       AND (:IN_DESP_TYPE = '1Z' AND "SAC_FUNCTION" = 'F0801'
         OR :IN_DESP_TYPE = '2Z' AND "SAC_FUNCTION" IN ('F0401','F0402','F0403','F05')
         OR :IN_DESP_TYPE = '3Z' AND "SAC_FUNCTION" IN ('F0101','F0102','F0103','F0104','F03','F9901','F9902')
         OR :IN_DESP_TYPE = '4Z' AND "SAC_FUNCTION" = 'F02')
    UNION ALL
    SELECT ..., "HSL" * -1  -- already allocated: negative
      FROM "EDW_F_CO_ALLO_AFT"
     WHERE "TIME_YM" = :IN_YEARMONTH
       AND ( /* same conditions */ )
) AS "TAIL"
GROUP BY "TAIL"."RBUKRS", "TAIL"."PRCTR", "TAIL"."RCNTR",
         "TAIL"."RACCT", "TAIL"."SOURCE", "TAIL"."SAC_FUNCTION", "TAIL"."RHCUR"
HAVING SUM("TAIL"."HSL") <> 0;      -- zero means balanced, no residual row
```

### 7.4 Period expenses: three-level revenue fallback

```sql
-- revenue this month → use this month's share
-- no revenue this month → use the other months of the year (HS_BEGIN_YM ~ HS_END_YM)
-- neither → designated customer
-- still none → residual 3Z
CASE WHEN "SECN"."TIME_YM" = :IN_YEARMONTH
     THEN 'C'                       -- C = current month
     ELSE 'H'                       -- H = other months of the year (fallback)
END                                                    AS "SRC"
```

```sql
-- Current month and fallback must not be mixed: one cost center uses exactly one base set
-- Otherwise the same expense is allocated twice — once by this month's share, once by the others
AND ( "ABEF"."SECN_SRC" = 'C' AND "ABEF"."HAS_CUR" = 1
   OR "ABEF"."SECN_SRC" = 'H' AND "ABEF"."HAS_CUR" = 0 )
```

### 7.5 Advanced payments: decided by cost-element code, not manual flags

```sql
-- The cost element decides the target column
-- F0401 own overhead:   advanced → C5, otherwise C2
-- F0402 public overhead: advanced → C6, otherwise C3
-- Advanced payments exist only for Indonesia and India; blank treated as local
CASE WHEN "ABEF"."SAC_FUNCTION" = 'F0401'
       AND "CC"."IS_ADVANCE" = 'X' THEN 'C5'
     WHEN "ABEF"."SAC_FUNCTION" = 'F0401' THEN 'C2'
     WHEN "ABEF"."SAC_FUNCTION" = 'F0402'
       AND "CC"."IS_ADVANCE" = 'X' THEN 'C6'
     WHEN "ABEF"."SAC_FUNCTION" = 'F0402' THEN 'C3'
END                                                    AS "ELEM_GP"
```

---

*Upstream: see [03 Inventory](03-Inventory.md) (hours originate from the quantity ledger); downstream: see [01 Profit & Loss](01-Profit-and-Loss.md) (overhead enters product cost)*
