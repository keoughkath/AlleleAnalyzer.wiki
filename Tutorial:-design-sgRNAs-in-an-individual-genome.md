# Requirements

* python >= 3.4 pandas >= 0.21.0 numpy >= 1.13.3 docopt >= 0.6.2 pyfaidx >= 0.5.1 regex Bio re
* bcftools >= 1.5 _this is optional - you can also use the pre-generated version of files for this tutorial_
* VCF/BCF file for your individual of interest

_You can get all of these using conda and/or pip._

### For this tutorial we'll explore the gene MFN2 (on chromosome 1) in the genome of WTC, an iPSC line generate by the Conklin Lab @ UCSF/Gladstone Institutes.

# Tutorial

1. Navigate to a directory where you want to keep the ExcisionFinder tools.

2. Make a directory to keep the materials for this tutorial. We're going to analyze the gene MFN2, so we'll name it after that.

`mkdir mfn2_ef`

3. Download the data you'll need into this new folder. If you don't have wget, [this StackOverflow answer](https://stackoverflow.com/questions/33886917/how-to-install-wget-in-macos-capitan-sierra) will help. 

`cd mfn2_ef`

`wget -r -np -nH --cut-dirs=3 -R "index.html*" http://lighthouse.ucsf.edu/public_files_no_password/excisionFinderData_public/mfn2_ef_tutorial/`

2. Move out of that directory, and clone the ExcisionFinder repo.

`cd ..`

`git clone https://github.com/keoughkath/ExcisionFinder.git`

_**optional**: skip this if you want to use the pre-generated file and not use bcftools_

3. Navigate into this folder, specifically into the preprocessing directory.

`cd ExcisionFinder/preprocessing/generate_gens_dfs/`

4. Generate a gens df for your genome / chromosome of interest and navigate back out. 

`bash get_chr_tables.sh ../../../mfn2_ef/data/wtc_grch38_chr1.vcf.gz 1 ../../../mfn2_ef`

`cd ../../`

_**end of optional section**_

6. Navigate to the scripts directory.

`cd ExcisionFinder/scripts/`

5. Find all the allele-specific sgRNAs for your locus of interest, in this case MFN2. The locus information is from [NCBI](https://www.ncbi.nlm.nih.gov/gene/9927).

`python gen_sgRNAs.py ../../mfn2_ef/chr1_gens.hdf5 1:11980181-12013515 ../../mfn2_ef/hg38_pams/ ../../mfn2_ef/hg38_chr1.fa ../../mfn2_ef/wtc_hg38_mfn2 SpCas9 20`

6. Use another script to generate an IGV-friendly file.

`python make_pretty_igv.py ../../mfn2_ef/wtc_hg38_mfn2_guides.tsv ../../mfn2_ef/mfn2_vars_hg38.txt ../../mfn2_ef/mfn2_as_igv.bed`