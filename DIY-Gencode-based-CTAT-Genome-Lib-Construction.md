# Do-it-yourself (DIY) Gencode-based CTAT Genome Lib Construction

This represents the protocol we follow when generating our source and plug-n-play CTAT Genome Libraries for Human and Mouse, leveraging data sets from [GENCODE](https://www.gencodegenes.org/human/releases.html).


## Obtain genome sequence and annotation data

Download the 'primary' genome and 'primary' annotation sets from GENCODE.

>for the legacy Human GRCh37 data, we use the 'GRCh37.p13.genome' fasta file and the 'gencode.v19.annotation.gtf' annotations file.

## Extract the primary chromosome sequences

The genome may come with unanchored scaffolds or haplotype representations.  To keep it simple for now, we generally use only the main chromosome sequences; these are the genome sequence accessions that begin with 'chr' in the GENCODE fasta file:

The following script will extract just those sequences with the 'chr' designation:

>below, we assert that the variable ${CTAT_GENOME_LIB_BUILDER} corresponds to the path to the base directory of the ctat-genome-lib-builder code.

    % ${CTAT_GENOME_LIB_BUILDER}/ctat-genome-lib-builder/util/restrict_genome_to_chr_entries.pl \
        GRCh37.p13.genome.fa  > GRCh37.p13.genome.chr_only.fa

## Remove likely readthru transcripts from the reference annotation

Readthru transcripts in the annotation can confound fusion identification, and it simplifies analysis if you remove them, retaining the non-fused counterparts.

    % ${CTAT_GENOME_LIB_BUILDER}/ctat-genome-lib-builder/util/remove_long_intron_readthru_transcripts.pl \
         gencode.v19.annotation.gtf 100000 > gencode.v19.annotation.no_readthrus.gtf

## Create IGH and IGL super-loci

IGH and IGL fusions are often messy, and unlike other fusions that may involve generating fusion transcripts with spliced exons from different genes, IGH fusions often involve repositioning part of a gene near an IG enhancer element. To facilitate the identification of these fusions, we create 'super loci', effectively creating a 'fake' transcript that covers all IGH or IGL exonic regions, and include it in both sense and antisense directions.

We do this as follows, separately for each IG locus:

### Create IGH super-locus for both strands

     ## extract the exon features for IGH
     % cat gencode.v19.annotation.no_readthrus.gtf  | \
         egrep 'IG_V_gene|IG_C_gene|IG_D_gene|IG_J_gene' | \
         egrep ^chr14  > IGH_locus.gtf

     ## make IGH super-locus
     % CTAT_GENOME_LIB_BUILDER/ctat-genome-lib-builder/util/make_super_locus.pl \
         IGH_locus.gtf IGH@ IGH.g@ IGH.t@ > IGH.superlocus.gtf

     ## add reverse complement
     % cat IGH.superlocus.gtf | \
            perl -lane 's/IGH/IGH-/g; print;'  | \
            perl -lane '@x = split(/\t/); $x[6] = "+"; print join("\t", @x);' \
            >  IGH.superlocus.revcomp.gtf

### Create IGL super-locus

    ## extract the exon features for IGL
    % cat gencode.v19.annotation.no_readthrus.gtf | \
          egrep 'IG_V_gene|IG_C_gene|IG_D_gene|IG_J_gene' | \
          egrep ^chr22 > IGL_locus.gtf

    ## make IGL super-locus
    % ${CTAT_GENOME_LIB_BUILDER}/ctat-genome-lib-builder/util/make_super_locus.pl \
          IGL_locus.gtf IGL@ IGL.g@ IGL.t@ > IGL.superlocus.gtf

    ## add reverse complement
    % cat IGL.superlocus.gtf  | \
        perl -lane 's/IGL/IGL-/g; print;' | \
        perl -lane '@x = split(/\t/); $x[6] = "-"; print join("\t", @x);' \
        >  IGL.superlocus.revcomp.gtf 

## Merge IG superloci with reference annotations:

    % cat gencode.v19.annotation.no_readthrus.gtf \
          IGH.superlocus.gtf IGH.superlocus.revcomp.gtf \
          IGL.superlocus.gtf IGL.superlocus.revcomp.gtf \
          > ref_annot.gtf

>Note, in the above concatenation, we use the reference annotations having the readthru transcripts removed.

## Building the CTAT Genome Library

Now that we have the genome and reference annotations refined, we can build the CTAT Genome library.  This step involves building a STAR index, determining regions of sequence similarity between reference transcripts, and computing positions of conserved domains within annotated protein sequences.

For domain annotation, we require Pfam.  Pull down the current version of the Pfam database and prepare it for searches.

    ## download Pfam
    %  wget ftp://ftp.ebi.ac.uk/pub/databases/Pfam/current_release/Pfam-A.hmm.gz

    ## uncompress it
    %  gunzip Pfam-A.hmm.gz 

    ## prepare it for HMM searches
    %  hmmpress Pfam-A.hmm


Now that Pfam database is ready, we can run the CTAT build process like so:

    % ~/GITHUB/CTAT_GENOME_LIB_BUILDER/ctat-genome-lib-builder/prep_genome_lib.pl \
         --genome_fa GRCh37.p13.genome.chr_only.fa \
         --gtf ref_annot.gtf \
         --pfam_db Pfam-A.hmm \
         --CPU 10 \
           2>&1 | tee build.log 

## Incorporate the fusion annotation library

TBD
