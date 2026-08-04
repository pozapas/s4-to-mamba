# Dynamic and cross-modal settings

This section exists because the survey makes a specific claim about these settings and
that claim needs to be checkable. The architectural argument for applying a state-space
model to a dynamic graph is strong: a dynamic graph is a sequence of structural
observations, and a recurrent state of fixed width is exactly a summary that is updated
as observations arrive. The empirical record is narrower than the argument. This page
separates what has been evaluated from what has not.

The distinction matters because the two are routinely conflated. A model that does well
at dynamic link prediction has not thereby been shown to reason over a temporal knowledge
graph, and the survey's rank-bound argument predicts that it will not transfer without
help.

---

## 1. Where state-space models have been evaluated

### Continuous-time dynamic graphs, dynamic link prediction

`DyGMamba` (Ding, Li, He, Norelli, Wu, Tresp, Bronstein and Ma, TMLR) is the most direct
test in this group. It composes a node-level state-space layer over the sequence of a
node's historical interactions with a time-level state-space layer that selects which
temporal patterns matter, rather than weighting all history equally.

| | |
|---|---|
| Task | Dynamic link prediction, transductive and inductive |
| Negative sampling | Random, historical, inductive |
| Datasets | Wikipedia, Reddit, MOOC, LastFM, Enron, UCI, Social Evolution, plus three synthetic sets (S1, S2, S3) built to probe temporal pattern modeling |
| Baselines | JODIE, DyRep, TGAT, TGN, CAWN, EdgeBank, TCL, GraphMixer, DyGFormer, CTAN |
| Claim | Competitive or better accuracy at a lower computational budget for the same temporal horizon |

Dataset sources: the seven real datasets are the standard continuous-time dynamic graph
collection used by the DyGLib evaluation suite. The synthetic sets are released with the
model.

### Static and long-range graphs with an imposed order

`Graph-Mamba` (Wang and Wang) substitutes a selective state-space block for the attention
module inside the GraphGPS framework, adding node prioritization and permutation-based
sparsification so that the scan order is not arbitrary. Evaluated on long-range graph
benchmarks against graph-Transformer baselines. Reported reductions in GPU memory of up
to 74 percent relative to the attention module it replaces, on the datasets its authors
evaluate.

**What this group establishes.** That a fixed-width recurrent state is a workable and
efficient summary of a node's interaction history, for a task whose answer depends on
that summary.

---

## 2. Where they have not been evaluated

### Temporal and spatio-temporal knowledge graph reasoning

No state-space model in the survey's corpus reports results on the standard temporal
knowledge graph benchmarks. The benchmarks are listed here so that the gap is concrete
and so that anyone closing it has the targets in one place.

| Benchmark | Type | Typical task |
|---|---|---|
| ICEWS14, ICEWS05-15, ICEWS18 | Event-based temporal KG | Extrapolation and interpolation link prediction over timestamped political events |
| GDELT | Event-based temporal KG, very large | Same, at higher edge volume and finer time granularity |
| YAGO11k | Interval-based temporal KG | Fact validity over time intervals rather than instants |
| Wikidata12k | Interval-based temporal KG | Same |

**Why the survey expects this to be hard.** A temporal knowledge graph query asks for a
specific typed fact at a specific time. That is a retrieval operation, and the
semiseparable characterization in the survey's Section 4.3 bounds what a fixed-width
state can carry forward from any earlier position. The prediction is that a pure
state-space model will be capacity-limited here in a way it is not on link prediction,
and that a hybrid with a small attention fraction is the first thing to try. This is a
prediction, not a finding.

### Structural evolution

Community detection in dynamic graphs, where the partition itself changes over time, is
not addressed by any state-space method in the corpus. The distinction from link
prediction is that the model must represent the change in structure rather than
re-derive the structure at each step.

### Cross-modal interaction under temporal change

Multimodal work with state-space backbones evaluates on aggregate task metrics and does
not separate the two cases the survey distinguishes: fusion as summarizing two streams
into a joint context, which a fixed-width state should handle, and fusion as locating
correspondences between them, which is retrieval and which the rank bound limits.

---

## 3. Problem-defining work

These papers establish the settings above. None of them uses a state-space model; they
are the problem statement, not evidence about state-space methods.

| Work | Setting |
|---|---|
| A Novel Representation Learning for Dynamic Graphs Based on Graph Convolutional Networks | Representation learning where graph structure evolves over time |
| Multi-scale Graph Contrastive Learning for Community Detection in Dynamic Graphs | Community structure resolved at multiple scales as it evolves |
| A Survey of Multimodal Fake News Detection: A Cross-modal Interaction Perspective | Cross-modal interaction as the carrier of signal, under temporal change |

---

## Contributing

An addition to section 1 needs a citation, the datasets, the baselines and the reported
figure with its measurement conditions. An addition to section 2 needs only the benchmark
and a note on why it is not yet covered. Moving an entry from section 2 to section 1
requires a published evaluation, not a preprint claim, and the entry should record whether
the figure comes from the originating authors or from a third party.
