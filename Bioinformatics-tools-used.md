* [FastQC](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/) – quality assessment and visualization of high-throughput sequence data
  * we used v0.11.9
* [BBDuk](https://jgi.doe.gov/data-and-tools/bbtools/bb-tools-user-guide/bbduk-guide/) – quality trimming and filtering (part of the [bbmap](https://sourceforge.net/projects/bbmap/) tool set)
  * we used v38.76
* [SPAdes](http://cab.spbu.ru/software/spades/) – an expansive assembler ([publication](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3342519/))
  * we used v3.14.0
* [CheckM](https://github.com/Ecogenomics/CheckM/wiki) – a set of tools for assessing the quality of genomes ([publication](https://genome.cshlp.org/content/25/7/1043.full))
  * we used v1.1.2
* [Bioinformatic Tools (bit)](https://github.com/AstrobioMike/bioinf_tools#bioinformatics-tools-bit) – small set of helper scripts
  * we used v1.4.71
* [GToTree](https://github.com/AstrobioMike/GToTree/wiki) – a user-friendly workflow for phylogenomics ([publication](https://doi.org/10.1093/bioinformatics/btz188))
  * we used v1.4.11
* [Interactive Tree of Life](https://itol.embl.de/) – a web-hosted tree visualization program ([publication](https://academic.oup.com/nar/article/47/W1/W256/5424068))
* [RAST](http://rast.theseed.org/FIG/rast.cgi) – fully automated service for annotating bacterial and archaeal genomes ([publication](https://bmcgenomics.biomedcentral.com/articles/10.1186/1471-2164-9-75))

## How we installed everything
We used the wonderful package and environment manager [conda](https://conda.io/en/latest/) to install all of the tools we needed. There is [excellent documentation](https://conda.io/projects/conda/en/latest/user-guide/index.html) available from the developers, and to get started, you can install a light-weight version called *miniconda* for your appropriate system, which can be found [here](https://conda.io/en/latest/miniconda.html).  

Once conda is installed, here is the line that created our "assembly" conda environment:

```
conda create -y -n assembly -c conda-forge -c bioconda -c defaults -c astrobiomike \
             fastqc bbmap spades checkm-genome bit gtotree python=3.7
```