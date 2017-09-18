Programme needed: [SortMeRNA](http://bioinfo.lifl.fr/RNA/sortmerna/)

To maximize the quality of the reads, it is important to remove as much ribosomal RNA (rRNA) as possible. Wet-lab protocols to extract mRNA usually include a rRNA removal step. Even so, this step is not fully sensitive and rRNA carryover can occur. So, we recommend to do an additional rRNA filtering. We filtered our raw FASTQ reads against the 8 default rRNA databases using SORTMERNA-v2.1 to remove possible ribosomal RNA (rRNA) contamination.

First, we indexed the rRNA databases:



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
