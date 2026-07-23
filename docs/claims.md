# Reported figures, with the conditions they were measured under

Efficiency claims in this literature are joint properties of a model, an
implementation and a device. Detached from any of the three they become false, and
they are detached often. This page records the figures that circulate most widely,
each with the configuration its source actually reports.

Every entry was checked against the primary paper, not against a citing work.
Where a source does not report a quantity, that is stated rather than filled in
from elsewhere.

---

## S4

**"60 times faster"** — This is *autoregressive generation throughput* against a
vanilla Transformer baseline. It is not a latency measurement and not a training
measurement.

| Setting | Value |
|---|---|
| WikiText-103 | 48K tokens/s against 0.8K tokens/s, at 249M and 247M parameters |
| CIFAR-10 density estimation | 20.84 images/s against 0.32 images/s, a ratio of 65.1 |
| Device | single A100 |
| Batch size | raised to fill memory; CIFAR-10 generation capped at 16 GB for comparability |
| Baselines | cached self-attention for CIFAR-10; a 247M Adaptive-Inputs-style Transformer for WikiText-103 |

**"30 times faster, 400 times less memory"** — against LSSL, and this one *is*
training. A single forward and backward pass of a *single layer* on one A100 at
hidden dimension 512. At dimension 128 the ratios are 1.9 and 42.0; at 512 they are
29.6 and 392.

**Efficiency against Transformers on the LRA protocol** — one A100, batch size 32,
4-layer models of roughly 600K parameters, S4 state size 256. At length 1024, S4 is
1.58 times the speed at 0.43 times the memory. At length 4096, 5.19 times the speed
at 0.091 times the memory.

**There is no percentage latency claim anywhere in the S4 paper.** A figure of the
form "reduces inference latency by 60 percent" has no basis in this source, and
appears to be a mis-transcription of the 60-times throughput ratio.

## Mamba

**"5 times higher inference throughput"** — the abstract says 5, the body says 4 to
5.

| Setting | Value |
|---|---|
| Models | Mamba-1.4B against Transformer-1.3B, and an untrained Mamba-6.9B against Transformer-6.7B |
| Prompt / generation | 2048 prompt tokens, 128 generated |
| Batch sizes swept | 1, 2, 4, 8, 16, 32, 64, 128 |
| Device | A100 80GB PCIe |
| Where the ratio is realised | at the *large* batch sizes, not at batch size 1 |

Note that the paper separately observes that an untrained Mamba-6.9B would have
higher throughput than a Transformer-1.3B. That is a parameter ratio of about 5,
not a speed factor of 5. The two "5 times" statements are different claims.

**"20 to 40 times faster scan"** — this compares Mamba's fused kernel against a
*standard scan written in PyTorch*, not against a Transformer. A100 80GB PCIe,
batch size 1, model dimension 1024, state size 16, bfloat16, sequence lengths from
512 to about 500K. It excludes the surrounding convolution and projection work.

**Memory** — for 125M models at sequence length 2048 on one A100 80GB, Mamba is
comparable to a FlashAttention-2 Transformer, not better. At batch 32 the figures
are 34.5 GB for the Transformer and 38.2 GB for Mamba.

## Mamba-2

**"2 to 8 times faster"** — the most frequently misquoted figure in this area.

| Setting | Value |
|---|---|
| What is compared | a dedicated SSD kernel against Mamba's fused selective scan |
| Scope | **core layer only**, a kernel microbenchmark, not end to end |
| Device | single A100 80GB PCIe |
| State size | 64 |
| Sequence lengths | swept from 512 to 512K; the 2-to-8 range is the spread across that sweep |
| Batch size | **not reported by the paper** |

Do not merge this with the separate comparison against FlashAttention-2 in the same
figure, which crosses over at length 2K and reaches 6 times at 16K. That is SSD
against attention, a different comparison.

The paper also gives the counter-case: at sequence lengths around 2K a complete
Mamba-2 model can still train more slowly than a parameter-matched Transformer,
because half the Transformer's layers are perceptrons, which suit matrix units
almost perfectly.

**Architecture figures.** Mamba-1 releases use state size 16. Mamba-2 raises it by
roughly eightfold or more; 64, 128 and 256 all appear across its experiments and
the paper names no single default. Head dimension is described as "typically 64 or
128", again with no stated default; the ablations use 64.

**Language modelling.** At 2.7B parameters on 300B tokens of the Pile, Pile
validation perplexity 6.09 against 6.22 for Mamba-2.8B and 6.73 for Pythia-2.8B.
The hybrid with 6 attention layers of 64 reaches 5.95.

## Jamba

**"3 times the throughput of Mixtral"** — belongs to **Jamba**, not Jamba-1.5.
Single A100 80GB, int8, 8K context, 512 output tokens. Architecture is 7 Mamba
layers per attention layer in blocks of 8, mixture-of-experts every second layer
with 16 experts and top-2 routing, 12B active of 52B total, 256K context.

**Jamba-1.5** reports a *latency curve* on 8 A100 80GB at batch 1 with 512 output
tokens, and no bare throughput multiplier. Its headline figure is the cache: 9 GB
at 256K context in 16-bit for Jamba-1.5-Large and 4 GB for Mini, against 80 GB for
a 70B-parameter Transformer.

## Samba

3.73 times the prompt-processing throughput of Llama-3 at 1.6B scale, on a 128K
prompt, single A100, bfloat16. The model is 3.8B parameters trained on 3.2T tokens
at a 4K context window, extrapolating to 256K. Sliding-window attention uses a
window of 2048.

## Hymba

11.67 times cache reduction and 3.49 times throughput against Llama-3.2-3B, at an
8K sequence length, batch size 128, on an A100 with a 16-bit cache.

## Hyena

**"100 times faster than attention"** — this is an order-2 Hyena *operator*
compared against attention and FlashAttention *layers*, at batch size 64. It is a
layer benchmark, not end to end, and the paper does not state the GPU used. The
crossover against FlashAttention occurs between lengths 4096 and 8196, not at 64K.

## GSS

Roughly 2 to 3 times faster training than DSS at comparable accuracy, and zero-shot
generalisation to sequences of up to 65K tokens. Both are the originating authors'
own figures from their own language-modelling setting, with no independent
replication located.

---

## How to read any figure in this area

Three questions settle most of them.

1. **Training or inference?** These are different algorithms applied to the same
   weights. A convolutional training benchmark says nothing about decoding.
2. **Layer or model?** Most of the large multipliers are kernel microbenchmarks.
   A model contains other layers, and they do not speed up.
3. **Against what, on what?** A speedup against an unoptimised reference
   implementation and a speedup against a tuned Transformer are not comparable
   quantities, and both depend on the device.

The figures that survive all three questions in this literature are the cache
reductions, because they follow from the architecture rather than from a kernel.
