gen_sgRNAs.py is a script that is designed to take the output of generate_targ_dfs (in preprocessing) and output allele-specific sgRNAs. This page is intended to help users understand the various options available when using gen_sgRNAs.py.

**Usage:**

`gen_sgRNAs.py [-ch] <bcf> <annots_file> <locus> <pams_dir> <ref_fasta> <out> <cas_types> <guide_length> [<gene_vars>] [--crispor] [<ref_gen>] [--hom] [--bed] [--max_indel=<S>]`

| Arguments:         | Details                                                      |
| ------------------ | ------------------------------------------------------------ |
| `bcf`              | BCF/VCF file with genotypes.                                 |
| `annots_file`      | Annotated variant targetability for allele-specificity.      |
| `locus`            | Locus of interest in format chrom:start-stop.                |
| `pams_dir`         | Directory where pam locations in the reference genome are located. |
| `ref_genome_fasta` | Fasta file for reference genome used, e.g. hg38.             |
| `out`              | Directory in which to save the output files.                 |
| `cas_types`        | Cas types you would like to analyze, comma-separated (e.g. SpCas9,SaCas9). |
| `guide_length`     | Guide length, commonly 20 bp, comma-separated if different for different cas types. |
| `gene_vars`        | Optional. Gene variants HDF5 file originating from 1000 Genomes Data, formatted in order to add rsID and allele frequency (AF) data to variants. Pre-generated, download [here](http://lighthouse.ucsf.edu/public_files_no_password/excisionFinderData_public/mfn2_ef_tutorial/). |

| Options:         | Details                                                      |
| ---------------- | ------------------------------------------------------------ |
| `-h` or  `—help` | Displays information about `gen_sgRNAs.py`.                  |
| `-c`             | Do not take the reverse complement of the guide sequence for '-' stranded guides (when the PAM is on the 5' end). Default behavior is to take the reverse complement. |
| `--hom`            | Use 'homozygous' mode, which is basically finding all CRISPR sites (non-allele-specific) in a more personalized way by taking in individual variants. |
| `—crispor`       | Add CRISPOR specificity scores to outputted guides. From Haeussler et al. Genome Biology 2016. For more information, see [Using CRISPOR with gen_sgRNAs.py](https://github.com/keoughkath/ExcisionFinder/wiki/Using-CRISPOR-with-gen_sgRNAs.py) |
| `ref_gen`        | Directory name of reference genome (complete) which can be downloaded from UCSC (see wiki). This is required if you specify --crispor |
| `--bed`          | Design sgRNAs for multiple regions specified in a BED file.  |
| `--max_indel=<S>`  | Maximum size for INDELS. Must be smaller than guide_length [default: 5]. |

