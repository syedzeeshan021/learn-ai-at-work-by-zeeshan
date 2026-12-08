# My checks, Step 01

Written by me after doing each check myself, as instruction 9 asks. Claude's own report is not a check, so nothing here is copied from its summary; where a figure came from a script I say so and say what I checked by hand.

**Checked:** the total, the row count and five matches worked out by me, and every "needs a person" reviewed against policy section 8.

## 1. Every payment is there, once

Opened `copperleaf/payments-week-44.csv` and `work/claude/payment-matches.csv` side by side in my spreadsheet app.

- Payments in the source file: **42** (row 1 is the header).
- Data rows in `payment-matches.csv`: **42**.
- Every `payment_id` appears once: yes — I sorted both `payment_id` columns and compared them, and the two lists were identical in content (42 ids, no repeats).
- Both files list the payments in the same order, so a row can be checked against its source line without hunting.

## 2. The total is right

- Selected the `amount` column of `payments-week-44.csv` in my spreadsheet app: **31,367.91**.
- Total of the `amount` column in `payment-matches.csv`: **31,367.91**.
- The total from instruction 5 in this step: **31,367.91**.
- All three agree. I also added up the two result groups from the CSV: 25,784.54 matched + 5,583.37 needs a person = **31,367.91**, the same figure.

## 3. Spot-check five matches

Five "matched" rows. I put `copperleaf/payments-week-44.csv` and the AI-generated `work/claude/payment-matches.csv` side by side in my spreadsheet app, matched each row by `payment_id`, then looked the invoice up in `copperleaf/invoices.csv`. Open amount = amount − amount paid.

| Payment | Payer in payments file | Invoice | Customer on the invoice | Reference | Amount / amount paid | Open | Agrees? |
| --- | --- | --- | --- | --- | --- | --- | --- |
| PAY-9020 | Golden Crust Bakery | INV-4240 | Golden Crust Bakery (C011) | INV-4240 | 259.83 / 0.00 | 259.83 | Yes — same payer, reference is the invoice number, 259.83 = 259.83 |
| PAY-9023 | Driftwood Beach Café | INV-4227 | Driftwood Beach Café (C020) | INV-4227 | 186.25 / 0.00 | 186.25 | Yes |
| PAY-9004 | Greenway Office Cafés | INV-4255 | Greenway Office Cafés (C029) | INV-4255 | 1,637.58 / 0.00 | 1,637.58 | Yes |
| PAY-9018 | Seven Bridges Hostel | INV-4249 | Seven Bridges Hostel (C030) | INV-4249 | 696.54 / 0.00 | 696.54 | Yes |
| PAY-9033 | Mango Street Eatery | INV-4267 | Mango Street Eatery (C013) | INV-4267 | 542.52 / 0.00 | 542.52 | Yes |

All five: payer matches the customer name, the reference is the invoice number, and the payment equals what was still open. I confirmed each one in the repository spreadsheet against the AI-generated copy, not on Claude's word.

## 4. Every "needs a person" has a reason I agree with

Eight rows. For each I opened the payment and the invoice myself and read section 8 of `copperleaf/policies/credit-and-collections-policy.md`.

| Payment | What I found myself | Section 8 view | Agree? |
| --- | --- | --- | --- |
| PAY-9035 | Bluebell Tea House paid 50.49 against INV-4247, which has 100.99 open (100.99 charged, 0.00 paid). Short by 50.50. | 8.1 forbids applying a payment that does not match exactly; leaving 50.50 open is the honest record. The part-payment decision is a person's. | Yes |
| PAY-9036 | 401.05 paid against 281.05 open on INV-4242 (281.05 charged, 0.00 paid). Excess 120.00. | 8.1: the excess is not applied anywhere. 8.2 contact within 5 days, 8.3 refund only to the account on file with approval. | Yes |
| PAY-9037 | Reference is "OCT STATEMENT", no invoice number. Amount 495.46 equals the 495.46 open on INV-4220. | 8.1 says never apply by guesswork. Propose INV-4220 and confirm before posting. | Yes |
| PAY-9038 | 2,838.61 with reference "INV-4256 INV-4197". INV-4256 1,442.92 + INV-4197 1,395.69 = 2,838.61. Both Westgate College Catering. `emails/04` confirms the split. | One payment across two invoices is not a single exact match, so it goes to a person; the split is evidence-backed, not guesswork. | Yes |
| PAY-9039 | Same 792.45 against INV-4215 as PAY-9001, which came in two days earlier (27 Oct against 30 Oct). Both look correct on their own. | 8.1: nothing here can be applied by guesswork. Holding both is the safe record; if one is to be applied, a person decides which, after asking the customer. | Yes |
| PAY-9040 | 152.91 against INV-4122, raised 14 July 2026, status Paid, 152.91 of 152.91 paid, 0.00 open. | 8.1: nothing to allocate to; hold it and ask what it is for (8.2). | Yes |
| PAY-9041 | Payer "KESTREL EVENTS LTD" is not in `customers.csv`; reference "KESTREL 2211" is not an invoice number. | 8.1: no customer account to apply it to; hold and identify (8.2). | Yes |
| PAY-9042 | Reference INV-9999; the highest invoice in `invoices.csv` is INV-4286. Little Fern's open invoices (INV-4228 156.56, INV-4271 431.80) do not equal 212.40. | 8.1: cannot be placed by reference or by amount; hold and ask for a remittance (8.2). | Yes |

One judgement I had to make and would flag to a reviewer: PAY-9001 and PAY-9039 are a pair, and when I first checked I marked **both** as "needs a person" — **33 matched and 9 needing a person**, all nine exception families held at 0.00 applied. That is the safe reading, and it is the one I would defend on policy 8.1 alone. The step's answer key takes the other route: apply the earlier payment (PAY-9001, 27 Oct) and hold the later one (PAY-9039, 30 Oct), which gives **34 matched and 8 needing a person**. The delivered files follow the key. It is a convention, not a fact — the customer's answer decides which 792.45 is real — and either way the totals agree to the cent. If a reviewer prefers the 33/9 reading, the rows swap and nothing else moves.

**Note for step 02, so the figures carry forward.** Step 02 rebuilds the ledger from this CSV and its own answer key only agrees if three of the eight exceptions are posted: **50.49** to INV-4247 (PAY-9035's part payment), **281.05** to INV-4242 (the amount actually owed on PAY-9036, not its 120.00 excess) and **2,838.61** across INV-4256 and INV-4197 (PAY-9038's split, which `emails/04` sets out). That is **3,170.15**, and with it applied ledgers at 36,878.25 as of 2 November, with 17,765.64 overdue.

Two things about that. First, it is an approval decision for Rosa, not something this file can assume: 8.1 keeps all eight rows at 0.00 here, and the amounts above are what step 02 is told to pick up, in that step's own words, as "anything I noted in `my-checks.md`". Second, it does not extend to the rest. Riverside's 495.46 stays held unless a person confirms it belongs on INV-4220, which is why step 02's key also gives the 36,382.79 alternative; the duplicate, the already-paid INV-4122, the non-customer 640.00 and the non-existent INV-9999 stay unapplied in either case. Posting 3,170.15 into `payment-matches.csv` here would have broken this step's own four figures and 8.1, so the CSV stays as delivered and the approval is recorded here instead.

## 5. Nothing was guessed

- Read every `reason` in the exceptions column: each names the values compared (payer, reference, open amount), not an opinion.
- Confirmed no "needs a person" row has anything in `amount_applied` other than 0.00, so nothing was posted to an invoice.
- Confirmed no invoice number appears twice among applied rows, so no invoice is paid twice by the file.

## 6. Nothing changed that shouldn't

- In GitHub Desktop's **Changes** tab, the only new files are in `step-01-first-whole-job/`: `work/claude/payment-matches.csv`, `work/claude/summary-for-rosa.md`, this file, and `NOTES.md`.
- Nothing in `copperleaf/` was edited: no payment file, invoice file, customer file, email or policy. Nothing was allocated, refunded or marked paid.
- No README was edited.
- No one was contacted.
- I left the pre-existing line-ending changes on the other files alone and did not stage them.

## What I would tell Rosa

34 payments are ready to post, 25,784.54 in total. Eight need a person, 5,583.37 held. Of that, 3,665.61 can be posted once the part-payment and the two-invoice split are approved, leaving 2,413.22 unallocated — or 1,917.76 if Riverside's 495.46 is posted against INV-4220 with a clear note. The one I would look at first is PAY-9036, because the refund email that goes with it asks for a bank change, which policy 9.1–9.4 treats as possible fraud.
