**10/5/2015**
I got new sequencing data today - these are very similar to the last batch except that there are 9 microsatellites instead of 6.

First, I downloaded one file and ran it through FastQC to make sure it looked okay.

Next, I need to upload all of the data as a backup onto Kure using the file transfer window.(julianog/sequence_reads/htsf_backups/2015_10_05_Steph_Microsatellites2) And also onto the bib6 server (in data/bailey/julianoCollaboration/sequence_reads/htsf_seq_backups/2015_10_05_Steph_Microsatellites2) by going to the directory in kure with the files, using `sftp parobekc@bib6.umassmed.edu` and entering password, then navigating to directory and typing `put *` to put everything from my kure folder into my bib6 folder.

Next step: extractor. This is done in Christian's directory on the bib6 server (SeekDeep/SteveM/2015_10_05_Steph_Microsatellites2). I had to make new ID files for these microsatellites - there's 6 separate files, one for each sample and they're the same (name of microsatellite, forward primer, reverse primer) except the microsatellite names have _MID1 (or 2,3...6). Note that this is a convention used DESPITE there not being MIDs used here... just 6 separately indexed Illumina libraries but the microsatellites get demultiplexed bioinformatically.

The code for extractor is: `sequenceTools extractor -fastq /data/bailey/julianoCollaboration/sequence_reads/htsf_seq_backups/2015_10_05_Steph_Microsatellites2/DRC_MS4* -checkComplement -minLen 50 -maxLen 400 -variableStart 250 -qualCheck 25 -qualCheckCutOff 0.75 -id nineMS4.id`
and you do it for each library (1-6) just change the file name (e.g. DRC_MS1*) and the ID file (e.g. nineMS1.id)

**10/6/2015**
Now that I've finished extracting the sequences, I want to batch based on microsatellite. So I need to reorganize the files so that all of the sequences for each microsatellite across samples are together.

First, `mkdir BM54 B5M51 B8M6 Pfg377 Pf9607 PolyAlpha TA109 TA119 TA88` to make the folders.

Then, 
`    mv *_extractor*/BM54*.fastq BM54`
    `mv *_extractor*/B5M51*.fastq B5M51`
    `mv *_extractor*/B8M6*.fastq B8M6`
    `mv *_extractor*/Pfg377*.fastq Pfg377`
    `mv *_extractor*/Pf9607*.fastq Pf9607`
    `mv *_extractor*/PolyAlpha*.fastq PolyAlpha`
    `mv *_extractor*/TA109*.fastq TA109`
    `mv *_extractor*/TA119*.fastq TA119`
    `mv *_extractor*/TA88*.fastq TA88`

Also need to make a file for each microsatellite called (e.g.) BM54.tab.txt which looks like this:  
BM54	BM54_MID1	MID1  
BM54	BM54_MID2	MID2  
BM54	BM54_MID3	MID3  
BM54	BM54_MID4	MID4  
BM54	BM54_MID5	MID5  
BM54	BM54_MID6	MID6  

And then need to make sample directories, for example:
`sequenceTools makesampledirectories -file BM54.tab.txt -dout BM54_clustering`

Next... batch!
Need to move into each new directory and run from there. So...  
`cd BM54`  
`sequenceTools batch -run qluster -ending fastq -alninfodir alnMaster -fastq THIS -markchimeras -par ~/SeekDeep/param_files/illumina_lkmer2 -noHomopolymerWeighting -additionalOut ../BM54_clustering/locationByIndex/BM54.tab.txt`  
`cd ../B5M51`  
`sequenceTools batch -run qluster -ending fastq -alninfodir alnMaster -fastq THIS -markchimeras -par ~/SeekDeep/param_files/illumina_lkmer2 -noHomopolymerWeighting -additionalOut ../B5M51_clustering/locationByIndex/B5M51.tab.txt`

Then, process clusters from within the newly created clustering folder (e.g. BM54_clustering) like this:
`sequenceTools processClusters -fastq output.fastq -par ~/SeekDeep/param_files/strict_nothingAtAll -population -markChimeras -condensedCollapse`

**10/7/2015**
Doing the last bit a little differently from last time. I made a configs folder under the SteveM folder and for each microsatellite I'll make a config file in it using this command:
`sequenceTools genProjectConfig -mainDir /home/parobekc/SeekDeep/SteveM/2015_10_05_Steph_Microsatellites2/B5M51_clustering/c -shortName MS_BM54 -projectName Microsatellites2 > /home/parobekc/SeekDeep/SteveM/steve_configs/Microsatellites2.config`

And then I can run them all in the viewer together!
`sequenceTools popClusteringViewer -resourceDirName /home/hathawan/hathaway/SeekDeepPrivate/serverResources/ -configDir /home/parobekc/SeekDeep/SteveM/steve_configs/ -name pcv13 -port 9893`


Just some notes on a useful tool - opening a new screen and running something in the background.
`screen -R server` opens a new screen called "server". To return to it, use `screen -R` and then if it's just one it'll default or if there are multiple it'll give you the option of which one to go to. To get out of the screen without closing it, use ctrl-A, ctrl-D.