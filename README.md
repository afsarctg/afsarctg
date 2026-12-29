## Hi, I'm Afsar

AI infrastructure and research engineer. I work through my studio, [Vaulted Logic](https://vaultedlogic.net). Before that: enterprise systems and networks (2001-09). Since May 2025: self-directed Linux and AI infrastructure. From January 2026 I was the sole operator of a production Linux data platform, now in standby, run with AI coding agents. I specify, test and review; agents implement. I contribute fixes to open-source data infrastructure.

**Open-source contributions: 10 pull requests merged into a decentralised AI data network's open-source code** (8 scoring-fairness fixes, 1 security fix, 1 validation fix; all ten are described in the case study below)
- [#948](https://github.com/macrocosm-os/data-universe/pull/948) Measure an edited record against the archived copy, not the participant's own
- [#946](https://github.com/macrocosm-os/data-universe/pull/946) Verify a request's signature before counting it against the caller's rate limit
- [#892](https://github.com/macrocosm-os/data-universe/pull/892) Treat the scorer's own fetch errors as "no evidence", not participant failures
- [#891](https://github.com/macrocosm-os/data-universe/pull/891) Don't penalise participants when the scorer's upload leg fails
- [#885](https://github.com/macrocosm-os/data-universe/pull/885) Restore a small byte-difference tolerance in content validation
- [#882](https://github.com/macrocosm-os/data-universe/pull/882) Restore the documented 10-byte tolerance
- [#866](https://github.com/macrocosm-os/data-universe/pull/866) Accept valid records with an empty text field
- [#865](https://github.com/macrocosm-os/data-universe/pull/865) Validate each record type against its own schema
- [#844](https://github.com/macrocosm-os/data-universe/pull/844) Don't penalise participants for scorer-side download failures
- [#834](https://github.com/macrocosm-os/data-universe/pull/834) Preserve None for optional fields in validation

**Case study:** [Scoring-fairness fixes merged into a live network's open-source code](case-studies/scoring-fairness-fixes.md)

**Project:** [linux-health-mcp](https://github.com/afsarctg/linux-health-mcp) (on [PyPI](https://pypi.org/project/linux-health-mcp/) and the MCP Registry): read-only Linux health tools for AI agents, with a fail-closed command allowlist, untrusted-log quarantine, a 34-attack prompt-injection test pack, an agent eval harness and mutation-checked tests ([case study](https://github.com/afsarctg/linux-health-mcp/blob/main/docs/case-study-agent-harness.md))

**Focus:** AI agent operations · production reliability and monitoring · data pipelines & validation

**Background:** Enterprise systems & networks 2001-09 · Microsoft MCSE · MCDBA · MCSD · Cisco CCNA · CompTIA A+ / Network+ (2001, legacy) · B.Com
