# Benchmarks: what the numbers mean and where they came from

Read this before quoting a Long Range Arena result. The rows that circulate in
comparison tables were produced by different groups under different protocols, and
at least one very widely quoted number is attributed to the wrong paper.

---

## The misattribution

An LRA average of **86.09** is routinely printed next to a citation to the 2021 S4
paper. It is not an S4 result.

The S4 paper's own appendix states that the table in question was updated with
results taken from the S4D paper and the *How to Train Your HiPPO* follow-up. The
S4 authors' own experiment gives an average of **80.48** with Path-X at **88.10**.

The consequence is not cosmetic. A table that reports 86.09 for S4 and then lists
S4D beneath it has credited S4D's own improvement to S4 and then ranked S4D as the
weaker model. If you are building a comparison table, use 80.48 for S4 and
attribute 86.09 to S4D.

## Three averaging conventions, one column name

| Convention | Definition | Transformer baseline under it |
|---|---|---|
| 5-task | the benchmark authors' own mean, **excluding Path-X** | 54.39 |
| 6-task, failure = 50 | used by S4, S4D and S5; a Path-X failure scores at chance | 53.66 |
| 6-task, failure = 0 | used by DSS for its own rows | varies |

The DSS paper uses the third convention for its own results while reprinting the
copied 53.66 Transformer row, so two conventions coexist inside one table. Averages
taken from different papers are therefore not comparable without conversion, and
often not convertible at all, since the per-task failures are not always reported.

## Protocol drift beneath identical-looking rows

- **Directionality.** DSS states that its state-space rows are unidirectional while
  competing rows may be bidirectional. S4D and S5 use bidirectional models.
- **Sequence lengths.** Papers print different lengths for nominally identical
  tasks: ListOps at 2000 in one and 2,048 in another, Text at 2048 in one and 4,096
  in another.
- **The Text baseline** in the original benchmark is a best-of-four selection over
  input lengths.
- **Scale.** No paper in this group reports parameter counts for its LRA models.
  Equal scale is asserted, never demonstrated.

## Rows that can be used

These are results reported by the models' own authors.

| Model | ListOps | Text | Retrieval | Image | Pathfinder | Path-X | Avg | Convention |
|---|---|---|---|---|---|---|---|---|
| Transformer | 36.37 | 64.27 | 57.46 | 42.44 | 71.40 | fail | 54.39 | 5-task |
| S4 | 58.35 | 76.02 | 87.09 | 87.26 | 86.05 | 88.10 | 80.48 | 6-task, 50 |
| S4 (updated) | 59.60 | 86.82 | 90.90 | 88.65 | 94.20 | 96.35 | 86.09 | 6-task, 50 — **originates in S4D, not S4** |
| S4D-LegS | — | — | — | — | — | — | 84.89 | 6-task, 50 |
| S4D-Inv | — | — | — | — | — | — | 85.50 | 6-task, 50 |
| S4D-Lin | — | — | — | — | — | — | 78.39 | 6-task, 50 |
| DSS-softmax | — | — | — | — | — | — | 81.88 | 6-task, 0 |
| DSS-exp | — | — | — | — | — | — | 81.18 | 6-task, 0 |
| S5 | — | — | — | — | — | — | 87.46 | 6-task, 50 |
| S5-Inv | — | — | — | — | — | — | 86.08 | 6-task, 50 |
| S5-Lin | — | — | — | — | — | — | 80.90 | 6-task, 50 |

## Mamba and Mamba-2 have no LRA rows

An exhaustive text search of both papers returns no results for ListOps or
Pathfinder. Any table that appears to place Mamba on the LRA leaderboard has
imported the number from somewhere the authors did not put it.

This absence is informative in itself. The field's flagship long-range benchmark
was quietly dropped by the models that went on to succeed at long-context language
modelling.

## Is LRA saturated?

No paper in this set says so. The inference is nonetheless reasonable, and rests on
three facts rather than on any author's statement: several architectures now cluster
in the mid-eighties while the Transformer baseline fails one task outright, the
remaining gaps are within the range that protocol differences alone can produce, and
the later models abandoned the benchmark rather than competing on it.

## Language modelling

Perplexity is the more discriminating axis now, but the setups differ so much that
cross-paper comparison is rarely legitimate.

| Model | Result | Setup |
|---|---|---|
| S4 | WikiText-103 test 20.95 at 249M | against a 247M Transformer at 20.51 |
| Mamba | Pile val 10.56 down to 6.22 across 130M to 2.8B | 300B tokens, context 2048 |
| Mamba-2 | Pile val 7.26 / 6.66 / 6.09 at 780M / 1.3B / 2.7B | 300B tokens |
| Mamba-2 hybrid | Pile val 5.95 at 2.7B | 58 SSD layers plus 6 attention layers |

S4D, DSS and S5 report no perplexity of any kind.
