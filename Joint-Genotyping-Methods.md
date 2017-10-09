[TOC]: #

# Table of Contents
- [Breakpoint-resolved structural variant calls](#breakpoint-resolved-structural-variant-calls)
    - [paragraph](#paragraph)
        - [Breakpoint graph alignment](#breakpoint-graph-alignment)
        - [SV joint genotyping](#sv-joint-genotyping)
- [Breakpoint-resolved calls](#breakpoint-resolved-calls)
    - [paragraph](#paragraph)
    - [grmpy](#grmpy)

- [Breakpoint-resolved structural variant calls](#breakpoint-resolved-structural-variant-calls)
    - [paragraph](#paragraph)


## Breakpoint-resolved structural variant calls

All breakpoint-resolved calls released in Polaris have been jointly called on
the using our SV breakpoint graph aligner and joint genotyping suite,
[`paragraph`][1.1].

### `paragraph`

#### Breakpoint graph alignment

`paragraph` realigns reads to graph models of breakpoint-resolved structural
variants or other complex genomic variants. Variants can be specified either in
a JSON or &mdash; through a helper script &mdash; a VCF file. Specifications for
the variant model JSON format are described [here][1.1.1].

`paragraph` outputs a JSON , which provides the coverage for each node, edge, and
path in the variant graph, and optionally provides all the alignments that were
realigned to the graph with additional, graph-specific, alignment information.

#### SV joint genotyping

`paragraph` output JSONs are then used to derive a population-based model to
call genotypes at a particular locus. Currently, a Poisson mixture model
expectation maximization approach is used to make calls. Its output is a CSV
file of genotypes for each sample at each breakpoint or variant in the variant
model.


[1.1]: link/to/paragraph
[1.1.1]: link/to/input_json_specification