*Requirements*

*python >= 3.4 pandas >= 0.21.0 numpy >= 1.13.3 docopt >= 0.6.2 pyfaidx >= 0.5.1 regex Bio re
*bcftools >= 1.5
*VCF/BCF file for your individual of interest

You can get all of these using conda and/or pip.

For this tutorial we'll explore the gene MFN2 (on chromosome 1) in the genome of WTC, an iPSC line generate by the Conklin Lab @ UCSF/Gladstone Institutes.

1. Navigate to a directory where you want to keep the ExcisionFinder tools.

2. Clone the ExcisionFinder repo.

`git clone https://github.com/keoughkath/ExcisionFinder.git`

3. Navigate into this folder, specifically into the preprocessing directory.

`cd ExcisionFinder/preprocessing/generate_gens_dfs/`

4. Generate a gens df for your genome / chromosome of interest. 

`bash get_chr_tables.sh ../../../mfn2_ef/data/wtc_grch38_chr1.vcf.gz 1 ../../../mfn2_ef`

6. Navigate to the scripts directory.

`cd ../../scripts/`

5. Find all the allele-specific sgRNAs for your locus of interest, in this case MFN2. The locus information is from (NCBI)[https://www.ncbi.nlm.nih.gov/gene/9927].

`python gen_sgRNAs.py ../../mfn2_ef/chr1_gens.hdf5 1:11980181-12013515 ../../mfn2_ef/hg38_pams/ ../../mfn2_ef/hg38_chr1.fa ../../mfn2_ef/wtc_hg38_mfn2 SpCas9 20`

6. Use another script to generate an IGV-friendly file.

`python make_pretty_igv.py ../../mfn2_ef/wtc_hg38_mfn2_guides.tsv ./../mfn2_vars_hg38.txt ./../mfn2_as_igv.bed`