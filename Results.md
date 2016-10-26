Results are presented in html to make them easy to navigate and understand. To generate the html files you must run the [generate_results.sh](https://github.com/AndreaRP/METAGENOMICS/blob/TFM/generate_results.sh) script. This will generate all the utils (css, js, img...) and necessary html files:

* [summary.html](https://github.com/AndreaRP/METAGENOMICS/wiki/summary.html): File with the samples overview. 

* [samples.html](https://github.com/AndreaRP/METAGENOMICS/wiki/samples.html): File with a detailed by sample and by organism results.

* [quality.html](https://github.com/AndreaRP/METAGENOMICS/wiki/quality.html): File with the analysis quality report.

* [info.html](): File with information about the results, and access to this wiki.


The report should be opened with an updated web browser
# Results
## Usage

###### [generate_results.sh](https://github.com/AndreaRP/METAGENOMICS/blob/TFM/generate_results.sh)

`bash generate_results.sh`


Note: To run this script you must have generated the sample name list with [[Sample Name list generator]] and all the analysis steps.

## In a nutshell...
  - 1. Copies web utilities into RESULTS/ (css, img, js...). 
  - 2. Generate [info.html](https://github.com/AndreaRP/METAGENOMICS/wiki/info.html).
  - 3. Generate quality reports of each sample. (with [listFastQCReports.pl](https://github.com/AndreaRP/METAGENOMICS/blob/TFM/html/quality/listFastQCReports.pl) and [createHTML.pl](https://github.com/AndreaRP/METAGENOMICS/blob/TFM/html/quality/createHTML.pl)).
  - 4. Generate quality web page.
  - 5. Generates merged results table (with [mergeResults.R](https://github.com/AndreaRP/METAGENOMICS/blob/TFM/mergeResults.R)).
  - 6. Generates results web table for each sample and organism. (with script [createResultHtml.sh](https://github.com/AndreaRP/METAGENOMICS/blob/TFM/createResultHtml.sh)).
  - 7. Generates statistics of each sample and organism(with script [statistics.sh](https://github.com/AndreaRP/METAGENOMICS/blob/TFM/statistics.sh)).
  - 8. Generates result summary page.

Note: This script must be run after [[assemblying|Assembly]] the reads into contigs.

##I/O
- **Arguments**:
  - $1 (sampleDir) = Directory with the sample analysis. (ANALYSIS/xx-organism/sampleName/)
  - $2 (refDB) = Directory where the blast db is located. (REFERENCES/ORGANISM_GENOME_REFERENCE/BLAST)

- **Input Files**: (In ANALYSIS/xx-organism/sampleName/contigs/)
  - sampleContig: fasta file with the contigs to be used as queries in blast.

- **Output files**: (In ANALYSIS/xx-organism/sampleName/blast/)
  - sampleName_blast_log.log: log file for the blast run.
  - sampleName_BLASTn.blast: hit file of the blast.
  - sampleName_BLASTn_filtered.blast: hit file of the blast filtered by % id >90% and query sequence length > 100bp.

