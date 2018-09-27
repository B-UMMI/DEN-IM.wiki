DEN-IM is a user-friendly automated workflow that enables the analysis of metagenomic or targeted sequencing data for the identification, serotyping and genotyping, and phylogenetic analysis of DENV.

It provides a set of default parameters and directives, derived from our own analysis experience, to make the execution of the workflow as simple.

Users can customize the workflow execution either by using command line options or by modifying a simple plain-text configuration file (`params.config`), where parameters are set as key-value pairs. 
The version of tools used can also be changed by providing new container tags in the appropriate configuration file (`containers.config`), as well as the resources for each process (`resources.config`). 

## 1. Download the example data
TODO - Save the data in a directory named `fastq`. 

## 2. Set the parameters in `nextflow.config` file

The raw sequencing data files are saved inside a folder named `fastq`, located in the repository folder. 
The first step will be to check the running parameters in `nextflow.config` file. Inside you can find all the parameters for the DEN-IM execution. 

If we do the command `head params.config`, this is the output:

`$ head params.config `
`params {`

        `fastq = 'fastq/*_{1,2}.*'`

        `/*`
        `Component 'integrity_coverage_1_1'`
        `---------------------------------`
        `*/`
        `genomeSize_1_1 = 0.012`
        `minCoverage_1_1 = 15`

We will alter the minimum coverage to `30` by altering the value in the `minCoverage_1_1`parameter by using your favorite document editor. 
The rest of the parameters will be left with their default values. 

## 3. Set the resources in the `resources.config` file

You can view and adjust the resources to be used by each process in the DEN-IM workflow by altering the `resources.config` file. For the sake of simplicity we will leave this file as is. 

`$ head resources.config  `
`process {`

        `$fastqc_1_2.cpus = 2`
        `$fastqc_1_2.memory = '4GB'`
        `$trimmomatic_1_2.cpus = 2`
        `$trimmomatic_1_2.memory = { 4.GB * task.attempt }`
        `$filter_poly_1_3.cpus = 1`
        `$filter_poly_1_3.memory = { 4.GB * task.attempt }`
        `$bowtie_1_4.memory = {5.Gb*task.attempt}`
        `$bowtie_1_4.cpus = 4`

## 4. Set the containers in the `containers.config` file

The Docker containers that are used by the workflow are listed in the `containers.config` file. We do not recommend this file to be altered as some images contain necessary databases for the functioning of the workflow. 

`$ head containers.config `
`process {`

        `$fastqc_1_2.container = "flowcraft/fastqc:0.11.7-1"`
        `$trimmomatic_1_2.container = "flowcraft/trimmomatic:0.36-1"`
        `$filter_poly_1_3.container = "flowcraft/prinseq:0.20.4-1"`
        `$bowtie_1_4.container = "flowcraft/bowtie_dengue:2-1"`
        `$bowtie_build_1_4.container = "flowcraft/bowtie_dengue:2-1"`
        `$retrieve_mapped_1_5.container = "flowcraft/bowtie2_samtools:1.0.0-1"`
        `$remove_host_1_6.container = "flowcraft/remove_host:2-0.1"`
        `$va_spades_1_7.container = "flowcraft/viral_assembly:0.1-1"`

## 5. Executing the DEN-IM workflow

If you have all the necessary dependencies installed [see Getting Started](https://github.com/assemblerflow/DEN-IM/wiki/Getting-started), you can execute the Den-IM workflow with the following command:

`nextflow run DEN-IM.nf -resume -profile Docker`

For nextflow execution options please consult [this link](). We recommend using the `-resume` option to resume a previous nextflow execution without loosing previous progress. We're running nextflow with Docker, so we set the `-profile Docker` option. 





