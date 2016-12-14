### - ANALYSIS
####   - 00-reads
     - _sampleName1__\*\_R1\_\*._fastq.gz_
     - _sampleName1__\*\_R2\_\*._fastq.gz_
     - ...
     - _sampleNameN__\*\_R1\_\*._fastq.gz_
     - _sampleNameN__\*\_R2\_\*._fastq.gz_
####   - 01-fastqc
      - sampleName1
      - ...
      - sampleNameN
####    - 02-preprocessing
      - sampleName1
      - ...
      - sampleNameN
####    - 03-preproQC
      - sampleName1
      - ...
      - sampleNameN
####    - 04-noHost
      - sampleName1
      - ...
      - sampleNameN
####    - 05-bacteria
      - sampleName1
        - blast
        - contigs
        - coverage
        - reads
      - ...
      - sampleNameN
        - blast
        - contigs
        - coverage
        - reads
####    - 06-virus
      - sampleName1
        - blast
        - contigs
        - coverage
        - reads
      - ...
      - sampleNameN
        - blast
        - contigs
        - coverage
        - reads
####    - 07-fungi
      - sampleName1
        - blast
        - contigs
        - coverage
        - reads
      - ...
      - sampleNameN
        - blast
        - contigs
        - coverage
        - reads
####    - 08-protozoa
      - sampleName1
        - blast
        - contigs
        - coverage
        - reads
      - ...
      - sampleNameN
        - blast
        - contigs
        - coverage
        - reads
####    - 09-invertebrate
      - sampleName1
        - blast
        - contigs
        - coverage
        - reads
      - ...
      - sampleNameN
        - blast
        - contigs
        - coverage
        - reads
####    - 99-stats
      - sampleName1
        - sampleName1\_prePro\_R1\_fastqc
        - sampleName1\_prePro\_R2\_fastqc
        - sampleName1\_trimmed\_R1\_fastqc
        - sampleName1\_trimmed\_R2\_fastqc
      - ...
      - sampleNameN
        - sampleNameN\_prePro\_R1\_fastqc
        - sampleNameN\_prePro\_R2\_fastqc
        - sampleNameN\_trimmed\_R1\_fastqc
        - sampleNameN\_trimmed\_R2\_fastqc





- REFERENCES
 - HUMAN_GENOME_REFERENCE
   - WG
     - bwt2
       - _hg38.AnalysisSet_    
 - BACTERIA_GENOME_REFERENCE
   - BLAST
      - blastn
        - _BACTERIA_blastn_
    - 16S/
      - bwt2/
        - _16S_
    -  WG/
        - _genome_length.txt_
        - bwt2
          - _WG_
  - VIRUS_GENOME_REFERENCE
     - BLAST
        - blastx
             - _VIRUS_blastx_
        - blastn
             - _VIRUS_blastn_
      - WG
         - _genome_length.txt_
         - bwt2
             - _virus_all_
   - FUNGI_GENOME_REFERENCE
     - BLAST
         - blastn
           - _FUNGI_blastn_
     - WG
         - _genome_length.txt_
         - bwt2
           - _fungi_all_
     - ITS
         - bwt2
           - _ITS_all_
   - INVERTEBRATE_GENOME_REFERENCE
     - BLAST
         - blastn
           - _INVERTEBRATE_blastn_
     - WG
         - _genome_length.txt_
         - bwt2
           - _invertebrate_all_
  - PROTOZOA_GENOME_REFERENCE
     - BLAST
         - blastn
           - _PROTOZOA_blastn_
     - WG
         - _genome_length.txt_
         - bwt2
           - _protozoa_all_