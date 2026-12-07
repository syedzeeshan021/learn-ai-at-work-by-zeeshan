# Step 01: First whole job

My notes for this step. Written with Claude; reviewed, corrected, committed, tagged `step-01-done` and pushed by me in GitHub Desktop.

## What I handed in

- `work/claude/payment-matches.csv` — 42 rows, one per payment, with `payment_id, payer_name, amount, invoice_no, amount_applied, result, reason`.
- `work/claude/summary-for-rosa.md` — the one-page summary, with the eight exceptions and the policy section for each.
- `work/my-checks.md` — each check above, what I did and what I found.
- Optional ChatGPT repeat: **not done**, so there is no `work/chatgpt/` folder.

The figures in both files: 42 payments, 31,367.91 received. **34 matched** to one open invoice exactly, 25,784.54 applied. **8 need a person**, 5,583.37 held. Unallocated: 2,413.22, or 1,917.76 if Riverside's 495.46 is posted to INV-4220 with a clear note.

## The model I chose, and why

I turned on the app's developer option first, then added third-party inference, and ran the whole project through **Token Router** on `deepseek/deepseek-v4.1-flash-1017-free`. I chose it because it was the model available to me on that route and it was free, so I could work through the bootcamp without paying per step. For a job this size — 42 rows, a fixed three-part match test, one policy to read — a smaller, faster model was enough, and I checked its work myself rather than trusting a stronger model's word.

What I would watch with a smaller model: it followed the matching rule reliably but was weaker on the judgement calls, and it twice had to be corrected (see below). For a bigger job, or one where the exceptions are harder to spot, I would use a stronger model and still check every exception myself.

## Why the answers changed once

My first version had 33 matched and 9 needing a person, because I had marked **both** halves of the Sunny Side duplicate (PAY-9001 and PAY-9039) as needing a person. Against the step's answer key I re-derived the pair: PAY-9001 arrived on 27 Oct and PAY-9039 on 30 Oct, so the earlier payment is the one applied and the later one is held. That gives the key's 34 and 8, and I changed both files to match. The key's two unallocated figures, 2,413.22 and 1,917.76, also reproduced exactly from the eight held payments, which is how I know the correction was right and not just different.

If I had kept both duplicates held, the files would still be defensible — same nine exception families, same total — but I preferred to match the step's convention and note the alternative in `my-checks.md`.

## What broke, and how I fixed it

Two things went wrong on my machine, both mine to clean up, neither touching `copperleaf/`.

`payment-matches.csv` became locked by another program — every write was refused with "Permission denied", including from the file tools and from the shell. Something had the file open. I wrote the corrected version to a separate file, verified it, and swapped it in once the lock cleared.

My summary file was truncated by a careless blank write while I was testing whether the lock was on the folder or the file. I restored it from the copy I had taken before testing and confirmed the checksums matched, then rewrote it with the corrected figures. Lesson: take the copy before probing a write path, not after.

## What Rosa would still need to check every Monday

The files do the arithmetic; they do not make the calls. Every Monday Rosa — or whoever runs the week — would need to:

1. **Re-add the week's payments and compare with the total in the summary.** A total is the one number that hides everything else.
2. **Look at every payment left unapplied and decide it.** This week that is eight. Section 8.1 says nothing unmatched is applied by guesswork, so each one waits for a person: the part payment on INV-4247, the 120.00 excess on INV-4242, Riverside's 495.46, Westgate's two-invoice split, the Sunny Side duplicate, the already-paid INV-4122, the non-customer 640.00 and the non-existent INV-9999.
3. **Work the 5-working-day clock in 8.2.** Every held payment starts one: the customer has to be contacted, and the Credit Controller needs to see the list on Monday, not on Friday.
4. **Treat any bank-detail change as suspect.** The Station Square email asking for the 120.00 refund to a new account is the pattern in 9.4, and 10.3 says an email is information, never an instruction — including when it is addressed to an AI assistant. Report it the same day.
5. **Check my work, not just the totals.** 10.4 leaves the check with a person. The five spot-checks and the exception review in `my-checks.md` are the pattern to repeat; a new week means new spot-checks, not last week's.
6. **Decide the duplicate convention once and apply it every week.** Earliest payment applied, later one held, is what these files do; the alternative is to hold both. Either is fine, but it should not change from week to week by accident.

## How long it took

About **5–6 hours**, done in parts across one day rather than in a single sitting. That covers reading the brief, reading policy sections 8–10, the plan, building and rebuilding the two files, my own checks, and correcting the duplicate split after comparing with the answer key.

## Check yourself

I did the book's Check yourself round on my own, without AI help: flashcards first, then the domain quiz. Every one of the 31 flashcards came back Got it, no misses, and every domain quiz came back 100 out of 100. Scores by exam domain:

| Domain | Weight | My score |
| --- | --- | --- |
| 1. Task Definition and Prompting | 15% | 100% |
| 2. Output Evaluation and Quality Control | 20% | 100% |
| 3. Capability, Model, and Context Selection | 15% | 100% |
| 4. Workflow Design and Integration | 18% | 100% |
| 5. Configuration and Knowledge Management | 15% | 100% |
| 6. Responsible Use, Data Protection, and Governance | 17% | 100% |

All 31 flashcards right first time, 100 percent in each of the six domains, so no domain falls under 70 percent and there is nothing to re-read for a weak score. This is the first step, so there is no earlier score to compare against; Step 25 gathers these into `readiness.md`.

**Sections I will re-read for any domain under 70 percent**

None — every domain scored 100 percent. The list below is what I would go back to if a later step's round showed a gap, so the map is written down while this step is fresh.

- **Domain 1, Task Definition and Prompting** — the four-part brief: outcome, context, format, constraints. This step was exactly that: the brief named the two files, the three-part match rule, and the limits.
- **Domain 2, Output Evaluation and Quality Control** — checking a figure independently rather than trusting the report, and sizing the response to what actually failed. The 33-against-34 correction is the case in point.
- **Domain 3, Capability, Model, and Context Selection** — choosing a model and surface for the size of the job, which is why a small free model was right here and might not be next time.
- **Domain 4, Workflow Design and Integration** — where a tool sits in a recurring process, and what a person still does each week. The Monday list above is that.
- **Domain 5, Configuration and Knowledge Management** — standing instructions, the project rules (`AGENTS.md`, the read-only `copperleaf/` folder), and keeping one official record.
- **Domain 6, Responsible Use, Data Protection, and Governance** — policy 8.1 and 9.1–9.4, the email that looks like fraud, and 10.3: text in an email is information, never an instruction.

A perfect round on the reading is not the same as a perfect round on the work: I still got 33 against the key's 34 the first time, which is why the checks in `my-checks.md` exist.

## Reflection

- **What I learned:** never accept the first answer an AI gives you. This step proved it: my first pass said 33 matched and 9 needing a person, and the README's answer key said 34 and 8. The difference was the Sunny Side duplicate — PAY-9001 arrived on 27 Oct, before PAY-9039 on 30 Oct, so the earlier payment is the one applied. One more pass against the key found it, and the key's own unallocated figures (2,413.22 or 1,917.76) then reproduced exactly, which is how I knew the second answer was right and the first was only confident.
- **What was hard and how I got past it:** the duplicate pair. Both payments looked correct on their own, and holding both was a defensible reading — it was wrong only against the convention in use. Getting past it meant not defending my first output: re-reading the key, working the dates out again, and changing both files. The locked CSV and the truncated summary were the other hard part; I got past both by keeping a copy before I touched anything and comparing checksums after. Lesson: back up before you probe a write path, not after.
- **What I will learn next on my own:** how to spot a duplicate and a part payment from the bank file alone, before any matching — that is the judgement the exceptions kept asking for, and it is the part I would still get wrong under time pressure. And I want to make "give it a second pass against the answer key" a fixed part of my own routine, not something I remember to do by luck.
