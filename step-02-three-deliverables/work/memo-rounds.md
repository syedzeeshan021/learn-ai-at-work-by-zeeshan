# Memo review rounds

The Dr. Gilsdorf method, applied to `work/claude/overdue-memo.docx`. Each round records a grade out of 10 and the changes that would raise it most. Nothing in the memo is changed until a round's changes are approved.

## Round 1

**Grade: 7 / 10.**

Read as Amira, Copperleaf's owner, opening it at her Monday meeting.

What is already right, and should survive every round: it is one page; every figure matches `figures.csv` (36,878.25 owed, 17,765.64 overdue, 18,028.55 not yet due, 1,084.06 disputed); every policy claim matches the policy, section by section; it recommends nothing the policy does not support; and the disputed invoice is correctly kept out of the overdue figure.

What holds the grade down is reader fit, not accuracy. The memo is addressed to Amira but never asks her for anything, never puts a number on any decision, and does not tell her whether the three accounts are the whole problem or a slice of it.

### Three changes, in order

**1. Say what Amira must do, and separate her decisions from Rosa's.** The memo is addressed "To: Amira, Owner and Managing Director", then lists four items, every one of them beginning "Rosa —". Nothing is addressed to the reader. Under 4.3 Amira is told the same day that Harbourline is on hold — that is the one thing this memo exists to tell her, and it is buried in the middle of the Harbourline Hold paragraph. Split the closing block into "What you are being told" (the 4.3 notification, with the date it takes effect) and "What Rosa is deciding" (the four items), and if nothing needs her signature, say so in one line. An owner should not have to work out whether she is being informed or asked.

**2. Put the money, and the consequence, against each account and each decision.** Harbourline's paragraph gives a 10,211.79 balance but never says that 5,113.66 of it is more than 30 days overdue, nor what a hold actually costs: under 4.2 no new order is delivered on credit, so the company's largest account stops buying. Pocket's 210.07 and Brickyard's 1,084.06 are small, and the memo should say so plainly rather than treat them with the same weight as Harbourline. Each of the four decision items should carry its amount — the final notice on INV-4161 covers 1,115.12; the credit note on INV-4199 is 1,084.06; the hold covers the whole 10,211.79. Amira can only rank decisions if she can see what is at stake.

**3. State the coverage, so the memo cannot be read as the whole overdue book.** The memo says 17,765.64 is overdue and that three accounts have an invoice more than 30 days overdue, but never says that only 5,323.73 of the overdue money is more than 30 days late — 30 per cent of it. The other 12,441.91 is 1 to 30 days overdue across the rest of the book and is simply on the 5.1 schedule, so nothing is proposed for it. One sentence fixes this. Without it, an owner cannot tell whether she is reading the whole problem or an extract, and will assume the latter is worse than it is.

### Checks run this round

- One page: confirmed by converting the file to PDF (US Letter, 1 page).
- Figures: each of the twelve amounts in the memo checked against `figures.csv`; all match.
- Credit limits: Harbourline 25,000, Pocket Espresso Bar 1,500, Brickyard Bistro 6,000, checked against `customers.csv`; all match.
- Policy: every citation (3.4, 4.1–4.4, 5.1–5.3, 6.1–6.3, 7.1, section 11) checked against `copperleaf/policies/credit-and-collections-policy.md`; all correct.

## Round 2

**Grade: 8.5 / 10.** Up from 7.

The three changes did what they were meant to. The memo now tells Amira what she is being told and what Rosa is deciding, puts money against each account and each decision, and says how much of the overdue book is more than 30 days late. Accuracy is still clean: all figures match `figures.csv`, all limits match `customers.csv`, and every citation matches the policy.

What still holds it below 9: the memo skips one invoice in its own reminder arithmetic, asks Amira to read the whole page before reaching the conclusion, and stops at "review the limit" without saying who would approve a new one.

### Three changes, in order

**1. Finish the reminder arithmetic on every open invoice in the three accounts.** Harbourline's Reminders paragraph names INV-4141, INV-4161 and INV-4193, then calls the other two "29 and 5 days overdue" and stops. INV-4207 at 29 days is past the 21-day step, so a second reminder with a statement of the account is already due under 5.1, and the memo never says so. INV-4238 at 5 days reaches the 7-day step on 4 November, which is worth a date. As written, an owner who reads 5.1 against the memo finds an invoice with no action against it — the one kind of gap she will assume is deliberate.

**2. Put the conclusion in the second paragraph, not the seventh.** The memo builds to its point: Harbourline is the problem, it holds almost all of the money that is more than 30 days late, and the other two accounts are small. Amira reads standing up. One sentence near the top that states it lets her stop reading at any point and still know the answer.

**3. Say who approves a change to Harbourline's limit.** The memo asks Rosa to decide whether the limit needs review under 3.4. It does not say that if a change follows, 3.3 makes a limit above 10,000 Amira's decision, not Rosa's. As it stands the item reads as entirely Rosa's, and the one place Amira may be asked to act is the one the memo leaves out.

### Checks run this round

- One page: confirmed by PDF conversion (US Letter, 1 page).
- Figures: every amount checked against `figures.csv`; all match.
- Policy: every citation checked against the policy. One gap found and described as change 1 (INV-4207, 21-day step).

## Round 3

**Grade: 9 / 10.** Up from 8.5, and the third round, so the review stops here.

Round 2's three changes landed: every open invoice in the three accounts now carries an action under 5.1, the conclusion is in the second paragraph, and the 3.3 point about who approves a limit above 10,000 is stated. Accuracy is still clean — all figures match `figures.csv`, all limits match `customers.csv`, every citation matches the policy — and the memo is still one page.

What keeps it off 10 is one substantive point and two smaller ones.

### Three changes, in order

**1. Do not call the memo a notice it cannot be.** "What you are being told" ended "so 4.3 has you told the same day; this is that notice". Under 4.3 the Owner is told the same day the Finance Manager *approves* a hold, and Rosa has not approved it — this is the Credit Controller's draft that proposes one. The sentence claimed a notification that has not happened. Change: say the notice falls due the day Rosa approves, and that the memo is the advance warning.

**2. Put the body back to 11pt.** The memo had been shrunk to 10.5pt to hold one page, which is small for an owner reading at a meeting. The space came out of a duplicated sentence instead (change 3), not out of the type. Change: body restored to 11pt; still one page.

**3. Remove the duplication the new detail created.** Harbourline's heading ended "The other two are 29 and 5 days overdue", and its Reminders paragraph then named those same two invoices with their 5.1 steps. The heading now stops at the three that bring the account into the memo, and the two smaller invoices are described once, where their actions are.

### Checks run this round

- One page: confirmed by PDF conversion (US Letter, 1 page) after the 11pt change; re-read as an image to confirm the foot.
- Figures: every amount checked against `figures.csv` by script; all match, and the 11pt rebuild did not touch a figure.
- Policy: every citation checked against the policy. Change 1 is the one place the memo had run ahead of 4.3.
- All three changes applied, then the checks re-run. The grade did rise again, but three rounds is the stop, so no Round 4.

## Second AI

An independent review, from a chat that had not seen the memo or these rounds, given `overdue-memo.docx` and `figures.csv`.

**Grade: 8 / 10.**

| Assessment area | Score |
| --- | --- |
| Financial accuracy | 10/10 |
| Invoice ageing analysis | 10/10 |
| Credit-control policy application | 8/10 |
| Identification of key risks | 9/10 |
| Management decision-making | 8/10 |
| Professional writing and presentation | 7/10 |
| **Overall** | **8/10** |

**Figures.** It checked the memo against all 40 invoice records and found no discrepancy: 36,878.25 total, 17,765.64 overdue excluding the dispute, 18,028.55 not yet due, 12,441.91 in 1–30 days, 5,323.73 over 30 days, 1,084.06 disputed, 10,211.79 / 339.22 / 1,880.25 per customer. Also correct: 40 open invoices, Harbourline's five and its three over 30 days, 5,113.66, Pocket's 37 days, Brickyard's 33 days, nothing past 90.

**What it would change, in its order:**

1. Improve the executive summary. The opening paragraph carries too many figures and policy references; give three messages up front — total owed, overdue excluding the dispute, and Harbourline as the priority with a hold recommended.
2. Make approval responsibilities clearer, as a table: hold, final notice and limit review to Rosa, the limit with Amira's approval above 10,000, the Brickyard dispute to Rosa.
3. Explain Harbourline's risk more plainly: three invoices over 30 days, one at 72 days, the hold triggered, further credit sales stopped.
4. Improve wording and presentation. "Nothing more is recommended, because the policy provides nothing else" sounds defensive; use something like "All recommended actions are based on the existing credit-control policy. No additional collection or write-off action is proposed at this stage." Also use a currency symbol, such as £, "if the underlying records confirm GBP".
5. Add a short action summary at the end: responsible person and deadline.

**What it could not check:** the policy and payment history were not supplied, so it could not test the 60-day hold trigger, the 35- and 45-day steps, the approval thresholds, Rosa's authority over the Brickyard dispute, or whether Harbourline has paid late twice in three months. It noted the memo says payment dates are needed for the last of these.

**One clarification it raised:** the three accounts with an invoice more than 30 days overdue include Brickyard's disputed invoice, which is consistent with the ageing but should be distinguished from collectible overdue balances.

**Its verdict:** sound, and it would not change the calculations. Strongest point is Harbourline as priority and the separation of hold, reminders and dispute. Weakest is presentation — it reads as compliance analysis rather than a concise management memo. With the changes it suggests, 9–9.5/10.

### Second AI, second review

A second independent review of the same memo, again without the policy, the rounds above, or the first review.

**Grade: 8.5 / 10.**

| Assessment area | Score |
| --- | --- |
| Financial accuracy | 10/10 |
| Credit policy application | 9/10 |
| Management decision-making | 9/10 |
| Structure and organisation | 8/10 |
| Professional language | 8/10 |
| Readability and presentation | 7.5/10 |
| **Overall** | **8.5/10** |

**Figures.** It checked all 40 invoice records and found no numerical discrepancy. It also reconciled the total: 17,765.64 overdue (excluding the dispute) + 18,028.55 not yet due + 1,084.06 disputed = 36,878.25. It verified the individual Harbourline, Pocket and Brickyard invoice amounts and overdue days, and agreed the disputed invoice is correctly kept out of ordinary collections.

**What it would change, in its order:**

1. Make the opening paragraph more decision-oriented: total outstanding, amount overdue, major customer risk, immediate decision. Give Harbourline and the proposed hold more prominence.
2. Explain Harbourline's risk more plainly: 10,211.79 owed, 25,000 limit, 5,113.66 more than 30 days overdue, oldest invoice 72 days.
3. Make the approval split clearer, with a table: Rosa approves the hold, Amira receives the same-day notification, Rosa signs the final notice, reviews the limit, and approves the Brickyard dispute.
4. Present the collection actions as a table (customer, invoice, days overdue, required action) rather than prose.
5. Rewrite the closing. "Nothing more is recommended, because the policy provides nothing else" sounds defensive.

**Strengths it named:** financial accuracy, traceable policy references, correct dispute treatment, the Amira/Rosa split, specific invoice numbers with balances and days, and no unsupported write-off.

**Its verdict:** no incorrect invoice amount, balance, days figure or total. The weakness is presentation, not accounting. With its three priority changes — shorter opening, action table, clearer approval split — it could reach 9.5/10.

### What the two independent reviews agreed and disagreed on

**Agreed, and worth acting on:** the opening paragraph is dense and should lead with the position; the closing sentence sounds defensive. Two independent readers landing on the same two passages is the strongest signal either review produced.

**Agreed, and rejected:** both asked for a decision or action table. The memo is one page at 11pt; a table costs height, and everything either table would contain is already written, with the same invoice numbers, days and actions, in the order the table would use.

**Agreed, and rejected:** neither had the policy, so both described Harbourline's risk as under-explained. All four facts they asked for — 10,211.79, the 25,000 limit, 5,113.66 over 30 days, 72 days — are in Harbourline's heading.

**Both missed:** neither noticed that "three accounts have an invoice more than 30 days overdue" sits beside a 5,323.73 total that excludes Brickyard's disputed 1,084.06. The first review raised it as a clarification; the second said the reconciliation was correct, which is true of the arithmetic but not of the wording.

**One review was wrong:** the first suggested a £ symbol "if the records confirm GBP". `copperleaf/README.md` says amounts carry no currency symbol and are in Copperleaf's local currency. Adding one would invent a fact.

### What was applied after the two reviews

Two points were approved and made; the rest were not.

**1. Sharpen the opening.** Paragraph one now gives the position first — 36,878.25 owed on 40 invoices, 17,765.64 overdue, 18,028.55 not due, Harbourline holding 5,113.66 of the 5,323.73 that is more than 30 days late — and the 1-30 day band with its 5.1 reference moved to its own short second paragraph. Both reviewers called the opening dense; this fixes it without changing a figure.

**2. Reword the closing line.** "Nothing more is recommended, because the policy provides nothing else" is gone. It now reads: "Every action above follows from the policy as it stands. Nothing is proposed beyond it: no write-off, because 7.1 needs two documented attempts to collect and collection to look unlikely, and no automatic reminder, because a person reads and sends every message (5.3)." Both reviewers flagged the old sentence.

**Not applied: the decision and action tables.** Both reviewers asked for one. The memo is one page at 11pt and a table costs height; every row either table proposed repeats detail already written, with the same invoice numbers, days and actions.

**Not applied: the disputed-invoice clause.** Offered as a third change and not taken. Neither reviewer's review required it, and the new opening removes the "three accounts" phrasing that made 5,323.73 sit oddly beside it.

**Not applied: a currency symbol.** The first review suggested £ "if the records confirm GBP". `copperleaf/README.md` says amounts carry no symbol and are in Copperleaf's local currency. Adding one would invent a fact.

### Checks after the change

- One page: PDF conversion, US Letter, 1 page; page re-read as an image.
- Figures: all eleven amounts recomputed from `figures.csv` and found in the memo; 17,765.64 + 18,028.55 + 1,084.06 = 36,878.25; no discrepancies.
- Policy: the 5.1, 5.2, 5.3, 6.2 and 7.1 citations in the changed paragraphs re-read against the policy; all correct.

## The grades, in one table

| Round | Grade | What changed |
| --- | --- | --- |
| 1 | 7 / 10 | First review; nothing changed yet |
| 2 | 8.5 / 10 | Round 1's three changes applied |
| 3 | 9 / 10 | Round 2's three changes applied; round 3's then applied and re-checked. Three rounds done, so the review stopped here |
| Second AI | 8 / 10 | Independent review without the policy or these rounds; figures all reconciled. Two of its points applied (opening, closing); the tables and the £ symbol not taken |
| Second AI, review 2 | 8.5 / 10 | Second independent review; no figure errors. Its opening and closing points were the same two, and were applied |

