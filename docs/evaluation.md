# Reading results across benchmarks

[Back to the collection](../README.md)

Use the [benchmark selection matrix](benchmark-matrix.md) to compare the task coverage, clarification protocol, domain and data access of the cataloged benchmarks.

For executable illustrations of ambiguity, missing information and valid empty results, start with the [synthetic SQLite walkthroughs](../examples/README.md).

The following questions help decide whether an evaluation matches an intended use. This guide synthesizes the public sources linked below; it does not reproduce their experiments.

| Check | Why it matters | Representative reading |
| --- | --- | --- |
| Does the benchmark allow several SQL interpretations? | A single reference can reject another supported interpretation or hide a silent choice. | [AmbiQT](https://aclanthology.org/2023.emnlp-main.436/), [AMBROSIA](https://arxiv.org/abs/2406.19073) |
| Is a clarification supplied, selected, or generated interactively? | Completing SQL after receiving clarification tests a different capability from deciding what to ask. | [PRACTIQ](https://aclanthology.org/2025.naacl-long.13/), [ABISS](https://arxiv.org/abs/2607.23340) |
| Are unanswerable requests part of the test? | Accuracy on answerable examples does not measure whether unsupported requests are declined. | [TrustSQL](https://arxiv.org/abs/2403.15879), [EHRSQL 2024](https://aclanthology.org/2024.clinicalnlp-1.62/) |
| Who provides user feedback? | Scripted replies, language-model simulators, and people produce different evidence about interaction. | [CoSQL](https://aclanthology.org/D19-1204/), [BIRD-INTERACT](https://github.com/bird-bench/BIRD-Interact) |
| What are the costs of asking, answering incorrectly, and abstaining? | A system that answers fewer questions may appear more accurate while serving fewer users. | [TrustSQL](https://arxiv.org/abs/2403.15879), [RTS](https://arxiv.org/abs/2501.10858) |
| Which database instances determine SQL correctness? | Queries can agree on one database and disagree on another. | [Distilled test suites](https://aclanthology.org/2020.emnlp-main.29/), [SpotIt](https://arxiv.org/abs/2510.26840), [ParSEval](https://www.vldb.org/pvldb/vol18/p4750-miao.pdf) |
| Is confidence evaluated against independent correctness evidence? | Calibration and selective risk inherit limitations of their correctness labels. | [Certified Against Which Oracle?](https://arxiv.org/abs/2609.25938) |
| What is released, and what was actually tested? | A generation pipeline, its output dataset, and an evaluated system are separate artifacts. | [CLARITY public release](https://github.com/duyvuleo/clarity) |

For any quantitative comparison, record the benchmark version and split, database snapshot, accepted answers, model and prompt configuration, access to external context, interaction budget, user or simulator protocol, metric denominator, and evaluation oracle. Keep paper-reported results separate from independent reproductions. We omit a combined leaderboard because these conditions differ across the collection.

Useful measures include ambiguity detection and localization, recovery of valid interpretations, answerability classification, clarification usefulness, end-to-end task success, incorrect-answer rate, answer coverage, and interaction cost. Each measure addresses a different decision; none is a substitute for the others.

## When a clarification earns credit

Suppose a user asks for the “top store” and the database tracks both revenue and number of orders. The system replies, “Do you mean the store with the highest revenue or the most orders?” The benchmark marks the question ambiguous, and the evaluator assigns that same label to the reply.

| What is being scored? | What happens on this turn? |
| --- | --- |
| [QDA-SQL, Equation 3](https://arxiv.org/pdf/2406.10593v3) | The matching type earns an AccS point. Only answerable questions also require a query match. |
| [MMSQL, Equation 1](https://arxiv.org/pdf/2412.17867v4) | The formula calls for execution matching on ambiguous turns. A question alone supplies no executable prediction. |
| [MMSQL’s released TDEX script](https://github.com/mcxiaoxiao/MMSQL/blob/72a4d9f354930cb92059d8a8ecadc5302692772d/TDEX_eval.py) | The matching label earns a point immediately. A separate check examines proposed SQL rewrites. |

The [response judge](https://github.com/mcxiaoxiao/MMSQL/blob/72a4d9f354930cb92059d8a8ecadc5302692772d/RQS_eval.py) can see the reference type and answer when it labels a reply. A type match by itself cannot tell us whether the clarification separates the two meanings or whether the next SQL uses the user’s choice. Report those outcomes separately and [check which conversations each result file covers](search-log/2026-12-27.md#are-the-archived-responses-paired).
