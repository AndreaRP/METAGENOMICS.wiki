Results are presented in html to make them easy to navigate and understand. For the web page to function properly it must be placed in the same directory as the js, css and img folder.

To create the quality html:


1. Create a new folder inside 99-stats named data and move all the sample reports inside

2. Copy the css and js directories inside 99-stats

3. Copy the template file inside 99-stats.

3. From inside 99-stats execute:

    `perl path/to/listFastQCReports.pl ./data > table.html`


    `perl path/to/createHTML.pl`

The formated html report can be accessed through report.html. The table.html and template.html files can be deleted now.