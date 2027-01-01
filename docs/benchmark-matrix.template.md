# Benchmark selection matrix

[Overview](../README.md) · [Dataset and access details](../datasets/README.md) · [Evaluation guide](evaluation.md)

Compare **{{BENCHMARK_COUNT}} dataset and benchmark entries** by the question you want to test. The two tables below cover [task coverage](#task-coverage) and [evaluation and access](#evaluation-and-access). Names link to the detailed resource index; expandable sources identify the public evidence used for each comparison.

## Choose a starting point

| If you want to evaluate… | Consider… | Check before using it |
| --- | --- | --- |
| Recovery of several valid SQL interpretations | [AmbiQT](#ambiqt-data), [AMBROSIA](#ambrosia-data) | Interpretation coverage differs from selecting the actual user's intent. |
| Detection of problematic or unanswerable requests | [TriageSQL](#triagesql-data), [MMSQL](#mmsql-data), [SCARE](#scare-data) | Classification labels, response tasks and candidate-SQL inputs differ. |
| Whether a missing field changes the response | [TriageSQL](#triagesql-data), [TACO](#taco-data) | TriageSQL labels the question with the supplied schema. TACO tests finding the right tables. [Compare missing data with missed retrieval](evaluation.md#when-the-schema-changes-the-answer). |
| SQL answering with an abstention option | [TrustSQL](#trustsql-data), [EHRSQL](#ehrsql-data), [EHRSQL 2024](#ehrsql-2024-data) | Record the error penalty, answer coverage and database access conditions. |
| Whether to execute a proposed query | [Spider-Realistic expert audit](#oracle-answer-audit), [Same SQL, Different Decision](#cross-lingual-verifier-scores) | The first records judgments about possible readings. The second tests decision changes across languages. A rejected candidate does not establish that the request is unanswerable. |
| Healthcare ambiguity and unanswerability | [SCARE](#scare-data), [OncoMX-NAQ](#oncomx-naq), [SM3-NAQ](#sm3-naq), [EHRSQL](#ehrsql-data), [EHRSQL 2024](#ehrsql-2024-data) | SCARE uses distinct labels for ambiguous and unanswerable cases. OncoMX-NAQ and SM3-NAQ score both as refusals. |
| Whether clarification selects the intended reading | [ARCS](#arcs-data), [SpecBridge](#specbridge-data) | ARCS samples several intentions per question. SpecBridge pairs an open request with two specific versions. [Check the scoring unit and files](search-log/2026-12-31.md) before comparing coverage. |
| SQL after receiving clarification | [PRACTIQ](#practiq-data), [CLARITY](#clarity-data), [CLAMBSQL](#clambsql-data) | Supplied clarification evaluates a different step from choosing what to ask. |
| Clarification or explicit abstention on modified schemas | [PASCAL on PRACTIQ medium](#pascal-practiq-medium) | The medium adaptation uses a separate abstain action and accepts any valid reference on ambiguous tasks. Its public inputs omit the reference SQL. |
| An agent that conducts clarification | [ABISS](#abiss-data), [ARCS](#arcs-data), [BIRD-Interact](#bird-interact-data), [TIDE-Bench](#tide-bench-data) | Pin the user simulator, interaction budget, protocol and available release. |
| Continued interaction as requests or database state change | [DySQL-Bench](#dysql-data), [BIRD-Interact](#bird-interact-data), [TIDE-Bench](#tide-bench-data) | Request revisions, SQL writes and clarification dependencies are different test conditions. |
| Testing a rule that every candidate may have misread | [Hidden business rule equality tests](#equality-rule-tests) | A service compares totals on edited tables. [See an example](evaluation.md#when-all-the-drafts-agree). These tests measure rule discovery without a user dialogue. |
| Business context or larger SQL workflows | [EntSQL](#entsql-data), [Spider 2.0](#spider2-data), [LiveSQLBench](#livesqlbench-data) | These adjacent tasks do not establish ambiguity detection or unanswerability coverage. |

These are starting options, not rankings. Match the task and access conditions to your experiment before comparing reported results.

## Healthcare benchmarks

**For explicit coverage of both ambiguity and unanswerability, start with [SCARE](#scare-data).** It jointly classifies question answerability and verifies/corrects a supplied SQL candidate over MIMIC-III, MIMIC-IV and eICU. This is a post-hoc task rather than a live clarification dialogue. [Primary source](https://proceedings.mlr.press/v297/lee26b.html).

[EHRSQL](#ehrsql-data) includes held-out unanswerable questions over MIMIC-III/eICU, while [EHRSQL 2024](#ehrsql-2024-data) evaluates reliable answering and abstention using MIMIC-IV demo. A separate ambiguity-resolution task is not established in the checked sources for these two entries. Use their rows below for the precise coverage and access notes. [EHRSQL paper](https://arxiv.org/abs/2301.07695) · [EHRSQL 2024 task](https://github.com/glee4810/ehrsql-2024).

[Text-to-OMOP](#text-to-omop-data) adds a synthetic OMOP setting with concept IDs supplied and an explicit abstention target. It evaluates SQL generation and answerability, not raw-text entity linking or live clarification. [Primary source](https://aclanthology.org/2026.clinicalnlp-1.40/).

[OncoMX-NAQ](#oncomx-naq) groups four types of ambiguity with four other reasons to decline. Half of its 80 questions concern ambiguity. Report detection by category to separate these cases from missing data and out-of-domain requests. The [question file](https://github.com/JasminSaxer/QueryCarefully/blob/e09a4491622139a18080a70e2e8001f48da2a814/data/addtional/unanswerable_questions.csv) is tab-separated. Trim the category labels before counting.

[SM3-Text-to-Query](#sm3-data) pairs each question about synthetic records with four query-language targets. [SM3-NAQ](#sm3-naq) extends the SQL evaluation with 400 new refusal questions. Of these, 199 concern ambiguity. The study also uses 32 distinct refusal questions from SM3 development, 18 of which appear in training. [Check the overlap](search-log/2026-12-28.md#which-sm3-questions-repeat) before using retrieved examples. Report SQL correctness separately from the decision to attempt an answer.

Public question/SQL annotations do not grant access to every underlying EHR database. Check the linked resource's version, license and access conditions before running an experiment. Benchmark correctness is distinct from clinical validity or deployment readiness.

## How to read the matrix

- **Yes** means an explicit task, category or protocol is described in the checked sources. It does not mean a model has solved it.
- **Not targeted** describes the recorded benchmark task, rather than asserting the dataset can never contain such a case.
- **Not reported** means the feature was not established in the checked sources. It must not be treated as a confirmed absence.
- **Supplied clarification** is annotated feedback or conversation history available to the evaluated model. **Generated clarification** is elicited by the agent at evaluation time. **Mixed** means the source defines different tasks or protocols; read the row's qualification.
- **Recorded** includes offline generated conversations as well as human dialogue. **Simulated** means a user responds during the evaluation. **Static** can still involve database/tool execution; it does not imply user dialogue.
- **Public artifacts** means visible task files or an official download link was checked. It does not establish execution, reproduction, or unrestricted access to every required database. **Release unverified** includes paper-described benchmarks and placeholders.

## Task coverage

{{COVERAGE_TABLE}}

## Evaluation and access

The evaluation column identifies the task or metric family, not a comparable score. Expand access details for download qualifications, licensing and upstream dependencies. Access descriptions come from the same canonical records as the [dataset index](../datasets/README.md).

{{PROTOCOL_TABLE}}

## Verification boundaries

Comparison fields are checked against public papers and official artifact pages. The latest recorded comparison check is **{{UPDATED}}**; each row retains its own source locators and check date in [benchmarks.json](../data/benchmarks.json). Labels summarize the particular setting described by those sources; they do not merge all versions of a project into a single capability claim. Missing information stays explicit.

The matrix includes the dataset/benchmark entries already cataloged here. It is not an exhaustive list of every evaluation setting in the literature. Scientific claims, download status, licenses and implementation reproducibility are separate checks. No linked experiments were executed for this matrix.

To suggest a correction, identify the benchmark and comparison field and include a public primary source through the [correction form](https://github.com/duyvuleo/awesome-reliable-text-to-sql/issues/new?template=correction.yml).
