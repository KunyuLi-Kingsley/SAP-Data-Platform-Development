# 06 · Tech Stack

> Every technology used in this warehouse. Each entry states **what I actually did, which technical points were involved, and where the code is** — no checklist-style self-assessment.

---

## 1. Overview

| Technology | Primary use | Supporting evidence |
|---|---|---|
| **SQLScript (HANA stored procedures)** | All ETL, costing, allocation and monitoring | 94 procedures / 34,899 lines, longest single 5,006 lines |
| **HANA data modelling (native hdb\* objects)** | Tables, views, authorization, scheduling | 189 tables + 51 virtual tables + 30 calculation views + 12 filters |
| **Row-level authorization (structured filters)** | Row-level isolation under SAC's single-account direct connection | 12 `hdbstructuredfilter` + authorization tables + roles |
| **HDI container & deployment** | Containerized deployment, cross-container grants | `mta.yaml` / `hdbgrants` / 3 container services |
| **SAP BTP (MTA / XSUAA / service binding)** | Application packaging, identity, cross-container access | MTA dual module + XSUAA + 2 cross-container services |
| **CAP / CDS** | Exposing a read-only OData catalog service | `schema.cds` + `service.cds` (12 read-only projections) |
| **SAP Analytics Cloud** | Report consumption, authorization and data-lineage troubleshooting | Report asset inventory, permission matrix, definition checks |
| **Python** | Data verification, bulk export, scripted investigation | 21 scripts / 1,317 lines (`hdbcli` + `openpyxl`) |
| **JavaScript / Node** | CAP project build, code style | Project configuration and `cds build` only, no business JS |
| **Git** | Branch collaboration, merging, history tracing | Long-running feature branch, multiple merges |
| **Technical documentation** | Definition specs, design docs, troubleshooting guides | 193 Markdown files, largest a 10-chapter spec |
| **Data analysis / reconciliation** | Variance localization, nine-step reconciliation, drill-down tooling | 848-line reconciliation SQL + playbook |

---

## 2. Data processing: SQLScript

This is the skeleton of the system. Not "can write a SELECT" — **implementing a costing engine in stored procedures**.

### 2.1 Language features used

| Feature | Where |
|---|---|
| **Window functions** | Allocation share `SUM() OVER (PARTITION BY ...)`, residual to first row `ROW_NUMBER()`, weighted average price, aging roll-forward |
| **Cursors + loops** | 30-round amount rolling, batching by material (`SUB_LOOP_TIMES`), mode dispatch |
| **Dynamic SQL** | `EXECUTE IMMEDIATE` to assemble procedure names, configuration-driven paged extraction engine |
| **Exception handling** | `DECLARE EXIT HANDLER FOR SQLEXCEPTION`, unified log table, error capture via `::SQL_ERROR_CODE` |
| **Temp tables / table variables** | Allocation bases, layer-by-layer expansion results, batch control |
| **Scalar functions** | Custom `SF_EDW_TRIMZERO` (trim leading zeros), reused inside JOIN conditions |
| **CTE / multi-level nesting** | 8-level material cost expansion, three-state ledger rebuild |
| **Regular expressions** | `LIKE_REGEXPR` to detect numeric-only values before zero-padding |
| **Types and formatting** | `TO_DECIMAL(x, 31, 8)` precision control, `TO_NVARCHAR(..., '999,999,990.99')` thousands separator |
| **COMMIT control** | Segmented commits for long transactions to avoid log growth |

### 2.2 Specific implementation judgements

**① Window partition columns must match the aggregation level exactly.**

Residual completion relies on `SUM(SUB_VAL) OVER (PARTITION BY 8 columns)`. Missing one column raises no error — it just makes the total slightly off. Such bugs are invisible to the eye and only caught by identity checks.

**② `OR … IN (subquery)` makes HANA materialize the whole block.**

Overhead allocation used this pattern for scope matching; the single statement hit 22 GB and was killed by the system. Rewritten as "build a mapping table first, then equi-join" — identical result, bounded memory.

**③ `NULLIF` alone does not prevent division by zero.**

The division gets pushed down by the optimizer and evaluated before `HAVING`, raising division by zero. The buy and sell sides must be split into two separate scans, each filtered in its own subquery.

**④ HANA does not support multi-row `INSERT ... VALUES (...),(...)`.**

Bulk insert requires `SELECT ... FROM DUMMY UNION ALL SELECT ... FROM DUMMY` — a single atomic statement.

---

## 3. Data modelling: HANA hdb\* objects

Building a layered HDI project from scratch, not "drawing a view".

### 3.1 Object types

| Extension | Count | Description |
|---|---|---|
| `.hdbtable` | 189 | Table definitions (column store, with keys and comments) |
| `.hdbvirtualtable` | 51 | Virtual tables, direct to SAP S/4HANA, no data stored |
| `.hdbprocedure` | 94 | Stored procedures |
| `.hdbcalculationview` | 30 | Calculation views (Join / Projection / calculated columns / measures) |
| `.hdbstructuredfilter` | 12 | Row-level authorization filters |
| `.hdbtabledata` | 27 | Declarative CSV loading (configuration tables) |
| `.hdbsynonym` | 2 | Cross-schema synonyms (IONE / DUMMY) |
| `.hdbrole` / `.hdbgrants` | 2 / 2 | Role definitions and cross-container grants |
| `.hdbschedulerjob` | 2 | Scheduled jobs |

### 3.2 Calculation view composition

A dimensional model built mainly on Join and Projection:

| Node type | Count |
|---|---|
| `AttributeMapping` | 542 |
| `JoinView` | 19 |
| `ProjectionView` | 18 |
| `UnionView` | 2 |

`CV_PROFIT_PRO` holds 40 measures and 1 calculated column, using `CASE WHEN` for account mapping.

**Nodes not used**: Aggregation, Hierarchy, Input Parameter. Known conceptually, but never used in production here.

---

## 4. Row-level authorization: structured filters

SAC uses a **single account with a direct database connection** and has no application-level row security. Restricting "this user sees three departments only" has to happen inside HANA, via structured filters.

### 4.1 What it looks like

```sql
STRUCTURED FILTER "SF_PROFIT_SAL"
FOR SELECT ON "CV_PROFIT_SAL"
    WHERE ( "SAL_PRODE" IN (SELECT "VALUES" FROM ODS_PERMISSION_PRORG
                             WHERE "USER_NAME" = CURRENT_USER) OR /* ALL */ )
      AND ( "PP_CODE"   IN (SELECT "VALUES" FROM ODS_PERMISSION_PPCOD
                             WHERE "USER_NAME" = CURRENT_USER) OR /* ALL */ );
```

Production side is single-dimension (department only); sales side intersects two dimensions (department **and** brand) — because sales responsibility is "these brands in these workshops", and a union would over-grant.

### 4.2 Points learned the hard way

- `CURRENT_USER` is the **database connection identity**, not the application user → each SAC account must connect with its own database user, otherwise all restrictions silently fail
- Grants must go through **CSV + HDI redeployment**; direct table edits are reverted by the next deployment (infrastructure as code)
- **Creating a view does not grant anything** — during an authorization audit, the `AV_PERMISSION_*` views turned out to be referenced by no filter at all and had no effect
- A role named `RO_` (read-only) actually contains `INSERT/UPDATE/DELETE/EXECUTE` and cannot be used as a read-only account

---

## 5. Deployment & platform: HDI / BTP

### 5.1 HDI container

- An HDI container is **a schema per application**; deployment is declarative: submit `hdb*` files, the deployer diffs and generates `gen/db`
- `mta.yaml` module `DW-db-deployer`: `type: hdb`, `TARGET_CONTAINER` pointing at the HDI instance
- `.hdinamespace` with `subfolder: append` produces dotted object names (`com.xxx.hana.dw.edw::SP_xxx`)
- **Cross-container access** via `cross-container-service` + `SERVICE_REPLACEMENTS`; two configured — the manual-data schema (reads IONE) and the SAC grant container
- `hdbgrants` grants container A's roles to container B's application users, with `roles_with_admin_option`

### 5.2 MTA / XSUAA

| Item | Approach |
|---|---|
| MTA dual module | `srv` (nodejs) + `db-deployer` (hdb), `enable-parallel-deployments: true` |
| Build hook | `before-all` runs `npm ci` + `cds build --production` |
| XSUAA | Binds the `DW-AUTH` service, `tenant-mode: dedicated` |
| Service binding | HANA credentials read from `VCAP_SERVICES` (the Python scripts connect the same way) |

### 5.3 BAS

Cloud development space: create Dev Spaces, run build/deploy, read deployment logs.

### 5.4 One conceptual distinction

HANA Cloud and BAS are **BTP native services**; SAC is **an independent SaaS running on BTP infrastructure**. They are not the same layer — a distinction that directly affects authorization and connectivity design.

---

## 6. Service layer: CAP / CDS

The project is CAP scaffolding, used to expose existing tables as OData:

```cds
// schema.cds: declare existing tables (do not take over DDL)
@cds.persistence.exists
Entity EDW_D_ACCOUNT { key RACCT : String(10); ... }

// service.cds: read-only projections for an external catalog service
service CatalogService {
    @readonly entity D_PRORG as projection on odata.EDW_D_PRORG;
    ...
}
```

**Used**: `@cds.persistence.exists` semantics, `cds build --production` generating `gen/`, `@readonly` projections, namespace references between service and db.

**Not written**: custom service handlers (`.js`/`.ts`), CAP `@restrict` / events / actions, Fiori Elements.

---

## 7. Consumption: SAP Analytics Cloud

Work on the SAC side is **consumption plus governance**:

- **Read and trace**: report data lineage, KPI definitions, mapping between model objects and reports
- **Authorization governance**: report asset inventory, finance permission matrix, verifying "who can see which departments / brands"
- **Troubleshooting**: "the report number is wrong" can be traced all the way down to a HANA base table — which is why the read-only query tooling exists

**Not owned**: Story page design, chart interaction, SAC built-in calculations.

---

## 8. Tooling: Python

Not engineering — **writing tools for specific problems**. 21 scripts / 1,317 lines.

### 8.1 Libraries used (the complete list)

| Library | Purpose |
|---|---|
| `hdbcli.dbapi` | Direct connection to HANA Cloud for queries and extracts (independent of CAP) |
| `openpyxl` | Styled Excel output (`Font` / `PatternFill` / `Alignment`), read-back verification |
| `csv` / `json` | Streaming large result sets, reading service binding credentials |
| `argparse` | CLI arguments (the query tool) |
| `re` | Read-only statement whitelist validation |
| `decimal` | Amount precision, avoiding floating-point drift |

### 8.2 Typical scripts

- Export 200k rows of inventory detail from HANA into CSV plus a summary Excel (styled header, frozen panes) for business review
- Bulk table-structure probing, distribution counts by month and status
- **A self-built read-only query executor**: three layers (single SELECT whitelist → keyword blacklist → row cap), with `--dry-run` for red-team testing

### 8.3 Not done

The data-analysis stack (pandas / numpy) — large volumes are computed inside HANA rather than pulled into memory; web services; packaging and project scaffolding (scripts are single files).

---

## 9. Engineering: JavaScript / Node, Git

### 9.1 JavaScript / Node

- Can read `package.json` / `mta.yaml` / `eslint.config.mjs`
- Can run `cds build` / `npm ci` / `cds deploy` to build and deploy
- **Have not written business JS**: no custom CAP handlers, no Node services, no frontend code

`CAP`'s `srv/service.cds` is entirely declarative and runs without JS, so no depth accumulated here.

### 9.2 Git

- Long-running `feature/xxx` branch development, multiple merges into main
- Able to read history to locate "when this line changed and why" — the most effective tool when investigating a definition change
- Commit messages state what changed **and why**, not "update"

**Not done**: complex rebase conflict resolution, bulk cherry-pick rollbacks, GitLab CI configuration.

---

## 10. Technical documentation

This is routinely underestimated, but it is the precondition for the system running at all.

**Scale**: 193 Markdown files, including structured sets:

- *India Business Logic Specification*, 10 chapters, every definition carrying a rule ID plus **implementation reference** (procedure / table / field / line)
- *Organization Dimensions and Authorization*, 77 rules, each with an implementation reference
- Design documents, code reviews, troubleshooting playbooks, weekly meeting material

**Method**:

- **Numbered rules** — `RIxx-xx` / `Rxx-xx`, so business can point at a number and say "this one is wrong"
- **Implementation reference** — every rule points at specific code, so documentation does not drift from code
- **State flags** — fallbacks, hard-coding and suspected defects in the code are **flagged as such**, never presented as "the requirement"
- **Spec first** — change the document, then change the code

---

## 11. Data analysis and reconciliation

Not "can query data" — **the ability to break "it does not reconcile" into verifiable steps**.

**Representative output:**

- **Nine-step reconciliation** (`EDW_F_PSI_CHK`): sales issue → P&L intermediate → P&L product cost, one row per step, variance plugged into two fixed rows
- **848-line reconciliation script**: four-trace order checks, nine-step reconciliation, pre/post allocation balancing, three-state month-over-month, extraction completeness, drill-down to a single material or order
- **Variance drill-down playbook**: total variance → which plant → which material → compare against other orders of the same material

---

## 12. Scope

Stating "within what range this was used" is more useful than listing "what I know".

| Technology | Used | Not used |
|---|---|---|
| SQLScript | Stored procedures, window functions, cursors, dynamic SQL, exception handling, performance rewrites | AFL machine learning, table partitioning, parallel execution tuning |
| HANA modelling | Tables, views, filters, roles, scheduling, synonyms | Hierarchy, input parameters, text analysis, graph |
| BTP | MTA deployment, XSUAA binding, cross-container, BAS | Destination, Connectivity, CI/CD, API Management |
| CAP | CDS models + read-only services | Custom handlers, events, Fiori |
| SAC | Consumption, authorization, troubleshooting | Story design, built-in calculations, predictive |
| Python | Scripted tooling (hdbcli + openpyxl) | Data-analysis stack (pandas), web frameworks, packaging |
| JS / Node | Project configuration and build | Business code, frontend, server-side development |

---

## 13. Summary

**The hardest part of this system is not any single language — it is translating business definitions into a model that is computable, reconcilable and re-runnable.**

SQLScript is only the means. The actual judgements are:

- Knowing **which money must be allocated, and which must be listed separately because it cannot be**
- Knowing **which fallback hides a problem, and which fallback is a necessary compromise**
- Knowing **that a "looks equivalent" rewrite can take memory from 1 GB to 22 GB**

None of this is in a language reference. It only grows out of the traps you have already fallen into.

---

*Companion reading: [00 Overview](00-Overview.md), [01 Profit & Loss](01-Profit-and-Loss.md), [02 Production & Cost](02-Production-and-Cost.md), [03 Inventory](03-Inventory.md), [04 Expense Allocation](04-Expense-Allocation.md), [05 Sales & Revenue](05-Sales-and-Revenue.md)*
