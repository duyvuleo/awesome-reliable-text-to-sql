# Datasets and benchmarks

[Back to the overview](../README.md)

Choose a dataset with the [benchmark selection matrix](../docs/benchmark-matrix.md).

Availability and licenses are source-specific. A linked paper, project, or dataset is not evidence of independent replication.

## Contents

- [All datasets and benchmarks](#all-datasets-and-benchmarks)
- [Healthcare benchmarks](#healthcare-benchmarks)

{{DATASET_CONTENTS}}

## All datasets and benchmarks

Groups use the publication year of the most recent linked paper, newest first. These are not dataset release dates. Resources without a linked paper appear in their own group. Names remain alphabetized within each year.

{{DATASET_TABLE}}

## Healthcare benchmarks

**SCARE gives ambiguity a separate label.** OncoMX-NAQ and SM3-NAQ group ambiguous requests with other reasons to decline. Choose the benchmark that matches the decision you want to evaluate.

| Benchmark | Ambiguity | Unanswerability | Clinical setting and task |
| --- | --- | --- | --- |
| **[SCARE](https://proceedings.mlr.press/v297/lee26b.html)** · [Data](README.md#scare-data) | **Explicit class** | **Explicit class** | MIMIC-III, MIMIC-IV and eICU; classify questions as answerable, ambiguous or unanswerable, and verify/correct candidate SQL. |
| [OncoMX-NAQ](https://arxiv.org/pdf/2512.21345v1) · [Data](README.md#oncomx-naq) | **Four categories** covering columns, values, operators and context | **Included** with a shared refusal target | OncoMX biomedical research questions. The benchmark tests whether the system declines, without scoring follow-up dialogue. |
| [SM3-Text-to-Query](https://proceedings.neurips.cc/paper_files/paper/2024/hash/a182a8e6ebc91728b6e6b6382c9f7b1e-Abstract-Datasets_and_Benchmarks_Track.html) · [Data](README.md#sm3-data) | Separate labels unverified | **Medical and non-medical** | Synthetic Synthea records with the same questions in four query languages. The 59 development refusal rows contain 32 distinct texts. |
| [SM3-NAQ](https://doi.org/10.1016/j.artmed.2026.103595) · [Data](README.md#sm3-naq) | **199 of 400 additions** | **432 cases** including 32 from SM3 | The SQL study scores refusals for ambiguous and unsupported requests. It scores answer correctness on 170 separate questions. |
| [EHRSQL](https://arxiv.org/abs/2301.07695) · [Data](README.md#ehrsql-data) | Separate ambiguity-resolution task not verified | **Included** | MIMIC-III and eICU; hospital questions, temporal reasoning, SQL generation and held-out unanswerable questions. |
| [EHRSQL 2024](https://aclanthology.org/2024.clinicalnlp-1.62/) · [Data](README.md#ehrsql-2024-data) | Separate ambiguity-resolution task not verified | **Included** | MIMIC-IV demo; reliable SQL answering with an abstention option and penalties for incorrect answers. |
| [Text-to-OMOP](https://aclanthology.org/2026.clinicalnlp-1.40/) · [Data](README.md#text-to-omop-data) | Concept ambiguity outside evaluated pipeline | **Included** | Synthetic OMOP CDM v5.4; concept-normalized questions, SQL-or-abstain contract and penalty-based reliability. |

Use the [healthcare route in the benchmark matrix](../docs/benchmark-matrix.md#healthcare-benchmarks) to compare protocols and access conditions. These static tasks do not establish clinical readiness or measure live clarification.
