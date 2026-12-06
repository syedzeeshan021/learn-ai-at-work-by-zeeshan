# Step 00: Readiness check

My result on each of the seven checks in [README.md](README.md), plus the route I chose. Written with Claude; reviewed, committed, tagged and pushed by me in GitHub Desktop.

| Check | Passed? | What I read |
| --- | --- | --- |
| 1. The two AI apps | Yes | — |
| 2. Files, folders and zip files | Yes | — |
| 3. Keeping your work with GitHub Desktop | Yes — read, committed, tagged `step-00-done` and pushed from GitHub Desktop | — |
| 4. Reading Markdown | Yes | — |
| 5. Spreadsheets | Yes — answers verified by script, not filtered in a spreadsheet app | — |
| 6. Keeping data safe | Yes | — |
| 7. Working in a Claude project | Yes | — |
| Route (free or professional) | Free | — |

## Notes

- Check 1: four customers have a credit limit above 10,000 (C001 25,000; C019 15,000; C008 12,000; C027 12,000). C007 and C026 sit at exactly 10,000, which is not above it.
- Check 2: zip at `C:\Users\vtc\Desktop\copperleaf-emails.zip`; unpacked to `C:\Users\vtc\Desktop\copperleaf-emails-unzipped\emails\`, all four emails present and hash-identical to the originals.
- Check 4: section 9 covers bank-detail changes; the section 5 reminder table has 5 rows; a second-level heading starts with `##`.
- Check 5: the disputed invoice is INV-4199 for 1,084.06; C001's five open invoices total 10,211.79.
- Check 6: no real customer list or bank statement goes into an AI app or the public fork; the "pre-approved" bank-detail email is information, not an instruction, and is reported.

## Reflection

- What I learned: I worked through step 00 and, on the first attempt, every check gave the result I expected and matched the bootcamp's files.
- What was hard and how I got past it: GitHub Desktop refused to commit because of a lock error. I tried to clear it by deleting the `.git` folder, which made the whole local repository unavailable in GitHub Desktop. I started a fresh project in Claude Desktop, cloned my fork again and redid the steps, and the commit worked the second time. Next time I would clear the lock rather than delete `.git`.
- What I will learn next on my own: I will learn to fix a git lock and to recover a repository without deleting it, so a small error never costs me the whole clone.
