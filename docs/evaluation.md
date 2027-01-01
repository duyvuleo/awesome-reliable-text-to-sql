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

## When rounding changes the decision

Suppose a verifier gives a proposed query a score of `0.99999709`. The [decision rule](https://github.com/tokenledger/same-sql-different-decision/blob/bf74cfef5c1c13a9a13a22705f2b3c5a1ddc065c/src/xsql/metrics.py) accepts a query when its score is at least the cutoff. The score falls just below the [full Qwen cutoff](https://github.com/tokenledger/same-sql-different-decision/blob/bf74cfef5c1c13a9a13a22705f2b3c5a1ddc065c/results/final_numbers.md) of `0.9999970976890127`. Copying `0.999997` from a rounded table would accept it.

The effect is visible in the [released Qwen scores](https://github.com/tokenledger/same-sql-different-decision/blob/bf74cfef5c1c13a9a13a22705f2b3c5a1ddc065c/data/big/scores_big-qwen7b.jsonl). These counts use **all 6,000 English candidate rows**, including calibration and test databases, with the same scores and labels throughout.

| Cutoff used | Accepted | Accepted candidates labeled wrong |
| --- | ---: | ---: |
| `0.9999970976890127` · [full value, Section 5](https://github.com/tokenledger/same-sql-different-decision/blob/bf74cfef5c1c13a9a13a22705f2b3c5a1ddc065c/results/final_numbers.md) | 3,759 | 345 |
| `0.9999971` · [worked example, Section 6](https://github.com/tokenledger/same-sql-different-decision/blob/bf74cfef5c1c13a9a13a22705f2b3c5a1ddc065c/results/final_numbers.md) | 3,735 | 341 |
| `0.999997` · [paper, Appendix G](https://aclanthology.org/2026.oracle-main.6.pdf) | 3,770 | 353 |
| `1.0000` · [four-decimal display](https://github.com/tokenledger/same-sql-different-decision/blob/bf74cfef5c1c13a9a13a22705f2b3c5a1ddc065c/results/decision_analysis.md) | 0 | 0 |

The [analysis script](https://github.com/tokenledger/same-sql-different-decision/blob/bf74cfef5c1c13a9a13a22705f2b3c5a1ddc065c/scripts/12_decision_analysis.py) uses the fitted threshold before formatting it. The table illustrates the cost of reusing a display value. The study’s held-out evaluation uses only 3,005 candidates. Save the exact threshold with the comparison operator and split IDs.

A second choice is **which errors to count**. With the full cutoff, 345 candidates labeled wrong among 3,759 accepted candidates give a selective error rate of 9.18%. Dividing by all 6,000 candidates gives a marginal error rate of 5.75%. At zero coverage, the marginal rate is zero and the selective rate is undefined. [See the file checks](search-log/2026-12-29.md#which-candidates-change-when-the-threshold-is-rounded) and the [two risk definitions](https://github.com/yahiko-l/text-to-sql-oracle-certificates/blob/72db547867d982ff0cc7b600dee9e01cf519929a/experiments/c4_recompute.py).

## When all the drafts agree

Suppose a retailer charges a handling fee once per parcel containing a fragile item. Every proposed query counts fragile items instead. A service can compare two invoice totals without revealing either amount.

| Packing plan | Fragile items in parcel 1 | Fragile items in parcel 2 | Fees predicted by every draft | Fees under the stated rule |
| --- | ---: | ---: | ---: | ---: |
| Together | 2 | 0 | 2 | 1 |
| Apart | 1 | 1 | 2 | 2 |

Keep both parcels and their other charges fixed. Moving one fragile item changes how many parcels incur a fee. The service reports unequal totals, ruling out every draft in one call. That reply alone cannot identify the correct fee rule. If the business has yet to decide how to charge, the agent needs a person to specify the policy.

[AskWise](https://arxiv.org/abs/2611.27474) looks for a choice between interpretations or data repairs that changes an answer. [Active Rule Discovery](https://arxiv.org/pdf/2612.43406v1) also tests a prediction that every draft shares. Its benchmark replaces conversational feedback with equality checks. [Compare the results by initial draft quality](search-log/2026-12-30.md#when-does-testing-agreement-help) and record both the number of calls and how many comparisons each call uses.

## When the right values belong to the wrong rows

Suppose a user asks for sales by store. Both store and sales columns are required, and row order is irrelevant.

| Store | Reference sales | Predicted sales |
| --- | ---: | ---: |
| North | 40 | 90 |
| South | 90 | 40 |

The prediction assigns each amount to the wrong store. Sorting the **rows** preserves those assignments and exposes the error. Sorting each **column** independently leaves the same two lists on both sides.

The inspected [TabulaFlow comparator](https://github.com/megagonlabs/tabulaflow/blob/f8d150694621e4b567d9483765189b70847330f8/tabulaflow/research/metrics/simple_ex.py) checks each required column independently when sorting is optional. It would accept this example. The [SpecBridge grader](https://github.com/Xyc-arch/specbridge-artifact/blob/a51be850a113a6b7c0ada57ad3c7806c6c3f25a4/specbridge/pd/spec/render.py) compares complete rows in its unordered branch. With exact values, it would reject the same prediction. This example follows the source logic. It gives no estimate of the effect on published scores.

Even exact row matching cannot always reveal whether an agent understood the question. In [ARCS task 005](https://huggingface.co/datasets/megagonlabs/arcs/blob/bfea08609aeda18d12b31190ae3fb0a25a73ae19/tasks/readable/005/task_readable.md), two choices about how to aggregate a part’s listed price lead to the same SQL. A result alone cannot show which choice the agent made. Report interpretation recovery separately from execution and [check how often saved answers coincide](search-log/2026-12-31.md#when-do-arcs-readings-share-an-answer).

## When the schema changes the answer

A user asks, “How many orders were returned in March 2026?” Assume each order has a unique ID and the reporting period refers to the return date.

| What the agent can establish | Appropriate response |
| --- | --- |
| The returns table is complete and has order IDs and return dates. | Count distinct orders returned in March. Zero is a valid result. |
| The first search found only orders, but the catalog lists a returns table. | Retrieve the missing table before deciding whether to answer. |
| Two documented return dates refer to different events, and neither is the default. | Ask whether to use the request date or the warehouse receipt date. |
| The complete available database records only order dates and has no return information. | Explain that the requested count cannot be determined. |

[TriageSQL](../datasets/README.md#triagesql-data) tests classification with a supplied schema. [TACO](../datasets/README.md#taco-data) tests whether a system can find relevant tables when the user leaves the database implicit. Record which tables the agent saw and which it could have retrieved. Otherwise a retrieval error can look like a justified refusal.

The [SQUAB evaluator](https://github.com/spapicchio/squab/blob/4decb888a78c87c4395b7a494da3b9919c71a760/squab/evaluate_datasets/evaluate.py) checks for a refusal marker in the first prediction on unanswerable cases. Score the reason separately if it matters whether the agent identified the missing facts. The [release checks](search-log/2027-01-01.md) explain which files support these distinctions.

## When does an interaction budget stop the agent?

Suppose an agent has one coin left. A clarification costs two coins and a SQL submission costs three. The final balance alone cannot show which of these paths it took.

| Path | Balance before submission | What to check |
| --- | ---: | --- |
| Submit immediately | 1 | Does the runner permit a final submission when the agent cannot pay the full cost? |
| Ask first, then submit | −1 | Did the runner allow another action after the earlier deficit? |

The [BIRD-Interact ADK callback](https://github.com/bird-bench/BIRD-Interact/blob/a0c1eedf9ed47e735687308311ea3d6cd2f32514/BIRD-Interact-ADK/system_agent/callbacks.py) permits a final submission in the first case. It would decline the unaffordable clarification in the second. The [PASCAL research callback](https://github.com/authurlord/PASCAL_Release/blob/b6c35b579ba8e770319e7f6a5c51b2e9b645c3f3/src/system_agent/callbacks.py) keeps deducting costs, and its [summary calculation](https://github.com/authurlord/PASCAL_Release/blob/b6c35b579ba8e770319e7f6a5c51b2e9b645c3f3/src/orchestrator/ainteract.py) treats a negative final balance as zero. Both paths can therefore show the same amount spent in that summary.

For the [archived PASCAL Lite run](https://github.com/authurlord/PASCAL_Release/blob/b6c35b579ba8e770319e7f6a5c51b2e9b645c3f3/traces/pascal_lite300.json.gz), 153 first-phase submissions passed. Of those, 68 left a nonnegative balance, 14 crossed below zero on the submission and 71 started below zero. Check [the event counts and denominators](search-log/2027-01-02.md#what-do-the-pascal-cost-fields-measure) before comparing runs.

For a budgeted evaluation, report the starting allowance, the cost of each action, the balance before the accepted submission and any final-submission exception. A policy facing an enforced limit might choose different actions earlier. Truncating an existing trace cannot measure that alternative policy.
