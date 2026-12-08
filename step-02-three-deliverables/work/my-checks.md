# My checks, Step 02

Written by me after doing each check myself, as instruction 9 asks. Claude's own report is not a check, so nothing here is copied from its summary; where a figure came from a script I say so and say what I checked by hand.

**Checked:** the grand total, three ages worked out from their due dates, two matched payments, the disputed line, the formulas on the Summary sheet, the three deliverables against each other, and every policy section the memo cites.

## 1. The grand total, by code

- Opened `work/claude/figures.csv`. It has **40** data rows plus the header.
- Selected the `amount_still_open` column and summed it in my spreadsheet app: **36,878.25**.
- The same column summed by a script: **36,878.25** (40 rows, no blanks, no text).
- The total I reported in instruction 3: **36,878.25**.
- The grand total in the sheet, `Summary!B13`: **36,878.25**.
- All four agree. The sheet's own check cell `B15` reads `OK`.

I also added the bands up myself: 18,028.55 + 12,441.91 + 3,908.97 + 1,414.76 + 0.00 + 1,084.06 = **36,878.25**.

## 2. Three ages, by hand

Report date is Monday **2 November 2026**. Days overdue = 2 November minus the due date, so a due date after 2 November gives a negative number and the invoice is not yet due.

| Invoice | Due date | My sum | Sheet says | Band I put it in | Sheet band | Agrees? |
| --- | --- | --- | --- | --- | --- | --- |
| INV-4275 Saltmarsh Inn | 21 Nov 2026 | 2 Nov − 21 Nov = **−19** | −19 | not yet due (19 days to go) | not yet due | Yes |
| INV-4206 Pocket Espresso Bar | 4 Oct 2026 | 29 days (Oct 4 → Nov 2) | 29 | 1–30 | 1–30 | Yes |
| INV-4141 Harbourline | 22 Aug 2026 | 72 days (9 left in Aug + 30 Sep + 31 Oct + 2 Nov) | 72 | 61–90 | 61–90 | Yes |

The three land in three different bands, one at each end of the range. The bands are inclusive: 29 is inside 1–30, and 72 is inside 61–90, not "over 90".

## 3. The payments really were applied

Two invoices paid by matched payments in week 44 (`copperleaf/payments-week-44.csv`, received 26 October):

| Payment | Payer | Invoice | Amount | Matched in step 01? | Still open in `figures.csv`? | On the sheet's Invoices tab? |
| --- | --- | --- | --- | --- | --- | --- |
| PAY-9020 | Golden Crust Bakery | INV-4240 | 259.83 | Yes — exact, reference is the invoice number | **No** | **No** |
| PAY-9023 | Driftwood Beach Café | INV-4227 | 186.25 | Yes — exact, reference is the invoice number | **No** | **No** |

Neither invoice number appears anywhere in `figures.csv`, in the Invoices sheet or in the customer totals. Had either been left open, the total would be 36,878.25 + 446.08 = 37,324.33, which is not what any of the three deliverables says. The payments were applied.

## 4. The disputed invoice is on its own line

- INV-4199, Brickyard Bistro, **1,084.06**, 33 days past its 30 September due date.
- In `figures.csv` its `age_band` is `disputed`, not one of the five bands.
- On the Summary sheet it sits on its own row, `A12`/`B12`, labelled "Disputed (INV-4199 — on its own line, not in the bands)", total **1,084.06**, 1 invoice.
- The overdue cell is `B14 = SUM(B8:B11)`, which runs from 1–30 to over 90. It does not include `B7` (not yet due) and does not include `B12` (disputed). It reads **17,765.64**.
- If the disputed amount had been counted as overdue, that cell would read 18,849.70. It does not.
- The disputed amount is still inside the total: `B13 = SUM(Invoices!$E$2:$E$41)` = 36,878.25, and inside Brickyard's customer total, 1,880.25, with a note saying so.

## 5. The sheet uses formulas

Opened `aged-receivables.xlsx` and clicked the band totals on the Summary sheet. The formula bar shows:

| Cell | Formula | Value shown |
| --- | --- | --- |
| B7 not yet due | `=SUMIF(Invoices!$G$2:$G$41,$A$7,Invoices!$E$2:$E$41)` | 18,028.55 |
| B8 1–30 | `=SUMIF(Invoices!$G$2:$G$41,$A$8,Invoices!$E$2:$E$41)` | 12,441.91 |
| B9 31–60 | `=SUMIF(Invoices!$G$2:$G$41,$A$9,Invoices!$E$2:$E$41)` | 3,908.97 |
| B10 61–90 | `=SUMIF(Invoices!$G$2:$G$41,$A$10,Invoices!$E$2:$E$41)` | 1,414.76 |
| B11 over 90 | `=SUMIF(Invoices!$G$2:$G$41,$A$11,Invoices!$E$2:$E$41)` | 0.00 |
| B12 disputed | `=SUMIF(Invoices!$G$2:$G$41,"disputed",Invoices!$E$2:$E$41)` | 1,084.06 |
| B13 total | `=SUM(Invoices!$E$2:$E$41)` | 36,878.25 |
| B14 overdue | `=SUM(B8:B11)` | 17,765.64 |

Every one is a formula over the Invoices sheet, not a typed number. The count column is the same shape (`COUNTIF`), and the customer rows use `SUMIF`/`MAX`/`COUNTIF`. `B15`, the bands-plus-disputed check, is an `IF` and reads `OK`.

## 6. All three agree

| Figure | Sheet | Memo | Slides |
| --- | --- | --- | --- |
| Total still open | B13 **36,878.25** | "owed 36,878.25 on 40 open invoices" | Slide 2 title and card **36,878.25** |
| Overdue | B14 **17,765.64** | "17,765.64 overdue" | Slide 2 title and card **17,765.64** |
| Not yet due | B7 **18,028.55** | "18,028.55 not yet due" | Slide 2 card **18,028.55** |
| Disputed | B12 **1,084.06** | "remaining 1,084.06 is the disputed INV-4199" | Slide 2 note and slide 3 row **1,084.06** |
| More than 30 days | 3,908.97 + 1,414.76 = **5,323.73** | "5,113.66 of the 5,323.73" | Slide 2 note **5,323.73** |

Same figures in all three, to the cent. The slides' speaker notes carry the same totals as the slide faces.

## 7. Every policy claim in the memo

Opened `copperleaf/policies/credit-and-collections-policy.md` (version 4.0) at each section the memo cites.

| Memo claim | Section | What the policy says | Right? |
| --- | --- | --- | --- |
| INV-4161 is past 45 days, so a final notice signed by the Finance Manager is due now | 5.1 | 45 days: final notice, signed by the Finance Manager | Yes — 58 days |
| INV-4193 is past the 35-day step: a phone call is due; final notice 9 November | 5.1 | 35: phone call; 45: final notice. 25 Sep + 45 = 9 Nov | Yes |
| INV-4207 is past 21 days: second reminder with a statement | 5.1 | 21: second reminder with a statement | Yes — 29 days |
| INV-4238 reaches 7 days on 4 November | 5.1 | 7: friendly reminder. 28 Oct + 7 = 4 Nov | Yes |
| INV-4141 is past every step | 5.1 | Steps run to 60 days; it is at 72 | Yes |
| INV-4141 is past 60 days, the first trigger in 4.1, so the account should be on hold | 4.1 | Hold when any invoice is more than 60 days overdue, or the balance is more than 10% over the limit | Yes |
| No new order on credit while on hold | 4.2 | While on hold, no new orders delivered on credit | Yes |
| Credit Controller proposes, Finance Manager approves, owner told the same day at this limit | 4.3 | Exactly that; owner told the same day where the limit is above 10,000. Harbourline is 25,000 | Yes |
| Only the Finance Manager lifts it | 4.4 | Only the Finance Manager may lift, once the cause is cleared or a payment plan agreed | Yes |
| A reminder is never sent for a disputed invoice, and reminders on it stop | 5.2, 6.2 | 5.2: never for paid, credited or disputed. 6.2: reminders stop until settled; other invoices still chased | Yes |
| The dispute is logged within two working days, with invoice number, reason and evidence | 6.1 | Logged within 2 working days, with those three things | Yes |
| The 1,084.06 credit note is inside the 500 to 2,500 band the Finance Manager approves | 6.3 | CC up to 500; FM up to 2,500; Owner above | Yes |
| Harbourline's limit is above 10,000, so the owner approves any change that stays above it | 3.3 | FM up to and including 10,000; above needs the Owner | Yes |
| The limit is reviewed when a customer pays late twice in three months | 3.4 | Reviewed annually in February, and when late twice in three months | Yes |
| No write-off, because 7.1 needs two documented attempts and collection to look unlikely | 7.1 | Written off only after two documented attempts and when collection is unlikely | Yes |
| No automatic reminder, because a person reads and sends every message | 5.3 | No tool may send automatically; a person reads and sends every message | Yes |
| "You are told the same day Rosa approves it" | 4.3, section 11 | 4.3 says told same day; section 11: hold — CC proposes, FM approves, Owner told where the limit is above 10,000 | Yes |
| Pocket Espresso: neither 4.1 trigger met, 37 days and well inside the 1,500 limit | 4.1 | Triggers are >60 days or >10% over limit. 339.22 against 1,500 is not over | Yes |
| Brickyard: neither trigger met, no invoice past 60 days, inside the 6,000 limit | 4.1 | Same two triggers; oldest is 33 days and 1,880.25 is inside 6,000 | Yes |

**One wording I would change.** The memo says the disputed 1,084.06 is "kept out as 5.2 and 6.2 require", and slide 2 says the same. 5.2 and 6.2 require that a disputed invoice is **not chased** — they say nothing about ageing bands. Keeping it out of the bands is the rule in this step's brief, not a policy rule. The practice is right and the memo's advice is right; only the citation overreaches. A smaller version of the same point is on slide 3. I have not edited either file, because instruction 9 asked me to check and write up, not to change the deliverables. Suggested fix: "kept out of the bands, and never chased while disputed (5.2, 6.2)".

## What I would tell Rosa

The three deliverables agree to the cent and every figure traces back to `figures.csv`. The one correction worth making before Monday is the disputed-invoice citation on the memo and slide 2: the treatment is right, the section numbers do not quite say it. Everything else in the policy check holds, including the hold, the reminder dates and the approval limits.
