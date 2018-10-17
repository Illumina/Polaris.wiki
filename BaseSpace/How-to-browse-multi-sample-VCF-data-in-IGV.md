# Introduction

The genome VCF from the 150 _Polaris 1 Diversity Cohort_ samples have been aggregated by the _GVCF Genotyper_ app into one multi-sample VCF file. 

This pages explains how to browse this file in the following flavours of IGV:
- [Desktop IGV via S3 URLs](#desktop-igv-via-s3-urls)


# Desktop IGV via S3 URLs

You can download the Desktop version of IGV from the [IGV website](http://software.broadinstitute.org/software/igv/).

Launch IGV and (also see image below):
1. Select _File_->_Load from URL..._
2. Retrieve the S3 URL of two files: **merged.vcf.gz** and **merged.vcf.gz.tbi**, located in [GVCF_Genotyper's appResult](https://euc1.sh.basespace.illumina.com/analyses/3597597/files/2975973).  
   [This page](How-to-retrieve-S3-URLs) explains how to do so.
3. Back in IGV, fill in both URLs:
  - _File URL_: S3 URL of _merged.vcf.gz_
  - _Index URL_: S3 URL of _merged.vcf.gz.tbi_
4. Confirm
5. If needed: Select a region small enough for IGV to show the variants (try gene "BEST2")
6. If needed: Set the reference genome to "Human hg19"

![Load IGV from URL](images/IGV-load-from-URL.png)
