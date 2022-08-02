# Configuration for Running PHoeNIx on a HPC 

To run PHoeNIx on an HPC and submit jobs to a cluster you will need to make config file for your executor. We provide a [template](https://github.com/DHQP/QuAISAR_Nextflow/blob/main/conf/HPC_Template.config) in the conf folder to edit. How to pass this to PHoeNIx depends on the type of install you are using. For full details on configs see [nextflow documentation](https://www.nextflow.io/docs/latest/config.html?highlight=params#configuration).

## If you used `git clone` to install

After editing the [template](https://github.com/DHQP/QuAISAR_Nextflow/blob/main/conf/HPC_Template.config) in the conf folder you save it in the same place and then run PHoeNIx with:

```console
nextflow run $PATH_TO_INSTALL/phoenix -entry PHOENIX -profile singularity,custom_HPC --input samplesheet.csv --kraken2db $PATH_TO_DB
```

## If you used `nextflow pull` or `nextflow run` to install

After editing the [template](https://github.com/DHQP/QuAISAR_Nextflow/blob/main/conf/HPC_Template.config) in the conf folder, then you save it to a new location passing it the PHoeNIx with the `-c` parameter. Now you can run PHoeNIx with:

```console
nextflow run cdcgov/phoenix -r v1.0.0 -entry PHOENIX -profile singularity -c mycustom_config.config --input samplesheet.csv --kraken2db $PATH_TO_DB
```