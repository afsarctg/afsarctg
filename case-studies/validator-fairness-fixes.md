# Case study 2 — Eight fairness fixes merged into a live subnet's validator code
Afsar Ahmed · November 2026

## One-line summary
From operating miners, I found eight places where Subnet 13's validator punished honest miners for its own infrastructure faults or for valid edge cases; each was diagnosed to a file and line, fixed, and merged by the maintainers between May and July 2026.

## Why it matters
On Bittensor, validator code decides who gets paid. When a validator mistakes its own network error for a miner's failure, every honest miner loses rewards. Fixing that improves fairness for the whole subnet, not just my fleet.

## The fixes (authored through my fork with AI agents; reviewed and merged upstream)
| PR | Merged | What was wrong | Fix |
|---|---|---|---|
| [#834](https://github.com/macrocosm-os/data-universe/pull/834) | 12 May 2026 | A missing "verified" field became `False`, so valid data was marked a mismatch | Keep `None` for optional fields |
| [#844](https://github.com/macrocosm-os/data-universe/pull/844) | 1 Jun 2026 | Validator-side download timeouts lowered the miner's score | Treat as skipped, not failed |
| [#865](https://github.com/macrocosm-os/data-universe/pull/865) | 7 Jul 2026 | Reddit comments required post-only fields, so every comment answer was penalised | Accept comments correctly |
| [#866](https://github.com/macrocosm-os/data-universe/pull/866) | 7 Jul 2026 | Media-only tweets (empty text) were rejected and zeroed a whole submission | Accept valid empty-text tweets |
| [#882](https://github.com/macrocosm-os/data-universe/pull/882) | 24 Jul 2026 | Code said 10-byte tolerance; value was 0 | Restore the tolerance |
| [#885](https://github.com/macrocosm-os/data-universe/pull/885) | 24 Jul 2026 | Like/view counters changing between scrapes failed tweets | Small byte-difference tolerance |
| [#891](https://github.com/macrocosm-os/data-universe/pull/891) | 28 Jul 2026 | An upload-leg infrastructure failure was scored as the miner's fault | Don't penalise infra failures |
| [#892](https://github.com/macrocosm-os/data-universe/pull/892) | 28 Jul 2026 | The validator's own scraper errors cut miner credibility | Treat as "no evidence" |

## How the work was done
1. Noticed a score drop in monitoring; reproduced it from logs.
2. Traced it to the exact validator code path and wrote the root cause into the PR with file and line references.
3. Kept each fix minimal (several are one or two lines) with tests where the change was larger.
4. Opened the PR from a fork, answered review, got it merged.

## Skills shown
Root-cause analysis in someone else's codebase · reading and reasoning about scoring logic · minimal, reviewable changes · open-source collaboration · turning operational evidence into an upstream fix.

## How I work
The code was written with AI agents under my direction and review; the diagnosis, evidence and judgement of what was unfair were mine.
