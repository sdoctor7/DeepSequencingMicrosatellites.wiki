8/6/2015

Continued PEAR aligning - used for loop to finish remaining samples.

for i in $(seq 2 13); do pear -f *$i*R1*.fastq -r *$i*R2*.fastq -o PearOutputs/MSAMA_$i; done
