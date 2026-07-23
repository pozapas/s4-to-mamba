# Taxonomy and membership rule

Published taxonomies of this area frequently place models together that work on
different principles, which makes the defining property of the family impossible to
recover from the taxonomy itself. This page states the rule used here.

---

## The rule

A model belongs to the **state-space families** if it implements a structured
state-space recurrence with a learned state transition, that is, if there is a
hidden state carried across positions and updated by a matrix whose structure is
part of the model design.

A model that reaches subquadratic sequence mixing by other means is **adjacent**.
It may be an excellent model, it may compete on the same benchmarks, and it is
included here for context, but it is not a state-space descendant and calling it
one obscures what the family actually is.

Applying the rule produces some outcomes worth stating explicitly:

- **The linear recurrent unit is adjacent.** It has a linear recurrence and a
  diagonal parameterisation, but no continuous-time or state-space derivation. It
  is the clearest available diagnostic of how much of the advantage comes from
  linearity alone, which is why it belongs here rather than being omitted.
- **HGRN is adjacent.** Its authors describe it as a gated linear RNN. Its decay
  behaviour is imposed by an explicit architectural constraint, a forget-gate lower
  bound that rises with depth, rather than arising from the parameterisation of a
  state matrix.
- **RWKV, Hyena, Mega and Toeplitz networks are adjacent.** Linear attention
  recast as a recurrence, implicit long convolutions, moving-average positional
  bias and relative-position Toeplitz mixing are four different mechanisms, and
  none is a state-space recurrence.
- **Hybrids are their own category**, not a subcategory of either parent.

## The families

### 1. Foundations

Continuous-time state-space theory, the memory-projection results supplying the
initialisation, and the layer that first unified the recurrent, convolutional and
continuous-time views. HiPPO, LSSL.

### 2. S4 family: linear time-invariant

The same operator is applied at every position regardless of content. This is what
permits the convolutional view, and it is also the family's ceiling: a fixed filter
cannot condition on what it is filtering.

S4, DSS, S4D, S5, S4ND, Liquid-S4, H3.

Internal trajectory: S4 makes the operator computable, DSS shows the low-rank
correction is dispensable, S4D explains why, S5 replaces the FFT with a scan.

### 3. Selective state-space models

The sequence-mixing parameters become functions of the input. This closes much of
the content-based reasoning gap and destroys time invariance, so the convolutional
view is no longer available and training must use a scan.

Mamba, Mamba-2.

Mamba-2 restricts the state transition to a scalar times the identity, which is a
deliberate loss of expressivity that exposes the semiseparable structure and makes
a matrix-multiplication algorithm available.

### 4. Hybrids

A small fraction of attention layers inside a state-space backbone. Sorted by *how*
the two are combined, which is the informative axis:

| Pattern | Models |
|---|---|
| Interleaved in depth | Jamba, Jamba-1.5 |
| One shared block reapplied | Zamba |
| Sequential stacking with local attention | Samba |
| Parallel heads inside one layer | Hymba |
| Gated linear recurrence with local attention | Griffin, RecurrentGemma |
| Obtained by distillation | MOHAWK |

### 5. Adjacent subquadratic models

RWKV, Hyena, Mega, TNN, GSS, LRU, HGRN, HGRN2.

### 6. Domain adaptations

Routed by modality rather than by architecture, since the architectural content is
usually a scan-order choice or a backbone substitution.

---

## Why the lineage rather than a flat catalogue

Each family answers a difficulty in the family before it, and the sequence is
legible:

1. HiPPO supplies a principled initialisation.
2. S4 makes the resulting operator computable, via the FFT convolution.
3. DSS and S4D show most of that machinery is unnecessary once the state matrix is
   diagonal.
4. S5 recovers parallelism through an associative scan rather than a convolution.
5. Selectivity buys content-dependence, at the cost of time invariance and
   therefore of the convolutional view.
6. Structured state-space duality recovers the hardware efficiency that
   selectivity had cost, by restricting the state transition until the sequence
   transformation matrix becomes tractable as a product of dense blocks.

Read this way, the field has a direction. Read as a catalogue, it does not.
