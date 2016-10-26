Results are presented in html to make them easy to navigate and understand. To generate the html files you must run the [generate_results.sh](https://github.com/AndreaRP/METAGENOMICS/blob/TFM/generate_results.sh) script. This will generate all the utils (css, js, img...) and necessary html files:

* [summary.html](https://github.com/AndreaRP/METAGENOMICS/wiki/summary.html): File with the samples overview. 

* [samples.html](https://github.com/AndreaRP/METAGENOMICS/wiki/samples.html): File with a detailed by sample and by organism results.

* [quality.html](https://github.com/AndreaRP/METAGENOMICS/wiki/quality.html): File with the analysis quality report.

* [info.html](): File with information about the results, and access to this wiki.

 The report should be opened with an updated web browser



1. Create a new folder inside 99-stats named data and move all the sample reports inside

2. Copy the css and js directories inside 99-stats

3. Copy the template file inside 99-stats.

3. From inside 99-stats execute:

    `perl path/to/listFastQCReports.pl ./data > table.html`


    `perl path/to/createHTML.pl`

The formated html report can be accessed through report.html. The table.html and template.html files can be deleted now.