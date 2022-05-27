Welcome to the QuAISAR-H wiki!

Quaisar-H is a bioinformatics analysis pipeline that is built with nf-core best-practices. The focus of the pipeline is for use on pathogens causing healthcare-associated bacterial infections. This comprehensive pipeline performs:
- Quality control
- Checks for contamination 
- Confirms taxa ID
- Performs sequence typing
- Assembles reads into scaffolds
- Detects antibiotic resistance and hypervirulence genes
- Searches for plasmids

QuAISAR-H generates several files that are compatible with downstream analytic tools, such as those for used for phylogenetic tree-building. QuAISAR-H was been developed to support bioinformatics capacity in public health laboratories. This pipeline will be available to run on Terra (coming Fall 2022), Nextflow tower, CLI and is incorporated into the [StaPH-B toolkit](https://github.com/StaPH-B/staphb_toolkit) (coming Fall 2022). Broad distribution of this tool will enhance both local public health capacity and national efficiency in utilizing WGS data for HAI surveillance and investigation.

This pipeline was developed in the [Division of Healthcare Quality Promotion](https://www.cdc.gov/ncezid/dhqp/index.html) at the CDC. For if you require assistance please contact CEMB at HAISeq@cdc.gov.

Credits: 
* Maria Diaz [@MzDiaz824](https://github.com/MzDiaz824)
* Nick Vlachos [@nvlachos](https://github.com/nvlachos)
* Jill Hagey [@jvhagey](jvhagey.github.io)
* Rich Stanton [@astanton](https://github.com/rastanton)
* Alyssa Kent [@alyssagkent](https://github.com/alyssagkent)