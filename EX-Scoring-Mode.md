EX Scoring is a new scoring method in AudicaEX. The system is judgement based, so timing, shot accuracy, and chain tracing are scored based on which judgement area you fall into.

# Note Scores

## Shot Timing
Shot timing is based on how far your shot happens from the note, measured in milliseconds. The number is a timing window before and after the exact timing of the target.

| Judgement Window | Timing (+/-) |
| ---------------- | ------------ |
| Impeccable       | 15ms         |
| Fantastic        | 25ms         |
| Excellent        | 45ms         |
| Great            | 70ms         |
| Good             | 100ms        |

## Shot Accuracy
Shot accuracy is based on how close your shot lands to the center of the target. The number is a value of 0 to 5, with 0 being pixel perfect on the center of the target, and 5 being the entire hitbox of the target.

| Judgement Window | Accuracy |
| ---------------- | -------- |
| Impeccable       | 0.75     |
| Fantastic        | 1.3875   |
| Excellent        | 2.2375   |
| Great            | 4.15     |
| Good             | 5        |

## Chain Tracing
Chain tracing is based on how accurately you trace the chain. The number is a value between 1 and 0, being an average of the accuracy of all nodes in the chain.

| Judgement Window | Trace Accuracy |
| ---------------- | -------------- |
| Impeccable       | 0.9            |
| Fantastic        | 0.75           |
| Excellent        | 0.6            |
| Great            | 0.4            |
| Good             | 0              |

## Melees
Melees are simply a hit or a miss. They do not score based on velocity. The only requirement is hitting the melee hard enough for the game to count the hit.

## Sustains
Sustains add 1 point is is added if you successfully hold. If not, no points are awarded for holding.

# Grading System

| Grade   | Percentage |
| ------- | ---------- |
| 4 Stars | 100%       |
| 3 Stars | 99%        |
| 2 Stars | 98%        |
| 1 Star  | 96%        |
| S+      | 94%        |
| S       | 92%        |
| S-      | 89%        |
| A+      | 86%        |
| A       | 83%        |
| A-      | 80%        |
| B+      | 76%        |
| B       | 72%        |
| B-      | 68%        |
| C+      | 64%        |
| C       | 60%        |
| C-      | 55%        |
| D       | <55%       |
| F       | Failed     |