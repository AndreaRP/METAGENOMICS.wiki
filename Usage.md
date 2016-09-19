# Usage

### Pssst... 
The first steps in order to use this software are installing all it's [[Dependencies]] and generating the [[References]] it will use when running.

Once those previous steps are taken, you can start analyzing your samples. Take a look at the [[Directory Structure]] in order to understand how the analysis output is organized. All the directories of the analysis are created automatically except for ANALYSIS/00-reads, where you should place your raw _fastq.gz_ files. Also all the directories below REFERENCES must be exactly as they appear on the [[Directory Structure]], including the file names. In the [[References page|References]] you will find all the necessary steps to create the structure.

## All set? 
Great! So you have made sure you have everything you need to make this run. Let's run it!. The gist of the analysis is as follows:

1. Quality analysis of the raw sample reads. [[preprocessing.sh]]
2. Read trimming (quality control).
3. Quality analysis of the trimmed reads.


