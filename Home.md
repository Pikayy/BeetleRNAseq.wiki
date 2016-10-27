Welcome to the beetleRNAseq wiki!

rRNA removal
 
for i in /proj/b2013028/INBOX/P.Hamback_14_01/**/pus*/*.fastq
do ln -s $i
done
Then

    /proj/b2013028/nobackup/xuyue/gene_annotation/longestpus/rRNAremoval/sortmerna-2.1/scripts/merge-paired-reads.sh /home/xuyue/beetle/rawdatapus/$i.1.fastq
    /home/xuyue/beetle/rawdatapus/$i.2.fastq "$i"merge.fq




**Compare replicates for each samples**

Run PtR like so to compare the biological replicates for each of your samples.
before that load R and install 

    source("https://bioconductor.org/biocLite.R")
    biocLite("Biobase")

than run this in batch

    /sw/apps/bioinfo/trinity/2.1.0/milou/Analysis/DifferentialExpression/PtR --matrix /proj/b2013028/INBOX/private/rsem500/pus500.counts.matrix \
                  --samples /proj/b2013028/INBOX/private/pca/pus.txt --CPM --log2 --compare_replicates
    
