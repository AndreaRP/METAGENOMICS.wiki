# DEPENDENCIES
You will need the following software:

* [SPAdes (3.8.0 or superior)](http://bioinf.spbau.ru/spades)
* [QUAST (4.1 or superior)] (http://bioinf.spbau.ru/quast)
* [NCBI_blast + (2.2.3 or superior)] (https://blast.ncbi.nlm.nih.gov/Blast.cgi?PAGE_TYPE=BlastDocs&DOC_TYPE=Download)
* [bedtools (2.25 or superior)] (http://bedtools.readthedocs.io/en/latest/)
* [R (3.2.5 or superior)] (https://www.r-project.org/)
* [bowtie2 (2.2.4 or superior)] (http://bowtie-bio.sourceforge.net/bowtie2/index.shtml)
* [samtools (1.2 or superior)] (http://samtools.sourceforge.net/)
* [FastQC (0.11.3 or superior)] (http://www.bioinformatics.babraham.ac.uk/projects/fastqc/)
* [Trimmomatic (0.33 or superior)] (http://www.usadellab.org/cms/?page=trimmomatic)

All these dependencies must be included in you $PATH for the pipeline to work without code editing.

# REFERENCES
Once you have all necessary dependencies, specially NCBI_blast +, samtools and bowtie, you can procede to generate the references the pipeline will use.


##  Bacteria

1. Download the sequences

###  [16S] (http://greengenes.secondgenome.com/downloads/database/13_5)

 1. Download the multifasta:

`curl 'https://s3.amazonaws.com/gg_sg_web/gg_13_5.fasta.gz' > bact_16S.fasta.gz`

 2. Decompress:

`tar xvzf bact_16S.fasta.gz`


### [Whole Genome] (ftp://ftp.ncbi.nlm.nih.gov/genomes/refseq/bacteria/)

 1. Download the assembly summary file, with a list of all the bacterias included.

`curl 'ftp://ftp.ncbi.nlm.nih.gov/genomes/refseq/bacteria/assembly_summary.txt' > assembly_summary_bacteria.txt`

 2. Get a list of complete and latest sequences.

`awk -F "\t" '$12=="Complete Genome" && $11=="latest"{print $1,$20}' assembly_summary_bacteria.txt > ftpdirpaths_complete_latest.txt`

 3. Download the fasta sequences. 

`cat ftpdirpaths_complete_latest.txt | while read line; do dir='echo $line | cut -d " " -f 1 ';mkdir -p $dir;url='echo $line | cut -d " " -f 2';echo "wget -P $dir $url/*" ; done >> wget_all_bacteria_complete_latest.sh`


WARNING! The last step will create a folder per genome and download several files into it, including nucleotide and protein sequences. Before executing this command please make sure you have sufficient storage space. We advise you create a new directory and execute this command from inside it, that will keep you working space well organized.
