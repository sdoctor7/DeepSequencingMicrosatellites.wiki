**8/5/2015**
Analyzing first test data for deep sequencing microsatellites.
Have 6 samples (3D7, Dd2, FCR3, and three mixtures) each with its own index, and 6 microsatellites amplified and pooled for each sample.
Library prepped using NEBNext DNA Library Prep for Illumina, sequenced using MiSeq 2x300
For analysis we are using Nick's program - SeekDeep - but the sort of beta version sequenceTools which has some updates and tools that aren't included in SeekDeep.

**8/19/2015**
First, we need to use extractor to separate out the six microsatellites from each sequencing file. The code is:

`sequenceTools extractor -fastq /data/bailey/julianoCollaboration/sequence_reads/htsf_seq_backups/2015_08_05_StephAndSujata_MSAMA/MSAMA_01* -checkComplement -minLen 50 -maxLen 400 -variableStart 250 -qualCheck 25 -qualCheckCutOff 0.75 -id sixMS1.id`

The * in the file name makes it just use the R1 (forward reads) file. We set the minLen really low because some of the microsatellite amplicons are very small, and variableStart because we used outer primers for PCR and we are just extracting out based on the inner primers. The ID file at the end contains the forward and reverse primers. This code should be run once for EACH SEQUENCE FILE (i.e. 6 times here - change the file path and the ID file). A separate ID file is necessary for each in order to create folders that work with qluster - but they're all the same since they all have the same microsatellites.


Next, we start clustering!
First, we use the `batch` command within each folder (e.g. the 2_319 folder) as follows: 

`sequenceTools batch -run qluster -ending fastq -alninfodir alnMaster -fastq THIS -markchimeras -par ~/SeekDeep/param_files/illumina_lkmer2 -noHomopolymerWeighting -additionalOut ../2_319_clustering/locationByIndex/2_319.tab.txt`

Then, process clusters from within the newly created clustering folder (e.g. 2_319_clustering) like this:

`sequenceTools processClusters -fastq output.fastq -par ~/SeekDeep/param_files/strict_nothingAtAll -population -markChimeras -condensedCollapse`

Finally, to view the interactive tool, use this command:

`SeekDeep popClusteringViewer -resourceDirName /home/hathawan/hathaway/SeekDeepPrivate/serverResources/ -mainDir /home/parobekc/SeekDeep/SteveM/2015_08_19_CongoMS_Steph/PfPK2_clustering/clusters_2015-08-19_14.55/ -name pcv12 -port 9892 -projectName PfPK2`

and then type bib6.umassmed.edu/pcv12 into a browser!
