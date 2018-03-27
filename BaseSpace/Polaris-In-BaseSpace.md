[TOC]: #

# Table of Contents
- [Introduction](#introduction)
- [Getting access to the data in BaseSpace](#getting-access-to-the-data-in-basespace)
- [Data pipeline](#data-pipeline)
- HowTos
  - **Multi-sample VCF**
    - [How to browse multi-sample VCF data in IGV](How-to-browse-multi-sample-VCF-data-in-IGV)
    - [How to query multi-sample VCF data with bcftools](How-to-query-multi-sample-VCF-data-with-bcftools)
    - [How to query multi-sample VCF data with Hail](How-to-query-multi-sample-VCF-data-with-Hail)
  - **Single-sample BAM**
     - [How to browse BAM data in IGV](How-to-browse-BAM-data-in-IGV)
     - [How to query BAM files with samtools](How-to-query-BAM-files-with-samtools)
  - **Metadata**
     - [How to query sample metadata](How-to-query-sample-metadata)
  - **Data access methods**
    - [How to retrieve S3 URLs](How-to-retrieve-S3-URLs)
    - [How to interactively access the data with BaseMount](How-to-interactively-access-the-data-with-BaseMount)
- [Tools and Services](tools-and-services)
  - [BaseSpace CLI tools](tools-and-services#basespace-cli-tools)
  - [Hail](tools-and-services#hail)


## Introduction

The 150 WGS samples from [Polaris 1 Diversity Panel](HiSeqX-Diversity-Panel) are
available in BaseSpace, including variant calls and metadata.

## Getting access to the data in BaseSpace

1. Log in to the Frankfurt instance of BaseSpace Sequence Hub:
   https://euc1.sh.basespace.illumina.com
2. Open this link to get access to the shared _Polaris 1 Diversity Panel_
   project: https://euc1.sh.basespace.illumina.com/s/ec3X5yWG3QEP

## Data pipeline

![Processing pipeline](images/BSSH-pipeline.png)

The
[_Polaris 1 Diversity Panel_](https://euc1.sh.basespace.illumina.com/projects/2265263)
BSSH project is made of 150 samples that independently went through _Whole
Genome Sequencing_ alignment and variant calling, then went together through the
[_GVCF Genotyper_](https://github.com/Illumina/gvcfgenotyper) app and finally
through _Hail ingestion_ (apps available on request).

- FASTQ files are individually stored as
  [BSSH BioSamples](https://euc1.sh.basespace.illumina.com/projects/2265263/biosamples)
- BAM files are stored in each sample's _Whole Genome Sequencing_ appResult,
  accessible form the
  [list of analyses](https://euc1.sh.basespace.illumina.com/projects/2265263/analyses)
- The multi-sample VCF is stored as _merged.vcf.gz_ in
  [the _GVCF Genotyper_ appResult](https://euc1.sh.basespace.illumina.com/analyses/3597597/files/2975973)
- The Hail VDS format (which contains the same multi-sample variants + metrics
  as the above-mentioned _GVCF Genotyper_ app result, but converted to a format
  that can be queried by [Hail](https://hail.is)) is stored in
  [the _Hail ingest_ appResult](https://euc1.sh.basespace.illumina.com/analyses/3603600/files/2976974).


Sample metrics are:
- individually stored in each _Whole Genome Sequencing_ appResult
- aggregated in the _metadata.csv_ and _metadata.header.csv_ files of the
  [_GVCF Genotyper_ appResult](https://euc1.sh.basespace.illumina.com/analyses/3597597/files/2975973)
- included in the
  [Hail VDS data structure](https://euc1.sh.basespace.illumina.com/analyses/3603600/files/2976974)

The FASTQ and BAM files are also available from
[ENA](https://www.ebi.ac.uk/ena/data/view/PRJEB20654).
