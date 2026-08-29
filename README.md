# Goa Sales Performance Dashboard — data documentation

This is the full explanation of what's in `goa_dashboard.html`: where every
number comes from, how it was derived, what each page shows, and where the
boundaries of this snapshot are. It is not about installing or hosting the
file — it's the record of what the data means.

## 1. Where the data actually comes from

There are three files in this project, and they are not three independent
data sources — they're three views of the same one:

- **`Goa_data_project.ipynb`** — the primary source for every number on the
  dashboard. This notebook connects directly to a SQL Server instance —
  `ITDSTANDBY-LAP\MSSQLSERVER01`, database `Sales_New` — and runs
  `SELECT * FROM final_sales`, pulling the full transaction table into a
  pandas DataFrame (`df`). Every figure on the dashboard traces back to a
  specific cell's output in this notebook.
- **`Final_sales_EDA.ipynb`** — an earlier/parallel version of the same
  analysis, same connection, same table. Used here only as a cross-check —
  its row counts and category breakdowns were compared against the primary
  notebook's and matched exactly, which is part of why the numbers below
  are trusted.
- **`Goa_final_sales.pbix`** — the Power BI file this dashboard's visual
  style is modelled on. Its `DataModel` is a compressed VertiPaq store
  (Power BI's internal columnar database format) — not human-readable, and
  no Python package available in this environment could parse it directly
  (see §6). None of the dashboard's numbers come from this file; it
  contributed the *look*, not the *data*.

So concretely: **SQL Server (`Sales_New.dbo.final_sales`) → pandas
DataFrame → this dashboard.** The notebook is the one and only place any
number was read from.

## 2. The underlying table: `final_sales`

7,176,819 rows × 17 columns, as loaded by `df = pd.read_sql("SELECT * FROM
final_sales", con)`. Column by column:

| Column | Type | What it is |
|---|---|---|
| `STORE` | int | Store code (e.g. `18896`) — one of 58 Goa outlets in this data |
| `custgroup` | int | Customer group code (loyalty/segment id; `0` = ungrouped/walk-in) |
| `itemid` | text | SKU code (e.g. `EVO0067`) |
| `itemname` | text | Product name as billed (e.g. "EVOCUS H20 ALKALINE WATER 500ML") |
| `ctg` | text | Top-level billing category — PHARMA, FMCG, PRIVATE LABEL, SURGICAL, CIRCLE SUBSCRIPTION, AYURVEDIC, STATIONERY |
| `subctg` | text | Sub-category (141 distinct values — TABLET, PERSONAL CARE, OTC, etc.) |
| `packsize` | int | Units per pack |
| `Generic_Flag` | text | Generic-drug flag (mostly `NULL` in this extract) |
| `BILLNO` | text | Bill/invoice number — the transaction id |
| `BILLDATETIME` | datetime | Full timestamp of the bill |
| `SALEQTY` | int | Quantity sold on that line (can be **negative** — see §5, returns) |
| `BILLDATE` | date | Calendar date of the bill (derived from `BILLDATETIME`) |
| `SALEVAL` | float | Line sale value in ₹ (can be **negative** — returns/credit notes) |
| `DISCOUNT` | float | Discount amount in ₹ on that line (can be negative — see §5) |
| `BILLS` | int | Always `1` in this extract — a per-line bill-count flag, not a running total |
| `MAXSALEQTY` | int | Max historical quantity sold for that SKU (a reference/benchmark field, not the line's own quantity) |
| `OFFERFLAG` | text | Promotional-offer flag (mostly `NULL` in this extract) |

## 3. Cleaning steps applied (and what they mean for the numbers)

In order, as run in the notebook:

1. **`DISCOUNT` nulls → 0.** Blank discount was read as "no discount
   given," not missing data.
2. **Duplicate check.** `df.duplicated().sum()` → **0**. No exact
   duplicate rows existed in the extract, so nothing was dropped on this
   account.
3. **`SALEVAL` nulls → median.** 6,834 rows (0.1% of the table) had a null
   sale value; these were filled with the column median, ₹109.50, rather
   than dropped — dropping would have understated total transaction count
   and the category mix.
4. **Post-cleaning null check.** Zero nulls remained in any column after
   steps 1–3.

Nothing else was removed or altered — every one of the 7,176,819 rows
loaded from SQL Server is represented in every count on this dashboard,
including the negative-value rows discussed next.

## 4. Anomaly detection (Data Quality page)

Three independent, standard methods were run over `SALEVAL` (and
`DISCOUNT`/`packsize` for the third) to flag unusual line items. None of
these rows were removed from the dashboard's totals — they're flagged for
review, not excluded:

- **MAD z-score (Modified Z-Score).** Uses the median and median absolute
  deviation instead of mean/std, so it isn't itself thrown off by extreme
  values. Formula: `0.6745 × (x − median) / MAD`. A row is flagged when
  `|z| > 3` (the standard cutoff). **736,673 rows flagged (10.27%).**
- **IQR (interquartile range).** Classic Tukey's-fences method: flags
  anything outside `[Q1 − 1.5×IQR, Q3 + 1.5×IQR]`. On this data, Q1 = ₹50,
  Q3 = ₹215.60, IQR = ₹165.60, giving bounds of roughly ₹‑198.40 to
  ₹464. **44,747 rows flagged (0.62%).**
  This method flags far fewer rows than MAD because pharmacy sale values
  are right-skewed (many small purchases, a long tail of expensive ones) —
  IQR's fixed multiplier is more forgiving of that skew than MAD's
  median-based scaling.
- **Isolation Forest.** A tree-based ML outlier detector (scikit-learn),
  run over `SALEVAL`, `DISCOUNT`, and `packsize` jointly (multivariate,
  unlike the two methods above which only look at `SALEVAL` alone), with
  `contamination=0.05` — meaning it was told to expect roughly 5% of rows
  to be anomalous, which is why its flagged count lands almost exactly at
  **358,660 rows (5.00%)** — that percentage is a modeling parameter, not
  an independently discovered rate.

These three numbers are not meant to agree — they're different lenses
(univariate robust statistics ×2, multivariate ML ×1) shown side by side
deliberately, so a reviewer sees the range of "how unusual" the data looks
depending on method, rather than one method's opinion presented as fact.

**Notable extreme values found in the data (not removed):**
- Lowest single-line `SALEVAL`: **‑₹20,625** — a large return/credit note.
- Lowest `SALEQTY`: **‑720** — a bulk return.
- Lowest `DISCOUNT`: **‑₹3,815.62** — a negative discount (i.e. a surcharge
  or a correction entry), which is unusual enough to be worth a look by
  whoever owns this data.
- Highest single-line `SALEVAL`: **₹1,03,125**.

## 5. Every KPI and where it comes from

| Dashboard figure | Value | Source |
|---|---|---|
| Total sales value | ₹137.44 Cr (₹1,37,43,75,741 exact) | `df['SALEVAL'].sum()`, read directly off the notebook's own rendered summary-box figure (not recomputed independently — see §7 on why that matters) |
| Total transactions | 71,76,819 | `df.shape[0]` |
| Total quantity sold | 5,53,74,226 units | `df['SALEQTY'].sum()`, same summary box |
| Total discount % | 11.77% | `df['DISCOUNT'].sum() / df['SALEVAL'].sum() × 100`, same summary box |
| Avg. bill value | ₹191.50 | Total sales ÷ total transactions; matches `df['SALEVAL'].mean()` from `df.describe()` |
| Store count | 58 | Count of distinct `STORE` values in `df.groupby('STORE')['SALEVAL'].mean()`'s output |
| SKUs sold | 24,592 | Distinct `itemname` count, from the `Length: 24592` footer on a groupby-by-product output |
| Sub-categories | 141 | Distinct `subctg` count, from the `Length: 141` footer on `df['subctg'].value_counts()` |
| Reporting window | 2024-01-01 00:25:00 → 2026-06-30 23:53:00 | Min/max of `BILLDATETIME`, from `df.describe()` |

**Category mix** (Overview donut + Products page table) — from
`df['ctg'].value_counts()`, exact, no truncation (only 7 categories):

| Category | Transactions | Share |
|---|---|---|
| PHARMA | 35,92,789 | 50.06% |
| FMCG | 23,34,121 | 32.52% |
| PRIVATE LABEL | 9,96,460 | 13.88% |
| SURGICAL | 1,15,257 | 1.61% |
| CIRCLE SUBSCRIPTION | 98,095 | 1.37% |
| AYURVEDIC | 40,028 | 0.56% |
| STATIONERY | 69 | 0.00% |

**Top 5 sub-categories** (of 141 total) — from `df['subctg'].value_counts()`,
the top 5 rows before pandas' truncation `...`:

| Sub-category | Transactions | Share |
|---|---|---|
| TABLET | 23,40,506 | 32.61% |
| PRIVATE LABEL | 9,95,629 | 13.87% |
| PERSONAL CARE | 6,69,946 | 9.33% |
| OTC | 5,02,819 | 7.01% |
| CAPSULE | 3,72,285 | 5.19% |

**Sales by time of day** — the notebook buckets each transaction's
`BILLDATETIME` hour into Morning/Day (05:00–12:00), Afternoon
(12:00–17:00), or Night (17:00–05:00), then sums `SALEVAL` per bucket:

| Period | Hours | Sales value | Share |
|---|---|---|---|
| Morning / Day | 05:00–12:00 | ₹29,38,33,983 | 21.38% |
| Afternoon | 12:00–17:00 | ₹37,36,97,387 | 27.19% |
| Night | 17:00–05:00 | ₹70,68,44,370 | 51.43% |

Read literally, "Night" means anything from 5pm to 5am — it's the widest
bucket by definition (12 hours vs. 7 and 5), so its dominance is partly a
bucket-width artifact, not purely a demand signal. Worth keeping in mind
before reading too much into "the store does half its business at night."

**Top 5 stores by total sales value** — from
`df.groupby('STORE')['SALEVAL'].sum().sort_values(ascending=False).head(5)`:

| Store | Total sales |
|---|---|
| 17267 | ₹7,55,97,200 |
| 17681 | ₹6,83,25,658 |
| 18378 | ₹6,64,15,325 |
| 18691 | ₹6,58,68,521 |
| 18955 | ₹6,23,44,033 |

**Store Performance page** ranks all 58 stores by a *different* measure —
**average bill value** (`df.groupby('STORE')['SALEVAL'].mean()`), not
total sales — so a small store with high-value baskets can rank above a
big store with many cheap transactions. Store 16868 has the highest
average bill (₹304.08); store 18192 the lowest (₹76.51). This is
deliberately a different cut from the "top 5 by total value" list above —
one shows scale, the other shows basket quality per visit.

## 6. What's deliberately *not* on this dashboard, and why

- **Product segmentation (ABC/XYZ classification, KMeans Top/Mid/Tail
  clustering, the supervised classifier trained on it).** The notebook
  contains a full second half building this — it's a real, separate
  analysis pipeline — but as of the 25 Aug 2026 snapshot, those cells had
  no saved output (they weren't executed before the notebook was last
  saved). Rather than guess at numbers or re-run code that wasn't run,
  none of that section is represented here. If it gets executed in a
  future version of the notebook, it's new scope to add deliberately, not
  something silently missing from this build.
- **The `.pbix` file's own data model.** Power BI's `DataModel` part is a
  proprietary compressed format (VertiPaq/xVelocity). The Python package
  that can read it (`pbixray`) isn't reachable from this environment's
  sandboxed package mirror (`pypi.org` itself returns `host_not_allowed` —
  only an internal allow-listed mirror is reachable, and it doesn't carry
  this package). So the `.pbix` file's role here is purely as a visual
  reference for the dashboard's look — none of its internal numbers were
  extracted or used.
- **Row-level interactivity.** The category filter chips on the Overview
  page highlight the donut/legend, but there's no full transaction-level
  table backing this snapshot to cross-filter the other charts against —
  everything here is pre-aggregated from the notebook's own outputs, by
  design (see §7).

## 7. Why some charts are embedded images instead of redrawn

Four charts — Month-over-Month Sales Growth, Year-wise Sales by Category
(stacked), Top 10 Products by Sales Value, and Top 10 Products by Quantity
— appear on the dashboard as the notebook's own rendered matplotlib output
(a picture), not redrawn from extracted numbers. This was a deliberate
choice: those charts' exact per-bar values were never printed as text in
the notebook, only plotted — extracting precise numbers would have meant
reading pixel positions off an image, which is not a reliable way to state
a number as fact. Embedding the notebook's own image instead means those
four charts are guaranteed to match the source exactly, because they *are*
the source, at the cost of not being redrawn in the dashboard's own visual
style or made interactive.

Every other figure on the dashboard — every KPI, every table, the donut,
the time-of-day chart, the top-5-stores chart, the store table — was
transcribed from the notebook's actual printed/rendered output and then
cross-checked (see §8), not estimated or interpolated.

## 8. The reconciliation checks (Data Quality page)

Before publishing, five internal consistency checks were run — the same
number pulled two different ways should agree if the transcription was
done correctly:

1. **Category counts sum to the total row count** — 35,92,789 + 23,34,121
   + 9,96,460 + 1,15,257 + 98,095 + 40,028 + 69 = 71,76,819. ✓ exact.
2. **Time-of-day split sums to total sales** — 29,38,33,983 + 37,36,97,387
   + 70,68,44,370 = 1,37,43,75,740, against a stated total of
   1,37,43,75,741 — a ₹1 gap from independent rounding in each of the
   four numbers, not a data error.
3. **Avg. bill value matches `df.describe()`'s own mean(SALEVAL)** —
   1,37,43,75,741 ÷ 71,76,819 = ₹191.50, matching `df.describe()`'s
   `SALEVAL` mean (1.915021e+02) to the cent.
4. **Avg. quantity per bill matches `df.describe()`'s own mean(SALEQTY)** —
   5,53,74,226 ÷ 71,76,819 = 7.72, matching `df.describe()`'s `SALEQTY`
   mean (7.715706) to two decimals.
5. **Store table row count matches the unique store count** — 58 rows in
   the `groupby('STORE')` output, 58 rows shown.

All five passed at publish time. This is the mechanism behind the
dashboard's "Verified vs. source" badge — it isn't a general claim, it's
shorthand for these five specific checks having passed.

## 9. Currency and number formatting

All monetary figures are INR (₹), shown in **Indian digit grouping**
(lakh/crore commas — `71,76,819`, not the international `7,176,819`) to
match how the source business actually reads its own numbers. "Cr" =
crore = 1,00,00,000 (10 million).

## 10. If the underlying data changes

This document describes the 25 Aug 2026 snapshot specifically. If
`Goa_data_project.ipynb` is re-run against a live SQL Server connection —
which by definition returns different rows over time — every number above
will need to be re-derived from scratch, not adjusted by hand. See
`README.md` in this same folder for the step-by-step process to do that
and republish the dashboard.
