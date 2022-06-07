# Quick Start

1. Install [`Nextflow`](https://www.nextflow.io/docs/latest/getstarted.html#installation) (`>=21.10.3`)

2. Install any of [`Docker`](https://docs.docker.com/engine/installation/) or [`Singularity`](https://www.sylabs.io/guides/3.0/user-guide/) for full pipeline reproducibility _(please only use [`Conda`](https://conda.io/miniconda.html) as a last resort; see [docs](https://nf-co.re/usage/configuration#basic-configuration-profiles))_

3. [Download the pipeline](https://github.com/cdcent/phoenix/wiki/Dependencies-and-Install#install-quaisar-h) and test it on a minimal dataset with a single command:

    ```console
    nextflow run CDCgov/phoenix -profile test,YOURPROFILE
    ```

    Note that some form of configuration will be needed so that Nextflow knows how to fetch the required software. This is usually done in the form of a config profile (`YOURPROFILE` in the example command above). You can chain multiple config profiles in a comma-separated string.

    > * The pipeline comes with config profiles called `docker`, `singularity` and `conda` which instruct the pipeline to use the named tool for software management. For example, `-profile test,docker`.
    > * Please check [nf-core/configs](https://github.com/nf-core/configs#documentation) to see if a custom config file to run nf-core pipelines already exists for your Institute. If so, you can simply use `-profile <institute>` in your command. This will enable either `docker` or `singularity` and set the appropriate execution settings for your local compute environment.
    > * If you are using `singularity` and are persistently observing issues downloading Singularity images directly due to timeout or network issues, you can use the `--singularity_pull_docker_container` parameter to pull and convert the Docker image instead. Alternatively, you can use the [`nf-core download`](https://nf-co.re/tools/#downloading-pipelines-for-offline-use) command to download images first, before running the pipeline. Setting the [`NXF_SINGULARITY_CACHEDIR` or `singularity.cacheDir`](https://www.nextflow.io/docs/latest/singularity.html?#singularity-docker-hub) Nextflow options enables you to store and re-use the images from a central location for future pipeline runs.
    > * If you are using `conda`, it is highly recommended to use the [`NXF_CONDA_CACHEDIR` or `conda.cacheDir`](https://www.nextflow.io/docs/latest/conda.html) settings to store the environments in a central location for future pipeline runs.

4. Download [mini Kraken2 V2 database](ftp://ftp.ccb.jhu.edu/pub/data/kraken2_dbs/old/minikraken2_v2_8GB_201904.tgz) and add the path to `k2db` parameter in the [nextflow.config](https://github.com/DHQP/QuAISAR_Nextflow/blob/ffbaa13eac72a586568010a7e8bec2a3e9cb2c01/nextflow.config#L30) file. This is an 8GB folder, so download time will be dependent on your internet speed. Remember to unzip this folder after downloading it to allow PHoeNIx access to the files inside. You can unzip it by running `tar -xvzf minikraken2_v2_8GB_201904.tgz` in your terminal. 

5. Download the tarball (type of zipped file) of RefSEQ assemblies required for ANI comparisons (33Gbs):
   - Email (@cdc.gov) to request access to the sharefile link (provide email address to send invite to)
   - After PHoeNIx is setup, make a new folder named ANI in the assets/databases directory of the pipeline 
   - Download or copy the RefSeq assemblies file (`RefSEQ_ANI_220821.tar.gz`) to this new folder location
   - Navigate to the new ANI folder and untar the file using `tar xvfz RefSEQ_ANI_220821.tar.gz`

6. Start running your own analysis with a [samplesheet](https://github.com/cdcent/phoenix/wiki/Running-PHoeNIx#samplesheet-input)!

    ```console
    nextflow run CDCgov/phoenix -profile <docker/singularity/conda/institute> --input samplesheet.csv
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

2. Choose a method (preferably Docker or Singularity) to fetch software for full pipeline reproducibility and install that software

- [`Docker`](https://docs.docker.com/engine/installation/)  
- [`Singularity`](https://www.sylabs.io/guides/3.0/user-guide/)  
- _(please only use [`Conda`](https://conda.io/miniconda.html) as a last resort; see [docs](https://nf-co.re/usage/configuration#basic-configuration-profiles))_

## Configuration for command-line interface (CLI) users

Configuration will be needed so that Nextflow knows how to fetch the required software. This is usually done in the form of a config profile. You can chain multiple config profiles in a comma-separated string.  

- The pipeline comes with config profiles called `docker`, `singularity` and `conda` which instruct the pipeline to use the named tool for software management. For example, `-profile test,docker`.
- Please check [nf-core/configs](https://github.com/nf-core/configs#documentation) to see if a custom config file to run nf-core pipelines already exists for your Institute. If so, you can simply use `-profile <institute>` in your command. This will enable either `docker` or `singularity` and set the appropriate execution settings for your local compute environment.
- If you are using `singularity` and are persistently observing issues downloading Singularity images directly due to timeout or network issues, you can use the `--singularity_pull_docker_container` parameter to pull and convert the Docker image instead. Alternatively, you can use the [`nf-core download`](https://nf-co.re/tools/#downloading-pipelines-for-offline-use) command to download images first, before running the pipeline. Setting the [`NXF_SINGULARITY_CACHEDIR` or `singularity.cacheDir`](https://www.nextflow.io/docs/latest/singularity.html?#singularity-docker-hub) Nextflow options enables you to store and re-use the images from a central location for future pipeline runs.  
  - To add `NXF_SINGULARITY_CACHEDIR` to your bash profile run the following:
    1. Open your `~/.bash_profile` by running `nano ~/.bash_profile` or some other text editor that isn't nano. 
    2. Inside the `~/.bash_profile` add the following lines
     ```console
     export NXF_SINGULARITY_CACHEDIR=/$PATH/Singularity_Containers
     export PATH
     ```
    3. Here $PATH is the full path to here you want to store the folder. You can name `Singularity_Containers` folder whatever you want. You will need to restart your terminal or run `source ~/.bash_profile` to allow nextflow to see the new path. 
- If you are using `conda`, it is highly recommended to use the [`NXF_CONDA_CACHEDIR` or `conda.cacheDir`](https://www.nextflow.io/docs/latest/conda.html) settings to store the environments in a central location for future pipeline runs.


## Install PHoeNIx

There are different options for installing PHoeNIx

1. Clone PHoeNIx github repo

```console
git clone https://github.com/CDCgov/phoenix 
```

2. Alternatively, PHoeNIx can be pulled from github and run directly like so:

```console
nextflow run CDCgov/phoenix -profile singularity,test
```

## Testing Install

To test that the pipeline was installed and configured correctly run the following

   ```console
   nextflow run CDCgov/phoenix -profile test,YOURPROFILE
   ```

This command will run the pipeline on preloaded data. If all goes well you should see some output that looks like this:

![run output](https://github.com/cdcent/phoenix/blob/master/Phoenix_run.PNG)



