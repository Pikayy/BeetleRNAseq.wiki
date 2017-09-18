Programme needed: [SortMeRNA](http://bioinfo.lifl.fr/RNA/sortmerna/)

To maximize the quality of the reads, it is important to remove as much ribosomal RNA (rRNA) as possible. Wet-lab protocols to extract mRNA usually include a rRNA removal step. Even so, this step is not fully sensitive and rRNA carryover can occur. So, we recommend to do an additional rRNA filtering. We filtered our raw FASTQ reads against the 8 default rRNA databases using SORTMERNA-v2.1 to remove possible ribosomal RNA (rRNA) contamination.

Before we start, we creat a symbolic link of all your reads to your working directory:
    
    for i in /proj/b2013028/INBOX/P.Hamback_14_01/**/pus*/*.fastq
    do ln -s $i
    done


For SortMeRNA to work, we first need to index the 8 rRNA databases:

    /path_to_sortmerna/indexdb_rna --ref \
    /path_to_sortmerna/rRNA_databases/silva-bac-16s-id90.fasta,/path_to_sortmerna/index/silva-bac-16s-db:\
    /path_to_sortmerna/rRNA_databases/silva-bac-23s-id98.fasta,/path_to_sortmerna/index/silva-bac-23s-db:\
    /path_to_sortmerna/rRNA_databases/silva-arc-16s-id95.fasta,/path_to_sortmerna/index/silva-arc-16s-db:\
    /path_to_sortmerna/rRNA_databases/silva-arc-23s-id98.fasta,/path_to_sortmerna/index/silva-arc-23s-db:\
    /path_to_sortmerna/rRNA_databases/silva-euk-18s-id95.fasta,/path_to_sortmerna/index/silva-euk-18s-db:\
    /path_to_sortmerna/rRNA_databases/silva-euk-28s-id98.fasta,/path_to_sortmerna/index/silva-euk-28s:\
    /path_to_sortmerna/rRNA_databases/rfam-5s-database-id98.fasta,/path_to_sortmerna/index/rfam-5s-db:\
    /path_to_sortmerna/rRNA_databases/rfam-5.8s-database-id98.fasta,/path_to_sortmerna/index/rfam-5.8s-db



Second, we merged our reads: As we have illumina pair-ended reads which ends with 1.fasta and 2.fasta respectively, we need to merge them before feeding the read to SortMeRNA: 

    for i in XXXXX # all names of your sample

    do /proj/b2013028/nobackup/xuyue/gene_annotation/longestpus/rRNAremoval/sortmerna-2.1/scripts/merge-paired-reads.sh /home/xuyue/beetle/rawdatapus/$i.1.fastq /home/xuyue/beetle/rawdatapus/$i.2.fastq "$i"merge.fq
   
    done


Third, we filtered the rRNA from our reads by running SortMeRNA

    for i in XXXXX # all names of your sample
    do

    /path_to_sortmerna/sortmerna --ref /path_to_sortmerna/rRNA_databases/silva-bac-16s-id90.fasta,/path_to_sortmerna/index/silva-bac-16s-db:\
    /path_to_sortmerna/rRNA_databases/silva-bac-23s-id98.fasta,/path_to_sortmerna/index/silva-bac-23s-db:\
    /path_to_sortmerna/rRNA_databases/silva-arc-16s-id95.fasta,/path_to_sortmerna/index/silva-arc-16s-db:\
    /path_to_sortmerna/rRNA_databases/silva-arc-23s-id98.fasta,/path_to_sortmerna/index/silva-arc-23s-db:\
    /path_to_sortmerna/rRNA_databases/silva-euk-18s-id95.fasta,/path_to_sortmerna/index/silva-euk-18s-db:\
    /path_to_sortmerna/rRNA_databases/silva-euk-28s-id98.fasta,/path_to_sortmerna/index/silva-euk-28s:\
    /path_to_sortmerna/rRNA_databases/rfam-5s-database-id98.fasta,/path_to_sortmerna/index/rfam-5s-db:\
    /path_to_sortmerna/rRNA_databases/rfam-5.8s-database-id98.fasta,/path_to_sortmerna/index/rfam-5.8s-db --reads 
    /Path_to_merged_RNAreads/"$i"merge.fq --num_alignments 1 --fastx --aligned "$i"rRNA.fq --other "$i"_non_rRNA --log -a 16 -m 64000 --paired_in -v

Parameters are defined as follows:

* `--ref:` FASTA reference file, index file.
* `--reads:` reads file.
* `--num_alignments 1:` report only first alignment per read.
* `--fastx:` output FASTA/FASTQ file.
* `--aligned reads_rRNA:` rRNA reads.
* `--other reads_non_rRNA:` rRNA-free reads.
* `--log:` output overall statistics.
* `-a 8:` number of threats to use.
* `-m 64000:` amount of RAM for loading reads into memory.
* `--paired_in:` specifies paired data.
* `-v:` verbose.

After running sormerna, we need to unmerge the reads:
   
    for i in XXXXX #names of your sample

    do /path_to_sortmerna/scripts/unmerge-paired-reads.sh "$i"_non_rRNA.fq "$i"_non_rRNA_1.fq "$i"_non_rRNA_2.fq

    done


At this point, for each sample we obtained two rRNA-free files:

    samplename_non_rRNA_1.fq
    samplename_non_rRNA_2.fq


..................................................................................................................................................

Complete scripts can be found in:

    /proj/b2013028/INBOX/private/allshfile/rRNAremoval.sh


..................................................................................................................................................