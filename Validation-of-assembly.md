##The Transcriptome Contig Nx Statistic 
(See trinity github pipeline: https://github.com/trinityrnaseq/trinityrnaseq/wiki/Transcriptome-Contig-Nx-and-ExN50-stats)

One way of assessing the quality of de-novo assembly is to compute N50 (at least half of all assembled bases are in transcript contigs of at least the N50 length value). In addition, the total number of transcripts, "genes", and the average length of contigs is usually (not always) a sign of the quality of assembly, further process of the "raw" transcriptome will be listed below.

    module load bioinfo-tools
    module load trinity
    /sw/apps/bioinfo/trinity/2.1.0/milou/util/TrinityStats.pl  Trinity.fasta
 
###Results of the Transcriptome Contig Nx Statistic of the raw output from trinity

Calm:
    
    ########################################
    ## Counts of transcripts, etc.
    ########################################
    Total trinity 'genes':	217015
    Total trinity transcripts:	302219
    Percent GC: 35.85

    ########################################
    Stats based on ALL transcript contigs:
    ########################################


	Contig N10: 4299
	Contig N20: 2891
	Contig N30: 2100
	Contig N40: 1539
	Contig N50: 1077


	Median contig length: 317
	Average contig: 625.34
	Total assembled bases: 188988639


Pus:

    ################################
    ## Counts of transcripts, etc.
    ################################
    Total trinity 'genes':	195422
    Total trinity transcripts:	283576
    Percent GC: 36.10


    ########################################
    Stats based on ALL transcript contigs:
    ########################################


	Contig N10: 6141
	Contig N20: 3806
	Contig N30: 2707
	Contig N40: 1983
	Contig N50: 1428


	Median contig length: 333
	Average contig: 726.44
	Total assembled bases: 206000170

##Filtering Transcripts Based on Expression Values to get "unigenes"???still not sure
For each transcriptome, we apply two methods to remove redundancy. In order to obtain the expression level of each transcript, We mapped all the reads back to the transcriptomes using RSEM methods (see Estimating Transcript Abundance) and got a gene matrix.

First, only retain the most highly expressed isoform per gene

    /proj/b2013028/INBOX/private/trinityfilter/trinityrnaseq-2.2.0/util/filter_low_expr_transcripts.pl --matrix /proj/b2013028/INBOX/private/calmrsem/calmiso.TPM.not_cross_norm --transcripts /proj/b2013028/INBOX/private/denocalm/trinitycalm/trinity.calm.a1/calmtrinity.fasta --trinity_mode --highest_iso_only > calmhighest.fasta
    /sw/apps/bioinfo/trinity/2.1.0/milou/util/misc/fasta_filter_by_min_length.pl /proj/b2013028/INBOX/private/trinityfilter/calmisohighest.fasta 500 > calmisohighest500.fasta #500bp as threshold
    #pushighet.fasta for pus

Second, retained only isoforms that accounted for 51% or more of the expression for that cluster to reduce redundancy.
    
    /proj/b2013028/INBOX/private/trinityfilter/trinityrnaseq-2.2.0/util/filter_low_expr_transcripts.pl --matrix /proj/b2013028/INBOX/private/calmrsem/calmiso.TPM.not_cross_norm --transcripts /proj/b2013028/INBOX/private/denocalm/trinitycalm/trinity.calm.a1/calmtrinity.fasta --trinity_mode --min_pct_dom_iso 51 > calmiso51.fasta
    /sw/apps/bioinfo/trinity/2.1.0/milou/util/misc/fasta_filter_by_min_length.pl /proj/b2013028/INBOX/private/trinityfilter/calmiso51.fasta 500 > calmiso51500.fasta

The parameters used for filter_low_expr_transcripts.pl are defined as follows:


    --matrix <string>            expression matrix (TPM or FPKM, *not* raw counts, ideally be your TPM matrix - or TMM-normalized TPM matrix

    --transcripts <string>       transcripts fasta file (eg. Trinity.fasta)


  # expression level filter:

     --min_expr_any <float>      minimum expression level required across any sample (default: 0)

  # Isoform-level filtering

     --min_pct_dom_iso <int>         minimum percent of dominant isoform expression (default: 0)
          or  
     --highest_iso_only          only retain the most highly expressed isoform per gene (default: off)
                                 (mutually exclusive with --min_pct_iso param)

     # requires gene-to-transcript mappings

     --trinity_mode              targets are Trinity-assembled transcripts
         or
     --gene_to_trans_map <string>   file containing gene-to-transcript mappings
                                    (format is:   gene(tab)transcript )




##Assessment of transcriptome assembly completeness using BUSCO

BUSCO stands for Benchmarking Universal Single-Copy Orthologs from OrthoDB. The aim of BUSCO is to provide quantitative measures of the completeness of de-novo assembled transcriptomes.

BUSCO genome assembly assessment first identifies candidate regions from the genome/transcriptome to be
assessed with tBLASTn (Blast+ package) searches using BUSCO consensus sequences. Gene structures are
then predicted using Augustus/EMBOSS with BUSCO block profiles. Finally, these predicted genes, or all
genes from an annotated gene set or transcriptome, are assessed using HMMER and lineagespecific
BUSCO profiles (in our case, arthropods BUSCO profiles) to classify matches as complete, duplicated, fragmented, or missing.


* Download Busco 
    http://busco.ezlab.org/
* Software needed: 

    Python 3

    HMMER 3.1: http://hmmer.janelia.org/

    Blast+: http://ftp.ncbi.nlm.nih.gov/blast/executables/blast+/LATEST/

    Augustus (genome assessment only)

    EMBOSS transeq (transcriptome assessment only): ftp://emboss.open-bio.org/pub/EMBOSS/

All the module above can be loaded in UPPMAX by module load. But if you download by yourself make sure that all the required software are installed and accessible in the environment variable by setting environment variable: e.g., if the path of hmmer is /proj/b2013028/INBOX/private/denopus/BUSCO_v1.22/hmmer-3.1b2-linux-intel-x86_64, do the following command to pull it to the environment path:

    export PATH=$PATH:/proj/b2013028/INBOX/private/denopus/BUSCO_v1.22/hmmer-3.1b2-linux-intel-x86_64/binaries

In the following code we assess the completeness of the two trancriptomes that we made for each speices in the previous section: 

* Calm:

calmhighest500.fasta: only keep the highest expressed isoform + a minimum contig length of 500 bp

    Total trinity transcripts:	39776
    Contig N50: 1395
    Average contig: 1175.45
    Total assembled bases: 46754593
calm51500.fasta: only including isoforms that accounted for 51% or more of the expression of a gene + a minimum contig length of 500 bp

    Total trinity transcripts:	47665
    Contig N50: 1506
    Average contig: 1232.46
    Total assembled bases: 58745284
* Pus: same as calm

pushighest500.fasta

    Total trinity transcripts:	38286
    Contig N50: 1498
    Average contig: 1231.00
    Total assembled bases: 47130136

pustrinity51500.fasta

    Total trinity transcripts:	46291
    Contig N50: 1636
    Average contig: 1299.90
    Total assembled bases: 60173611

(/proj/b2013028/INBOX/private/allshfile/busco.sh)

    #!/bin/bash

    #SBATCH -A b2013028
    #SBATCH -p core
    #SBATCH -n 16
    #SBATCH -t 1-00:00:00
    #SBATCH --mail-user=xuyue.yang@su.se
    #SBATCH --mail-type=ALL

    PATH=$PATH:/proj/b2013028/INBOX/private/denopus/BUSCO_v1.22/buscocalm #set environment path

    module load python/3.4.3
    module load bioinfo-tools
    module load blast/2.2.31+
    module load emboss/6.5.7
    export PATH=$PATH:/proj/b2013028/INBOX/private/denopus/BUSCO_v1.22/hmmer-3.1b2-linux-intel-x86_64/binaries

    cd /proj/b2013028/INBOX/private/denopus/BUSCO_v1.22/buscocalm
   
    #calm

    python /proj/b2013028/INBOX/private/denopus/BUSCO_v1.22/BUSCO_v1.22.py -o buscocalmhighest500 -in /proj/b2013028/INBOX/private/trinityfilter/calmhighest500.fasta -l /proj/b2013028/INBOX/private/denopus/arthropoda -m trans

    #python /proj/b2013028/INBOX/private/denopus/BUSCO_v1.22/BUSCO_v1.22.py -o buscocalm51500 -in /proj/b2013028/INBOX/private/trinityfilter/calm51500.fasta -l /proj/b2013028/INBOX/private/denopus/arthropoda -m trans

    #pus
    python /proj/b2013028/INBOX/private/denopus/BUSCO_v1.22/BUSCO_v1.22.py -o buscopushighest500 -in /proj/b2013028/INBOX/private/trinityfilter/pushighest500.fasta -l /proj/b2013028/INBOX/private/denopus/arthropoda -m trans

    python /proj/b2013028/INBOX/private/denopus/BUSCO_v1.22/BUSCO_v1.22.py -o buscopus51500 -in /proj/b2013028/INBOX/private/trinityfilter/pustrinity51500.fasta -l /proj/b2013028/INBOX/private/denopus/arthropoda -m trans


###Busco results

Transcriptome of for calm: 
    
    * Best: calm51500.fasta

    Total trinity transcripts:	47665
    Contig N50: 1506
    Average contig: 1232.46
    
     1960    Complete BUSCOs (73.27%)
     1654    Complete and single-copy BUSCOs
     306     Complete and duplicated BUSCOs
     192     Fragmented BUSCOs
     523     Missing BUSCOs
     2675    Total BUSCO groups searched
    
    calmhighest500.fasta: (66.69%)

Transcriptome of pus:

    * Best: pustrinity51500.fasta:

    Total trinity transcripts:	46291
    Contig N50: 1636
    Average contig: 1299.90

    1929 Complete BUSCOs (72.11%)
    1672 Complete and single-copy BUSCOs
    257  Complete and duplicated BUSCOs	
    213  Fragmented BUSCOs
    533  Missing BUSCOs
    2675 Total BUSCO groups searched

    pushighest500.fasta: (66.46%)

According to the busco results and basic statistics of both transcriptomes, the best transcriptome for both species is the one which filters for isoforms that accounted for 51% or more of the expression of a gene + a minimum contig length of 500 bp 

   ``/sw/apps/bioinfo/trinity/2.1.0/milou/util/support_scripts/get_Trinity_gene_to_trans_map.pl /proj/b2013028/INBOX/private/trinityfilter/pustrinity500.fasta >  Trinitypus.fasta.gene_trans_map``