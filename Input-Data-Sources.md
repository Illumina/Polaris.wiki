[TOC]: #

# Table of Contents
- [Summary](#summary)
- [Structural and copy number variant inputs](#structural-and-copy-number-variant-inputs)
    - [Private SV / CNV inputs](#private-sv--cnv-inputs)
        - [PG-pop](#pg-pop)
        - [Pop-Manta](#pop-manta)
    - [Public SV / CNV inputs](#public-sv--cnv-inputs)
        - [PopIns Icelandic insertions](#popins-icelandic-insertions)
- [References](#references)
V inputs](#public-sv--cnv-inputs)
        - [PopIns Icelandic insertions](#popins-icelandic-insertions)
        - [Parliament insertions](#parliament-insertions)
- [References](#references)
- [References](#references)
ences)


## Summary

Input for variants characterized on Polaris cohorts can be derived from any
number of public or private datasets.

In the case of public datasets, Polaris provides additional validation to
increase confidence in calls that are either common or found in a characterized
pedigree. For private datasets, Polaris additionally provides a means of sharing
variants and supporting alignments that might have been difficult or impossible
to share otherwise. Additionally, candidates may be provided as input without
any prior evidence from an SV dataset, based on, for instance population genetic
signals or other, novel means, of variant detection.

## Structural and copy number variant inputs

### Private SV / CNV inputs

#### PG-pop

A set deletion and compound deletion / insertion calls that were initially
identified as pedigree-consistent in the Platinum Genomes from a variety of SV
callers. Reads from these regions were then extracted in a larger population and
reassembled using [SPAdes][2.1.1]<sup>[1](#Bankevich2012)</sup>. Any SVs that
produced a single unique breakpoint contig within the cohort were taken as input
candidates.

#### Pop-Manta

Population calls identified by [Manta][2.1.2]<sup>[2](#Chen2016)</sup> that were
re-identified in a Polaris panel.

### Public SV / CNV inputs

#### PopIns Icelandic insertions

Insertions described in Kehr, et al<sup> [5](#Kehr2017)</sup> identified in a
population of Icelandic individuals using
[PopIns][2.2.1]<sup>[4](#Kehr2016)</sup>. Candidates were limited to those that
could be converted to a graph input and contained flanking sequence matching the
reference.


#### Parliament insertions

Insertions described in English, et al<sup>[3](#English2015)</sup> identified
using Parliament and incorporating data types and SV calling methods to call SVs
in a single subject.

## References

1. <a name="Bankevich2012"></a> Bankevich, et al (2012) SPAdes: a new genome
   assembly algorithm and its applications to single-cell sequencing. *J Comput
   Biol.* 19(5):455-77. [doi:10.1089/cmb.2012.0021][3.2]
2. <a name="Chen2016"></a>Chen, et al (2016) Manta: rapid detection of
   structural variants and indels for germline and cancer sequencing
   applications. *Bioinformatics* 32(8):1220-1222.
   [doi:10.1093/bioinformatics/btv710][3.1]
3. <a name="English2015"></a>English, et al (2015) Assessing structural
   variation in a personal genome-towards a human reference diploid genome. *BMC
   Genomics.* 16:286 [doi:10.1186/s12864-015-1479-3][3.5]
4. <a name="Kehr2016"></a>Kehr, et al (2016) PopIns: population-scale detection
   of novel sequence insertions. *Bioinformatics.* 32(7):961-7.
   [doi: 10.1093/bioinformatics/btv273][3.4]
5. <a name="Kehr2017"></a>Kehr, et al (2017) Diversity in non-repetitive human
   sequences not found in the reference genome. *Nat Genet.* 49(4):588-593.
   [doi: 10.1038/ng.3801][3.3]


[2.1.1]: http://cab.spbu.ru/software/spades/
[2.1.2]: https://github.com/Illumina/manta
[2.2.1]: https://github.com/bkehr/popins
[3.1]: https://academic.oup.com/bioinformatics/article-lookup/doi/10.1093/bioinformatics/btv710
[3.2]: https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3342519/
[3.3]: https://www.nature.com/ng/journal/v49/n4/full/ng.3801.html
[3.4]: https://academic.oup.com/bioinformatics/article/32/7/961/2240308/PopIns-population-scale-detection-of-novel
[3.5]: https://bmcgenomics.biomedcentral.com/articles/10.1186/s12864-015-1479-3
