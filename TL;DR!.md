You want to get straight to the point? We got you!

1. Install [Nextflow](https://www.nextflow.io/docs/latest/getstarted.html) and Container Engine (like [Docker](https://www.nextflow.io/docs/latest/docker.html) or [Singulatiry](https://www.nextflow.io/docs/latest/singularity.html))

2. Clone the DEN-IM repository 
`git clone https://github.com/B-UMMI/DEN-IM.git`

3. Execute the DEN-IM workflow
`nextflow run DEN-IM.nf --fastq /path/to/input/files/*_{1,2}.*`

OR

2. Run the DEN-IM workflow directly with nextflow
`nextflow run B-UMMI/DEN-IM --fastq /path/to/input/files/*_{1,2}.*`
