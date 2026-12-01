# Emails to the hiring coordinator

## Email 1: Day 1, problem choice

**Subject:** ASA Case Study — Rahul Yadav — PS-1

Hi [Coordinator name],

Thank you for moving me to the case-study round. I'd like to take up **PS-1: Invoice processing, from PDF to
decision**.

My plan is a process that takes a vendor invoice PDF (digital or scanned), extracts and validates it, checks
the vendor and duplicates, matches it to the purchase order (including split and missing-PO cases), and returns
an approve / review / reject decision with the reasoning and next owner visible at every step.

I'll share the live process and a 5-minute demo video by Day 7.

Best regards,
Rahul Yadav
B.Tech Chemical Engineering, IIT Roorkee · 23112080
rahul_y@ch.iitr.ac.in

---

## Email 2: Day 7, submission

**Subject:** ASA Case Study — Rahul Yadav — PS-1 — Submission

Hi [Coordinator name],

Please find my PS-1 (invoice processing) submission below:

1. **Live process:** [Streamlit app URL]
2. **5-minute demo video:** [Loom / video URL]
3. Code (for reference): [GitHub repo URL]

**In short:** the process reads an invoice PDF (digital, or scanned via offline OCR), extracts the fields,
validates the arithmetic and dates, checks the vendor master, detects duplicates, and matches the invoice to a
purchase order. It then returns APPROVED, NEEDS REVIEW or REJECTED, with the reasons, the person who needs to act,
and a draft email to the vendor. A live run view shows each stage as it executes, and a dashboard shows history
and the exception queue.

**Edge cases built in:** split invoices that eventually over-bill a PO; a duplicate re-sent with a reformatted
invoice number; an invoice with no PO number (the PO is inferred); and a scanned image invoice. The app includes
a "Reset demo data" button, so every scenario can be replayed live.

Happy to walk through it in the interview.

Best regards,
Rahul Yadav
