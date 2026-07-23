---
name: Add a paper
about: Suggest a work to include in the index
title: "[add] "
labels: addition
---

**Paper**

Title:
Authors (as printed on the source you checked):
Venue and year:
DOI or arXiv identifier:

**Source you verified against**

Paste the URL of the publisher page, arXiv record, Crossref deposit, ACL
Anthology entry, PMLR page, OpenReview record or proceedings listing you actually
opened, and say which fields it confirmed.

If the work was previously a preprint and has since been published, please give
both.

**Where it belongs**

Which section, and why. If it is a model, note whether it implements a structured
state-space recurrence with a learned state transition, since that is what
separates the state-space families from the adjacent models. See
`docs/taxonomy.md`.

**Reported figures, if any**

If the paper reports a speedup, throughput or memory figure you would like added,
give it with its conditions: what it was compared against, the device, the batch
size if stated, whether it is a kernel or end-to-end measurement, and whether it
concerns training or inference. Figures without conditions cannot be added.
