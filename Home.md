**Welcome to the Polaris wiki!**

The purpose of this wiki is to provide in-depth information about the panels,
variant sources, and methods behind the Polaris variant calls described in the
[main repo][0.1].

[TOC]: #

# Tab[TOC]: #

# Table of Contents
- [Watch this space!](#watch-this-space)
- [Sequencing panels](#sequencing-panels)
- [Input sources](#input-sources)
- [Methods](#methods)
- [Usage](#usage)
- [Contact](#contact)

- [Watch this space!](#watch-this-space)
- [Sequencing panels](#sequencing-panels)
- [Input sources](#input-sources)
- [Methods](#methods)
- [Contact](#contact)
ge)
- [Contact](#contact)


## Watch this space!

Polaris is an ongoing project! We expect to add:
* More panels
* New input sources for current and novel variant types
* Novel joint calling methods
* Expanded validation methods

Watch or star us on github to hear all the latest news on Polaris!

## Sequencing panels

The current sequencing data made available as part of Polaris was processed
using HiSeqX PCR-Free data from Coriell samples originally part of the HapMap,
1000 Genomes, and Personal Genomes projects. There are 2 panels available
currently with unrestricted access, with a third pending:

* [Diversity Panel][2.1]
* [PGx Panel][2.2]
* *[Trio Panel][2.3]* &mdash; pending

Additionally, there is a restricted access [repeat expansion panel][2.4].

**No variant calls are ever reported in Polaris for restricted access panels.**

Polaris also uses additional publicly available data sequenced by Illumina,
details of which can be found [here][2.5].

## Input sources

All candidate variant sources for Polaris validation are described in the
section on [input data sources][3.1].

## Methods

Joint genotyping within the Polaris cohort is done using software developed by
Illumina. These methods are described in more detail [here][4.1].

Polaris emphasizes population genetic and Mendelian validation of the variants
it reports. For detailed descriptions of these methods, please see the section
on [validation methods][4.2].

## Usage

Polaris is meant to be used as a means of coordinating population analyses in a
transparent manner with the larger genomics community. While the sequencing data
provided here is currently used as a means of validating SVs / CNVs, we
encourage anyone interested to use the Polaris cohorts for their own analyses to
share with the community.

The variant calls provided in these releases are meant to provide resources for
annotation and benchmarking for SVs / CNVs. We will make every effort to
publicize tools and resources that enable these efforts as they become
available.

## Contact

Please [open an issue][6.1] to provide feedback or ask questions.

[0.1]: ../tree/master
[2.1]: HiSeqX-Diversity-Panel
[2.2]: HiSeqX-PGx-Panel
[2.3]: HiSeqX-Trio-Panel
[2.4]: HiSeqX-Repeat-Expansion-Panel
[2.5]: Sample-Information#related-datasets
[3.1]: Input-Data-Sources
[4.1]: Joint-Genotyping-Methods
[4.2]: Validation-Methods
[5]: Polaris-In-BaseSpace
[6.1]: ../issues
