# Quick Start

1. Install [`Nextflow`](https://www.nextflow.io/docs/latest/getstarted.html#installation)(For PHX `v2.2.1` use `>=v25.10.2`)

<!-- (`>=24.01.0,<25.04.2`). --> 

   There are several options for install if you do not already have it on your system:

   * Install into conda environment, which will require a version of Anaconda to be installed on your system.

       ```console
       mamba create -n nextflow -c bioconda nextflow=25.10.2  
       ```

      <!---```console
       mamba create -n nextflow -c bioconda -c conda-forge nf-core=2.2 nextflow=21.10.6 git=2.35.0 openjdk=8.0.312 graphviz
       ```--->

   * If you prefer a to use `curl` or `wget` for install see the [Nextflow Documentaiton](https://www.nextflow.io/docs/latest/getstarted.html) 

2. Install [`Docker`](https://docs.docker.com/engine/installation/) or [`Singularity >=3.8.0`](https://www.sylabs.io/guides/3.0/user-guide/) for full pipeline reproducibility. 

3. Download kraken database that is required for the kraken2 subworkflow of PHoeNIx.

For PHoeNIx >=2.0.0 you will need to download the public Standard-8 version kraken2 database **created on or after March 14th, 2023** from [Ben Langmead's github page](https://benlangmead.github.io/aws-indexes/k2). **You CANNOT use an older version of the public kraken databases** 

4. (optional) If you installed nextflow via a conda environment activate the nextflow environment with:  

   ```console
   conda activate nextflow
   ```

6. Run PHoeNIx on a test sample loaded with the package with a single command:

    ```console
    nextflow run cdcgov/phoenix -r v2.1.1 -profile <singularity/docker/custom>,test --mode PHOENIX --kraken2db $PATH_TO_DB
    ```

Note that this command clones (downloads) the repo to `~/.nextflow/assets/cdcgov/phoenix`. See [below](https://github.com/cdcent/phoenix/wiki/Dependencies-and-Install#install-phoenix) for how to clone and have the software downloaded to a different location. 

    > * The pipeline comes with config profiles called `docker` and `singularity` which instruct the pipeline to use the named tool for software management. For example, `-profile test,docker`.
    > * Please check [nf-core/configs](https://github.com/nf-core/configs#documentation) to see if a custom config file to run nf-core pipelines already exists for your Institute. If so, you can simply use `-profile <institute>` in your command. This will enable either `docker` or `singularity` and set the appropriate execution settings for your local compute environment.
 

7. Start running your own analysis with a [samplesheet](https://github.com/cdcent/phoenix/wiki/Running-PHoeNIx#samplesheet-input)!

    ```console
    nextflow run cdcgov/phoenix -profile <singularity/docker/custom> --mode PHOENIX --input <path_to_samplesheet.csv> --kraken2db $PATH_TO_DB
    ```

# All the Details
## Install and Set up Dependencies

### 1. Install [`Nextflow`](https://www.nextflow.io/docs/latest/getstarted.html#installation) (For PHX v2.2.1 use `>=v25.10.2`). 

   There are several options for install if you do not already have it on your system:

   * Use `curl` or `wget` for install see the [Nextflow Documentation](https://www.nextflow.io/docs/latest/getstarted.html)  

   * A good way to install Nextflow is with conda or [mamba](https://anaconda.org/conda-forge/mamba). Mamba is much faster so we would recommend that. 
   This will require installation of Anaconda first. A short tutorial on Anaconda and its set up can be found [here] 
   (https://jvhagey.github.io/Tutorials/mydoc_Installation.html).  

     If you need mamba installed and you already have anaconda on your system run:

        ```console
        conda install -c conda-forge mamba
        ```

     To install Nextflow run:

        ```console
        mamba create -n nextflow -c conda-forge -c bioconda nextflow=25.10.2  
        ```

     Then you can activate the environment with:  

       ```console
       conda activate nextflow
       ```

       ```diff
       - You will run PHoeNIx from inside this environment!
       ```  

### 2. Configuring Nextflow for command-line interface (CLI) users

Configuration will be needed so that Nextflow knows how to fetch the required software. This is usually done in the form of a config profile. You can chain multiple config profiles in a comma-separated string.  

- The pipeline comes with config profiles called `docker` and `singularity` which instruct the pipeline to use the named tool for software management. For example, `-profile test,docker`.
- Please check [nf-core/configs](https://github.com/nf-core/configs#documentation) to see if a custom config file to run nf-core pipelines already exists for your Institute. If so, you can simply use `-profile <institute>` in your command. This will enable either `docker` or `singularity` and set the appropriate execution settings for your local compute environment.
- If you are using `singularity` and are persistently observing issues downloading Singularity images directly due to timeout or network issues, you can use the `--singularity_pull_docker_container` parameter to pull and convert the Docker image instead. Alternatively, you can use the [`nf-core download`](https://nf-co.re/tools/#downloading-pipelines-for-offline-use) command to download images first, before running the pipeline. Setting the [`NXF_SINGULARITY_CACHEDIR` or `singularity.cacheDir`](https://www.nextflow.io/docs/latest/singularity.html?#singularity-docker-hub) Nextflow options enables you to store and re-use the images from a central location for future pipeline runs.  
  - To add `NXF_SINGULARITY_CACHEDIR` to your bash profile run the following:
    1. Open your `~/.bash_profile` by running `nano ~/.bash_profile` or some other text editor that isn't nano. 
    2. Inside the `~/.bash_profile` add the following lines
     ```console
     export NXF_SINGULARITY_CACHEDIR=/$PATH/Singularity_Containers
     export PATH
     ```
    3. Here $PATH is the full path to where you want to store the folder. You can name `Singularity_Containers` folder whatever you want. You will need to restart your terminal or run `source ~/.bash_profile` to allow nextflow to see the new path. 

### 3. Installing Container Software

Install [`Docker`](https://docs.docker.com/engine/installation/) or [`Singularity`](https://www.sylabs.io/guides/3.0/user-guide/)

### 3. Download Database files for Kraken2

* For PHoeNIx >=2.0.0 you will need to download the public Standard-8 version kraken2 database **created on or after March 14th, 2023** from [Ben Langmead's github page](https://benlangmead.github.io/aws-indexes/k2). **You CANNOT use an older version of the public kraken databases** on Ben Langmead's github page. We thank @BenLangmead and @jenniferlu717 for taking the time to include an extra file in public kraken databases created after March 14th, 2023 to allow them to work in PHoeNIx!

## Run PHoeNIx  

To run PHoeNIx there are two options the difference being where you want it installed:  

1. Install the latest version via cloning PHoeNIx github repo into a folder of your choosing:

   ```console
   cd $PATH_TO_INSTALL
   git clone https://github.com/CDCgov/phoenix 
   ```

   If you want to run a particular version then you can download that using the `-b` argument like this (example with v2.2.1):

   ```console
   git clone -b v2.2.1 https://github.com/CDCgov/phoenix 
   ```

   Then you can run it (make sure you activate your conda environment first, if that is how nextflow is installed!):

   ```console
   nextflow run $PATH_TO_INSTALL/phoenix/main.nf --mode PHOENIX -profile <singularity/docker/custom> --input <path_to_samplesheet.csv> --kraken2db $PATH_TO_DB
   ```

2. Alternatively, PHoeNIx run directly (will download to `~/.nextflow/assests/cdcgov/phoenix`):

   ```console
   nextflow run cdcgov/phoenix --mode PHOENIX -profile <singularity/docker/custom> --input <path_to_samplesheet.csv> --kraken2db $PATH_TO_DB
   ```  

   Running PHoeNIx this way means it will just pull the version specified with `-r` on github to run and it will be installed into `~/.nextflow/assets/cdcgov/phoenix`.

## Testing Install

To test that the pipeline was installed and configured correctly run the following by running either:

   ```console
   nextflow run phoenix/main.nf -profile test,<singularity/docker/custom> --mode PHOENIX --kraken2db $PATH_TO_DB
   ```

   or 

   ```console
   nextflow run cdcgov/phoenix -profile test,<singularity/docker/custom> --mode PHOENIX --kraken2db $PATH_TO_DB
   ```

This command will run the pipeline on preloaded data. If all goes well you should see some output that looks like this:

![run output](https://github.com/cdcgov/phoenix/blob/main/images/Phoenix_run.PNG)

As you can see from the screenshot this takes ~18mins to run 🐢. This is because the test is limited to 2 cpus. If you want to speed it up into 🐇 mode go into [phoenix/conf/test.config](https://github.com/cdcgov/phoenix/blob/master/conf/test.config) and increase the `max_cpus` parameter and save the file before running. Notice there are some steps that aren't run in this pipeline, specifically some SPADES_WF stats, these will only run if you have a sample fail SPAdes where contigs are created, but not scaffolds, so the this behaviour is normal. 

# Version notes:
These are noted differences in phx requirements, params and input, if you must use an old version. BUT PHX has [so many cool new features and improvements in new versions](https://github.com/CDCgov/phoenix/releases) so we always suggest you use the latest stable version found in the main branch!

## Modes vs profiles

For PHX <v2.1.1:

    ```console
    nextflow run cdcgov/phoenix -profile <singularity/docker/custom> -entry PHOENIX --input <path_to_samplesheet.csv> --kraken2db $PATH_TO_DB
    ```
## Dependency versions
PHX v2.2.1 use Nextflow >=v25.10.2 --> v24.10.5 produced an [error](https://github.com/CDCgov/phoenix/issues)

PHX <v2.1.1
* Use [`Nextflow`](https://www.nextflow.io/docs/latest/getstarted.html#installation) (`>=21.10.3,<24.01.0`).  

* To create conda environment to run  
       ```console
       mamba create -n nextflow -c bioconda nextflow=21.10.6  
       ```

## Nextflow Notation
* Nextflow's use of `-entry` has been [deprecated since nextflow v24.10.0](https://www.nextflow.io/docs/latest/reference/cli.html). So as of v2.2.0 PHX has transitioned to using the parameter `--mode` so use `--mode PHOENIX' rather than '-entry PHOENIX` 

## Kraken2 Database Differences
* For PHoeNIx >=2.0.0 you will need to download the public Standard-8 version kraken2 database **created on or after March 14th, 2023** from [Ben Langmead's github page](https://benlangmead.github.io/aws-indexes/k2). **You CANNOT use an older version of the public kraken databases** on Ben Langmead's github page. We thank @BenLangmead and @jenniferlu717 for taking the time to include an extra file in public kraken databases created after March 14th, 2023 to allow them to work in PHoeNIx!
  * For PHoeNIx >=1.1.1 you will need to download the public Standard-8 version kraken2 database created on May 17, 2021 from [Ben Langmead's github page](https://benlangmead.github.io/aws-indexes/k2). The download link is https://genome-idx.s3.amazonaws.com/kraken/k2_standard_8gb_20210517.tar.gz.


