# BOL Extraction — Design Spec (POC)

The companion `bol_extraction_schema.json` is the OpenAI strict-mode Structured Outputs
schema. This file explains how the system uses it. Hand both to Claude Code.

## Scope (POC)
- Single-page images/PDFs, read one at a time from a local folder.
- Vision model only (no OCR). Handwriting and scans are handled by the model's vision.
- No batching, no document classification.
- OpenAI provider, Structured Outputs with `strict: true`.

## The object, in three tiers
Every document produces the **same** object. Absence is `null`, never a missing key.

| Section | Purpose | Wrapper per field |
|---|---|---|
| `core` | Escalation-critical fields | `{ value, source_text, confidence }` |
| `supplemental` | Nice-to-have | `{ value, confidence }` |
| `line_items[]` | Commodity rows | mixed (rich on weight/class/desc/nmfc) |
| `additional_fields[]` | Catch-all for surprises | `{ raw_label, value, confidence }` |
| `quality_flags` | Routing signals | booleans |

`source_text` (the verbatim text a value was read from) is only on fields that get
validated or escalated — it roughly quadruples that field's output tokens, so it is
spent only where it earns its keep. This is a deliberate cost lever.

## Critical field set (drives escalation)
Keep this as a config constant in code, NOT implied by the JSON section — so tiering can
change without touching the schema or prompt.

```
CRITICAL = [
  "core.bol_number",
  "core.carrier_pro",
  "core.pitt_ohio_pro",
  "core.ship_from",
  "core.ship_to",
  "core.ship_date",
  "line_items[].weight_lbs",
  "line_items[].class",
]
```

## Confidence philosophy
Self-reported `confidence` is a **weak** signal — models report high confidence on
hallucinated values, precisely on the handwritten/low-contrast cases that matter most.
Rank the signals:

1. **Deterministic validation** (strongest) — see rules below.
2. **Cheap-vs-expensive agreement** — when you escalate, keep the cheap answer and
   compare. Agreement = strong. Disagreement = flag for review even if both sound sure.
3. **`source_text` grounding** — a value with no supporting `source_text` is suspect.
4. **Self-reported `confidence`** (weakest) — a tiebreaker prior, never the arbiter.

## Escalation logic
```
1. Cheap model extracts against the schema.
2. Run validation on all CRITICAL fields.
3. If every critical field passes validation AND clears confidence threshold
   AND quality_flags show no handwriting/low_contrast -> ACCEPT.
4. Otherwise -> expensive model re-extracts the same image.
5. Compare the two outputs field by field:
     - agree + valid            -> accept the value
     - disagree, OR still fails -> route to review (write both answers + source_text)
6. Anything still unresolved -> needs_review = true.
```
"Review" for the POC = write the record to a `needs_review/` folder (or set
`review_required: true`) with the failing fields and both model answers attached. No UI yet.

## Validation rules
**Schema-enforced (the model literally cannot break these):**
- `line_items[].class` — restricted to the standard freight-class enum.
- Every key present; types correct; nullability respected.

**App-side (strict mode does NOT enforce ranges or regex — do these in code):**
- `pitt_ohio_pro` — expect `AAA-##########` (3-letter terminal, dash, 10 digits). Regex check.
- `carrier_pro` vs `pitt_ohio_pro` — keep separate; never merge. (In the samples they
  sometimes match numerically and sometimes don't — do not build a hard cross-check on 4 docs.)
- `nmfc` — loose numeric pattern like `#####[-##]`. Flag, don't reject.
- `weight_lbs` — must parse as a positive number.
- Any field with a non-null `value` but null `source_text` -> lower trust / candidate for review.

## Dates
The schema captures the **raw** string only. In app code, as a separate step:
- Attempt to parse.
- If the string is ambiguous (e.g. `07/08/2026`, could be Jul 8 or Aug 7) AND the
  document has both US and Canadian parties, mark the date ambiguous and route to review.
- Never let the model silently normalize a date.

## Notes on the sample data
- The Pitt Ohio barcode is the most reliably-shaped identifier on the page — a good
  high-confidence anchor when Pitt Ohio is the carrier.
- Freight terms appear as text in some layouts and checkboxes in others; the model reads
  both into `supplemental.freight_terms` as text.
- `region` intentionally unifies US state and Canadian province so cross-border BOLs
  don't need a second schema.
