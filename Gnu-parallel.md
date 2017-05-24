GNU Parallel is a tool for running many sequential tasks at the same time on one or more nodes. It speeds up the tasks dramatically. 


###Example1: compress files

Gzip all the files that ends with fastq in the second sub-directory after entering /proj/b2013028/INBOX/P.Hamback_14_01

    module load bioinfo-tools gnuparallel/20150522

    parallel --gnu gzip  ::: /proj/b2013028/INBOX/P.Hamback_14_01/pus*/**/*.fastq
