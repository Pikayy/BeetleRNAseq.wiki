Manual of using SortMeRNA for rRNA removal can be found here

https://github.com/biomendi/QUICK-GUIDE-TO-BUILD-DE-NOVO-ASSEMBLIES/wiki/rRNA-removal

First creat a symbolic link of all your reads to your working directory:
    
    for i in /proj/b2013028/INBOX/P.Hamback_14_01/**/pus*/*.fastq
    do ln -s $i
    done

As we have illumina pair-ended reads which ends with 1.fasta and 2.fasta respectively, we need to merge them before feeding the read to sormerna: 

    for i in XXXXX # names of your sample

    do /proj/b2013028/nobackup/xuyue/gene_annotation/longestpus/rRNAremoval/sortmerna-2.1/scripts/merge-paired-reads.sh /home/xuyue/beetle/rawdatapus/$i.1.fastq /home/xuyue/beetle/rawdatapus/$i.2.fastq "$i"merge.fq
   
    done

After running sormerna, we need to unmerge the reads:
   
    for i in XXXXX #names of your sample

    do /proj/b2013028/nobackup/xuyue/gene_annotation/longestpus/rRNAremoval/sortmerna-2.1/scripts/unmerge-paired-reads.sh "$i"_non_rRNA.fq "$i"_non_rRNA_1.fq "$i"_non_rRNA_2.fq

    done
