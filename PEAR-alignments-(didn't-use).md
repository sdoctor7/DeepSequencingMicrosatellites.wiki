**8/5/2015**
Want to merge forward and reverse paired reads for each sample using PEAR.

    pear -f MSAMA_01_ATCACG_L001_R1_001.fastq -r MSAMA_01_ATCACG_L001_R2_001.fastq -o PearOutputs/MSAMA_01

Will test clustering using only forward, only reverse, and merged reads to see if paired reads are necessary in the future.

**8/6/2015**
Continued PEAR aligning - used for loop to finish remaining samples.

    for i in $(seq 2 13); do pear -f *$i*R1*.fastq -r *$i*R2*.fastq -o PearOutputs/MSAMA_$i; done

**Update - 8/19/2015**
We decided not to use the PEAR aligned sequences because there was a risk of slippage due to the repeats!
