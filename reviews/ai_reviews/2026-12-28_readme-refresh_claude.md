# Review of f88481e: README refresh

**Reviewer.** Claude Code, a different session from the builder's. **Builder.** Claude Code. **Date.** 2026-12-28.
**Motivating journal entry.** docs/dev_journal/2026-12-28.md#0040--claude-code
**Verdict.** SIGNED, with the limit named at the end.

## What was checked

- The new `README.md` was read in full against the previous one.
- The figures of the fixed-panel study were counted again from the 143 raw rows of `confirm1v4`:
  138 valid; fully correct 26 of 35, 21 of 33, 2 of 34 and 1 of 36 for the four requested names.
- The returned model names were counted again from `per_turn[].provider_model`: 444 of 450 responses
  to `devstral-2512` requests and 423 of 423 responses to `mistral-medium-2508` requests carry
  `mistral-medium-3-5`; both `ministral` names came back as requested. The wording "four requested
  model names" and the entry under "Known limits" follow from that.
- The scoring weights in the README are those of the scorer code it links to.
- `tests/run_all.py` lists 39 suites.
- The change touches `README.md`, the journal and this note only: no code, test, task, digest or
  published record.

## Problems

- [minor] not in this change: `docs/REFERENCE.md`, `docs/evaluation_pack/PACK.md`, `reviews/README.md`
  and `docs/assets/scoring-overview.svg` hold stale statements. They are listed in the journal entry
  of 28 December and are left for a separate change.

## Limit of this review

Rule 3 of `AGENTS.md` asks for a review by the other agent. Gemini has not read this change. The owner
decided the publication in writing; the journal entry of 28 December quotes him. The full test battery
was not run locally; the pull request's CI runs it.
