# Lessons Learnt

Lessons from designing and building the RetailSphere data platform.
Each entry records what happened, why, and what we now do differently.

---

## LL-001: A design formula can look right and still be wrong

**Date:** 15 Nov 2026

**Area:** Design (STM-001) · Silver layer

**What happened**

STM-001 defined `discount_pct` as `discount_amount / unit_price × 100`.
When building `stg_pos_sales`, a worked example showed the formula was wrong:
3 items × R100 with a R30 discount gave 30% instead of the correct 10%. 

**Why**

The formula ignored quantity. It was only correct when quantity = 1,
and the design was never tested against a multi-item example.

**Impact**

Every multi-item sales line would have shown an inflated discount percentage.
Caught during the build, before any report used it.

**What we changed**

The Silver model uses `discount_amount / (quantity × unit_price) × 100`.
STM-001 v1.1 corrects the formula in the design document.

**Lesson**

Test design formulas with a worked example, including edge cases
(quantity > 1, zero values), before building on them.

**References:** STM-001 v1.1 · `models/silver/stg_pos_sales.sql`

---

## LL-002: Pin tool versions so CI only changes when we choose

**Date:** 
15 Nov 2026

**Area:**
CI/CD · Tooling

**What happened**

A dbt notice warned that dbt v2 was coming, with breaking changes. The CI workflow was installing whatever the latest version was.

**Why**

Nothing was pinned, so CI could change tools without anyone choosing to.

**Impact**

CI could start behaving differently from the local environment, with no change to the code, and we would waste time looking for a bug in the wrong place.

**What we changed**

Pinned `dbt-core==1.12.6` and `dbt-duckdb==1.11.0`, and later `pre-commit==4.7.0`.  `package-lock.yml` already locks `dbt_utils` at 1.4.1.

**Lesson**

Pin every tool CI installs to the current, locally tested version.
Upgrade only when there's a need (a new feature, or a deprecation or security warning): test the new version locally first, then update the pin through a pull request so the CI gate checks it.

**References:**

`.github/workflows/dbt-ci.yml` · `package-lock.yml`

---

## LL-003: Deleting a model doesn't delete its table

**Date:** 
20 Nov 2026

**Area:**
dbt · Deployment

**What happened**

We retired `raw_sales` and `stg_sales` (PR, 20 Nov). dbt stopped managing them, but their tables stayed in the local DuckDB file.

**Why**

dbt only creates and updates the objects in the project. It never drops the objects that were removed.

**Impact**

No impact in CI as it starts with a fresh database every time, but on Fabric, where old tables would be left behind with nobody owning them. This could leave unnecessary storage cost. Worse, someone could query an old table and think the data is current.

**What we changed**

Nothing yet. The tables remain locally (harmless). Dropping retired objects is noted as a step for the Fabric stage.

**Lesson**

When retiring a model:

1. Check for references

2. Remove the code

3. Then drop the table in each environment as a separate, deliberate step

**References:**

`src/dbt/retailsphere/models/stg_sales.sql`, `src/dbt/retailsphere/seeds/raw_sales.csv`, `src/dbt/retailsphere/models/silver/schema.yml`

---

## LL-004: Measure a fresh baseline

**Date:** 
20 Nov 2026

**Area:**
dbt · Testing

**What happened**

To predict the PASS count after retiring the sandbox files, we started from an old number (18) remembered from an earlier build

**Why**

The old number 18 came from memory, and we didn't check what it included.

**Impact**

A correct-looking total can hide wrong reasoning. We would have carried wrong test counts into the Gold layer, and a test silently lost in a change could not have been detected.

**What we changed**

We ran a fresh `dbt build` before changing anything. It showed the real baseline: 14 tests + 2 seeds + 2 models = 18. Both earlier counts were off: `stg_pos_sales` has 11 tests (the composite key had been missed) and `stg_sales` has 3, not 5. The prediction became 18 - 1 - 1 - 3 = 13, and both local build and CI showed `PASS=13.`

**Lesson**

Before changing anything, run a fresh build to measure the baseline. Predict the result, make the change, and compare.

**References:**

[PR #6: retire sandbox files](https://github.com/Tmbalo/RetailSphere-Data-Platform/pull/6) , [CI run](https://github.com/Tmbalo/RetailSphere-Data-Platform/actions/runs/44785834061/job/136460329280)

---

## LL-005: Read CI, don't just watch the colour

**Date:** 
23 Nov 2026

**Area:**
CI/CD · GitHub Actions

**What happened**

We noticed `dbt build` listed twice in `dbt-ci.yml`. CI was green, but it doubled the build time and made the workflow confusing. It had crept in during an earlier edit, and nobody noticed because the build passed.

After the fix, CI was green but showed **1 warning**: Node.js 20 is deprecated for `actions/checkout@v4` and `actions/setup-python@v5`, which GitHub is forcing to run on Node 24.

**Why**

We only looked at whether CI was green. No one looked past the green tick at the run details and no one re-read the workflow file after editing it

**Impact**

**The duplicate:**  every CI run took about twice as long, and anyone reading the workflow would wonder whether it was deliberate.

**The warning:** when GitHub stops supporting Node 20, CI could suddenly fail on a PR that has nothing to do with it, and someone would waste time finding out why.


**What we changed**

We removed the duplicate line (and pinned pre-commit) in one PR. The Node 24 action upgrade is noted as a separate task.

**Lesson**

After changing a workflow, read the file and the full run log, not just the result.

Treat every warning as a task: either fix it, or log it with a plan.

**References:**

[PR #7 remove duplicate dbt build step](https://github.com/Tmbalo/RetailSphere-Data-Platform/pull/7), [CI run with duplicate build runs](https://github.com/Tmbalo/RetailSphere-Data-Platform/actions/runs/44785834061/job/136460329280), [Latest CI run after the fix](https://github.com/Tmbalo/RetailSphere-Data-Platform/actions/runs/45218150753/job/137844804725), [Deprecation of Node.js](https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/)

---

## LL-006: Verify tool assumptions

**Date:** 
12 Nov 2026

**Area:**
Design (MET-001) · CI/CD 

**What happened**

MET-001 stated that `dbt build` would fail if a model or column was missing its description. When we built the CI gate (12 Nov), we found dbt doesn't do that on its own. It needed **dbt-checkpoint**, run through **pre-commit**.

**Why**

The design was written from what we expected the tool to do, before anyone had used it.

**Impact**

Undocumented models would have merged without anyone noticing, while MET-001 told readers the documentation standard was enforced.

**What we changed**

Added dbt-checkpoint with three hooks, and proved the gate both ways (undocumented columns failed, documented ones passed). MET-001 v1.1 is owed to correct the wording. We also started the **Tool Assumptions Register**, which lists every design claim that depends on untested tool behaviour.

**Lesson**

Verify tool assumptions before a design depends on a tool behaving a certain way. Record it as an assumption, then prove it with a small hands-on test before building on it. If it turns out wrong, correct the design.

**References:**

`.dbt-checkpoint.yaml`, `.pre-commit-config.yaml`, MET-001 v1.0, Tool Assumptions Register, `.github/workflows/dbt-ci.yml`

---


