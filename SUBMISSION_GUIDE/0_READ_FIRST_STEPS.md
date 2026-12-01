# ASA Case Study: what to do, step by step

Problem chosen: **PS-1 · Finance / AP: Invoice processing, from PDF to decision**
Code: `assignment 2/invoice_agent/`
How to use the app: `4_HOW_TO_USE_THE_APP.md`

## Timeline (from the guide)
| When | What | Status |
|---|---|---|
| **Day 1** | Email the hiring coordinator with your choice | ⬜ send `1_EMAILS.md` → email 1 |
| Days 2–6 | Build | ✅ built and tested |
| **Day 7** | Email two links: **live runnable process** + **5-minute demo video** | ⬜ |
| Interview | Run it live: happy path + edge cases, explain decisions. No slides | ⬜ practise with `3_LIVE_DEMO_RUNBOOK.md` |

---

## Step 1 (today): tell them your choice
Send **email 1** from `1_EMAILS.md`. Subject: `ASA Case Study — Rahul Yadav — PS-1`.

## Step 2: run it on your laptop once
```bash
cd "assignment 2/invoice_agent"
pip install -r requirements.txt
streamlit run app.py
```
It opens in the browser. Click **Reset demo data**, then run each sample once to get a feel for it.

## Step 3: put the code on GitHub
Make a new **public** repo, e.g. `ap-invoice-agent`, and upload everything inside `invoice_agent/`
(same as for Kuku). It contains only made-up data, so it's safe to make public.
Don't upload `data/app.db` if it's there (it's in `.gitignore`).

## Step 4: deploy it (this is your "live and runnable" link)
1. Go to https://share.streamlit.io and sign in with GitHub.
2. **Create app → Deploy a public app from GitHub**. Repo: your repo, branch `main`, file `app.py`.
3. **Advanced settings → Python version 3.12** (important: the OCR library doesn't support 3.13 yet).
4. Click **Deploy**. The first build takes about 3–5 minutes. You get a URL like `https://xxxx.streamlit.app`.
5. Open the URL and run every sample once to check it works. Then click **Reset demo data**.

If the deploy fails, copy the error from "Manage app → logs" and send it to me.

## Step 5: record the 5-minute video
Follow `2_VIDEO_SCRIPT.md`. Use Loom (free). Click **Reset demo data** before recording.
Show the happy path, then at least one edge case (the script covers all four in 5 minutes).

## Step 6 (Day 7): submit
Send **email 2** from `1_EMAILS.md` with the app URL, the GitHub repo URL and the video URL.

## Step 7: interview prep
Read `invoice_agent/docs/DESIGN.md` (your assumptions and decisions) and practise with
`3_LIVE_DEMO_RUNBOOK.md`. They will ask *why* for every choice.

## Checklist
- [ ] Day-1 email sent
- [ ] GitHub repo public
- [ ] App deployed, all samples run correctly on the live URL
- [ ] Demo data reset after testing
- [ ] Video at most 5 minutes, shows happy path + edge case(s), link viewable by anyone
- [ ] Day-7 email sent with both links (+ repo)
- [ ] Rehearsed the live demo twice
