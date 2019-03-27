# Do-it-yourself (DIY) Gencode-based CTAT Genome Lib Construction

This represents the protocol we follow when generating our source and plug-n-play CTAT Genome Libraries for Human and Mouse, leveraging data sets from [GENCODE](https://www.gencodegenes.org/human/releases.html).


## Obtain genome sequence and annotation data

Download the 'primary' genome and 'primary' annotation sets from GENCODE.

>for the legacy Human GRCh37 data, we use the 'GRCh37.p13.genome' fasta file and the 'gencode.v19.annotation.gtf' annotations file.

## Extract the primary chromosome sequences

The genome may come with unanchored scaffolds or haplotype representations.  To keep it simple for now, we generally use only the main chromosome sequences; these are the genome sequence accessions that begin with 'chr' in the GENCODE fasta file:

The following script will extract just those sequences with the 'chr' designation:

    CTAT_GENOME_LIB_BUILDER/ctat-genome-lib-builder/util/restrict_genome_to_chr_entries.pl GRCh37.p13.genome.fa  > GRCh37.p13.genome.chr_only.fa



