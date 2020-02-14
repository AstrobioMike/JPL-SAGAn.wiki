**This page holds the general overview of our process of going from raw reads through to analyzing an assembled genome.**

---
[PAPER Draft](https://docs.google.com/document/d/1srqD6Tszb7YqhjyskS6Eo7raFhWt9TEr5_T5ppsMywQ/edit?usp=sharing)

[Workshop Data](https://docs.google.com/spreadsheets/d/1Ium6WpG6KScZjyTYVGif0G5k_KAazegtH-7K232p0Ys/edit?usp=sharing)




[Intro presentation](https://docs.google.com/presentation/d/13VtUTFRrux1BqN21bmvlFE6w_nb9QVJoVQOMfx_y-XI/edit?usp=sharing)


Processing code specific to each genome can be found below. Feel free to try to build the commands needed yourself and/or follow along on your appropriate genome page and copy-and-paste at will. This isn't a typing test, it's more about overall concepts 🙂

[Group 1 – DSM-105190](DSM-105190-example-code)  
[Group 2 – DSM-105191](DSM-105191-example-code)  
[Group 3 – DSM-105192](DSM-105192-example-code)  
[Group 4 – MER-111](MER-111-example-code)  
[Group 5 – MER-TA-151](MER-TA-151-example-code)  

---

Our general steps include:

1. [Quality-trimming and filtering](Bacterial-WGS-assembly-and-analysis-overview#1-quality-trimming-and-filtering)
2. [Assembly](Bacterial-WGS-assembly-and-analysis-overview#2-assembly)
3. [Evaluation and assigning taxonomy](Bacterial-WGS-assembly-and-analysis-overview#3-evaluation-and-assigning-taxonomy)
4. [Making a tree](Bacterial-WGS-assembly-and-analysis-overview#4-making-a-tree)
5. [Annotation](Bacterial-WGS-assembly-and-analysis-overview#5-annotation)


## 1. Quality-trimming and filtering
We are using [BBDuk](https://jgi.doe.gov/data-and-tools/bbtools/bb-tools-user-guide/bbduk-guide/) to quality-trim (trim bad parts off of reads) and filter (completely throw away some reads) our raw reads. BBDuk is part of the [bbmap](https://sourceforge.net/projects/bbmap/) tool set, which holds a lot of useful tools. Another popular read trimming and filtering tool is [trimmomatic](http://www.usadellab.org/cms/?page=trimmomatic). And though we are not able to spend the time on it here, there are tools to help with visualizing read quality, which can help guide how we do our quality-trimming and filtering. One very popular and easy to use one is [FastQC](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/). 

## 2. Assembly
We are using [SPAdes](http://cab.spbu.ru/software/spades/) to perform our isolate genome assembly. SPAdes is a very popular assembler for isolates and mixed communities, both DNA and RNA, and is capable of incorporating long-read sequencing information also if it is available. Another popular assembler in the microbial world is [MEGAHIT](https://github.com/voutcn/megahit#megahit).

## 3. Evaluation and assigning taxonomy
There are many ways to assess the quality of an assembly, and no one way tells us everything we might want to know. We will be using a small helper script from a [Bioinformatic Tools (bit)](https://github.com/AstrobioMike/bioinf_tools#bioinformatics-tools-bit) (`bit-summarize-assembly`) that quickly reports some basic assembly summary stats. Then we will be assessing the quality of the assembly in terms of a bacterial genome, which we expect it to be, with [CheckM](https://github.com/Ecogenomics/CheckM/wiki). And though we don't have the ability to run it altogether here, we used the **G**enome **T**axonomy **D**ata**b**ase **t**ool **k**it [GTDB-tk](https://github.com/Ecogenomics/GTDBTk#gtdb-tk) to assign taxonomy to our genome assemblies. 

## 4. Making a tree
We are using a program called [GToTree](https://github.com/AstrobioMike/GToTree/wiki) in order to make a phylogenomic tree to see where our new genomes are in relation to representative genomes from NCBI of close neighbors. We are then using the [**I**nteractive **T**ree **o**f **L**ife (iToL) website](https://itol.embl.de/upload.cgi) to quickly visualize our new trees.  

## 5. Annotation
We are uploading our genome assemblies to [RAST](http://rast.theseed.org/FIG/rast.cgi) (**R**apid **A**nnotation using **S**ubsystem **T**echnology) to perform our genome annotation. Assemblies generated in very much the same way for these isolates have already been uploaded to NCBI, so we need to use those for our manuscript. So here we can download the NCBI-archived assemblies of our isolates we are going to upload to RAST for annotation by clicking on the appropriate genome.

[RAST Guide](https://docs.google.com/document/d/1XoevsF63Aq7yxR1BIisKfmtgLmkLtWZZoddu1GYy0QY/edit?usp=sharing)

[Group 1 – DSM-105190 RefSeq fasta file](https://github.com/AstrobioMike/JPL-SAGAn/raw/master/refseq-assemblies/DSM-105190-GCF_003429095.1_ASM342909v1_genomic.fna.gz)  

[Group 2 – DSM-105191 RefSeq fasta file](https://github.com/AstrobioMike/JPL-SAGAn/raw/master/refseq-assemblies/DSM-105191-GCF_003429085.1_ASM342908v1_genomic.fna.gz)  

[Group 3 – DSM-105191 RefSeq fasta file](https://github.com/AstrobioMike/JPL-SAGAn/raw/master/refseq-assemblies/DSM-105192-GCF_003429105.1_ASM342910v1_genomic.fna.gz)  

[Group 4 – MER-111 RefSeq fasta file](https://github.com/AstrobioMike/JPL-SAGAn/raw/master/refseq-assemblies/MER-111-GCF_008710135.1_ASM871013v1_genomic.fna.gz)  

[Group 5 – MER-TA-151 RefSeq fasta file](https://github.com/AstrobioMike/JPL-SAGAn/raw/master/refseq-assemblies/MER-TA-151-GCF_008710145.1_ASM871014v1_genomic.fna.gz)