You should have already set up your config file to make sure nextflow knows how to run the programs within QuAISAR-H. If you haven't please review the [config set up portion of the install page](https://github.com/DHQP/QuAISAR_Nextflow/wiki/Dependencies-and-Install#configuration). 

# Inputs

QuAISAR-H currently only runs on Illumina paired-end reads. Multiple samples can be run using a `samplesheet.csv` file

```console
nextflow run CDCgov/quaisar -profile <docker/singularity/conda/institute> --input samplesheet.csv
```

## Samplesheet Input

You will need to create a samplesheet with information about the samples you would like to analyze before running the pipeline. Use the `--input` parameter to specify its location. It has to be a comma-separated file (csv) with at least 3 columns, and a header row as shown in the examples below.

```console
--input '[path to samplesheet file]'
```

### Full Samplesheet

The samplesheet can have as many columns as you desire, however, there is a strict requirement for the first 3 columns to match those defined in the table below.

A final samplesheet file consisting of paired-end data may look something like the one below.

```console
sample,fastq_1,fastq_2
SAMPLE_1,AEG588A1_S1_L002_R1_001.fastq.gz,AEG588A1_S1_L002_R2_001.fastq.gz
SAMPLE_2,AEG588A2_S2_L002_R1_001.fastq.gz,AEG588A2_S2_L002_R2_001.fastq.gz
SAMPLE_3,AEG588A3_S3_L002_R1_001.fastq.gz,AEG588A3_S3_L002_R2_001.fastq.gz
```

| Column         | Description                                                                                                                                                                            |
|----------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `sample`       | Custom sample name. This entry will be identical for multiple sequencing libraries/runs from the same sample. Spaces in sample names are automatically converted to underscores (`_`). |
| `fastq_1`      | Full path to FastQ file for Illumina short reads 1. File has to be gzipped and have the extension ".fastq.gz" or ".fq.gz".                                                             |
| `fastq_2`      | Full path to FastQ file for Illumina short reads 2. File has to be gzipped and have the extension ".fastq.gz" or ".fq.gz".                                                             |

An [example samplesheet](https://github.com/CDCgov/mycosnp-nf/blob/b4216fec5d1ec2e7d8b136539748c3623a02fb45/assets/samplesheet.csv) has been provided with the pipeline and can be used for testing. 

## Samplesheet Creation - Automated

A script is available to create a samplesheet from a directory of fastq files. The script will search 1 directory deep and attempt to determine sample id names and pairing/multilane information and will automatically create a samplesheet. **Please review the samplesheet for accuracy before using it in the pipeline.**

```console
quaisar/bin/create_samplesheet.sh <directory of fastq files> > samplesheet.csv
```




# Outputs

**This portion should include a screenshot of the outputs and an explanation as to what they mean. Also, we should include a file tree image to show what files are produced by the pipeline.**

# Running on an HPC

To run Q-H on an HPC and submit jobs to a cluster you will need to make config file for your executor. We provide a [template](https://github.com/DHQP/QuAISAR_Nextflow/blob/main/conf/HPC_Template.config) in the conf folder to edit. Then run the program by running:

```console
nextflow run CDCgov/quaisar -profile singularity,custom_HPC --input samplesheet.csv
```