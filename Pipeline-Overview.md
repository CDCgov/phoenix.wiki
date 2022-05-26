# Pipeline Summary:

![Pipeline Workflow](https://github.com/cdcent/Quaisar-H/blob/master/Q-H_Beta.png)

-------------------------------------------------------------------------------------------------------------------------------------------------------

## QC

1. PhiX174 read removal and adapter removal using [`BBDuK`](https://github.com/BioInfoTools/BBMap)
2. Filtering, trimming, and base correction using [`fastp`](https://github.com/OpenGene/fastp) that includes:
    - quality trimming with a window size of 20 and quality of 30
    - quality pruning at 3' and 5' ends
    - removal of short reads
    - forced polyG tail trimming
3. Contamination check of trimmed reads using [`Kraken2`](https://github.com/DerrickWood/kraken2/wiki/Manual) and the [MiniKraken2_v2_8GB](https://ccb.jhu.edu/software/kraken2/index.shtml?t=downloads). 

## Analysis of Trimmed Reads

4. QC Metrics Generated (all data generated for paired and unpaired reads generated post-trimming):
 - Number of total reads/bases
 - Percent of reads/bases remaining (from raw sequences)
 - Number of Q20/Q30 bases
 - Percent Q20/Q30 bases

## Analysis Using Trimmed Reads

5. Gene detection and allele calling for antibiotic resistance [`srst2`](https://github.com/katholt/srst2) in gene mode. DHQP has curated an AR gene database that is a combination of three AR gene databases with redundancies removed and gene names standardized. 
  - The DHQP database includes complete genes from these AR gene databases: 
    - [AMRFinderPlus](https://ftp.ncbi.nlm.nih.gov/pathogen/Antimicrobial_resistance/AMRFinderPlus/database/)  
    - [ARG-ANNOT](http://backup.mediterranee-infection.com/arkotheque/client/ihumed/_depot_arko/articles/2041/arg-annot-v4-aa-may2018_doc.fasta)  
    - [ResFinder](https://bitbucket.org/genomicepidemiology/resfinder_db/src/master/)  
6. (optional) Sequence types determined based on MLST alleles and profile definitions using [`srst2`](https://github.com/katholt/srst2) in MLST mode. The MLST schemes are downloaded from [PubMLST](https://pubmlst.org/) with the `getMLST.py` script from srst2. Which MLST is download based on the organism ID that was determined by FastANI/Kraken2. 
 - NOTES: 
    - **This step is optional and is only run if the MLST step (see below) fails.**
    - The `getMLST.py` script from srst2 was [edited to correct and error](https://github.com/katholt/srst2/issues/138).

## Assembly 

7. Assembly of trimmed reads using [`SPAdes`](https://github.com/ablab/spades)
8. Filter reads to remove any contigs less than 500bp in length. 

## QC of Assembled Reads >= 500bps

9. Assess assembly quality using [`QUAST`](https://github.com/ablab/quast) and custom scripts
10. QC Metrics Generated:
 - Raw coverage (total raw bases / assembly length)
 - Trimmed coverage (total trimmed bases / assembly length)
 - Assembly ratio (assembly size / median genome size of species)

## Analysis of Assembled Reads >= 500bps

11. Assess assembly quality using [`QUAST`](https://github.com/ablab/quast)
12. Measure the average nucleotide identity (between genomes) using [`fastANI`](https://github.com/ParBLiSS/FastANI) to determine species
13. Type multiple loci to characterized isolates of microbial species using [`MLST`](https://github.com/tseemann/mlst)
14. AR genes, hypervirulence genes and plasmids are detected with [`GAMMA`](https://github.com/rastanton/GAMMA). DHQP has curated an AR gene database that is a combination of three AR gene databases with redundancies removed and gene names standardized. 
  - The DHQP database includes genes from these AR gene databases: 
    - [AMRFinderPlus](https://ftp.ncbi.nlm.nih.gov/pathogen/Antimicrobial_resistance/AMRFinderPlus/database/)  
    - [ARG-ANNOT](http://backup.mediterranee-infection.com/arkotheque/client/ihumed/_depot_arko/articles/2041/arg-annot-v4-aa-may2018_doc.fasta)  
    - [ResFinder](https://bitbucket.org/genomicepidemiology/resfinder_db/src/master/) 
 
Also, the additional databases are used:
  - DHQP curated database of hypervirulence genes  
  - [PlasmidFinder](https://bitbucket.org/genomicepidemiology/plasmidfinder/src/master/)  

15. Rapid whole genome annotation using [`PROKKA`](https://github.com/tseemann/prokka)
16. (optional) If [`fastANI`](https://github.com/ParBLiSS/FastANI) (step 7) fails to identify the taxa present [`Kraken2`](https://github.com/DerrickWood/kraken2/wiki/Manual) is run on the assembled reads using the [MiniKraken2_v2_8GB](https://ccb.jhu.edu/software/kraken2/index.shtml?t=downloads). 

## Analysis Using Annotated Genes

17. Assess genome assembly for completeness using [`BUSCO`](https://busco.ezlab.org/)

