De-novo transcriptome assembly is the method of creating a transcriptome without the aid of a reference genome. De-novo assembly is often the preferred method to studying non-model organisms, since it is cheaper and easier than building a genome, and reference-based methods are not possible without an existing genome. The transcriptomes of these organisms can thus reveal novel proteins and their isoforms that are implicated in such unique biological phenomena.

[Trinity](https://github.com/trinityrnaseq/trinityrnaseq/wiki) is one of the most popular software for de novo transcriptome assembly. 

First, make Trinity available by using the ‘module load’ command. If Trinity is not installed in your machine, you must download it and install it on your own.

    module load bioinfo-tools
    module load trinity


As we talked in previous pages, trimmomatic is included in trinity pipeline for quality trimming and adapter removal. Also, Large RNA-seq data sets (e.g. > 300M paired end reads) will have a large excess of reads corresponding to moderately and highly expressed transcripts, and these are far more than what are needed for their assembly. By removing the excess reads, you can lower memory consumption and speed up the assembly process using normalization function.

  In the following bash file, we uses 
* 12 cpus: (--CPU 12) 

* quality trimming (quality score is lower than 5 in both read start and end and only keep reads ≥ 50 bp) and adapater removal (adapter file: TruSeq_adapters.fa): (--trimmomatic) and (--quality_trimming_params "ILLUMINACLIP:/home/xuyue/beetle/rRNAremoval/TruSeq_adapters.fa:2:30:10 SLIDINGWINDOW:5:20 LEADING:5 TRAILING:5 MINLEN:50")

* normalizes (--normalize_reads) 

* Trinity first normalizes each set of reads (if it instead normalized all at once it might run out of RAM) before finally combining the remainder and normalizing a final time (--normalize_by_read_set)

* We ran 2 assemblies (one for G. calmariensis, and one for G. pusilla).


    #!/bin/bash

    #SBATCH -A b2013028
    #SBATCH -p core
    #SBATCH -n 16
    #SBATCH -t 72:00:00
    #SBATCH --mail-user=xuyue.yang@su.se
    #SBATCH --mail-type=ALL

    module load python
    module load bioinfo-tools
    module load trinity

    cd /home/xuyue/beetle/trinity

    Trinity --seqType fq --max_memory 30G --left /home/xuyue/beetle/rRNAremoval/X8103_non_rRNA_1.fq.gz,\
/home/xuyue/beetle/rRNAremoval/X8104_non_rRNA_1.fq.gz,\
/home/xuyue/beetle/rRNAremoval/X8107_non_rRNA_1.fq.gz,\
/home/xuyue/beetle/rRNAremoval/X8108_non_rRNA_1.fq.gz,\
/home/xuyue/beetle/rRNAremoval/X8111_non_rRNA_1.fq.gz,\
/home/xuyue/beetle/rRNAremoval/X8112_non_rRNA_1.fq.gz,\
/home/xuyue/beetle/rRNAremoval/X107_non_rRNA_1.fq.gz,\
/home/xuyue/beetle/rRNAremoval/X108_non_rRNA_1.fq.gz,\
/home/xuyue/beetle/rRNAremoval/X6109_non_rRNA_1.fq.gz,\
/home/xuyue/beetle/rRNAremoval/X6110_non_rRNA_1.fq.gz,\
/home/xuyue/beetle/rRNAremoval/X117_non_rRNA_1.fq.gz,\
/home/xuyue/beetle/rRNAremoval/X118_non_rRNA_1.fq.gz,\
/home/xuyue/beetle/rRNAremoval/X119_non_rRNA_1.fq.gz,\
/home/xuyue/beetle/rRNAremoval/X127_non_rRNA_1.fq.gz,\
/home/xuyue/beetle/rRNAremoval/X128_non_rRNA_1.fq.gz,\
/home/xuyue/beetle/rRNAremoval/X129_non_rRNA_1.fq.gz,\
/home/xuyue/beetle/rRNAremoval/X130_non_rRNA_1.fq.gz,\
/home/xuyue/beetle/rRNAremoval/X131_non_rRNA_1.fq.gz,\
/home/xuyue/beetle/rRNAremoval/X6132_non_rRNA_1.fq.gz \
--right /home/xuyue/beetle/rRNAremoval/X8103_non_rRNA_2.fq.gz,\
/home/xuyue/beetle/rRNAremoval/X8104_non_rRNA_2.fq.gz,\
/home/xuyue/beetle/rRNAremoval/X8107_non_rRNA_2.fq.gz,\
/home/xuyue/beetle/rRNAremoval/X8108_non_rRNA_2.fq.gz,\
/home/xuyue/beetle/rRNAremoval/X8111_non_rRNA_2.fq.gz,\
/home/xuyue/beetle/rRNAremoval/X8112_non_rRNA_2.fq.gz,\
/home/xuyue/beetle/rRNAremoval/X107_non_rRNA_2.fq.gz,\
/home/xuyue/beetle/rRNAremoval/X108_non_rRNA_2.fq.gz,\
/home/xuyue/beetle/rRNAremoval/X6109_non_rRNA_2.fq.gz,\
/home/xuyue/beetle/rRNAremoval/X6110_non_rRNA_2.fq.gz,\
/home/xuyue/beetle/rRNAremoval/X117_non_rRNA_2.fq.gz,\
/home/xuyue/beetle/rRNAremoval/X118_non_rRNA_2.fq.gz,\
/home/xuyue/beetle/rRNAremoval/X119_non_rRNA_2.fq.gz,\
/home/xuyue/beetle/rRNAremoval/X127_non_rRNA_2.fq.gz,\
/home/xuyue/beetle/rRNAremoval/X128_non_rRNA_2.fq.gz,\
/home/xuyue/beetle/rRNAremoval/X129_non_rRNA_2.fq.gz,\
/home/xuyue/beetle/rRNAremoval/X130_non_rRNA_2.fq.gz,\
/home/xuyue/beetle/rRNAremoval/X131_non_rRNA_2.fq.gz,\
/home/xuyue/beetle/rRNAremoval/X6132_non_rRNA_2.fq.gz \
--CPU 16 --trimmomatic --quality_trimming_params "ILLUMINACLIP:/home/xuyue/beetle/rRNAremoval/TruSeq_adapters.fa:2:30:10 SLIDINGWINDOW:5:20 LEADING:5 TRAILING:5 MINLEN:50" --normalize_reads --normalize_by_read_set --output trinity.pus.a1

