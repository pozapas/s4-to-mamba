# s4-to-mamba

A curated index of structured state-space sequence models, organized by the
developmental lineage that runs from HiPPO and S4 through the diagonal and
simplified variants to the selective models Mamba and Mamba-2, and on to
state-space and attention hybrids.

This repository accompanies the survey *Advancing Intelligent Sequence Modeling:
Evolution, Trade-offs, and Applications of State-Space Architectures from S4 to
Mamba*. It exists because a reference list in a PDF goes stale the day it is
typeset, and because the numbers that circulate in this area frequently lose the
conditions under which they were measured.

Four things here are not in the usual list-of-papers repository:

- **Every entry is grouped by family under a stated membership rule**, so that
  models which reach subquadratic sequence mixing by other means are not silently
  presented as state-space descendants. See [`docs/taxonomy.md`](docs/taxonomy.md).
- **Every reported speed or efficiency figure is recorded with its measurement
  configuration**: the baseline, the device, the batch size where the source gives
  one, and whether it is a kernel benchmark or an end-to-end result. See
  [`docs/claims.md`](docs/claims.md).
- **Benchmark results carry their provenance**, including which averaging
  convention each source used and which widely quoted numbers are misattributed.
  See [`docs/benchmarks.md`](docs/benchmarks.md).
- **Dynamic and cross-modal settings are separated into evaluated and not yet
  evaluated**, so that the gap between the architectural argument and the
  empirical record is explicit rather than implied. See
  [`docs/dynamic-graphs.md`](docs/dynamic-graphs.md).

Bibliographic metadata for every entry was checked against a publisher page, an
arXiv record, a Crossref deposit or a proceedings listing, not against a citing
paper. Where a preprint has since been published, the published version is given.
The verified BibTeX is in [`data/papers.bib`](data/papers.bib).

---

## Contents

- [Foundations](#foundations)
- [The S4 family](#the-s4-family)
- [Selective state-space models](#selective-state-space-models)
- [Hybrids](#hybrids)
- [Adjacent subquadratic models](#adjacent-subquadratic-models)
- [Domain adaptations](#domain-adaptations)
- [Surveys](#surveys)
- [Benchmarks and evaluation](#benchmarks-and-evaluation)
- [Reading order](#reading-order)

---

## Foundations

Continuous-time state-space theory, the memory-projection results that supply the
initialization, and the layer that first unified the three views.

| Work | Venue | Why it matters |
|---|---|---|
| [HiPPO: Recurrent Memory with Optimal Polynomial Projections](https://arxiv.org/abs/2008.07669) | NeurIPS 2020 | Derives the state matrix as an optimal online projection of the input history onto an orthogonal polynomial basis. This is where the initialization comes from. |
| [Combining Recurrent, Convolutional, and Continuous-time Models with Linear State Space Layers](https://arxiv.org/abs/2110.13985) | NeurIPS 2021 | Shows the recurrent, convolutional and continuous-time views are the same layer. Computationally impractical, which is the problem S4 was written to solve. |
| [How to Train Your HiPPO](https://arxiv.org/abs/2206.12037) | ICLR 2023 | Generalizes the basis projections and explains the initializations that the diagonal models inherit. |

## The S4 family

Linear time-invariant structured state spaces. Sequence mixing does not depend on
content, which is what permits the convolutional view and what ultimately limits
these models.

| Work | Venue | Contribution |
|---|---|---|
| [Efficiently Modeling Long Sequences with Structured State Spaces](https://arxiv.org/abs/2111.00396) | ICLR 2022 | S4. Diagonal-plus-low-rank state matrix evaluated as a global convolution by FFT. First model to exceed chance on LRA Path-X at length 16,384. |
| [Diagonal State Spaces are as Effective as Structured State Spaces](https://arxiv.org/abs/2203.14343) | NeurIPS 2022 | DSS. Drops the low-rank correction entirely and loses little. |
| [On the Parameterization and Initialization of Diagonal State Space Models](https://arxiv.org/abs/2206.11893) | NeurIPS 2022 | S4D. Explains why diagonal works by deriving diagonal initializations from the HiPPO analysis. Diagonal becomes the default after this. |
| [Simplified State Space Layers for Sequence Modeling](https://arxiv.org/abs/2208.04933) | ICLR 2023 | S5. Replaces the bank of single-input single-output systems with one multi-input multi-output state, and the FFT convolution with an associative parallel scan. |
| [S4ND: Modeling Images and Videos as Multidimensional Signals](https://arxiv.org/abs/2210.06583) | NeurIPS 2022 | Extends the kernel to multiple spatial dimensions rather than serializing the input. |
| [Liquid Structural State-Space Models](https://arxiv.org/abs/2209.12951) | ICLR 2023 | Adds an input-dependent correction to the state transition, an early step toward selectivity. |
| [Hungry Hungry Hippos](https://arxiv.org/abs/2212.14052) | ICLR 2023 | H3. Stacked state-space layers with multiplicative interaction, plus a fused convolution kernel. |
| [StableSSM](https://arxiv.org/abs/2311.14495) | ICML 2024 | Stable reparameterization of the state transition, and the curse of memory. |

## Selective state-space models

The state transition, input and output projections become functions of the input.
This closes much of the content-based reasoning gap and costs the convolutional
view.

| Work | Venue | Contribution |
|---|---|---|
| [Mamba: Linear-Time Sequence Modeling with Selective State Spaces](https://arxiv.org/abs/2312.00752) | COLM 2024 | S6. Input-dependent parameterization with a hardware-aware fused selective scan. Note: rejected at ICLR 2024, accepted at COLM 2024; do not cite it as an ICLR paper. |
| [Transformers are SSMs: Structured State Space Duality](https://arxiv.org/abs/2405.21060) | ICML 2024, PMLR 235:10041–10071 | Mamba-2 and SSD. The state-space transformation matrix is semiseparable; the recurrent and attention-like forms are two orderings of the same contraction. Authors are Dao and Gu, alphabetical. |
| [Theoretical Foundations of Deep Selective State-Space Models](https://arxiv.org/abs/2402.19047) | NeurIPS 2024 | What selective models can represent. |
| [The Hidden Attention of Mamba Models](https://arxiv.org/abs/2403.01590) | ACL 2025 | Recovers attention-like maps from Mamba, useful for interpretability. |

## Hybrids

A small fraction of attention layers inside a state-space backbone. The designs
differ in *how* the two are combined, which is the axis worth comparing them on.

| Work | Venue | How it hybridises |
|---|---|---|
| [Jamba](https://arxiv.org/abs/2403.19887) | ICLR 2025 | Interleaves in depth: 7 Mamba layers per attention layer, in blocks of 8, plus mixture-of-experts every second layer. |
| [Jamba-1.5](https://arxiv.org/abs/2408.12570) | preprint | Same recipe at scale. Reports a 9 GB key-value cache at 256K context in 16-bit. |
| [Zamba](https://arxiv.org/abs/2405.16712) | preprint | A single weight-shared attention and perceptron block, reapplied roughly every six Mamba blocks. |
| [Samba](https://arxiv.org/abs/2406.07522) | ICLR 2025 | Sequential stacking of Mamba, sliding-window attention and a perceptron. Trained at 4K, extrapolates to 256K. |
| [Hymba](https://arxiv.org/abs/2411.13676) | ICLR 2025 | Parallel heads: attention and state-space heads run side by side inside one layer and are fused. |
| [Griffin](https://arxiv.org/abs/2402.19427) | preprint | Gated linear recurrence interleaved with local attention, two recurrent blocks per attention block. |
| [RecurrentGemma](https://arxiv.org/abs/2404.07839) | preprint | The released model built on the Griffin recipe. |
| [MOHAWK: Transformers to SSMs](https://arxiv.org/abs/2408.10189) | NeurIPS 2024 | Obtains a hybrid by distillation rather than pretraining, in three alignment stages. |

## Adjacent subquadratic models

Included for context. These reach subquadratic sequence mixing without a
structured state-space recurrence, and are **not** state-space descendants. The
distinction is kept explicit because several published taxonomies blur it.

| Work | Venue | Mechanism |
|---|---|---|
| [RWKV: Reinventing RNNs for the Transformer Era](https://arxiv.org/abs/2305.13048) | Findings of EMNLP 2023 | Linear attention recast as a recurrence with learned exponential decay. |
| [Hyena Hierarchy](https://arxiv.org/abs/2302.10866) | ICML 2023 | Implicitly parameterized long convolutions with elementwise gating. |
| [Mega: Moving Average Equipped Gated Attention](https://arxiv.org/abs/2209.10655) | ICLR 2023 | Single-head gated attention with an exponential moving average positional bias. |
| [Toeplitz Neural Network](https://arxiv.org/abs/2305.04749) | ICLR 2023 | Token mixing by Toeplitz matrices built from relative position alone. |
| [Long Range Language Modeling via Gated State Spaces](https://arxiv.org/abs/2206.13947) | ICLR 2023 | GSS. Gating over a diagonal state-space layer. |
| [Resurrecting Recurrent Neural Networks for Long Sequences](https://arxiv.org/abs/2303.06349) | ICML 2023 | The linear recurrent unit. Shows how much of the advantage comes from linearity rather than from the state-space derivation. |
| [Hierarchically Gated Recurrent Neural Network](https://arxiv.org/abs/2311.04823) | NeurIPS 2023 | HGRN. A forget gate with a learnable lower bound that increases with depth. Its authors describe it as a gated linear RNN, not a state-space model. |
| [HGRN2](https://arxiv.org/abs/2404.07904) | COLM 2024 | Adds state expansion to HGRN. |

## Domain adaptations

Grouped by what property of the architecture the adaptation actually uses.

**Vision and point clouds**
- [Point Cloud Mamba](https://doi.org/10.1609/aaai.v39i10.33098), AAAI 2025
- [DGMamba: Domain Generalization via Generalized State Space Model](https://doi.org/10.1145/3664647.3681247), ACM MM 2024

**Medical imaging**
- [U-Mamba](https://arxiv.org/abs/2401.04722), preprint
- [FusionMamba](https://doi.org/10.1007/s44267-024-00072-9), *Visual Intelligence* 2(1):37, 2024

**Anomaly detection**
- [MambaAD](https://arxiv.org/abs/2404.06564), NeurIPS 2024

**Time series**
- [MambaTS](https://arxiv.org/abs/2405.16440), preprint

**Speech**
- [Exploring the Capability of Mamba in Speech Applications](https://doi.org/10.21437/Interspeech.2024-994), Interspeech 2024

**Graphs and dynamic graphs**
- [Graph-Mamba](https://arxiv.org/abs/2402.00789), preprint
- [DyGMamba](https://arxiv.org/abs/2408.04713), TMLR 2025

**Multimodal**
- [Coupled Mamba](https://arxiv.org/abs/2405.18014), NeurIPS 2024
- [VL-Mamba](https://arxiv.org/abs/2403.13600), NeurIPS ENLSP Workshop 2024

**Reinforcement learning**
- [KalMamba](https://arxiv.org/abs/2406.15131), preprint

## Surveys

Existing reviews, with what each is actually organized around. If you need
exhaustive coverage of one application domain, the domain-specific surveys below
are the better reference.

| Survey | Scope | Organized by |
|---|---|---|
| [Mamba-360](https://doi.org/10.1016/j.engappai.2025.111279), *Eng. Appl. Artif. Intell.* 159:111279, 2025 | Multi-domain | Three model paradigms, then applications by domain |
| [A Survey of Mamba](https://doi.org/10.1145/3819582), ACM TIST | Cross-domain | Architecture advances, modality adaptation, applications |
| [A Comprehensive Survey on Mamba](https://doi.org/10.1109/MC.2025.3571322), *Computer* 58(8):64–76, 2025 | Architecture-centric | Architectural variants and open issues |
| [A Survey on Visual Mamba](https://arxiv.org/abs/2404.15956) | Vision | Backbones, then enhanced models, then task |
| [Visual Mamba: A Survey and New Outlooks](https://arxiv.org/abs/2404.18861) | Vision | Scanning strategy as the critical design axis |
| [Mamba Architectures for Medical Image Analysis](https://arxiv.org/abs/2410.02362) | Medical imaging | Architecture first, then scanning and datasets |
| [Computation-Efficient Era](https://arxiv.org/abs/2406.03430) | Medical imaging | Application, modality and target organ. The only one of these that states its search protocol. |
| [Vision Mamba in Remote Sensing](https://arxiv.org/abs/2505.00630) | Remote sensing | Five dimensions from foundations to open problems |
| [A Survey of RWKV](https://doi.org/10.1016/j.neucom.2025.130711), *Neurocomputing* 649:130711, 2025 | RWKV | Model generations and applications |

## Benchmarks and evaluation

- [Long Range Arena](https://arxiv.org/abs/2011.04006), ICLR 2021. The benchmark
  that defined the early evaluation of this family. Read
  [`docs/benchmarks.md`](docs/benchmarks.md) before quoting any LRA number: three
  incompatible averaging conventions circulate under one name, and the average
  most often attributed to S4 is not an S4 result.

## Reading order

If you are new to this area, the shortest path that leaves you able to read
current papers:

1. **HiPPO** for where the state matrix comes from.
2. **S4** for the model, and specifically for the convolutional view.
3. **S4D** for why the complicated part turned out to be unnecessary.
4. **S5** for the scan, which is how everything after this is computed.
5. **Mamba** for selectivity, and for what it costs.
6. **Mamba-2** for the duality, which is the result that connects this whole
   family to attention.
7. Any one hybrid, for what the two mechanisms buy together.

---

## Citing

If this index is useful in your work, please cite the accompanying survey. The
BibTeX entry will be added here once the paper appears.

## Contributing

Additions are welcome. Please read [`CONTRIBUTING.md`](CONTRIBUTING.md) first: the
one firm requirement is that entries carry verified metadata and that any
performance figure comes with the configuration it was measured under.

## License

Released under the MIT License. See [`LICENSE`](LICENSE).
