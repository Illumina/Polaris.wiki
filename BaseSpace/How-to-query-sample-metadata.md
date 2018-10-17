# Introduction

As described in [Data Structure](polaris-in-basespace#data-structure), sample metrics are:
- individually stored in each _Whole Genome Sequencing_ appResult
- aggregated in the _metadata.csv_ and _metadata.header.csv_ files of the [_GVCF Genotyper_ appResult](https://euc1.sh.basespace.illumina.com/analyses/3597597/files/2975973)
- included in the [Hail VDS data structure](https://euc1.sh.basespace.illumina.com/analyses/3603600/files/2976974)

You can query either of these, but the most convenient ones are the last two.


# Hail queries

Querying sample metadata with Hail is done in exactly the same way as [querying multi sample VCF data with Hail](How-to-query-multi-sample-VCF-data-with-Hail).  
The additional advantage of Hail is that you can mix queries on variants and metadata together.


# CSV file queries

- Set up a (possibly very small) execution environment as described in [samtools tutorial](how-to-query-BAM-files-with-samtools#setting-up-your-execution-environment).

- Query the CSV file with any standard linux tool:

```
cd "BaseSpace/Projects/Polaris 1 Diversity Cohort/AppResults/GVCF_Genotyper/Files"

# Find the column number for "Non-synonymous SNVs"
COLUMN=`sed "s/Non-synonymous SNVs.*/,/" metadata.header.csv | grep -o , | wc -l`
echo $COLUMN

# Get the value of this metric for sample HG03445
grep -P "^HG03445," metadata.csv | cut -d , -f $COLUMN
```
