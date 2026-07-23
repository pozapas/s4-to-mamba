# Contributing

Additions and corrections are welcome. There is one firm requirement, and it is the
reason this index exists rather than being another list of links.

## Metadata must be verified

Every entry must have been checked against a **primary source**: the publisher
page, the arXiv record, a Crossref deposit, the ACL Anthology, PMLR, the OpenReview
record, or the proceedings listing. Not against a citing paper, and not from
memory.

When you open a pull request, say in the description which page you checked and
what it confirmed. If a field cannot be confirmed, leave it out rather than
guessing.

Two failure modes are common enough in this area to call out:

- **A preprint that has since been published.** Several works in this index sat as
  arXiv preprints for a year or more before appearing at a conference, and the
  arXiv journal-reference field is often never updated. Check DBLP and OpenReview
  as well.
- **Author lists that change between preprint and camera-ready.** Names are added,
  removed and reordered. Use the published byline.

## Performance figures must carry their conditions

Do not add a speedup, throughput or memory figure without the configuration it was
measured under. At minimum:

- what it was compared against,
- the device,
- the batch size, if the source states one,
- whether it is a kernel or layer benchmark or an end-to-end result,
- whether it concerns training or inference.

If the source does not report one of these, write that it is not reported. Do not
fill it in from another paper.

A figure without its conditions will be asked for changes.

## Adding a paper

1. Add the entry to the right section of `README.md`, following the existing table
   format for that section.
2. Add the verified BibTeX to `data/papers.bib`.
3. If the work reports a headline efficiency figure, add it to `docs/claims.md`
   with its conditions.
4. If it reports benchmark results, check `docs/benchmarks.md` for the relevant
   caveats and add the row with its averaging convention.

## Placement

If you are adding a model, check `docs/taxonomy.md` first. The membership rule is
narrow on purpose: a model belongs to the state-space families only if it
implements a structured state-space recurrence with a learned state transition.
Models that reach subquadratic sequence mixing by other means go under adjacent
models. This is not a judgement about quality, only about mechanism.

## Corrections

Corrections are as valuable as additions, and misattributed results are the most
valuable of all. If you find a number in this index that does not match its source,
open an issue with the page or table you checked and it will be fixed.

## Scope

This index covers structured state-space sequence models and the immediately
adjacent subquadratic architectures. It does not aim to cover every application
paper that uses one; for exhaustive coverage of a single domain, the domain-specific
surveys listed in the README remain the better reference.
