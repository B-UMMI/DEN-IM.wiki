You want to get straight to the point? We got you!

1. Install [Nextflow](https://www.nextflow.io/docs/latest/getstarted.html) and Container Engine (like [Docker](https://www.nextflow.io/docs/latest/docker.html) or [Singulatiry](https://www.nextflow.io/docs/latest/singularity.html))

2. Clone the DEN-IM repository 
`git clone https://github.com/assemblerflow/DEN-IM.git`

3. Execute the DEN-IM workflow
`nextflow run DEN-IM.nf`

OR

2. Run the DEN-IM workflow directly with nextflow
`nextflow run assemblerflow/DEN-IM`

We assume your read data is in the `fastq` folder in the execution directory! If not, alter the DEN-IM behaviour with the `--fastq` option:
`nextflow run DEN-IM.nf --fastq "PATH\TO\READ\DATA\*_{1,2}.fq.gz"`