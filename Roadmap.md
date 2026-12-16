# Roadmap

This is a list of planned work.

1. A benchmark of how well the template grades, run on the same set of copies every
time. It would show whether a change to the rubric step, the graders' instructions, the tools or the
model makes grading better or worse, and it would give a new course figures to compare its own pilot
against.

<details><summary>Details on previous benchmarks</summary>
<p>

The first tests measured these:

- agreement with grades reviewed by the instructor;
- stability: how many checks and totals change when the same copies are graded again;
- omissions: pages a grader skipped, and checks it left out;
- the share of checks flagged for review;
- cost per copy.

Several tools already compute parts of this. `calibracion.py` compares the graders with the
instructor's blind grades in the pilot. The stability check (grading guide, step 6) compares two runs.
`comprobar_omisiones.py` finds skipped work, and `medir_tokens.py` gives the cost at API prices.

These figures come from the course where the template was developed (2026), measured on its own
problem sets. They are a starting point, not a result that carries over to other courses.

| What | Result |
|---|---|
| Grader model | On 20 copies, Claude Sonnet 5.5 graders came as close to the instructor-reviewed grades as Claude Opus 5.5, which graded the first problem sets. |
| Cost | Both grading passes together cost about $0.45 per copy at API prices with Sonnet as the grader, against $1.40–1.60 with Opus. It depends on the length of the assignment and on how many answers are graphs or handwriting. |
| Stability | A re-run with Opus changed 2% of checks and no total by more than 0.25 (out of 10). On the 20 copies, two Sonnet first passes differed on 3% of checks, and by 0.12 points per copy on average. |
| Effect of the rulings | The rulings added after the first stability check cut the checks that changed between runs from 3.8% to 2.0%. Two review rounds were enough for the first problem set graded this way. |
| Changes nobody flagged | In one re-run, 6 of 840 checks changed without being flagged. |
| Skipped reading | On the 20 copies, half the graders that read pages as separate images skipped part of their reading, and none of those reading the files `lectura.py` now makes did. A grader given three copies at once twice left a check out. |
| Grading without a pilot | One folder of 50 copies ended with one flag in every four checks, most about reading a graph or about two valid readings of the same part. |
| Where the flags were | In one problem set, five checks held 60–65% of each folder's flags. In one problem set, checks that judged a graph as a whole produced most of the flags, which is why the guide now proposes scoring a graph's elements separately. |
| Copying and AI signals | In one problem set, graders judging style gave a 1 or more to nearly every copy, so a script (`similitud.py`) now scores these signals. Its thresholds come from a first calibration in the same course. |


</p>
</details> 



