# Changelog

## 2027-01-02

- Added the [DySQL-Bench evaluator](systems/README.md#dysql-evaluator). Its [13 released task lists](docs/search-log/2027-01-02.md#how-many-tasks-are-in-dysql-bench) contain 1,062 entries, matching the paper’s short and long subtotals.
- Checked [PASCAL](papers/notes/pascal.md) against the [BIRD-Interact](papers/notes/bird-interact.md) task files. In 71 of 153 first-phase successes on Lite, the passing submission began with a negative balance. A [worked example](docs/evaluation.md#when-does-an-interaction-budget-stop-the-agent) explains why the summary alone cannot show when the agent stopped.
- Added [PASCAL’s PRACTIQ medium inputs](datasets/README.md#pascal-practiq-medium) separately from the [original dialogue benchmark](papers/notes/practiq.md). The adaptation changes how agents receive clarification and how abstention earns credit.

## 2027-01-01

- Checked [TACO’s revised human evaluation](papers/notes/taco.md) and [public release](docs/search-log/2027-01-01.md#what-does-the-taco-file-count-include). The 12,422 JSON files include 46 schema files. The public ablation runner still uses placeholders.
- Added the [TriageSQL classifier](systems/README.md#triagesql-classifier) and [SQUAB evaluator](systems/README.md#squab-evaluator). A [worked example](docs/evaluation.md#when-the-schema-changes-the-answer) shows how the same question can require an answer, a clarification or a refusal. The [test-file comparison](docs/search-log/2027-01-01.md#when-does-the-same-triagesql-question-change-label) identifies 11 questions whose labels change with the visible schema.

## 2026-12-31

- Added the [TabulaFlow agent](systems/README.md#arcs-agent) and checked the [ARCS release](papers/notes/arcs.md). Its 311 test instances come from 101 questions. For 14 questions, different intended readings share a saved result. A [worked example](docs/evaluation.md#when-the-right-values-belong-to-the-wrong-rows) explains what the execution check can miss.
- Checked [SpecBridge](papers/notes/specbridge.md) against its [archived answers](docs/search-log/2026-12-31.md#which-specbridge-requests-do-the-examples-cover). The example files cover 161 of 204 accepted sets. The full archive includes the filter cases, and its frozen labels resolve a 17-set difference in the category counts.

## 2026-12-30

- Added [Active Rule Discovery](papers/notes/active-rule-discovery.md) and its [paper-described tests](datasets/README.md#equality-rule-tests). A [worked example](docs/evaluation.md#when-all-the-drafts-agree) shows how to expose a shared mistake. The [six comparisons](docs/search-log/2026-12-30.md#when-does-testing-agreement-help) separate trials with a passing draft from trials where all five fail.
- Updated [IntentGuard](papers/notes/intentguard.md) and its resources to separate the released recovery logs from newer experiments in v2. Revised [Right Rows, Wrong Rule?](papers/notes/right-rows-wrong-rule.md) to distinguish a single counterexample from a reusable test suite. Confirmed [What Is a Clarification?](papers/notes/circleclar.md) as a non-archival LP4FM oral.

## 2026-12-29

- Added the [Spider-Realistic expert verdicts](datasets/README.md#oracle-answer-audit) and [risk analysis tool](systems/README.md#oracle-risk-tool). The two reviewers agreed on 33 of the 69 question–SQL pairs that either marked as underspecified. The [file comparison](docs/search-log/2026-12-29.md#when-do-reviewers-agree-on-underspecification) separates pairs from distinct questions.
- Added [multilingual verifier scores](datasets/README.md#cross-lingual-verifier-scores) and a [worked example](docs/evaluation.md#when-rounding-changes-the-decision) showing how copying a rounded cutoff can change which queries run. Clarified the [confidence toolkit’s input requirements](papers/notes/confidence-error.md) and verified that [Sports Agent v2](papers/notes/sports-agent.md) leaves the evaluated policy unchanged.

## 2026-12-28

- Added [SM3-Text-to-Query](papers/notes/sm3-text-to-query.md) and [Query Carefully revisited](papers/notes/query-carefully-revisited.md), their evaluation tools and the [SM3-NAQ extension](datasets/README.md#sm3-naq). The [split comparison](docs/search-log/2026-12-28.md#which-sm3-questions-repeat) shows why skipping a single nearest example may leave an identical refusal question available.
- Added [TK-Boost](papers/notes/tk-boost.md) with its inference costs and checked all six [Living Context Graphs annotation files](datasets/README.md#living-context-graphs-splits). Updated [EntSQL](papers/notes/entsql.md) to flag changes in every long document across releases.

## 2026-12-27

- Checked [MMSQL](papers/notes/mmsql.md) and [QDA-SQL](papers/notes/qda-sql.md) against the released dialogue files. Both projects distribute the same training JSON. Its 6,493 records contain 4,779 distinct conversations after removing only the record ID.
- Added the [MMSQL evaluator](systems/README.md#mmsql-evaluator) and a [clarification scoring example](docs/evaluation.md#when-a-clarification-earns-credit). The [file comparison](docs/search-log/2026-12-27.md) shows how the script scores ambiguous turns and why archived predictions need alignment before comparison.

## 2026-12-26

- Added [OncoMX-NAQ](datasets/README.md#oncomx-naq) and the [Query Carefully pipeline](systems/README.md#query-carefully-system) to the healthcare coverage. The [file check](docs/search-log/2026-12-26.md#what-does-a-refusal-mean-in-oncomx-naq) explains how to recover eight categories from eleven raw labels. Half the questions concern ambiguity.
- Matched [FALCON](papers/notes/falcon-synthesis.md) to its published AKBC paper and [Sentinel](papers/notes/sentinel.md) to the non-archival workshop program. The notes explain what counts as a valid alternative query and when an agent’s intermediate steps improve confidence estimates.
- Added [IntentGuard](papers/notes/intentguard.md), its checker and two evaluation resources. The [paired comparison](docs/search-log/2026-12-26.md) locates all 15 additional correct recoveries in one time-window task family and separates them from the six ambiguity decisions shared by both methods.
- Added the [BIRD column audit](papers/notes/column-error-audit.md), [WikiSQL filter tests](papers/notes/right-rows-wrong-rule.md) and [VALASQL](papers/notes/valasql.md) with its data generator. Updated AmbiVal and RAQS-SQL with verified WikiSQL coverage and documented shared generation files.
- Reviewed [BAP-SQL v3](papers/notes/bap-sql.md) and updated Pipette’s handling of ambiguous references in nested queries.

## 2026-12-24

- Added [SQLDriller](papers/notes/sqldriller.md) and its repaired Spider and BIRD data. The [file comparison](docs/search-log/2026-12-24.md) shows where to find alternative answers and why the BIRD change file alone cannot recover the original queries.
- Updated [SQLution](papers/notes/sqlution.md) for the revised results and newly accessible proofs. Added both verification tools and SQLution’s Spider pairs. Its 997 retained case IDs contain 814 distinct combinations of database and SQL strings.
- Linked RTS-SQL to the EDBT implementation and documented how its result grouping treats duplicates. Updated Pipette with its new check for ambiguous dates.

## 2026-12-23

- Added [Shakespeare-SQL](papers/notes/shakespeare-sql.md), [Autoformalization for Ambiguous Inputs](papers/notes/ambiguous-autoformalization.md) and [Pipette](papers/notes/pipette.md). The notes compare how often systems decline unsupported questions, miss valid readings or return extra answers.
- Added the Shakespeare-SQL system, Pipette compiler, Ambrosia+ questions, Mini-Dev audit labels and a synthetic query suite. [Checked the split and audit counts](docs/search-log/2026-12-23.md), distinguished AMBROSIA from its extension and linked three released adapters for Disambiguate First, Parse Later.

## 2026-12-22

- Added [MUVE](papers/notes/muve.md), its visual query interface, LogicalBeam and the VINE spoken and written query dataset. The MUVE note distinguishes time spent computing alternatives from time spent finding the desired answer.
- Updated AmbiQT and CLEAR with a [comparison of their public files](docs/search-log/2026-12-22.md). Of 1,400 CLAMBSQL cases, 623 match an AmbiQT validation input on database ID, question and schema text. Replaced the unavailable CLEAR code link with the publication and verified the separate dataset release.

## 2026-12-21

- Added [SQLWitness](papers/notes/sqlwitness.md), the [ParSEval dashboard](papers/notes/parseval-demo.md), [LLM-SQL-Solver](papers/notes/llm-sql-solver.md) and [FLEX](papers/notes/flex.md). The notes show how a database counterexample and an expert judgment can answer different questions about the same SQL pair.
- Added three tools and three evaluation datasets. Updated the ParSEval and distilled test-suite entries with their comparison settings. The [search record](docs/search-log/2026-12-21.md) documents which rows enter each score and how to align the published labels.

## 2026-12-20

- Added three readings on [judging database results](papers/notes/scholar-feedback.md), [asking about uncertain SQL decisions](papers/notes/misp-neil.md) and [simulating corrections](papers/notes/simulated-sql-feedback.md), with links to the released implementations.
- Verified the original SPLASH splits and added the derived SPLASH and EditSQL training files. The [search record](docs/search-log/2026-12-20.md) explains which examples overlap and how the two studies score literal values differently.

## 2026-12-19

- Added [BIF-SIF](papers/notes/bif-sif.md) and its public implementation. The two-stage system answered 150 BIRD questions that both individual stages missed and failed on 57 that both solved. The note checks the published scores and documents the extra model calls and simulated feedback.
- Added [Keel](papers/notes/keel.md) and its synthetic retail benchmark design, [BAP-SQL](papers/notes/bap-sql.md) on execution budgets and [an enterprise study](papers/notes/erp-vocabulary.md) on business vocabulary defaults. The collection now covers 172 papers, 78 systems and tools and 59 benchmark entries.

## 2026-12-18

- Added [Duoquest](papers/notes/duoquest.md) and its public implementation. The reading note compares clarification with user-supplied result examples against simulations that draw examples from the reference SQL. See the [search record](docs/search-log/2026-12-18.md).

## 2026-12-17

- Added full readings of three EHRSQL 2024 submissions. PromptMind compares execution results across models, ProbGate filters low-confidence generations, and KU-DMIS rewrites questions toward familiar templates before checking the SQL. The notes explain how the benchmark’s error penalty affects comparisons.
- Added the public ProbGate filter and KU-DMIS pipeline. All three papers use the existing EHRSQL benchmark. The catalog now contains 167 papers, 76 systems/tools and 58 dataset/benchmark entries.

## 2026-12-16

- Added TableQA’s Chinese single-table answerability study and its public competition dataset. The four public question files contain 54,059 rows. Their labels do not identify the unanswerable subset used to report the paper’s answerability scores.
- Added SpecDB, its SQLite write verifier, and the SpecBench and SpecProgram benchmarks. The reading note explains which errors remain when the checker infers the requested change, and how many candidate pairs it defers for review. The catalog contains 164 papers, 74 systems/tools and 58 dataset/benchmark entries.

## 2026-12-15

- Added CDBFlow and its released Chinese database-QA benchmark. For unanswerable cross-database requests, the study compares missing subject data with a missing relationship between otherwise relevant records.
- Added the M3 clinical database assistant and its published EHRSQL evaluation. Its local model abstained on 69 of 100 unsupported requests. Twelve failures used real SQL results to answer a different question. The catalog contains 162 papers, 73 systems/tools and 55 dataset/benchmark entries.

## 2026-12-14

- Added a full reading of Ning and colleagues’ study of SQL error repair and the SQLVis tool used in its diagram condition. Thirteen of 26 participants preferred step-by-step explanations, while the study found no significant overall difference in repair accuracy across the four interfaces.
- Updated Text2SQL-Eval with its precomputed results archive. Five benchmark configurations have prediction-level files. BEAVER has aggregate summaries only. The catalog contains 160 papers, 72 systems/tools and 54 dataset/benchmark entries.

## 2026-12-11

- Added FINCH 2.0 to the paper catalog and benchmark matrix. Its financial dialogues distinguish requests that need clarification from requests the schema cannot answer. The test replays fixed user messages, so it can score the choice to ask but cannot measure how the ensuing dialogue would change.
- The benchmark is listed as paper-described. The public FINCH download covers the earlier single-turn edition. The collection now contains 159 papers, 71 systems/tools and 54 dataset/benchmark entries.

## 2026-12-10

- Added full-paper readings of BudgetSchemaBench and ISEE. One tests whether a generator can name tables omitted from its prompt. The other asks domain experts to clarify field meanings before later SQL generation.
- Added BudgetSchemaBench to the comparison matrix as a paper-described benchmark. Its linked repository currently contains a release notice. The catalog contains 158 papers, 71 systems/tools and 53 dataset/benchmark entries.

## 2026-12-09

- Added two paper readings on execution-based evaluation and training. One tests whether retrieved tables support a correct-looking answer. The other compares original and corrected BIRD training examples. The new paired dataset entry records which fields actually changed.
- Updated PleaSQLarify with its CHI proceedings record and added its public visual clarification system. The catalog now contains 156 papers, 71 systems/tools and 52 dataset/benchmark entries.

## 2026-12-08

- Added papers and tools for reviewing disagreements with reference SQL. NL2SQLBench traces errors through generation and revision. Text2SQL-Eval shows how the verdict changes when a question permits several outputs. The collection now contains 154 papers, 70 systems/tools and 51 dataset/benchmark entries.

## 2026-12-07

- Updated ABISS to v2 and replaced its benchmark-design placeholder with verified BIRD and Spider releases. Added the public evaluation harness. The new reading note distinguishes receiving a relevant reply from successfully resolving both interpretations.
- Added full readings of Photon and SQLConsensus, their released detector and confidence scorer, and the SpiderUTran benchmark. The catalog now contains 152 papers, 68 systems/tools and 51 dataset/benchmark entries.

## 2026-12-04

- Added three full-paper readings on the original PRECISE system, its ATIS parser study, and an independent GeoQuery reimplementation. The notes distinguish coverage, inclusion of the correct SQL among candidates, and correctness when just one answer is returned.
- Added two systems and the NoisySP benchmark. Updated the existing DTE paper and system with verified data-access details. The collection now contains 150 papers, 65 systems/tools and 50 dataset/benchmark entries.

## 2026-12-03

- Added three complete readings on naturally underspecified Stack Exchange queries, human review of cross-domain benchmark disagreements and BIRD-Python’s reference-informed clarification protocol. The collection now includes 147 papers.
- Added three datasets and three systems/tools: SEDE and its partial-match scorer, a cross-domain SQL audit collection, BIRD-Python and its Logic Completion Framework, and the CAREFUL evaluation harness. The catalog now includes 63 systems/tools and 49 dataset/benchmark entries.

## 2026-12-02

- Added three full-paper readings on confidence-based withholding, Lean checks for alternative SQL, and BIRD-Persona’s paired requests. The catalog now contains 144 papers.
- Updated Mind the Trap and the misqal tool for the version-two cross-benchmark audit. Added its model-labeled fan-out cases and the gated BIRD-Persona release, bringing the collection to 46 dataset/benchmark entries and 60 systems/tools.

## 2026-12-01

- Added full readings of BASIL-W and VGSG-CoT. The notes distinguish missing values in a partial preview from an established absence, and traceable clinical SQL from a verified choice of meaning.
- Verified AmbiSQL’s SIGMOD Companion citation and updated the Text2SQL Dataset Analyzer entry to explain what an unresolved rule decision represents. The catalog now contains 141 papers, 60 systems/tools and 44 dataset/benchmark entries.

## 2026-11-30

- Added three full-paper readings on ambiguity in ReViSQL’s residual errors, DualSQL’s execution comparator, and manual review of Spider answerability flags. The paper catalog now contains 139 entries.
- Added the ReViSQL-BIRD system and Text2SQL Dataset Analyzer tool. Added three data entries: BIRD-Platinum verified training splits, the paired Arcwise-Plat evaluation and selected Spider manual-audit cases. The paired evaluation counts its two configurations as one entry.
- Added Text2SQL Clarification Engine, a standalone SQLite prototype that asks about disagreement between query results and reuses earlier clarifications. The catalog now contains 60 systems/tools and 44 dataset/benchmark entries.

## 2026-11-27

- Added readings of Counterfactual SQL Rewards and Sports Agent. The first distinguishes catching incorrect SQL from improving a trained policy. The second documents partial answers when retrieved evidence is incomplete. The catalog now covers 136 papers.
- Added the counterfactual-reward evaluator and synthetic SQLite benchmark. The collection now has 57 systems/tools and 41 benchmark entries.
- Updated the annotation-error note to distinguish the five-agent CIDR evaluation from the sixteen-agent PVLDB evaluation by the same authors.

## 2026-11-26

- Added SQLution and LOCuST, bringing the catalog to 134 papers. The notes explain the limits of bounded SQL equivalence and partial credit for selecting the requested statistics. LOCuST has a complete reading. SQLution’s separate proofs remain unavailable.
- Added the LOCuST benchmark and its query evaluator, bringing the totals to 40 benchmark entries and 56 systems/tools. The paper and release README give different inventory counts.

## 2026-11-25

- Added complete readings of Know When to Abstain, Semantic-aware Decoding, Mind the Trap and LTRC-IIITH’s EHRSQL 2024 system. Totals are 132 papers, with 129 complete readings and three existing access gaps.
- Added one clinical system, the misqal tool, and separate BIRD-FanOut and GrainTraps comparisons. Counts are 55 systems/tools and 39 benchmark entries; data-license, labeling and evaluation limits remain explicit.
- Distinguished conditional risk bounds from semantic truth, candidate coverage from dialogue success, and repetition flags from intended counting. Held unresolved theoretical and broader-scope leads outside the catalog; no experiments were reproduced.

## 2026-11-24

- Added complete readings of AskWise, Know Your Context Bank and QO-Verify, with conditional guarantees, simulated evaluation, context-label and rewrite-verification limits. Totals are 128 papers, with 125 complete readings and three existing access gaps.
- Added the AskWise tool and one combined paper-described CAT-BIRD/CAT-Spider benchmark comparison. Counts are 53 systems/tools and 37 benchmark entries; CAT’s release remains unverified.
- Recovered the broader arXiv search after the prior rate limit using an extended overlap. Existing records and their original dates remain unchanged; no linked research code or datasets were executed.

## 2026-11-23

- Reconciled Query Carefully with its verified Springer CCIS 2830 publication on 1 April 2026. Updated publication year/status and primary source while preserving its original inclusion date and arXiv-specific full reading.
- Regenerated year-based paper views; counts remain 125 papers, 52 systems/tools and 36 benchmark entries. No new artifact release or full-paper reading is claimed.
- Recorded the broad arXiv feed's HTTP 429 coverage gap, with its last successful check retained as 22 November, and held unresolved public leads outside the catalog.

## 2026-11-22

- Added a complete PV-SQL reading and one public system, with constraint-level metrics, development-set limits, conflicting VES values and pinned paper/source differences made explicit. Totals are 125 papers, 52 systems/tools and 36 benchmarks; 122 papers have complete readings and three retain access gaps.
- Corrected AMBROSIA’s dataset license metadata to the author-declared CC BY 4.0, preserving the separate download and no-mirroring request. No dataset was downloaded or newly counted.
- Rechecked the three previously inconclusive VLDB links successfully; recorded unchanged recent feeds and unresolved public leads without advancing unchanged catalog dates.

## 2026-11-21

- Added complete readings of Two Surfaces of Ambiguity, PoolDPP and the NOVAS operationalization-failure study. The catalog now contains 124 papers, with 121 complete readings and three access gaps.
- Added two source-code tools while preserving separate benchmark dependencies and license qualifications; totals are 51 systems/tools and 36 benchmark entries.
- Retained detection-versus-task-success distinctions, precision/coverage trade-offs, conditional sampler guarantees and executable-case selection. Identified the formative study’s shared corpus with VSL rather than treating it as independent replication.

## 2026-11-20

- Added complete readings of VSL and Spider𝕊 as adjacent context and evaluation work. The catalog now contains 121 papers, with 118 complete readings and three access gaps.
- Distinguished implemented validation from proposed clarification/calibration, and alternative SQL realizations from ambiguous intent. Preserved selected-failure, prompt-conflict and evaluator-verification limits.
- Added one explicitly paper-described Spider𝕊 benchmark and comparison row; its public release and license remain unverified. The collection now contains 36 benchmark entries and 49 systems/tools.

## 2026-11-19

- Added a complete DisGuAD reading with structural-disagreement, lexical-coverage, simulated-user and inference-cost limits. The catalog now contains 119 papers, with 116 complete readings and three access gaps; resource counts are unchanged.
- Reconciled SQLens with its complete 34-page NeurIPS final version. Documented the comparison table’s fix-only versus net-accuracy discrepancy, persistent stopping-rule inconsistency and final release restriction while preserving its original addition date.
- Expanded documented search coverage to include announcement listings after a newly announced arXiv paper was found with older submission metadata. Both primary dates are retained.

## 2026-11-18

- Added complete readings of DecoVal, Living Context Graphs, DIY and PLUQ, preserving conditional validation guarantees, context-admission evidence, qualitative user-study limits and transductive test-pool training. The catalog now contains 118 papers, with 115 complete readings and three access gaps.
- Added the DecoVal tool and a paper-described DIY system; no additional benchmark was counted from reused or evaluation-specific material.
- Updated LASSO’s official repository and root license metadata. Recorded SQLens’s accessible final-paper release statement while retaining the existing full preprint review and its date.

## 2026-11-17

- Added full readings of Bridge, LuthorSQL, STEPS and Role-Conditioned Refusals, separating gold-informed simulation, confidence routing, real-user correction and policy denial. The catalog now contains 114 papers, with 111 complete readings and three access gaps.
- Added three system entries and one combined role-conditioned Spider/BIRD dataset comparison, preserving release, labeling and licensing limits.
- Recorded cost/accuracy counterexamples, development-set reuse, idealized feedback and permission-label construction boundaries; no linked experiments were executed or reproduced.

## 2026-11-16

- Added complete readings of SQLucid, AIRI’s EHRSQL 2024 system and the access-control probing study, with explicit user-study denominators, false-refusal behavior and authorization limits. The catalog now contains 110 papers, with 107 full readings and three access gaps.
- Added SQLucid and AIRI system entries, distinguishing paper-era code, cached-prediction replay and unverified external artifacts; no additional dataset was counted.
- Independently verified AmbiSQL’s SIGMOD 2026 demonstration status and clarified the MISP branch for the original 2019 experiments. Original addition dates and existing scientific reviews were preserved.

## 2026-11-14

- Added complete readings of FlinkEval, MTSQL-R1 and STRATOS, distinguishing oracle clues, learned memory checks and automatic domain grounding from verified intent resolution. The catalog now has 107 papers, including 104 full readings and three access gaps.
- Added FlinkEval as a paper-described benchmark and comparison row with unverified public release; judge-pass and operational execution outcomes remain separate.
- Added the MTSQL-R1 system with pinned implementation caveats and separately checked checkpoint licensing, plus two explicitly documentation-only hosted systems: Databricks Genie Agents and Snowflake Cortex Analyst. No service or model execution was performed.

## 2026-11-13

- Added three full-paper readings: the CIDR 2024 ambiguity/semantic-mismatch study, InQuRe on unavailable-source reformulation, and UncertaiNLP 2026 drill-down error diagnostics. The catalog now contains 104 papers, with 101 complete readings and three explicit access gaps.
- Added Archerfish, InQuRe and BIRD-mini drill-down resources, distinguishing relaxed matching, meaning-changing alternatives and heuristic error labels from semantic correctness. No new dataset count was added.
- Verified the root source licenses for RAQS-SQL and SpotIt+, preserving separate dependency/data terms, original addition dates and article-reading status.

## 2026-11-12

- Added a complete reading of Calibrated Interpretation (TACL 2023), separating teacher-forced token confidence, generated-program confidence, exact-match labels and the specific Spider test-suite analysis.
- Added the associated calibration-metric tool with explicit API-documentation and licensing-verification limits. No new SQL dataset was counted from its dialogue-only challenge subsets.
- Recorded scope exclusions and retained a clarification prototype as a lead pending end-to-end outcome evidence; prior catalog records and check dates remain unchanged.

## 2026-11-11

- Added two fully reviewed papers on sub-clause confidence calibration and policy-conditioned SQL/refusal, with detailed notes and six source-located checks. The catalog now contains 100 papers.
- Added the verified PCC-SQL decoder and Spider-CU annotation dataset/comparison, distinguishing policy-compliant output from intent-correct answers and intrinsic unanswerability.
- Preserved calibration-label uncertainty, restricted-grammar guarantees and artifact boundaries; BIRD-CU remains unverified as released, and no research results were reproduced.

## 2026-11-10

- Added four fully reviewed papers: concept-based ambiguity detection, node-level SQL uncertainty, SQLoom and OmniTQA, with 12 source-located checks and links to their detailed notes.
- Distinguished detection from SQL/clarification success, ROC-AUC from probability calibration, query disagreement from intended meaning, and oracle candidate coverage from selected-answer accuracy.
- Reconciled preprint/proceedings title variants and verified OmniTQA's public source and code license. Kept unverified releases explicit and resource/benchmark counts unchanged.

## 2026-11-09

- Audited all 94 cataloged papers: 91 complete readings of specified public versions and three explicit full-text access gaps (CLEAR, RaQAD and RAQS-SQL). Added detailed notes with methods, evaluation conditions, limitations and located claim checks.
- Linked reading notes from the paper tables, year index and explorer; added validation that prevents an incomplete reading from being labeled complete.
- Revised summaries and benchmark protocols to distinguish supplied/simulated interaction, human evidence, interpretation coverage, conditional guarantees and actual artifact availability. Verified additional official links for Query Carefully, semantic path compilation, oracle-abstention analysis, RAQS-SQL and EntSQL; no experiments were reproduced.
- Added BAR-SQL with its source implementation, Ent-SQL-Bench artifact entry and comparison row; distinguished response-level clarification scoring from multi-turn resolution and retained license/dependency limits.
- Added the foundational SPLASH and NL-EDIT papers, recorded human-feedback dataset and partial-release edit utilities, separating correction of fully specified questions from ambiguity detection.
- Added two benchmark comparisons without counting NL-EDIT's repackaged SPLASH annotations as another copy of the original dataset.

## 2026-11-08

- Added SQLStructEval and its public diagnostics tool, distinguishing structural variation from semantic errors and visible code from complete reproduction artifacts.
- Added the UAI 2025 consistency-hypothesis study and Findings of EMNLP 2025 SIMBA UQ paper, with execution-label, calibration and distribution-shift limits.
- Updated the annotation-error audit to its verified PVLDB proceedings URL and volume metadata, preserving its original addition date. No dataset count was added for reused benchmarks.

## 2026-11-06

- Added SpecBridge with its request-set dataset, scoring/disclosure tools and benchmark comparison, preserving the single-choice and idealized-user limits.
- Added the SynCA judge-audit paper and scripts while keeping its deferred audit datasets distinct from released code.
- Updated CLUES to the verified ClinicalNLP proceedings link without duplicating the work or changing its original addition date.

## 2026-11-05

- Added PASCAL's EMNLP paper and public system entry, distinguishing archived replay from live inference and simulator evaluation from real-user evidence.
- Added the business-semantics revalidation and Post-SQLFix preprints after checking their finite-test and rule-coverage boundaries, resolving two earlier literature leads.
- Preserved unverified artifact status for the preprints; no new benchmark dataset was counted.

## 2026-11-04

- Added two recent preprints on clinician-facing conversational clarification and enterprise requirement discovery, preserving the distinction between real participants and simulated customers.
- Added SQLens with its verified NeurIPS 2025 publication and offline-debugging limitations, resolving the earlier literature lead.
- Kept resource counts unchanged because no additional study implementation or dataset release was verified.

## 2026-11-02

- Added the KDD 2025 NL2SQL-BUGs paper, official annotation-data entry and benchmark comparison, resolving the prior semantic-error-evaluation lead.
- Distinguished candidate-SQL correctness from request answerability and clarification; preserved the reference-dependent labeling and artifact-access limitations.
- Verified annotation-file availability without claiming an executable evaluator, dataset license or independent reproduction.

## 2026-11-01

- Added KODE after inspecting its history-dependent grounding protocol and limitations, resolving the earlier public literature lead.
- Added the LASSO preprint and SQL-validation tool, distinguishing counterexample discovery from equivalence proof and generated-SQL accuracy.
- Verified visible LASSO source through the official GitLab API; retained unverified license and reproduction boundaries and did not infer a venue from manuscript placeholders.

## 2026-10-31

- Added two 2025 clinical answerability studies: schema-description-based SQD and retrieval-based RaQAD, resolving the earlier CIKM literature lead.
- Distinguished SQD's full-text limitations from RaQAD's abstract-level evidence; recorded inaccessible artifact/publisher endpoints without inferring that implementations do not exist.
- Kept dataset and system counts unchanged: these are method papers, with no newly verified artifact release.

## 2026-10-30

- Added AtomSQL and Same SQL, Different Decision with concise summaries of candidate-limited interaction and multilingual execute/defer instability.
- Added the AtomSQL system and multilingual audit tool, distinguishing visible source and saved outputs from reproduced results and verified reuse terms.
- Updated TACO to its verified PVLDB proceedings record, preserving its original addition date and released-snapshot qualification.

## 2026-10-29

- Added the AIDB 2025 intent-scoping and paraphrasing paper, with partial answerability and component-level limitations made explicit.
- Updated TIDE-Bench to its verified EMNLP 2026 proceedings record while retaining the unverified artifact-release qualification and original addition date.

## 2026-10-28

- Simplified dense graph overviews with automatic labels, focus-based connections, and nearby collision-free name placement. Preserved all matching works, multi-theme filters, shared URLs, and exports.

- Added Table/Cards reading-list views with shared filters, source links and URL state; aligned the graph frame with the surrounding sections.

- Replaced the approximate canvas map with the reference-style SVG view: warm palette, fixed proportions, top zoom toolbar, keyboard-focusable nodes, name placement and full-width evidence navigation.

- Adapted the explorer graph to outer topic hubs and an inner work ring, with counts, lighter membership lines, hover emphasis and a summary panel. Retained multi-theme filters and default-on label controls.

- Added Schema-Free Text-to-SQL with an explicit distinction between query-log discovery and its schema-derived BEAVER adaptation.
- Updated AIR to its verified EMNLP 2026 proceedings record, preserving the existing entry and original addition date.

## 2026-10-27

- Added the ClinicalNLP 2026 Text-to-OMOP paper, released dataset entry and benchmark comparison, including the healthcare highlight after all datasets.
- Distinguished concept-normalized SQL/abstention evaluation from raw-text entity linking and clinical deployment safety; recorded the released split-input qualification.

## 2026-10-26

- Added EquiTrace on replayable SQL-equivalence proofs and the PVLDB study of verification algorithms and selective abstention, resolving the latter’s previously logged literature lead.
- Preserved proof assumptions, UNKNOWN outcomes and verification error trade-offs; no new code or dataset release was asserted.

## 2026-10-25

- Added AIR (Probing Ambiguity), distinguishing schema-only generation context from full-database execution verification and interpretation coverage from live-user clarification evaluation.
- Rechecked ABISS and ARCS artifact pages; no release-status change was established.

## 2026-10-24

- Added multi-theme explorer filters with any/all matching and shareable repeated theme parameters; removed catalog graph mode and retained explicit cross-references in work details.

- Added a static collection explorer with theme cloud, explicit relationship graph, reading table, shareable filters, source-preserving export and benchmark inspection; adapted the companion AI Co-Scientist explorer.

- Added two previously published works on annotation-error auditing and semantic path compilation, with scoped summaries and public primary evidence.
- Kept artifact availability separate from paper inclusion; no new runnable-system or dataset-release claims were made.

## 2026-10-23

- Added PremiseSQL, ROSE and Never the Number with original summaries and primary-source evidence; the latter two are newly indexed older works.
- Added PremiseSQL and ROSE evaluation tools plus two benchmark entries and matrix rows. PremiseSQL remains a paper-described dataset; ROSE-VEC annotation files are public, with reuse terms unverified.
- Rechecked ABISS and TIDE-Bench repository placeholders; no release-status change was established.

## 2026-10-22

- Simplified the README's Start here section to three short entry paths: worked examples, research browsing, and benchmark selection.
- Added a newest-first paper view by year and year-grouped dataset listings with jump links; retained stable entry anchors and the healthcare section after all datasets.
- Highlighted SCARE, EHRSQL and EHRSQL 2024 in the datasets index and benchmark matrix, distinguishing explicit ambiguity/unanswerability coverage from answerability-focused evaluation.
- Added three original, offline SQLite walkthroughs for ambiguity and clarification, unsupported information, and a valid empty result; checked their expected answers, ties and date boundaries.
- Added original light/dark banners and a matching social-preview image, plus validation and license badges.
- Added a source-backed benchmark selection matrix covering every cataloged dataset/benchmark, with coverage, clarification, interaction, domain, evaluation and access fields.
- Verified the official ARCS implementation and public dataset release; replaced the earlier unverified-release description and retained a release/paper snapshot qualification.
- Adopted topic-grouped paper tables and system/tool and dataset tables, preserving summaries, stable links, and expandable source and release notes.
- Removed source-depth labels from displayed paper entries while retaining the metadata in the catalog.
- Established a focused annotated collection covering ambiguity, answerability, clarification, contextual grounding, uncertainty, and evaluation in Text-to-SQL.
- Added public-source paper summaries, separate system/tool and dataset/benchmark records, starting papers, reading routes, and an evaluation guide.
- Recorded publication and artifact corrections, including repository placeholders and differences between paper descriptions and released data.
- Added a documented search method, dated search record, contribution templates, and maintenance checks.
- Added deterministic page generation, catalog and local-link validation, public-content checks, and GitHub Actions verification.

See the generated indexes for current entry counts. These changes organize and annotate public evidence; they do not report new experiments or independent reproduction of linked results.

- Kept recurring curation instructions outside the public documentation.
