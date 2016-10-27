Welcome to the beetleRNAseq wiki!

rRNA removal
 
for i in /proj/b2013028/INBOX/P.Hamback_14_01/**/pus*/*.fastq
do ln -s $i
done
Then

    /proj/b2013028/nobackup/xuyue/gene_annotation/longestpus/rRNAremoval/sortmerna-2.1/scripts/merge-paired-reads.sh /home/xuyue/beetle/rawdatapus/$i.1.fastq
    /home/xuyue/beetle/rawdatapus/$i.2.fastq "$i"merge.fq


