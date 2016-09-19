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

All these dependencies must be included in your $PATH for the pipeline to work without code editing.

# REFERENCES
Once you have all necessary dependencies, specially NCBI_blast +, samtools and bowtie, you can procede to generate the references the pipeline will use.
We strongly advise you to get a look at the Directory Structure our pipeline uses before starting to create the references. 


##  Bacteria

Create a directory named BACTERIA_GENOME_REFERENCES/ and go inside it.


###  [16S] (http://greengenes.secondgenome.com/downloads/database/13_5)

  1. Create a new directory BACTERIA_GENOME_REFERENCES/16S/ and go inside it.

  2. Download the multifasta:

    `curl 'https://s3.amazonaws.com/gg_sg_web/gg_13_5.fasta.gz' > bact_16S.fasta.gz`

  3. Decompress:

     `tar xvzf bact_16S.fasta.gz`


### [Whole Genome] (ftp://ftp.ncbi.nlm.nih.gov/genomes/refseq/bacteria/)

  1. Create a directory BACTERIA_GENOME_REFERENCES/WG/ and go inside it.

  2. Download the assembly summary file, with a list of all the bacterias included.

     `curl 'ftp://ftp.ncbi.nlm.nih.gov/genomes/refseq/bacteria/assembly_summary.txt' > assembly_summary_bacteria.txt`

  3. Get a list of complete and latest sequences.

     `awk -F "\t" '$12=="Complete Genome" && $11=="latest"{print $1,$20}' assembly_summary_bacteria.txt > ftpdirpaths_complete_latest.txt`

  4. Download the fasta sequences. 

     `cat ftpdirpaths_complete_latest.txt | while read line; do dir='echo $line | cut -d " " -f 1 ';mkdir -p $dir;url='echo $line | cut -d " " -f 2';echo "wget -P $dir $url/*" ; done >> wget_all_bacteria_complete_latest.sh`


     WARNING! The step will create a folder per genome and download several files into it, including nucleotide and protein sequences. Before executing this command please make sure you have sufficient storage space. We advise you create a new directory and execute this command from inside it, that will keep you working space well organized. In this example we have created the folder _all_genomes_ for the download.

  5. Create the multifasta file with the genomic data.

     `find BACTERIA_GENOME_REFERENCE/WG/all_genomes/ ! -name '*from_genomic.fna.gz' -name '*_genomic.fna.gz' -exec zcat {} \; > BACTERIA_GENOME_REFERENCE/WG/bacteria_genome_all.fna`

  6. Create multifasta file with proteomic data.

     `find BACTERIA_GENOME_REFERENCE/WG/all_genomes/ -name '*_protein.faa.gz' -exec zcat {} \; > BACTERIA_GENOME_REFERENCE/WG/bacteria_protein_all.faa`

  7. Get length of each sequence

     `samtools faidx BACTERIA_GENOME_REFERENCE/WG/bacteria_genome_all.fna` (generates index: bacteria_genome_all.fna.fai)

     `cut -f1-2 BACTERIA_GENOME_REFERENCE/WG/bacteria_genome_all.fna.fai > BACTERIA_GENOME_REFERENCE/WG/genome_length.txt` 

  8. Create Bowtie2 genome index

    `bowtie2-build REFERENCES/BACTERIA_GENOME_REFERENCE/WG/bacteria_genome_all.fna REFERENCES/BACTERIA_GENOME_REFERENCE/WG/bwt2/bacteria_all`