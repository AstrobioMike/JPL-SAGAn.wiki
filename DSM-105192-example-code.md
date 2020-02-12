## Setting up our starting environment
**Activate conda environment**
```
conda activate assembly
```

**Create and enter a new working directory**
```
cd
mkdir DSM-105192_assembly/
cd DSM-105192_assembly/
```

**Make a directory for the raw reads and copy them over**
```
mkdir raw_reads
cp /opt/workshop-genome-raw-data/DSM-105192_?.fastq.gz raw_reads/
```

## Quality-trimming and filtering

Sometimes it can be helpful to visualize the quality of our reads in order to help us decide how to quality-trim and filter them. [FastQC](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/) is one commonly used program for doing that. Here we're going to make a directory to hold the output from that, and then run the program on our forward and reverse raw reads.

```
mkdir fastqc_output/
fastqc -o fastqc_output/ -t 2 raw_reads/DSM-105192_1.fastq.gz raw_reads/DSM-105192_2.fastq.gz
```

This produces an html file for each read set that we can open on our local computers. We can either download them through our Jupyter web interface, or we can download the results with [**this link here**](https://github.com/AstrobioMike/JPL-SAGAn/raw/master/downloadable-results/DSM-105192-fastqc-files.zip). 

>**NOTE:** Whenever there is a `\` at the end of some of the lines like in the `bbduk.sh` command below, that can be ignored. It is just there so the command can be copy-and-pasted with no errors. The `\` is a special character telling the command line to ignore the return character that immediately follows it. If that `\` weren't there, the computer would be trying to execute the command before we finished entering all the arguments.


```
mkdir trimmed_reads/

bbduk.sh -Xmx29g in=raw_reads/DSM-105192_1.fastq.gz \
         in2=raw_reads/DSM-105192_2.fastq.gz \
         out1=trimmed_reads/DSM-105192_1.bbduk.fq.gz \
         out2=trimmed_reads/DSM-105192_2.ddbuk.fq.gz \
         ktrim=l qtrim=rl trimq=10 minlength=80 \
         ref=/opt/miniconda3/envs/assembly/opt/bbmap-38.76-0/resources/adapters.fa
```

## Assembly

```
spades.py -o DSM-105192.spades --isolate -1 trimmed_reads/DSM-105192_1.bbduk.fq.gz \
          -2 trimmed_reads/DSM-105192_2.ddbuk.fq.gz -t 24 -m 48
```

## Evaluation

**Putting our primary assembly output fasta into its own directory**
```
mkdir assembly_fasta
cp DSM-105192.spades/contigs.fasta assembly_fasta/DSM-105192-spadescontigs.fa
```

**Taking a quick look at some assembly summary stats**
```
bit-summarize-assembly -i assembly_fasta/DSM-105192-spadescontigs.fa
```

**Assessing genome quality**
```
mkdir checkm_output

checkm lineage_wf -t 20 -x spadescontigs.fa assembly_fasta/ checkm_output/ \
                  --tab_table -f checkm-quality-est-out.tsv
                  
cat checkm-quality-est-out.tsv
```

**Or we can use** `column` **like this to try to organize by column for us**
```
column -ts $'\t' checkm-quality-est-out.tsv
```

**Copying over taxonomy results**
```
cp /opt/workshop-genome-results/DSM-105192_assembly/DSM-105192-tax.tsv .

cat DSM-105192-tax.tsv
```

## Making a tree
**Grabbing all NCBI RefSeq high-quality assembly accessions for the family Bacillaceae**  
  
*Don't worry about this ugly* `esearch` *command. None of us remember how to do this part off the top of our heads* 😊  

```
esearch -query 'Bacillaceae[ORGN] AND "latest refseq"[filter] AND \
        "complete genome"[filter] AND \
        ("reference genome"[filter] OR "representative genome"[filter]) AND \
        (latest[filter] AND all[filter] NOT anomalous[filter])' -db assembly | \
        esummary | xtract -pattern DocumentSummary -def "NA" \
        -element AssemblyAccession > refseq_accessions.txt
```

**Adding a Staphylococcus we can use to root the tree**
```
echo "GCF_000007645.1" >> refseq_accessions.txt
```

**Putting our genome location into a text file**
```
ls assembly_fasta/* > our-input-genome-files.txt
```

**Creating tree with our new genome and references**
```
GToTree -a refseq_accessions.txt -f our-input-genome-files.txt -H Firmicutes \
        -t -L Genus,Species -j 20 -o Bacillaceae-DSM-105192-GToTree-out
```

**Making a color mapping file to highlight our new genome when viewing the tree**
```
echo "DSM-105192-spadescontigs" > ids-to-color.txt

gtt-gen-itol-map -g ids-to-color.txt -o iToL-colors.txt
```

We can download our tree and color file to our local computers through the Jupyter web interface, or we can download them by clicking [**this link here**](https://github.com/AstrobioMike/JPL-SAGAn/raw/master/downloadable-results/DSM-105192-tree-files.zip).

---

After we download our tree and color-mapping files to our local computers, we are going to load them into the [**I**nteractive **T**ree **o**f **L**ife (iToL) website](https://itol.embl.de/upload.cgi) to quickly visualize them. We can simply drag and drop the tree file (*-GToTree-out.tre) onto [the upload page](https://itol.embl.de/upload.cgi), and then once the tree loads we can drag and drop the color file (*-iToL-colors.txt) on top of it 🙂