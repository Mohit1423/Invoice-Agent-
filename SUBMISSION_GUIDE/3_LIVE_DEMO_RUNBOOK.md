# Live interview demo: runbook and likely questions

## 10 minutes before
1. Open the **deployed URL** (wake it up: free Streamlit apps sleep after inactivity; the first load takes about 30 s).
2. Also have the local copy ready as a backup: `streamlit run app.py` (or `python run.py samples/<file>.pdf` in a terminal).
3. Click **Reset demo data**.

## Run order (always the same)
1. Happy path → **APPROVED**
2. Edge 1a split (3 of 3) → **APPROVED** (split billing note)
3. Edge 1b over-bill → **NEEDS REVIEW** (show the PO match stage)
4. Edge 2 duplicate "417" → **REJECTED**
5. Edge 3 missing PO → **APPROVED, PO inferred** (show the candidate scores)
6. Edge 4 scanned → **APPROVED via OCR** (show the OCR text and confidence)
7. Dashboard
8. Bonus if asked: run the happy path **again**. It's now **REJECTED** as an exact duplicate, because the process remembers.

⚠️ Run 1a **before** 1b. Both orders give NEEDS REVIEW for 1b, but the explanation is cleaner this way.
If they ask you to upload their own PDF: it will either extract and decide, or hold with "missing fields".
It doesn't crash. That's a good moment to explain the LLM fallback.

## Questions they'll likely ask

**Why rules for the decision and not an LLM?**
Money decisions have to be auditable and repeatable. The same invoice must always get the same answer, with a
reason a controller can check. AI is used where it's strong: reading (OCR, and an LLM fallback for unfamiliar layouts).

**How do you stop OCR or the LLM from inventing numbers?**
Arithmetic cross-check. Line items must sum to the subtotal, and subtotal plus tax must equal the total. A misread digit
breaks the sums, so the invoice goes to review instead of being paid. The LLM prompt also says "null if not printed".

**Why are those your edge cases?**
They're the expensive real failures: paying twice (duplicate), paying more than ordered (over-billing), invoices
that can't be routed (missing PO), and documents a simple parser can't read (scans). And split billing is a trap:
same-amount invoices are *normal* there. My first version wrongly flagged them as duplicates, so I switched to using
the PO balance as the guard.

**What's the tolerance logic?**
`data/policy.json`: amount ±2% or $25, whichever is larger; unit price ±2%; auto-approve up to $25k; duplicate
window 60 days; PO inference needs ≥ 75% and a 15-point lead over the next PO. Changing a number there changes the behaviour, with no code change.

**How does PO inference work?**
For each open PO of that vendor: 50% amount fit (invoice subtotal vs PO remaining) + 50% line-item text similarity.
Auto-match only if one clearly wins; otherwise hold and ask the vendor for the PO number.

**How does duplicate detection work?**
Exact number match → reject. Same digit core (`INV-00417` → `417`) + same vendor + same amount → reject. Same amount
within 60 days but a different number → review, *unless* the PO still has budget (split billing).

**What happens to a held invoice?**
It's registered (so a resubmission is caught) but doesn't use up PO budget. It gets an owner (the PO buyer, AP
manager or AP clerk) and a draft vendor email.

**How would this run in production?**
Intake from the AP mailbox (Gmail API or an n8n email trigger) instead of upload. Master data from the ERP instead of
CSV. Approved invoices posted to the ERP/payment run. Reviewer overrides logged to tune tolerances per vendor. A 3-way
match once goods-receipt data is available.

**Cost?**
Zero per invoice in the default mode: offline OCR and rules. With the LLM fallback, about 1–2k tokens per invoice,
used only when rules miss fields.

**What doesn't it handle?**
Multi-currency; credit notes; 3-way match; truly novel layouts without the LLM fallback; and line matching by SKU
(it uses text similarity).

## Code map (if they look at the code)
- `agent/pipeline.py`: the 8 stages + all decision rules (start here)
- `agent/extract.py`: rule extraction (label patterns that survive OCR's missing spaces)
- `agent/reader.py`: text layer vs OCR
- `agent/store.py`: invoice register (duplicates, PO consumption) + run history
- `app.py`: UI
