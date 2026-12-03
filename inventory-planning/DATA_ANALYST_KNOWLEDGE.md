# Inventory Planning — Data Analyst Knowledge Notes

These notes summarise everything we decided while building the BOSS Bahrain
Inventory Planning tool: what each source file contains, how records from
different files are matched to each other, every calculation the tool runs,
and the business rules/exceptions we agreed on along the way. Written for a
data analyst who needs to understand (or manually reproduce) what the tool
does — no app code included.

---

## 1. The Three Source Files

The tool combines three Excel exports plus one small lookup file. Nothing is
saved between sessions — every time the tool is used, all four files are
re-uploaded fresh and everything is recalculated from scratch.

### 1.1 INV01 — Current Stock Snapshot

A point-in-time export of what's physically on the shelf **today**, one row
per SKU (Item Code). It is the single most trusted source in the whole
system — see "Category and Sub Category," below.

Key columns:

| Column | Meaning |
|---|---|
| Item Code | The SKU identifier. This is the matching key used everywhere. |
| Category / Sub Category | The product's classification — the primary source of truth for both. |
| Reference | A combined code in the form `Style-ColourCode-Size` (e.g. `50494697-002-L`), used to work out size and colour since INV01 has no separate colour/size columns of its own. |
| Brand, Department, Item Desc, Season, Product, Product Sub Group | Descriptive fields, not used in any calculation. |
| Ageing Mths, Market Price, Item Cost, Margin | Reference fields, not used in Phase 1's calculations. |
| Cur Stk / Cur Stk Cost (×4, one pair per location) | Quantity on hand and its cost value, **one pair of columns per selling location**. INV01 carries all four locations (the three normal stores plus Bazaar) side by side in one row. |

Each location's Cur Stk/Cur Stk Cost pair is identified not by a fixed
column position, but by a label found in the row directly **above** the
header row (a merged-cell heading). The tool reads that label and guesses
which location it belongs to; a person confirms or corrects the guess
before anything is calculated.

INV01 exports commonly end with subtotal/grand-total rows (e.g.
`TOTAL-`, `TOTAL-ACCESSORIES`, `TOTAL-BOSS`) carrying a running total instead
of a real SKU in the Item Code column — these are always filtered out before
any calculation, otherwise they would inflate every stock total.

### 1.2 SA79 — Sales History

A transaction-level export of **every individual sale**, going back several
years (a real export we tested covered over six years and 26,000+ rows). One
row per sale transaction, not one row per SKU.

Key columns:

| Column | Meaning |
|---|---|
| Transaction Date | The date of the sale. All month-by-month sales totals are built by grouping on this date. |
| Store Name | Which physical location made the sale — matched against the four known locations (see Section 2). |
| Item Code / Line | The SKU identifier — same matching key as INV01's Item Code. Real exports sometimes carry several code-like columns (e.g. "User Barcode", "Barcode") alongside this one; only the genuine Item Code/Line column matches INV01's format, so the others are ignored even if their names look similar. |
| Reference | Same `Style-ColourCode-Size` format as INV01, used to derive size and colour for sales rows directly, and read whenever Item Size isn't itself in the file. |
| Category / Sub Category | **Optional and usually left blank on purpose.** Real SA79 exports we've seen have no column that genuinely matches INV01's Category — only coarser, incompatible groupings. Mapping one of those in by mistake would wrongly flag almost every SKU as a "category conflict." SA79's Category is only used if a person explicitly opts in. |
| Qty | Units sold in that transaction. |
| Sale Value | Revenue from that transaction, treated as sales *before* deducting cost — see "Sales ex-VAT" below. |
| Cost Price / Cost Value | What the goods cost the business. |
| RTP | Retail price per unit, not used in any current calculation. |

### 1.3 Order on the way (also called the Brand Order Tracker)

A list of stock that has been ordered from the brand/supplier but hasn't
arrived yet — one row per incoming order line (so one style/colour/size
combination can appear multiple times if ordered for different seasons or
in different quantities).

Key columns:

| Column | Meaning |
|---|---|
| EAN/UPC | The barcode used to match this order line to a SKU. See Section 2 for the matching rule — this is **not** the same length as INV01's Item Code and needs a conversion step. |
| Season | Which selling season this order belongs to. |
| Expected delivery date | When the goods are due to arrive. This is the field used to calculate "Next shipment" for a category or SKU. |
| pending Units QTY / pending Units value | How many units (and their value) are still outstanding on this order line. |
| Category / Sub Category | **Optional**, same reasoning as SA79's — real "Order on the way" exports often carry no genuine equivalent to INV01's Category (only a different, incompatible grouping). Only used if a person explicitly maps it, and only trusted the same way as every other source (see Section 3) — never assumed correct just because it's present. |
| Line, Color Code, Color Name, Size, Wholesale price | Descriptive/reference fields. |

A season-level date override is also supported: a person can set one single
date for an entire season, which then replaces every row's own Expected
delivery date for that season only (useful when a whole season's real
delivery date isn't finalised row-by-row yet, but a planning date is known).

Two real-world quirks worth knowing if looking at a raw file directly:

- The true header for several trailing columns can be split across two
  rows — the real field name sits one row above a blank or unit-label cell
  (e.g. "EUR") on the header row itself.
- A genuine typo has been seen in a real export: "pending **Unites** QTY"
  instead of "Units" — this is a known, tolerated variant, not an error.

### 1.4 Colour Key file

A small two-column lookup: a numeric Colour Code and its Colour Name (e.g.
`002` → `Black`). Used only to translate the colour code parsed out of a
Reference field into a human-readable name on the Size/Colour report.

Colour codes in this file are often stored as **plain numbers** (`2`), while
the same code parsed out of a Reference field is zero-padded text (`002`).
Both sides have any leading zeros stripped before comparing, so a code can
be 1, 2, or 3 digits wide in either file without causing a mismatch.

---

## 2. How Records Are Matched Across Files

Everything hinges on getting one SKU's rows from INV01, SA79, and Order on
the way to line up correctly. The matching key is always the raw Item Code
/ Line / EAN text, with two specific corrections applied:

### 2.1 The EAN-13 → 12-digit conversion

Real "Order on the way" exports (and occasionally SA79) carry the barcode
as a **13-digit EAN**, while INV01's own Item Code is **12 digits**. A
13-digit EAN here is simply the 12-digit Item Code with a standard
check-digit appended (e.g. Item Code `406354967677` → EAN `4063549676774`).

The rule applied: if a code is exactly 13 digits **and** the 13th digit is
a verified, correct EAN-13 checksum of the first 12 digits, the 13th digit
is stripped and the 12-digit code is used as the matching key. If the
checksum doesn't check out, the code is left exactly as-is — this is never
a blind "chop off the last digit," specifically so a genuinely 13-digit
code that isn't one of these derived barcodes is never corrupted.

In the one real Order file tested, 100% of the 3,062 EAN codes carried a
valid checksum over their first 12 digits, and applying this rule alone
took the real match rate against INV01 from 0% to 24% (746 of 3,062 lines).
The other 76% were genuinely new styles not yet in INV01/SA79's stock — a
normal and expected shape for a live order book, not a data problem.

### 2.2 Store Name → Location matching

SA79's Store Name column is matched against the four known selling
locations (see Section 4) using a **best-match score**, not a first-match
rule. Real store names carry a numeric prefix (e.g. "001-JNS DEPARTMENT
STORE - AL AALI MALL"), and the two JDS locations share nearly all their
words ("JNS DEPARTMENT STORE"). Scoring every location and picking the
single best match avoids misattributing one JDS counter's sales to the
other, which a simpler "first one that matches" approach would do.

A Store Name that doesn't match any known location is excluded from every
location-based total rather than guessed at or silently dropped into
"combined."

### 2.3 Reference field parsing (Style-ColourCode-Size)

Both INV01's and SA79's Reference field are parsed into three parts — Style,
Colour Code, and Size — to drive the Size/Colour report. The normal pattern
is hyphen-separated: `Style-ColourCode-Size` (e.g. `50494697-002-L`).

A real-world exception (observed in roughly 1% of real SA79 rows, typically
size-range packs) uses **spaces** instead of hyphens, and the size segment
can itself legitimately contain a hyphen (e.g. `50522704 100 43-46` — style
`50522704`, colour `100`, size `43-46`). The space-separated form is always
checked first, specifically so a hyphen-based split doesn't chop that kind
of size range in half.

---

## 3. How Category and Sub Category Are Decided

This is the part of the system with the most business logic, because three
different files can each claim a different category for the same SKU.

### 3.1 The three sources are treated as equals

INV01, SA79, and Order on the way are all first-class sources for both
Category and Sub Category — none is automatically trusted over another
purely because of which file it came from. (SA79's and Order's Category
columns are optional to map in the first place — see Section 1 — but once
mapped, they participate on equal footing.)

### 3.2 When sources agree, it's automatic

For a given SKU:

- If only **one** file mentions a category/sub-category for it at all, that
  value is trusted automatically — no human needs to confirm it.
- If **more than one** file mentions it and they all agree once letter
  case is ignored (e.g. `JERSEY` and `Jersey` are treated as the same
  value), it's also trusted automatically — a pure casing difference is
  never treated as a real disagreement, since real exports disagree on
  casing constantly.

### 3.3 When sources genuinely disagree, a person decides

If two or more files give a **genuinely different** value for the same SKU
(not just a casing difference — e.g. `JERSEY` vs. `KNITWEAR`), it's flagged
as a conflict that must be resolved by a person before any report can be
generated. Conflicts can be resolved:

- One at a time, by picking the correct value for that one SKU, or
- In bulk, by picking one source (e.g. "always trust INV01's value") and
  applying it to every currently-unresolved conflict at once — optionally
  narrowed first by a filter (matching Item Code or any candidate value),
  so different bulk rules can be applied to different subsets rather than
  only all-or-nothing.

A bulk rule never overwrites a SKU that's already been individually decided
or covered by an earlier bulk rule. The full list of both resolved and
unresolved conflicts stays visible and editable at any time — nothing is
ever locked in.

### 3.4 Which casing "wins" when sources agree

When multiple sources agree on a value (ignoring case) but spell it
differently, the version that gets displayed, stored, and exported
everywhere follows this priority order: **INV01's casing first, then
SA79's, then Order's** — whichever of those actually mentioned that SKU.

### 3.5 Carrying decisions into a future session

Nothing is saved between sessions automatically. A person can download a
full guideline file — every SKU categorised that session, whether trusted
automatically or decided by hand — as a simple three-column Item Code |
Category | Sub Category spreadsheet, and load it back in next time to skip
re-deciding anything that hasn't changed. Important exception: if the
source files themselves still genuinely disagree on a SKU in the new
session, that conflict comes back and must be re-resolved even if a
previous decision file is loaded — a previous decision only auto-applies
once there's no live disagreement left to resolve.

### 3.6 SKUs with no category at all

A SKU that no uploaded file assigns any category to falls into an
"(Uncategorized)" bucket, which appears as its own row/category in every
report rather than being silently dropped. This is common and expected —
e.g. in one real dataset, SA79 covered six-plus years of history while
INV01 was only a current snapshot, so the large majority of historically
sold SKUs are long since discontinued and no longer appear in INV01 at all.

---

## 4. Locations and Scopes

There are four physical selling points, but they are **not** treated
equally:

| Location | Type |
|---|---|
| Boss Boutique — City Centre | Normal, replenished retail store |
| JDS counter — City Centre / BCC | Normal, replenished retail store |
| JDS counter — Al Aali Mall | Normal, replenished retail store |
| Bazaar | Clearance / sale-event destination, **not** replenished |

**Bazaar is excluded everywhere except the Profitability report.**
Specifically:

- Category Study, Risk Flagging, and Size/Colour Suggestion % never include
  Bazaar at all, in any view — "Combined (whole business)" on those three
  reports always means the three normal stores only, never all four.
- Only the Profitability report can include Bazaar, via an "Include
  Bazaar" toggle that is **off by default**. Turning it on shows a second
  set of numbers ("including clearance") side by side with the default
  core-retail numbers — Bazaar's typically-discounted, sometimes
  below-cost sales are never silently blended into the main margin figure.

Every report that supports locations lets a person view one location at a
time, or "Combined," which sums the three normal stores together.

---

## 5. The "Report Date" — What "Today" Means

Category Study and Risk Flagging never use the real-world calendar date as
"today." Instead, every calculation on those two reports is anchored to the
**latest Transaction Date found in the uploaded SA79 file** — shown in a
banner at the top of the Reports screen (e.g. "Report date: 31-Aug-2026").

This matters because a sales export is a point-in-time snapshot: it should
be forecast forward from the date its own data actually ends, not from
whenever someone happens to open the tool days or months later. If SA79
has no usable Transaction Date at all, the tool falls back to the system
clock and says so clearly in the banner, rather than guessing silently.

Everything downstream — Gap months, all three forecast methods, Coverage,
and even which "Order on the way" rows count as a *future* shipment at all
— is measured against this report date.

---

## 6. Core Calculations

### 6.1 "Next shipment" date

For a given category (or an individual SKU, on the drill-down), "Next
shipment" is the **earliest future Expected delivery date** among all
Order-on-the-way rows belonging to that category/SKU — "future" meaning on
or after the report date. A shipment whose date is before the report date
is ignored (it should already have arrived by now). Order on the way isn't
treated as location-specific — it's whole-business/warehouse incoming
stock, used the same regardless of which location view is selected.

If no qualifying order exists, Next shipment is blank, and every forecast
method below reads zero for that category/SKU (see 6.3) — this is correct
behaviour, not a bug: with no known future shipment date, there is no
defined time horizon to forecast demand for.

### 6.2 Gap months

**Gap months** = the real calendar distance between the report date and
the next shipment date, measured in days and rounded to the nearest whole
month using an average of 30.44 days per month.

> Example: report date 31 Aug, next shipment 31 Oct → 61 days → 61 ÷ 30.44
> = 2.0 → rounds to **2 gap months**.

If the shipment date is on or before the report date (or there is no
shipment date at all), Gap months is **0**.

All three forecast methods below calculate demand for exactly this gap
period — never a flat, generic full-year number.

### 6.3 The three forecast methods

A forecast method is selected once at the top of the Reports screen and
shared by Category Study and Risk Flagging. Each produces a forecasted
quantity to be sold **during the gap period** (not per month, not per
year — specifically scaled to however many gap months apply).

**Average /12** — Spreads last year's total sales evenly across every
month, then scales that even rate up to the gap length.
> Formula: (total quantity sold in the trailing 12 full months before the
> report date ÷ 12) × gap months.

**Year-over-Year (YoY)** — Uses what actually sold in the *same* calendar
months one year earlier as the gap period will cover.
> The specific months used: count back from — and *including* — the
> shipment's own month, for as many months as the gap covers, then shift
> that whole list back one year. Example: a 2-month gap ending in an
> October shipment uses September + October of the current cycle →
> shifted back a year → sums actual sales from September and October of
> the prior year. The shipment's own month is deliberately included,
> because even a shipment arriving late in its month doesn't cover any of
> that month's demand — stock on hand still has to last through it.
> If a given gap month has no matching data from a year earlier, that
> month simply contributes zero and the result is flagged as
> lower-confidence.

**Trailing 3-month** — Reacts fastest to a recent trend: averages the last
three calendar months' actual sales quantity, then scales that average
rate up to the gap length.
> Formula: (sum of the last 3 calendar months' quantity sold ÷ however many
> of those 3 months actually have data) × gap months. If fewer than 3
> months have any sales history, the result is flagged as lower-confidence.

A fourth method ("Seasonality-adjusted") was considered and deliberately
dropped: built from only a single year of history, it mathematically
reduced to exactly the same answer as Year-over-Year, so it never actually
added anything different.

### 6.4 Coverage (months)

**Coverage (months)** answers: *at the forecasted demand rate, how many
months will the current stock on hand last?*

> Formula: first convert the forecast into a **monthly rate** by dividing
> it by the number of gap months it covers, then divide current stock on
> hand by that monthly rate.
>
> Coverage (months) = SOH ÷ (Forecast quantity ÷ Gap months)

This two-step approach matters whenever the gap is longer than one month:
dividing stock on hand directly by the raw multi-month forecast total (skipping
the "convert to a monthly rate first" step) would understate how long the
stock actually lasts. Coverage is blank whenever there's no gap to measure
(Gap months = 0) or the computed monthly demand rate is zero or negative.

Caution worth flagging to anyone reading this report: because current
stock on hand and matched sales history don't always fully overlap (e.g. a
SKU in stock today might have thin or no recent sales history matched to
it), Coverage can look extreme for a thinly-traded category. That's
arithmetically correct given what's actually matched — not a bug — but
worth cross-checking against another forecast method, or plain intuition,
before acting on an outlier number.

---

## 7. Risk Flagging — Classification Rules

Risk Flagging re-uses the same Category Study numbers (same forecast
method, same gap/coverage logic) and classifies each category — and, on
drill-down, each individual SKU — into one of three tiers by comparing
stock on hand against predicted sales for the gap period:

| Tier | Condition | Meaning |
|---|---|---|
| 🔴 Red | Stock on hand is less than 95% of predicted sales | Will likely run out before the next shipment |
| 🟢 Green | Stock on hand is between 95% and 105% of predicted sales | Healthy — roughly matched to demand |
| 🔵 Blue | Stock on hand is more than 105% of predicted sales | Overstocked relative to demand |

**Special case:** if predicted sales for the period is zero or negative
(no demand was forecast — most often because there's no known future
shipment, see 6.1), the tier is Blue if there's any stock on hand at all
("overstock" with nothing driving a sale), or Green if there's also no
stock (nothing to flag).

The same tiering rule applies identically whether looking at a whole
category, a Sub Category drilled into from it, or an individual SKU
drilled into one level further.

---

## 8. Size/Colour Suggestion %

This report compares **what's selling** against **what's in stock**, broken
down by Size and Colour within each category, to flag mismatches.

For each Size+Colour combination within a category:

- **Sales Mix %** = that combination's share of total units sold in the
  category (sales side comes from SA79, which already carries resolved
  size/colour).
- **SOH Mix %** = that combination's share of total current stock in the
  category (stock side comes from INV01, with size/colour parsed out of
  its Reference field the same way as SA79's — see Section 2.3 — and only
  for SKUs with non-zero stock).
- **Diff (percentage points)** = SOH Mix % − Sales Mix %.

The suggestion is then:

| Diff | Suggestion |
|---|---|
| More than 3 percentage points below zero (selling faster than it's stocked) | **Increase** — under-supplied |
| More than 3 percentage points above zero (stocked heavier than it's selling) | **Decrease** — over-supplied |
| Within ±3 percentage points | **Balanced** |

The ±3 percentage point threshold is a deliberate buffer so that small,
normal noise between the two mixes doesn't get flagged as a real
imbalance.

---

## 9. Profitability

Profitability works differently from the other three reports: it's a
SKU-level calculation engine first, which can then be grouped either by
**Category** (with Sub Category drill-down) or by **Location**, rather
than being a single fixed table.

Per SKU, per sale, the engine tracks: quantity sold, Sales ex-VAT, and
Cost Value, each attributable to a Category, Sub Category, Location, and
Season.

Calculations, once grouped (by category or by location):

- **Margin Value** = Sales ex-VAT − Cost Value.
- **Margin %** = Margin Value ÷ Sales ex-VAT × 100. Left blank (not zero)
  if there were no sales to divide by.
- **Sell-through %** = Quantity Sold ÷ (Quantity Sold + current Stock on
  Hand) × 100. This stands in for a "beginning inventory" figure, since
  none of the source files carry one explicitly.
- **"Sales ex-VAT"** is simply SA79's Sale Value used as-is — none of the
  source files carry a separate VAT field or rate to net out, so this is
  not a true net-of-VAT figure, just the label used for what's available.

**Location grouping** shows one row per physical location, plus a bold
"Combined" row summing the three normal stores. With "Include Bazaar"
turned on, it adds a second bold "Combined incl. Bazaar" row and Bazaar's
own row — so core-retail and including-clearance numbers always sit
side by side rather than silently blending into one number.

In one real dataset, Bazaar's own numbers came back with a genuinely
negative margin (clearance stock sold below cost) — this is exactly the
kind of result the core-vs-including-clearance split exists to surface
honestly, not something to treat as an error.

---

## 10. Business Rules and Exceptions — Quick Reference

A consolidated list of the judgment calls and exceptions agreed on, for
quick lookup:

1. **Bazaar is excluded from Category Study, Risk Flagging, and
   Size/Colour Suggestion % entirely**, in every view including
   "Combined." Only Profitability can include it, and only via an
   off-by-default toggle.
2. **INV01's Category is the only truly required classification field.**
   SA79's and Order's Category/Sub Category columns are optional by
   design — real exports of either file frequently have no genuinely
   equivalent column, and forcing a mapping would create false conflicts.
3. **A casing-only difference between files is never a real conflict** —
   only a genuine difference in the actual value is. When sources agree
   except for casing, INV01's casing wins, then SA79's, then Order's.
4. **Report date is the latest SA79 Transaction Date, not the real
   calendar date**, for Category Study and Risk Flagging. Falls back to
   the system clock (clearly flagged) only if SA79 has no usable date.
5. **Gap months use a 30.44-day average month** and round to the nearest
   whole month; a shipment due on/before the report date counts as a
   0-month gap (nothing to forecast for).
6. **Coverage (months) always converts the forecast to a monthly rate
   first**, then compares stock on hand to that rate — never a direct
   stock-over-raw-forecast division.
7. **Risk tiers**: Red < 95%, Green 95–105%, Blue > 105% of predicted
   sales; a SKU/category with stock but literally zero predicted sales is
   tiered Blue (overstock), not Red.
8. **Size/Colour balance threshold is ±3 percentage points** between
   stock mix and sales mix before a real imbalance is flagged.
9. **Sell-through % substitutes for "beginning inventory"**, since no
   source file provides one: Qty Sold ÷ (Qty Sold + current SOH).
10. **"Sales ex-VAT" is not actually net of VAT** — it's SA79's Sale Value
    used as-is, since no VAT field/rate exists in the source data.
11. **A SKU with no category anywhere lands in "(Uncategorized)"** rather
    than being dropped or guessed at — it appears as its own visible
    row/category on every report.
12. **Grand-total/subtotal rows in INV01 and SA79 are always filtered
    out** before any calculation (they are not real SKUs and would
    otherwise inflate every stock or sales total).
13. **A genuine category conflict between files re-surfaces every new
    session**, even if a previous decisions file is loaded — a prior
    decision only auto-applies once there's no live disagreement left.
14. **13-digit barcodes are only converted to 12-digit Item Codes when
    the 13th digit verifiably checksums against the first 12** — never a
    blind truncation, to avoid corrupting a genuinely different code.
15. **A Store Name that doesn't match any known location is excluded
    from every location-based figure**, not folded into "Combined" or
    guessed at.

---

## 11. Known Real-World Data Quirks (worth checking for in any new export)

These were observed in actual production files during testing, and are
worth re-checking whenever a new export is received, since they can
silently distort results if unhandled:

- INV01 and SA79 exports can end with summary/subtotal rows that look like
  real SKU rows unless the Item Code column is inspected closely (e.g.
  "TOTAL-ACCESSORIES", a trailing "Grand Total" row with no item code).
- A barcode/EAN column can be 13 digits where the "real" SKU code is 12 —
  always check whether the extra digit is a valid checksum before assuming
  the codes simply don't match.
- Colour codes can appear as plain numbers in one file and zero-padded
  text in another for the exact same colour.
- A Reference-style field (`Style-ColourCode-Size`) can occasionally use
  spaces instead of hyphens, and the size portion can itself contain a
  hyphen (size ranges) — don't assume a single fixed delimiter.
- Store names can carry numeric prefixes and share most of their words
  with another location's name — don't match on a simple "contains" check
  against the shortest/first candidate.
- Dates stored as text (not true Excel date values) are very often
  day-first (DD/MM/YYYY or DD.MM.YYYY) in these exports, which a
  spreadsheet tool's default date parsing can silently misread as
  month-first, especially for any day-of-month of 12 or below where no
  obvious error is thrown.
- A file's true column header can sit one row above a blank or
  placeholder cell on the header row itself, when a group of related
  columns shares one label (common in SAP-style exports).
