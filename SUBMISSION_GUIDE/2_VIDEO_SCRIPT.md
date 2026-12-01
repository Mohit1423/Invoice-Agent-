# 5-minute demo video script

**Before recording:** open the app, click **Reset demo data**, set Demo pace to about 0.5 s.
Have the Process page open. Speak in your own words; the lines below are a guide.

---

### 0:00–0:30 | The problem
> "Hi, I'm Rahul. I picked PS-1, invoice processing. Today an AP clerk opens every invoice PDF, finds the PO in a
> spreadsheet, checks the numbers and decides. It's slow, and on a Friday afternoon it's where expensive mistakes
> happen: paying a duplicate, or paying more than was ordered. I built a process that does that end to end and
> shows its reasoning at every step."

Screen: the How it works page, with the process map.
> "Eight stages: read the PDF (with OCR if it's scanned), extract fields, validate the maths, check the vendor,
> check duplicates, match the PO, then decide. My key design choice: **AI reads, rules decide.** OCR, and
> optionally an LLM, handle perception. The approve or reject decision comes from explicit rules, because a finance
> team has to be able to audit why money went out."

### 0:30–1:30 | Happy path
Process page → sample **Happy path** → **Run process**. Let the stages light up.
> "Clean digital invoice from Delta Precision. It reads the text layer, extracts 11 fields and 2 line items…"
Open **3. Extract fields** briefly, then **7. PO match**:
> "…the maths checks out, the vendor is approved, there's no duplicate, and it matches PO-1004 line by line at the
> PO price. Decision: approved, pay $6,235.20 by December 11th, queued for the payment run."

### 1:30–2:30 | Edge 1: split billing and over-billing
Run **Edge 1a**:
> "Freight is billed one truckload at a time, so the same $1,450 amount repeats. A naive duplicate rule would hold
> this. Mine sees the PO still has budget, so it's approved as split billing: 3 of 3 shipments, 100% of the PO."
Run **Edge 1b**, then open **7. PO match**:
> "Now the vendor bills two more shipments. The PO is already fully used, so this would be $2,900 over. It's held,
> with the arithmetic shown, routed to Marcus, the buyer who owns the PO, and there's a draft email to the vendor."

### 2:30–3:15 | Edge 2: disguised duplicate
Run **Edge 2**:
> "This is invoice '417' marked 'second notice' with a new date. We already paid INV-00417. The numbers look
> different, but the digit core, the vendor and the amount all match, so it's rejected as a duplicate. Paying twice
> is the most common expensive AP mistake."

### 3:15–4:00 | Edge 3 + Edge 4
Run **Edge 3** (missing PO), open **7. PO match** to show the candidate table:
> "No PO number on this one. The vendor has two open POs; it scores both on amount and line items, and PO-1003
> wins 100% to 13%, so it's matched and the inference is noted. If it were close, it would hold and ask."
Run **Edge 4** (scanned), open **2. Read text**:
> "This one is an image with no text at all. Offline OCR reads it at 98% confidence. Because OCR can misread a
> digit, it checks the invoice's own arithmetic: line items to subtotal to tax to total. They all agree, so the
> reading is verified and it's approved."

### 4:00–4:45 | Dashboard
> "Every run is recorded. Here's touchless rate, value approved, the exception queue with who has to act, and I
> can open any past run and see its full stage log, which is the audit trail."

### 4:45–5:00 | Close
> "It runs on free tools: Streamlit, offline OCR, rules in plain Python, and an optional LLM fallback. Next I'd add
> email intake and 3-way matching with goods receipts. Thanks!"

---
**If you're running long:** cut Edge 3 and the master-data page; keep the happy path, Edge 1b, Edge 2 and the dashboard.
