# Quick Start

1. Install [`Nextflow`](https://www.nextflow.io/docs/latest/getstarted.html#installation) (`>=21.10.3`). **This will require a version of Anaconda to be installed on your system.**

    ```console
   mamba create -n nextflow -c bioconda -c conda-forge nf-core=2.2 nextflow=21.10.6 git=2.35.0 openjdk=8.0.312 graphviz
   ```

2. Install [`Singularity`](https://www.sylabs.io/guides/3.0/user-guide/) for full pipeline reproducibility

3. Clone the PHeoNIx Repository from GitHub

    ```console
    git clone https://github.com/CDCgov/phoenix
    ```

4. Download [Kraken2 hash.k2b database](https://lomanlab.github.io/mockcommunity/mc_databases.html). This is an 32GB folder, so download time will be dependent on your internet speed. **Do NOT try to drag and drop or otherwise add a local copy of your kraken2 database! This often results in pipeline failures due to faulty copying.**
  
    ```console
    cd ~./assets/databases
    ```
   
    ```console
    wget -c https://refdb.s3.climb.ac.uk/kraken2-microbial/hash.k2d
    ```

5. Email (@cdc.gov) to request access to the sharefile link and provide the email address to send invite to.

6. Download the additional databases from the CDC sharefile link. You should be in the databases directory. If not, please change to the databases directory:

    ```console
    cd ~./assets/databases
    ```

   Download the tarball (type of zipped file) of RefSEQ assemblies required for ANI comparisons (33Gbs):

   - Download or copy the RefSeq assemblies file (`RefSEQ_ANI_220821.tar.gz`) to this new folder location
   - Untar the file 

    ```console
    tar xvfz RefSEQ_ANI_220821.tar.gz
    ```

7. Activate the environment with:  

   ```console
   conda activate nextflow
   ```

8. Run PHeoNIx on a minimal dataset with a single command: (not sure if we are doing this yet)

    ```console
    nextflow run CDCgov/phoenix -profile singularity 
    ```

    > * The pipeline comes with config profiles called `docker` and `singularity` which instruct the pipeline to use the named tool for software management. For example, `-profile test,docker`.
    > * Please check [nf-core/configs](https://github.com/nf-core/configs#documentation) to see if a custom config file to run nf-core pipelines already exists for your Institute. If so, you can simply use `-profile <institute>` in your command. This will enable either `docker` or `singularity` and set the appropriate execution settings for your local compute environment.
 

9. Start running your own analysis with a [samplesheet](https://github.com/cdcent/phoenix/wiki/Running-PHoeNIx#samplesheet-input)!

    ```console
    nextflow run CDCgov/phoenix -profile singularity --input samplesheet.csv
    ```
# All the Details
## Install and Set up Dependencies

1. [`Nextflow`](https://www.nextflow.io/docs/latest/getstarted.html#installation) (`>=21.10.3`)

A good way to install Nextflow is with conda or [mamba](https://anaconda.org/conda-forge/mamba). Mamba is much faster so we would recommend that. This will require installation of Anaconda first. A short tutorial on Anaconda and its set up can be found [here](https://jvhagey.github.io/Tutorials/mydoc_Installation.html). 

To install Nextflow run:

   ```console
   mamba create -n nextflow -c bioconda -c conda-forge nf-core=2.2 nextflow=21.10.6 git=2.35.0 openjdk=8.0.312 graphviz
   ```

Then you can activate the environment with:  

   ```console
   conda activate nextflow
   ```

2. Install [`Singularity`](https://www.sylabs.io/guides/3.0/user-guide/)


## Configuration for command-line interface (CLI) users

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


## Install PHoeNIx

There are different options for installing PHoeNIx

1. Clone PHoeNIx github repo

```console
git clone https://github.com/CDCgov/phoenix 
```

2. Alternatively, PHoeNIx can be pulled from github and run directly like so:

```console
nextflow run CDCgov/phoenix -profile singularity --input <path_to_samplesheet.csv>
```

## Testing Install

To test that the pipeline was installed and configured correctly run the following

   ```console
   nextflow run CDCgov/phoenix -profile test,YOURPROFILE
   ```

This command will run the pipeline on preloaded data. If all goes well you should see some output that looks like this:

![run output](https://github.com/cdcent/phoenix/blob/master/Phoenix_run.PNG)



