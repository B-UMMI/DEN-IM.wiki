- **Output Results**

After completion and as with any other Nextflow pipeline, the output files of all tools in DEN-IM are stored in the `results`in the directory where the workflow was executed. 
It includes the QC'ed read data, the read data after DENV filtering and the amount of sequences that mapped to the reference DENV sequences, the assembled sequences, the ORF sequences, the serotyping and genotyping results, the ORF alignment file and the phylogenetic tree file.
The execution log file for each component, as well as a log file for the execution of the workflow, are also available.  

- **Report**

DEN-IM creates an interactive HTML report, stored in the `pipeline_results` folder in the directory where the workflow was executed. It contains all the information in the results divided into 4 sections: report overview, tables, charts and phylogenetic tree. 
To open the report simply click oh the `pipeline_report.html` file and the report will open on your default browser. To share the report with someone, zip the entire `pipeline_results` folder as the `pipeline_report.html` file won't function without the files inside `src` directory included here.

