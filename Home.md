8/5/2015

Analyzing first test data for deep sequencing microsatellites.
Have 6 samples (3D7, Dd2, FCR3, and three mixtures) each with its own index, and 6 microsatellites amplified and pooled for each sample.
Library prepped using NEBNext DNA Library Prep for Illumina, sequenced using MiSeq 2x300
Want to merge forward and reverse paired reads for each sample using PEAR.

pear -f MSAMA_01_ATCACG_L001_R1_001.fastq -r MSAMA_01_ATCACG_L001_R2_001.fastq -o PearOutputs/MSAMA_01

Will test clustering using only forward, only reverse, and merged reads to see if paired reads are necessary in the future.