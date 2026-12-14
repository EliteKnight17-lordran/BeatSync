# Decisions

The 7 core decisions below were approved by the project owner in Codes Betwixt on 2026-12-14. Changing an approved decision needs the owner's approval.

| Decision | Choice | Why | Consequence | Status |
|---|---|---|---|---|
| Project name | BeatSync | Working name | Use it everywhere | approved |
| Platform | Browser web app | Keep development small | No mobile or desktop install | approved |
| Technology stack | HTML5, CSS3, JavaScript, Web Audio API, Canvas API, LocalStorage, Git | Avoid complexity | No backend or database | approved |
| Game mechanics | Four-lane falling notes, keys D F J K | Simple rhythm gameplay | Straightforward input and note detection | approved |
| Scoring | Perfect, Good, Miss | Immediate feedback | Score, accuracy, combo tracking | approved |
| Difficulty | Easy, Normal, Hard | Replayability | Different note speeds and chart difficulty | approved |
| Data storage | LocalStorage | Stay lightweight | High scores saved locally, no accounts | approved |

## Gameplay numbers (approved by the owner, 2026-12-15)

Timing windows, measured from the exact beat time:

| Judgment | Window |
|---|---|
| Perfect | within 50 ms |
| Good | within 110 ms |
| Miss | outside 110 ms, or the note passes the hit line |

The Good window is a bit generous on purpose, since browser keyboard input has some lag.

Scoring:
- Perfect = 300 points, Good = 100, Miss = 0
- Combo goes up on Perfect or Good and resets on Miss
- Highest streak = best combo of the run
- Accuracy = (Perfects + 0.5 x Goods) / total notes
- No combo multiplier in the MVP

Difficulty (note fall time from top of the lane to the hit line):

| Level | Fall time |
|---|---|
| Easy | 2.0 s |
| Normal | 1.5 s |
| Hard | 1.0 s |

## Not decided yet

- Song source and chart format. Deferred on purpose by the owner. Until decided, the MVP uses a built-in metronome beat as a placeholder.
- Test tooling.
