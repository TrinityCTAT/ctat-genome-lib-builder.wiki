# ctat-genome-lib-builder

The CTAT Genome Lib is a resource collection used by the [Trinity Cancer Transcriptome Analysis Toolkit (CTAT)](https://github.com/NCIP/Trinity_CTAT/wiki).  This CTAT-genome-lib-builder system is leveraged for preparing a target genome and annotation set for use with Trinity CTAT tools, including fusion transcript detection and cancer mutation discovery.  The genome resource building process creates a 'CTAT genome resource library'.  Inputs required for building a human genome resource library, in addition to pre-compiled CTAT human genome resource libs, are made available at <https://data.broadinstitute.org/Trinity/CTAT_RESOURCE_LIB/>.  See below if you want to create your own CTAT genome resource lib for human or for other organism or genome targets.


## Installing a CTAT Genome Lib Data Resource

Data resources required are readily available at
<https://data.broadinstitute.org/Trinity/CTAT_RESOURCE_LIB/>, which includes the human genome, Gencode annotations, and coding annotations in gtf format.  Also included are precomputed BLAST+ results from an all-vs-all search of the transcript sequences, Pfam domains identified in human protein sequences, and human cancer fusion annotations, which we compile from multiple sources <https://github.com/FusionAnnotator/CTAT_HumanFusionLib/releases>.

Alignment utilities used by Trinity CTAT include [STAR](https://github.com/alexdobin/STAR) and [GMAP](http://research-pub.gene.com/gmap/).  Be sure to have each installed and available for use via your PATH setting.

Then, unpack the data resources and index the resources like so:

     tar xvf CTAT_resource_lib.tar.gz


>Download a pre-compiled CTAT genome lib, if possible.  The download is larger and takes long, but it includes all processed data and saves you from having to run through the time-intensive and computationally-intensive build process below.

If you download a 'data source' build, then you need to execute the genome lib build process like so:

     %  cd CTAT_resource_lib/

     %  ${ctat-genome-lib-builder-basedir}/prep_genome_lib.pl \
                         --genome_fa ref_genome.fa \
                         --gtf ref_annot.gtf \
                         --fusion_annot_lib CTAT_HumanFusionLib.dat.gz \
                         --annot_filter_rule AnnotFilterRule.pm \
                         --pfam_db Pfam-A.hmm

>Note, the Pfam results are already compiled for you in the source build. Just putting Pfam-A.hmm as the parameter value (even if it's not there) will trigger the system to just use the existing results.  Also, pre-computed blast results are provided in the source data lib, which will also just be used by the system automatically.  If you were building your own custom data lib (see bottom of page for info), the system would run pfam and blast to generate the required results.

Once the build is complete, you then refer to the above resource directory (specifically, the ctat_genome_lib_buld_dir/ subdirectory) via the '--genome_lib_dir' parameter of the CTAT utility to be executed, or set the path to an environmental variable 'CTAT_GENOME_LIB' to be conveniently auto-recognized among CTAT tools (where indicated as available).

## Building a Custom Genome Resource Library for Fusion Detection

If you'd like to build a new Gencode-based CTAT genome library, for example, because a new genome annotation set is available or you for whatever reason need to use an older annotation set, you can do so by following our [DIY Gencode-based CTAT Genome Lib Construction](DIY-Gencode-based-CTAT-Genome-Lib-Construction) instructions. This is the process we follow when preparing our source and plug-n-play CTAT genome libraries.

If you want to build a resource data set for another genome (ie. non-human or non-mouse, effectively non-Gencode) or different corresponding reference annotation set, see our documentation on [Building a Custom CTAT Genome Lib](Building-a-Custom-CTAT-Genome-Lib).

## User support

Contact us on our google group <https://groups.google.com/forum/#!forum/trinity_ctat_users>