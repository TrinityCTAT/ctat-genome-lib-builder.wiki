# Upgrading and supplementing an installed CTAT genome lib

`ctat-genome-lib-builder/util/ctat_genome_lib_manager.py` keeps an installed CTAT genome lib up to date without downloading a whole new lib, and adds the optional supplements that some CTAT tools need:

| command | what it does | run it with |
|---|---|---|
| `status` | what is installed, and which newer releases are available | any CTAT image, or plain python3 |
| `upgrade-fusion-lib` | installs the latest CTAT human fusion annotation lib (and its matching AnnotFilterRule.pm) and rebuilds the fusion annotation index | the STAR-Fusion image |
| `install-mutation-lib` | installs the CTAT mutation lib supplement (`ctat_mutation_lib/`) used by [ctat-mutations-DV](https://github.com/MethodsDev/ctat-mutations-DV) | the ctat-mutations-DV image |
| `install-vif-lib` | installs the virus database and builds the combined human+virus STAR index (`VIF/`) used by [CTAT-VirusIntegrationFinder](https://github.com/TrinityCTAT/CTAT-VirusIntegrationFinder/wiki) | the CTAT-VirusIntegrationFinder image |

The ctat-genome-lib-builder is included with STAR-Fusion and ctat-mutations-DV (and their Docker and Singularity images). In the STAR-Fusion image (from the release after v1.15.1) the utility is at `/usr/local/src/STAR-Fusion/ctat-genome-lib-builder/util/ctat_genome_lib_manager.py`. It needs only python3 and the tools of the step being run, so it can also be run from a plain checkout of this repository.

Releases are listed in the CTAT resource catalog, <https://data.broadinstitute.org/Trinity/CTAT_RESOURCE_LIB/ctat_resource_catalog.json>. Every download is checked against the checksum in the catalog.

## Examples

Set `CTAT_GENOME_LIB` to your `ctat_genome_lib_build_dir`, or pass `--genome_lib_dir` to each command.

    % ctat_genome_lib_manager.py status --genome_lib_dir /path/to/ctat_genome_lib_build_dir

    CTAT genome lib: /path/to/ctat_genome_lib_build_dir
      genome: GRCh38 (human)
      fusion annotation lib: unknown (not a catalog release)
        -> newer release available: Dec152026  (upgrade-fusion-lib)
      mutation lib: not installed  (install-mutation-lib)
      virus insertion finding lib: not installed  (install-vif-lib)
      latest GRCh38 CTAT genome lib: GRCh38_gencode_v49_CTAT_lib_Dec152026

Upgrade the fusion annotation lib (a few minutes), eg. with Singularity:

    % singularity exec -e -B /path/to/ctat_genome_lib_build_dir star-fusion.v1.15.1.simg \
        /usr/local/src/STAR-Fusion/ctat-genome-lib-builder/util/ctat_genome_lib_manager.py \
        upgrade-fusion-lib --genome_lib_dir /path/to/ctat_genome_lib_build_dir

Install the mutation lib supplement (about 15 minutes) with the ctat-mutations-DV image; see the [ctat-mutations-DV documentation](https://github.com/MethodsDev/ctat-mutations-DV) for the exact command:

    % ctat_genome_lib_manager.py install-mutation-lib --genome_lib_dir /path/to/ctat_genome_lib_build_dir --CPU 4

Install the virus insertion finding supplement. This builds a STAR index of the genome plus the virus genomes: about an hour with 8 threads, about 40 GB of RAM, and 33 GB of disk. Run it with the CTAT-VirusIntegrationFinder image, giving it a copy of ctat-genome-lib-builder (eg. the one included with STAR-Fusion):

    % singularity exec -e -B /path/to/ctat_genome_lib_build_dir -B /path/to/ctat-genome-lib-builder ctat_vif.simg \
        /path/to/ctat-genome-lib-builder/util/ctat_genome_lib_manager.py \
        install-vif-lib --genome_lib_dir /path/to/ctat_genome_lib_build_dir --CPU 8

Each command can be rerun safely: a release that is already installed is left alone (use `--force` to reinstall), and an interrupted `install-vif-lib` continues where it stopped.

## Notes

* **Fusion annotation lib.** One lib serves all human genome libs: gene pairs are indexed under both older and current gene symbols, so the latest fusion lib works with genome libs built from older GENCODE releases (eg. v22). The replaced files are kept under `__lib_manager/previous/` and `upgrade-fusion-lib --revert` restores them (use `--no_keep_previous` to save the ~2.5 GB). Genome libs supplemented with additional gene models ([see here](Supplementing-a-CTAT-Genome-Lib-with-Additional-Gene-Models)) are upgraded too, so that a later supplement or revert keeps the new fusion lib.
* **Mutation lib.** Available for GRCh38. A release can include optional parts (eg. an OpenCRAVAT module library); `--skip NAME` leaves one out, and a part that has not changed is kept rather than downloaded again on upgrade. COSMIC is not included because of its license terms. A `cosmic.vcf.gz` you added to `ctat_mutation_lib/` yourself is copied into a newly installed mutation lib (`--no_carry_over_cosmic` to leave it out). An existing `ctat_mutation_lib/` is kept under `__lib_manager/previous/` (or removed, with `--no_keep_previous`).
* **Files are replaced, never rewritten in place**, so libs that share files through hard links (eg. linked copies) are safe to upgrade.
* What was installed, and when, is recorded in `ctat_genome_lib_manifest.json` in the genome lib.
* Don't run a CTAT tool on the genome lib while it is being upgraded.
* To use a local copy of the resource lib, pass `--resource_url /path/to/CTAT_RESOURCE_LIB`, or install from files with `upgrade-fusion-lib --fusion_lib ... --annot_filter_rule ...`, `install-mutation-lib --tarball ...` or `install-vif-lib --virus_db ...`.
