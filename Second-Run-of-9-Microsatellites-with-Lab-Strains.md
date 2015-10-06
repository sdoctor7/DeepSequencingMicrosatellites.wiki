**10/5/2015**
I got new sequencing data today - these are very similar to the last batch except that there are 9 microsatellites instead of 6.

First, I downloaded one file and ran it through FastQC to make sure it looked okay.

Next, I need to upload all of the data as a backup onto Kure using the file transfer window.(julianog/sequence_reads/htsf_backups/2015_10_05_Steph_Microsatellites2) And also onto the bib6 server (in data/bailey/julianoCollaboration/sequence_reads/htsf_seq_backups/2015_10_05_Steph_Microsatellites2) by going to the directory in kure with the files, using `sftp parobekc@bib6.umassmed.edu` and entering password, then navigating to directory and typing `put *` to put everything from my kure folder into my bib6 folder.

Next step: extractor. This is done in Christian's directory on the bib6 server (SeekDeep/SteveM/2015_10_05_Steph_Microsatellites2). I had to make new ID files for these microsatellites - there's 6 separate files, one for each sample and they're the same (name of microsatellite, forward primer, reverse primer) except the microsatellite names have _MID1 (or 2,3...6). Note that this is a convention used DESPITE there not being MIDs used here... just 6 separately indexed Illumina libraries but the microsatellites get demultiplexed bioinformatically.

The code for extractor is: `sequenceTools extractor -fastq /data/bailey/julianoCollaboration/sequence_reads/htsf_seq_backups/2015_10_05_Steph_Microsatellites2/DRC_MS4* -checkComplement -minLen 50 -maxLen 400 -variableStart 250 -qualCheck 25 -qualCheckCutOff 0.75 -id nineMS4.id`
and you do it for each library (1-6) just change the file name (e.g. DRC_MS1*) and the ID file (e.g. nineMS1.id)