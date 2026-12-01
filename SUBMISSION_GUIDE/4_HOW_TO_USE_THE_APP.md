# How to use the app

**Live app:** https://invoiceagent-iodpjwj6zdwvtwwvybhdcc.streamlit.app/
**Code:** https://github.com/Rahul2004Yadav/invoice_agent

The app is an automated accounts-payable clerk for a company called **Northwind Manufacturing**.
You give it a vendor invoice (PDF). It checks the invoice and decides one of three things:

| Decision | Meaning | What happens next |
|---|---|---|
| 🟢 **APPROVED** | Everything matches | Queued for payment by the due date |
| 🟡 **NEEDS REVIEW** | Something a person must look at | Held and sent to a named person (e.g. the PO buyer) |
| 🔴 **REJECTED** | Must not be paid (duplicate, blocked vendor) | Not paid; a draft email to the vendor is ready |

---

## 1. Before you start (every time)

1. Open the link. If you see **"This app has gone to sleep"**, click **"Yes, get this app back up!"** and wait
   about 30 seconds. Free apps sleep when nobody uses them.
2. In the left sidebar, click **↺ Reset demo data**. This puts everything back to the starting state.

> **Why reset?** The app *remembers*, like a real AP system. After an invoice is approved, its PO budget is used
> up, and running the same invoice again is (correctly) rejected as a duplicate. Reset gives you a clean slate.

## 2. The left sidebar

| Item | What it does |
|---|---|
| ▶️ **Process invoice** | Run an invoice through the process (main page) |
| 📊 **Dashboard** | History of every run, totals, and the "who needs to act" queue |
| 📚 **Master data** | The company's vendors, purchase orders (with how much budget is left), and rules |
| 🗺️ **How it works** | The process map and the decision rules in one page |
| Reading engines | Shows which readers are on: PDF text, OCR (for scans), LLM (off by default) |
| ↺ **Reset demo data** | Clears history and restores starting data |

## 3. Process an invoice (main page)

1. **Input:** choose **Sample invoice** (ready-made test files) or **Upload a PDF** (your own invoice).
2. **Sample:** pick one from the list (see section 5 for what each one shows).
   The invoice appears on the right.
3. **Extraction:** leave it on **Auto**.
4. **Demo pace:** how long to pause between stages so viewers can follow. **0.5 s** is good for demos;
   **0** runs at full speed.
5. Click **▶ Run process**.

### What you'll see: the live run
The 8 stages light up one by one:

| # | Stage | What it checks |
|---|---|---|
| 1 | Ingest document | File received: pages, size |
| 2 | Read text | Digital PDF: reads the text. Scanned image: uses **OCR** and shows its confidence |
| 3 | Extract fields | Finds invoice number, dates, PO number, line items, subtotal, tax, total |
| 4 | Validate invoice | Do line items add up? Does subtotal + tax = total? Is the tax rate sensible? Are the dates OK? |
| 5 | Vendor check | Is the vendor known and approved? Tax ID matches? Any "new bank details" request? |
| 6 | Duplicate check | Was this invoice already received, even with a different-looking number? |
| 7 | PO match | Which purchase order? Are the items and prices on it? Is there enough budget left? |
| 8 | Decide & record | Makes the decision and saves it |

Icons: ✅ passed · ⚠️ needs a person · ❌ blocks payment.
**Click any stage to open it and see the evidence** (the text it read, the fields it found, the PO comparison table…).

### Then: the decision
- A coloured **decision card**: the decision, a one-line reason, the **next action** and the **owner**.
- **Why:** every problem found, and who should handle it.
- **Notes:** things that are fine but worth knowing (e.g. "PO was inferred").
- **Vendor email draft** tab: a ready-to-send email when the vendor needs to fix something.
- **Raw record (JSON)** tab: the full machine-readable result.

## 4. Dashboard
- **Top row:** invoices processed, how many were auto-approved ("touchless" %), held, rejected, total $ approved,
  average processing time.
- **Decisions chart** and the **exception queue**: every held or rejected invoice with the person who must act.
- **Run history:** every run, filterable by decision.
- **Open a run:** pick any past run to see its decision card and full stage log. This is the audit trail.

## 5. The sample invoices: what each one shows

Run them **in this order** after a reset:

| # | Sample | Result | What to point at |
|---|---|---|---|
| 1 | **Happy path**: Delta Precision | 🟢 APPROVED | All 8 stages green; stage 7 shows each line matches the PO |
| 2 | **Edge 1a**: split invoice, shipment 3 of 3 | 🟢 APPROVED | Same $1,450 as earlier invoices, but the PO still has budget, so it's normal split billing (see Notes) |
| 3 | **Edge 1b**: split invoice that over-bills | 🟡 NEEDS REVIEW | Stage 7: PO is $4,350, already fully billed; this would go over. Routed to the PO buyer |
| 4 | **Edge 2**: duplicate "417" | 🔴 REJECTED | "417" is INV-00417 (already paid) re-sent with a new date |
| 5 | **Edge 3**: no PO number | 🟢 APPROVED | Stage 7 table: the vendor's open POs scored; PO-2026-1003 wins clearly |
| 6 | **Edge 4**: scanned image | 🟢 APPROVED | Stage 2: OCR text + 98% confidence; Notes: the sums confirm the OCR reading |
| 7 | Extra: blocked vendor | 🔴 REJECTED | Vendor is blocked **and** asks to pay new bank details (fraud warning) |
| 8 | Extra: price variance | 🟡 NEEDS REVIEW | Toner billed at $66.50 vs PO $64.00 (+3.9%, limit 2%) |

**Bonus:** after the above, run **Happy path** again → 🔴 **REJECTED** as an exact duplicate. It remembers.

## 6. Uploading your own PDF
Choose **Upload a PDF**, drop in any invoice, and click **Run process**.
- If it's from a vendor in the master data, it's checked fully.
- If the vendor is unknown, or fields can't be found, it goes to 🟡 **NEEDS REVIEW** and says exactly what's
  missing. It never crashes or guesses.

## 7. Master data page
- **Vendors:** who is approved or blocked.
- **Purchase orders:** each PO's total, **how much is already invoiced, and what remains**. Watch this change
  as you approve invoices.
- **Invoice register:** every invoice the system knows about (used for duplicate checks).
- **Policy:** the thresholds the rules use (±2% price tolerance, $25,000 auto-approve limit, etc.).

## 8. Tips and troubleshooting
| Problem | Fix |
|---|---|
| App says it's asleep | Click "Yes, get this app back up!" and wait about 30 s |
| Scanned sample is slow the first time (~8 s) | The OCR model is loading; it's faster after the first run. Run it once before a demo |
| A sample gives a different result than the table above | You ran samples out of order or twice: click **Reset demo data** and run again |
| Page shows an error | Refresh the browser; if it persists, Streamlit's "Manage app → Reboot" |
| Need a backup during an interview | Run locally: `pip install -r requirements.txt` then `streamlit run app.py` (or `python run.py samples/<file>.pdf` in a terminal) |
