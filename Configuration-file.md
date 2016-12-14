Before starting the analysis you must create a [configuration file](https://github.com/AndreaRP/METAGENOMICS/blob/config/pikaVirus.config) with the following information and save it as _pikaVirus.config_ inside the directory where you are executing the workflow.     

### workingDir="/absolute/path/to/your/chosen/directory/"     
Full path to the directory where the whole analysis will take place. It is optional and not used in the workflow, but it can make the config file cleaner.        
### analysisDir="/absolute/path/to/your/analysis/directory/"       
Full path to your analysis directory. The analysis directory must contain a directory named 00-reads with all the raw reads you want to analyse. The raw reads can be gzipped or not, but must be paired end and with a file name with the following structure:        
<html>sampleName_*_R1__*.fastq.gz</html>             
<html>sampleName_*_R2__*.fastq.gz</html>            




