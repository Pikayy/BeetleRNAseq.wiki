Welcome to the beetleRNAseq wiki!

**Bash file title**

    #!/bin/bash

    #SBATCH -A b2013028
    #SBATCH -p core
    #SBATCH -n 2
    #SBATCH -t 20:00:00
    #SBATCH --mail-user=xuyue.yang@su.se
    #SBATCH --mail-type=ALL


**rRNA removal**
 
for i in /proj/b2013028/INBOX/P.Hamback_14_01/**/pus*/*.fastq
do ln -s $i
done
Then

    /proj/b2013028/nobackup/xuyue/gene_annotation/longestpus/rRNAremoval/sortmerna-2.1/scripts/merge-paired-reads.sh /home/xuyue/beetle/rawdatapus/$i.1.fastq
    /home/xuyue/beetle/rawdatapus/$i.2.fastq "$i"merge.fq




**Compare replicates for each samples**

Run PtR like so to compare the biological replicates for each of your samples.
Everything stored /proj/b2013028/INBOX/private/allshfile/pca.sh, before that load R and install 

    source("https://bioconductor.org/biocLite.R")
    biocLite("Biobase")
    biocLite("qvalue")

than run this in batch

    /sw/apps/bioinfo/trinity/2.1.0/milou/Analysis/DifferentialExpression/PtR --matrix /proj/b2013028/INBOX/private/rsem500/pus500.counts.matrix \
                  --samples /proj/b2013028/INBOX/private/pca/pus.txt --CPM --log2 --compare_replicates

    /sw/apps/bioinfo/trinity/2.1.0/milou/Analysis/DifferentialExpression/PtR --matrix /proj/b2013028/INBOX/private/pcacalm/calmhighest500.counts.matrix \
                  --samples /proj/b2013028/INBOX/private/pcacalm/calm.txt --CPM --log2 --compare_replicates

Here, PtR reads in the matrix of counts, performs a counts-per-million (CPM) data transformation followed by a log2 transform, and then generates a multi-page pdf file (named ${sample}.rep_compare.pdf) for each of your samples, including several useful plots:

**Compare Replicates Across Samples**

Now let's compare replicates across all samples. Run PtR to generate a correlation matrix for all sample replicates like so:

   
    /sw/apps/bioinfo/trinity/2.1.0/milou/Analysis/DifferentialExpression/PtR --matrix /proj/b2013028/INBOX/private/rsem500/pus500.counts.matrix \
                                   -s /proj/b2013028/INBOX/private/pca/pus.txt --log2 --sample_cor_matrix #pus
    
    /sw/apps/bioinfo/trinity/2.1.0/milou/Analysis/DifferentialExpression/PtR --matrix /proj/b2013028/INBOX/private/pcacalm/calmhighest500.counts.matrix \
                                   -s /proj/b2013028/INBOX/private/pcacalm/calm.txt --log2 --sample_cor_matrix #calm


**Run Principal Component Analysis (PCA)** 

    /sw/apps/bioinfo/trinity/2.1.0/milou/Analysis/DifferentialExpression/PtR --matrix /proj/b2013028/INBOX/private/rsem500/pus500.TMMcounts.matrix \
    -s /proj/b2013028/INBOX/private/pca/pus.txt --log2 --prin_comp 4 #prin_comp 4 means print out 4 PCs, can always change
    #use normalized matrix for PCA plotting

    /sw/apps/bioinfo/trinity/2.1.0/milou/Analysis/DifferentialExpression/PtR --matrix /proj/b2013028/INBOX/private/pcacalm/calmhighest500.counts.matrix \
    -s /proj/b2013028/INBOX/private/pcacalm/calm.txt --log2 --prin_comp 4

Useful parameters for PCA

    --CPM #convert to counts per million (uses sum of totals before filtering)
    --add_prin_comp_heatmaps <int>  #draw heatmaps for the top <int> features at each end of the prin. comp. axis.                       (requires '--prin_comp') 
    --add_top_loadings_pc_heatmap <int>  #draw a heatmap containing the <int> top feature loadings across all PCs.
    --output <string>        prefix for output file (default: "\${matrix_file}.heatmap")