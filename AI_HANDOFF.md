# AI handoff

Last updated: 2026-12-15

## Current state

- Branch: main
- Latest commit on origin/main when this was updated: dbe2253 ("Documentation")
- Code: none. The repository started empty. Only documentation exists.
- Tests: none exist, none were run.
- CI: none configured.
- Open pull requests and issues: none known.

## Done

- Read the Codes Betwixt context package (snapshot 2026-12-14 18:30 UTC).
- Verified the repository was empty before this work.
- Added README.md, docs/PROJECT_CONTEXT.md, docs/DECISIONS.md and this file. The owner pushed them. They first landed in the repo root, then were moved into docs/.
- Owner approved the 7 core decisions in Codes Betwixt.
- Owner approved the gameplay numbers (timing windows, scoring, difficulty). See docs/DECISIONS.md.

## Not done

- No game code of any kind.
- Songs and charts are undecided on purpose.

## Known gaps and risks

- No audio source or chart format, which the engine will depend on later.
- No test plan.
- An earlier ChatGPT planning session in Codes Betwixt is marked unverified and produced no code.

## Next steps

1. Build a tiny playable prototype: four lanes, metronome placeholder beat, judgments and score using the approved numbers.
2. Add difficulty selection and local high scores.
3. Decide songs and charts only when the owner brings it up.
