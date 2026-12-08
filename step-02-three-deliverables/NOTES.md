# Step 02: One Job, Three Deliverables

My notes for this step. Written with Claude; to be reviewed, corrected, committed, tagged `step-02-done` and pushed by me in GitHub Desktop.

## What I handed in

- `work/claude/figures.csv` — the checked figures: 40 open invoices, one row each, with customer, dates, amount still open, days overdue and age band.
- `work/claude/aged-receivables.xlsx` — the sheet, with an `Invoices` tab and a `Summary` tab whose band totals are formulas, not typed numbers.
- `work/claude/overdue-memo.docx` — the one-page memo to Amira on the accounts most overdue, with the policy section for each.
- `work/claude/monday-slides.pptx` — five slides for the Monday meeting, with the source and date in a footer on slides 2 to 5.
- `work/my-checks.md` — the three totals I worked out by hand, and the result of every check.
- `work/memo-rounds.md` — the review rounds with their grades, and the second AI's review.
- Optional ChatGPT repeat: **not done**, so there is no `work/chatgpt/` folder. ChatGPT was used only for the independent memo review the README asks for.
- Optional connector dashboard: **not done**, so there is no `work/dashboard-note.md`.

The figures all three deliverables share: **36,878.25** owed on 40 open invoices, of which **17,765.64** is overdue and **18,028.55** is not yet due. The disputed INV-4199, **1,084.06**, sits on its own line, out of the bands and out of the overdue total, but still inside the total owed.

## Where each app saved its files

Claude Desktop saved everything into `step-02-three-deliverables/work/claude/`, which is where the brief told it to put them. I opened each file on disk after it was made — the sheet in a spreadsheet app, the memo and the slides in their own apps — rather than accepting the app's word that a file existed.

ChatGPT saved nothing into this project. It was used in its web version for the second review only, at the point the README asks for it, and its answer was pasted straight into `work/memo-rounds.md`. Because it built no deliverable, there is no band-total comparison to make between the two apps and no `work/chatgpt/` folder.

## What broke, and how I fixed it

**The step-01 total did not agree with this step's answer.** At the start of step 02, the closing total from step 01 did not match the figure the repository's step 02 answer gives. That had to be settled before anything else was built, because every figure in this step carries forward from it. I raised it in this chat and had the app fix it; from then on step 02 was run in order, and every figure after the fix agrees with the answer key — 36,878.25 total, 17,765.64 overdue.

**One wording I flagged but did not change.** The memo and slide 2 say the disputed 1,084.06 is "kept out as 5.2 and 6.2 require". Those sections require that a disputed invoice is not chased; they say nothing about ageing bands. Keeping it out of the bands is this step's own rule. The treatment is right, the citation overreaches. It is written up in `my-checks.md` and left for me to decide before committing.

**A README that looks changed.** `step-02-three-deliverables/README.md` shows as modified in GitHub Desktop, but the diff is only line endings — every line is the same. I left it out of the commit.

## The memo rounds

Five graded readings, all recorded in `work/memo-rounds.md`:

| Round | Grade | What changed |
| --- | --- | --- |
| 1 | 7 / 10 | First review against the brief; three ordered changes named |
| 2 | 8.5 / 10 | Round 1's three changes applied |
| 3 | 9 / 10 | Round 2's three changes applied; three rounds done, so the review stopped |
| Second AI | 8 / 10 | Independent review, without my grades in front of it |
| Second AI, round 2 | 8.5 / 10 | The points I approved from that review, applied and checked |

A failed check outweighs a grade: before each round I re-ran the figures against `figures.csv`, and no round went up while a figure was wrong.

## What Rosa would still need to check every Monday

The files do the arithmetic; the decisions stay with a person.

1. **Re-add the week's invoices and compare with the total.** One number hides everything else.
2. **Decide the four items the memo puts to Rosa** — what to do about the disputed INV-4199 credit note, whether Harbourline goes on hold under 4.1, who approves anything that keeps its limit above 10,000 under 3.3, and what happens to the 495.46 payment that is still unapplied under 8.1.
3. **Keep the disputed invoice out of the chase.** No reminder goes to Brickyard for it while it is disputed (5.2, 6.2), but the other invoices on that account are still chased.
4. **Watch the 5.1 dates.** The 7, 21, 35, 45 and 60-day steps move every week; a reminder missed on Friday is a week late on Monday.
5. **Check my work, not just the totals.** `my-checks.md` is the pattern to repeat; a new month means new hand-worked ages, not last month's.

## How long it took

Two days, in parts, about **6 to 8 hours** in total. That covers settling the step-01 total first, the reading, building the four files, my own checks, and the memo rounds. It sits inside the README's estimate.

## Check yourself

I did the book's Check yourself round on my own, without AI help. Scores by exam domain:

| Domain | Weight | My score |
| --- | --- | --- |
| 1. Task Definition and Prompting | 15% | 70% |
| 2. Output Evaluation and Quality Control | 20% | 70% |
| 3. Capability, Model, and Context Selection | 15% | 70% |
| 4. Workflow Design and Integration | 18% | 70% |
| 5. Configuration and Knowledge Management | 15% | 70% |
| 6. Responsible Use, Data Protection, and Governance | 17% | 70% |

From this step's own reading, [One job, three deliverables](https://agentfactory.panaversity.org/claude-and-chatgpt-2/build-something/one-job-three-deliverables/) came back **100 percent**. Everything else sat at 70 percent, which is the pass mark and not the target: it means there are concepts here I can still be caught out on, and that is the point of rechecking rather than moving on.

**Sections I will re-read**

No domain falls below 70 percent, so nothing is strictly required by the checklist. But 70 is not a comfortable score, so these are the sections I will go back to before the next step that leans on them:

- **Domain 1, Task Definition and Prompting** — the four-part brief. The three deliverables only agreed because the brief named the figures, the form of each file and the rule for the disputed invoice.
- **Domain 2, Output Evaluation and Quality Control** — checking a figure against its source, not against another deliverable. Two files agreeing on a wrong number is still wrong.
- **Domain 3, Capability, Model, and Context Selection** — choosing the app and the model for the shape of the work, and knowing when a review from a second AI is worth asking for.
- **Domain 4, Workflow Design and Integration** — where the sheet, the memo and the slides each sit in the Monday routine, and what a person still does after them.
- **Domain 5, Configuration and Knowledge Management** — project rules, the read-only `copperleaf/` folder, and one official record of the figures so three files cannot drift apart.
- **Domain 6, Responsible Use, Data Protection, and Governance** — policy 5.2 and 6.2 on disputed invoices, 4.1 to 4.4 on holds and approvals, 8.1 on unapplied money, and the rule that a document's citation has to be checked as carefully as its numbers.

## Reflection

- **What I learned:** checking the result by hand at the start is compulsory, not a formality. If the figures are not settled before the work is presented, the accounts workflow is wrong no matter how good the files look, and the AI's result is only as good as the number it was given. Settling the step-01 total first, and working the three ages out by hand before reading the sheet, is what made the rest of this step safe to accept.
- **What was hard and how I got past it:** the step-01 total that did not match this step's answer. It would have been easy to build everything on top of it and find the error at the end. Getting past it meant stopping before the first deliverable, raising it in the chat and having the app fix it, then running every step in order and looking at each file as it was saved. The other thing that helped was giving a proper brief with the right words — the age bands, the report date, the disputed rule — because a clear brief came back close to the mark and left little to re-check.
- **What I will learn next on my own:** I am leaving this open rather than guessing. It will be decided by the next steps — whichever domain still reads at 70 percent when the work asks more of it is the one I take on.
