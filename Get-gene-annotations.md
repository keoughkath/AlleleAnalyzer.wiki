ExcisionFinder defines a gene as targetable in an individual for allele-specific excision if it has at least two allele-specific sgRNA sites that are predicted to disrupt at least one coding exon. To implement this, we need to have the coding exons annotated for each gene. Here is how you get that gene annotation file. This page is intended to support the code in [this Jupyter notebook](https://github.com/keoughkath/ExcisionFinder/blob/master/preprocessing/get_gene_list/get_gene_list.ipynb)

Settings for UCSC browser to get NCBI RefSeq annotations for GrCh37:

![](http://lighthouse.ucsf.edu/public_files_no_password/excisionFinderData_public/github_images/ucsc_refseq_grch37_settings.png)

Settings for UCSC browser to get NCBI RefSeq annotations for GrCh38:

![](http://lighthouse.ucsf.edu/public_files_no_password/excisionFinderData_public/github_images/ucsc_refseq_grch38_settings.png)

We have tested this with human reference genome GrCh37 and GrCh38. 

Other instructions are in the Jupyter notebook. Please don't hesitate to contact us with any issues/questions. 