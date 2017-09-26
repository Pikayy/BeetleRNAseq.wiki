![ggg](https://github.com/xuuuuuuuuya/beetleRNAseq/blob/master/bunny.jpg)

Welcome to the beetleRNAseq wiki!

Pus

All the samples in 12h are generated 1 year before others, when performing PCA better remove them

    cut -f 1-24 pus500.TMM.EXPR.matrix > pus500no12.TMM.EXPR.matrix

Then remove samples from lane 6 which showed large amount of duplications

    cut -f 1-21 pus500.TMM.EXPR.matrix > pus500no12no6.TMM.EXPR.matrix

Calm

    cut -f 1-24,29-35 calm51500.TMM.EXPR.matrix > calm51500no12.TMM.EXPR.matrix

    cut -f 1-7,9-14,16-17,20-23,29-30,32-35 pus500.TMM.EXPR.matrix > calm51500no12no6.TMM.EXPR.matrix

    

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