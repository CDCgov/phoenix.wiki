# Beta Testing Process

Thank you for your willingness to be a PHoeNIx beta tester! The team appreciates the time and effort in helping to improve the pipeline. 

## Test 1 - Correct install and pipeline runs to completion

The goal of this first test is to determine if the instructions provided are sufficient for correct install. Please follow the instructions on the [Dependencies and install page](https://github.com/DHQP/QuAISAR_Nextflow/wiki/Dependencies-and-Install) and provide any feedback on wording, points of confusion or errors that you run into while going through this process. 

## Test 2 - Download Samples from SRA and Run through pipeline

Download the following samples and run them through the pipeline following the instructions in XXX. For this section please provide feedback on the following:

- The process getting PHoeNIx to run (What was your user experience?)
- Thoughts on the output looks like and are there other metrics/files you would like included?
- What was the organism in each SRA?
- Return `Phoenix_Output_Report.tsv`
- Return nextflow reports?
- Feedback on install/configure process. How long did it take to download database files?
- Based on the QC guidance how would you categorize these samples (pass, fail, borderline pass, borderline fail). 

## Downloading samples

- SRR17084768
- SRR16492550
- SRR8668707
- SRR13183128
- SRR15503286
- SRR15167040
- SRR12352255
- SRR13965548
- SRR16820311
- SRR11594646
- SRR17250615

SRA samples can be downloaded with the [SRAtoolkit](https://github.com/ncbi/sra-tools)

You can get SRA data one at a time with 

```
prefetch SRR11953697
cd SRR11953697/
```

Or you can download many SRAs at once by creating a file with one SRA on each line then run the following
`prefetch --option-file SRRs_to_Fetch.txt`

Once the files are downloaded you will need to convert the `.sra` to fastq forward and reverse files. 
```
fastq-dump SRR11953697.sra --split-files
```
## Test 3 - Throw everything at it...
