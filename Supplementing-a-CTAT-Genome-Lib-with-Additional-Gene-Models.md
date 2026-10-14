# Supplementing a CTAT Genome Lib with Additional Gene Models

Fusion detection with STAR-Fusion and FusionInspector depends on the reference annotation: a fusion breakpoint that falls in an exon or isoform missing from the annotation (for example an unannotated exon, a tumor-specific isoform, or a gene model discovered with long reads) may be poorly characterized or missed altogether.

Rather than rebuilding the CTAT genome lib from scratch with a modified GTF, you can **supplement an existing (installed) CTAT genome lib** with additional transcript models provided in GTF format. This takes seconds to minutes instead of the many hours of a full lib build, and it is fully reversible.

The utilities are included with ctat-genome-lib-builder:

* `util/supplement_ctat_genome_lib.pl` - adds supplemental transcripts to a lib
* `util/revert_ctat_genome_lib_supplement.pl` - restores the lib to its original state


If you are **building** a CTAT genome lib, you can instead include the additional transcript models in the build, so that all of the lib's resources include them (see [Including supplemental gene models in a lib build](#including-supplemental-gene-models-in-a-lib-build) below).


## Quick start

Preview how your transcripts will be assigned to genes, without changing anything:

```
%  ${ctat-genome-lib-builder-basedir}/util/supplement_ctat_genome_lib.pl \
          --genome_lib_dir /path/to/ctat_genome_lib_build_dir \
          --supp_gtf my_isoforms.gtf \
          --dry_run
```

Then either supplement a **linked copy** of the lib (recommended; the original lib is left untouched):

```
%  ${ctat-genome-lib-builder-basedir}/util/supplement_ctat_genome_lib.pl \
          --genome_lib_dir /path/to/ctat_genome_lib_build_dir \
          --supp_gtf my_isoforms.gtf \
          --linked_copy /path/to/my_supplemented_lib
```

or supplement the lib **in place**:

```
%  ${ctat-genome-lib-builder-basedir}/util/supplement_ctat_genome_lib.pl \
          --genome_lib_dir /path/to/ctat_genome_lib_build_dir \
          --supp_gtf my_isoforms.gtf
```

Then run STAR-Fusion or FusionInspector as usual, pointing `--genome_lib_dir` at the supplemented lib. When validating the lib at startup, STAR-Fusion notes that it has been supplemented.


## Input: the supplemental GTF

Provide `exon` records (and optionally `transcript` and `CDS` records) for each supplemental transcript, on the same genome assembly as the lib. Each transcript needs:

* a `transcript_id` that is **not already used** in the lib (by the reference annotation or by an earlier supplement)
* a strand (`+` or `-`); unstranded transcripts are skipped and reported
* something that identifies which gene it belongs to (see below)

For example, a novel isoform of a gene, here a hypothetical GENE_A that includes an exon absent from the reference annotation, could be provided as:

```
chr1  my_isoforms  exon  1000100  1000250  .  +  .  gene_id "ENSG00000000001.1"; transcript_id "GENE_A_novel.1"; gene_name "GENE_A";
chr1  my_isoforms  exon  1004000  1004120  .  +  .  gene_id "ENSG00000000001.1"; transcript_id "GENE_A_novel.1"; gene_name "GENE_A";
chr1  my_isoforms  exon  1007500  1007640  .  +  .  gene_id "ENSG00000000001.1"; transcript_id "GENE_A_novel.1"; gene_name "GENE_A";
chr1  my_isoforms  exon  1012000  1012800  .  +  .  gene_id "ENSG00000000001.1"; transcript_id "GENE_A_novel.1"; gene_name "GENE_A";
```

`gene` records in the supplemental GTF are ignored; gene spans are computed from the transcripts.


### How transcripts are assigned to genes

Fusions are reported between genes, so each supplemental transcript is assigned to a gene in the lib. In order of preference, by:

1. `gene_id` matching a reference gene_id
2. `ref_gene_id` (as written by StringTie and similar tools)
3. the above with version suffixes removed (eg. `ENSG00000000001` matches `ENSG00000000001.5`), for reference genes on the same chromosome and strand
4. `gene_name` or `ref_gene_name`, on the same chromosome and strand
5. exon overlap with a single reference gene on the same strand, only with `--assign_by_overlap`

Assigned transcripts are rewritten to carry the reference gene's gene_id, gene_name and gene_type, so they are treated as isoforms of that gene. In the lib's GTF they are labeled with source `SUPPLEMENTAL` and, unless they already have one, `transcript_type "supplemental"`.

Transcripts that cannot be assigned stop the run with a report of each one, unless `--allow_novel_genes` is given, in which case they are added as new genes (with gene_type `novel_gene`, or as set by `--novel_gene_type`). Genes added by earlier supplements are also valid assignment targets.

Fusions are reported by gene name where the gene has one. A novel gene, like any gene without a `gene_name`, is reported by its gene_id (eg. `STRG.123--GENE_B`), so give novel genes a gene_id you'll recognize.

A transcript assigned to a gene (by gene_id or gene_name) whose span it doesn't overlap at all is reported as a problem, and nothing is changed. This usually indicates a different genome assembly than the lib's, or a gene_id or gene_name reused for an unrelated locus. If it is intended, `--allow_nonoverlapping` accepts it and extends the gene's span to include the transcript.

Problems are collected and reported together: each transcript that can't be added, plus any malformed lines (eg. lines without 9 tab-delimited fields, or a transcript_id used under two different gene_ids).

Always start with `--dry_run`: it reports how each transcript was assigned and any problems, and changes nothing. Add `--dry_run_out <file>` to also get the supplement as it would be added to the lib, with the gene assignments applied.


## In place, or a linked copy?

### In place

The lib itself is modified. Before any file is changed the first time, the original is preserved as `<file>.bkup`, and each supplement is recorded under `ctat_genome_lib_build_dir/supplemental/`. Use this for a lib that's yours alone.

Don't supplement a lib in place while jobs are running against it, or if other users or pipelines share it: they will start seeing the supplemental gene models.

### Linked copy (`--linked_copy <new_dir>`)

The original lib is left unchanged. A new lib is created at `<new_dir>` whose files are **hard links** to the files of the original lib, so the copy takes essentially no extra disk space; only the files rewritten by the supplement take new space (roughly 3.5 GB for a human lib). The copy is then supplemented.

This is the recommended route for shared or read-only installs, when jobs are using the lib, or to keep several differently-supplemented libs side by side (eg. one per project).

Because the copy's files are hard links rather than symlinks, the copy is **self-contained**: it can be mounted on its own in Docker or Singularity, at any path:

```
docker run -v /path/to/my_supplemented_lib:/ctat_genome_lib:ro ... \
     STAR-Fusion --genome_lib_dir /ctat_genome_lib ...
```

Hard links are only possible when the copy is on the **same filesystem** as the original lib and you own the lib's files (or have write access to them). Otherwise the copy falls back to symlinks, and the script warns you: a symlinked copy only works where the original lib is visible at its original path (eg. in a container, only if the original lib is also mounted at that same path).

> **About hard links.** A hard-linked file is the same file under two names. The script tells you when it uses them. They are safe here because `supplement_ctat_genome_lib.pl` and `revert_ctat_genome_lib_supplement.pl` never edit a lib file in place: they write a new file and swap it in. But **do not edit lib files in place by other means** (eg. in a text editor), since the change would appear in both libs. Deleting either lib, or any file in it, does not affect the other.

The `.bkup` backups of an in-place supplement are also made as hard links where possible, so they take no extra disk space either.


## Adding more supplements

You can supplement a lib more than once. Each supplement has a label, set with `--label` (by default, the GTF file name). The label names the supplement's files under `supplemental/` and its entry in `supplemental/manifest.json`, and it keeps the same supplement from being added twice: each run must use a different label, and transcript_ids must be unique across all supplements.

Each run rebuilds the modified files from the original `.bkup` files plus all supplements added so far, so supplements never stack up duplicate records.


## Reverting

```
%  ${ctat-genome-lib-builder-basedir}/util/revert_ctat_genome_lib_supplement.pl \
          --genome_lib_dir /path/to/ctat_genome_lib_build_dir
```

This restores every `.bkup` over its modified file and removes the `supplemental/` directory (or keeps it, renamed, with `--keep_supplement_files`). It first verifies each backup against the checksum recorded when it was made, and refuses to change anything if one differs (`--force` restores the backups anyway).

Reverting removes all supplements at once. To keep some of them, revert and then add those again.

For a linked copy, you can simply delete the copy instead.


## If a run is interrupted

Supplementing and reverting are safe to interrupt (eg. Ctrl-C, or a job killed by a scheduler):

* An interrupted **supplement** cleans up after itself, and the lib's files are left unchanged (backups of them may already have been made and recorded; a revert clears these). If it was interrupted in the middle of putting the new files in place, the supplement is recorded, and running the same command again completes it.
* An interrupted **revert** is completed by running the revert again.
* Each run holds a lock (`supplemental/.lock`) on the lib. If a run is ended so abruptly that it can't clean up (eg. the machine goes down), the next run reports the lock, along with the host and process that held it. If that process no longer exists, remove the lock directory and run again.


## What gets updated

| lib file | update |
|---|---|
| `ref_annot.gtf` | supplemental transcripts appended |
| `ref_annot.gtf.mini.sortu` | new exons appended (used for mapping breakpoints to genes) |
| `ref_annot.gtf.gene_spans` | gene spans extended; novel genes added |
| `fusion_annot_lib.idx` | gene coordinates and gene types updated for affected genes |
| `ref_annot.gtf.mm2.splice.bed` | splice junctions added (long-read / minimap2 alignment), if present |
| `ref_annot.prot_info.dbm`, `ref_annot.cds`, `ref_annot.pep` | only if the supplements include CDS records (coding effect of fusions) |

**Not updated:** the STAR genome index, the blast homology data (`blast_pairs`, `trans.blast`), Pfam domains, the cDNA/CDS sequence files and indexes, `ref_annot.collapsed.gtf`, and the mutation and splicing libs used by other CTAT tools. In particular:

* Splice junctions of the supplemental transcripts are not in the STAR index's junction database. STAR still detects unannotated splice junctions during alignment, so this is usually not limiting for fusion detection.
* Supplemental transcripts with novel sequence (eg. novel genes) are not included in the homology checks that filter likely false-positive fusions between similar genes.


## Including supplemental gene models in a lib build

When building a CTAT genome lib with `prep_genome_lib.pl`, give the supplemental GTF with `--supp_gtf` (more than one can be given):

```
%  ${ctat-genome-lib-builder-basedir}/prep_genome_lib.pl \
          --genome_fa ref_genome.fa \
          --gtf your_annotation.gtf \
          --supp_gtf my_isoforms.gtf \
          ...
```

The supplemental transcripts are assigned to genes of the `--gtf` annotation exactly as described above, and added to it before anything else is built. So, unlike supplementing a lib that's already built, **all** of the lib's resources include them: their splice junctions are in the STAR index, and their sequences are included in the homology (blast) and Pfam data. Transcripts that can't be assigned to a gene stop the build, as do transcripts that don't overlap the gene they're assigned to (eg. coordinates from a different genome build).

In the lib's `ref_annot.gtf` the supplemental records have source `SUPPLEMENTAL`, and the supplements included are listed in `ref_annot.build_supplements.tsv`. They are part of the lib as built: the lib isn't reported as supplemented, and `revert_ctat_genome_lib_supplement.pl` doesn't remove them. You can still supplement the lib afterwards as described above.

### Curated supplements in human GRCh38 libs

The builder includes a small set of curated supplemental transcript models for GRCh38 (`resources/GRCh38.ctat_curated_supplements.gtf`, source `CTAT_CURATED` in `ref_annot.gtf`). These are added automatically when building a GRCh38 lib with `--human_gencode_filter`, unless `--no_curated_supplements` is given.

A build is treated as GRCh38 if the genome file name includes `GRCh38` (as for the genome provided in the CTAT source libs), or if `--genome_build GRCh38` is given. The build log reports which genome build it concluded and whether the curated supplements were added.


## Requirements

The supplement utility uses Perl (with DB_File and JSON::PP), `k8` (for paftools, already required by ctat-genome-lib-builder), and `samtools` (only when supplements include CDS records). These are all included in the STAR-Fusion Docker and Singularity images. Images released before these utilities were added to ctat-genome-lib-builder won't include them, but you can run the utilities from a ctat-genome-lib-builder checkout instead: they don't need to match the version that built the lib.
