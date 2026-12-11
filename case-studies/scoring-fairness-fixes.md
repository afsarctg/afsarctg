# Case study 2: Scoring-fairness fixes merged into a live network's open-source code
Afsar Ahmed · December 2026

## One-line summary
While operating production nodes on a decentralised AI data network, I found eight places where its scoring code punished honest participants for its own infrastructure faults or for valid edge cases. I traced each one to a file and line, and the maintainers merged all eight between May and July 2026. Two more were merged in December 2026: a request-signature check and a fix for padded records.

## Why it matters
In this network the scoring code decides how every participant is ranked. When it mistakes its own infrastructure error for a participant's failure, every honest participant is ranked unfairly. Fixing that makes scoring fairer for all participants.

## The fixes (written with AI agents through my fork; reviewed and merged upstream)
| PR | Merged | What was wrong | Fix |
|---|---|---|---|
| #834 | 12 May 2026 | A missing optional field became `False`, so valid records were marked a mismatch | Keep `None` for optional fields |
| #844 | 1 Jun 2026 | The scorer's own download timeouts lowered the participant's score | Treat as skipped, not failed |
| #865 | 7 Jul 2026 | One record type was checked against fields only another type has, so every answer of that type was penalised | Validate each type against its own schema |
| #866 | 7 Jul 2026 | Records with a valid empty text field were rejected and zeroed a whole submission | Accept valid empty fields |
| #882 | 24 Jul 2026 | A comment said 10-byte tolerance; the value was 0 | Restore the tolerance |
| #885 | 24 Jul 2026 | Counters that legitimately change between checks failed valid records | Small byte-difference tolerance |
| #891 | 28 Jul 2026 | A failure on the upload leg of the scorer's infrastructure was scored as the participant's fault | Don't penalise infrastructure failures |
| #892 | 28 Jul 2026 | The scorer's own fetch errors cut participant credibility | Treat as "no evidence" |
| #946 | 3 Dec 2026 | Requests were counted against a caller's rate limit before their signature was verified | Verify the signature first |
| #948 | 7 Dec 2026 | Records padded with extra text passed validation at an inflated size | Cap how much unverified extra text is accepted |

## How the work was done
1. Noticed a score drop in monitoring and reproduced it from logs.
2. Traced it to the exact code path and wrote the root cause into the PR with file and line references.
3. Kept each fix minimal (several are one or two lines), with tests where the change was larger.
4. Opened the PR from a fork, answered review, got it merged.

## Skills shown
Root-cause analysis in someone else's codebase · reasoning about scoring logic · minimal, reviewable changes · open-source collaboration · turning operational evidence into an upstream fix.

## How I work
The code was written with AI agents under my direction and review; the diagnosis, the evidence and the judgement of what was unfair were mine.
