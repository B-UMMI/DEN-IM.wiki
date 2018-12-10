## Dependencies:

Before installing DEN-IM, a few dependencies must be installed in your system:

* Nextflow

Nextflow (version 0.26.x or higher) can be used on any POSIX compatible system (Linux, OS X, etc). It requires BASH and Java 8 (or higher) to be installed. More instructions are available [here](https://www.nextflow.io/docs/latest/getstarted.html).

* Container Engine

All components of DEN-IM are executed in docker containers, which means that you’ll need to have a container engine installed. The container engines available are the ones supported by Nextflow:
    - [Docker](https://www.nextflow.io/docs/latest/docker.html),
    - [Singularity](https://www.nextflow.io/docs/latest/singularity.html),
    - Shifter (undocumented)

If you already have any one of these installed, you are good to go as the provided docker containers are compatible with all engines available. If not, you’ll need to install one.

If you want a local installation of DEN-IM, you can clone this repository with `git clone https://github.com/assemblerflow/DEN-IM.git`, and all files will e cloned to your local machine.
Alternatively, you can run DEN-IM directly with nextflow with the command `nextflow run assemblerflow/DEN-IM`.

More information on how to execute DEN-IM in available in the [How to Run DEN-IM](https://github.com/assemblerflow/DEN-IM/wiki/How-to-Run-DEN-IM) page.



