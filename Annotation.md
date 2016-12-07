
Drosophila database

    wget ftp://ftp.ensembl.org/pub/current_fasta/drosophila_melanogaster/pep/Drosophila_melanogaster.BDGP6.pep.all.fa.gz


Arthropods database

    wget ftp://ftp.ebi.ac.uk/pub/databases/fastafiles/uniprot/uniprotkb_arthropoda.gz

Prepare database

At the first place my plan was to annotate using trinotate, however, trinotate has very strict rules for database (uniprot), which did not fit my needs. So I switched to blast2go.

Trinotate:

    cd /proj/b2013028/INBOX/private/pusannotation

    /sw/apps/bioinfo/blast/2.2.31+/milou/bin/makeblastdb -in /proj/b2013028/INBOX/private/pusannotation/Drosophila_melanogaster.BDGP6.pep.all.fa -dbtype prot

    /sw/apps/bioinfo/blast/2.2.31+/milou/bin/makeblastdb -in /proj/b2013028/INBOX/private/pusannotation/uniprotkb_arthropoda -dbtype prot



Run trinotate

     #!/bin/bash

    #SBATCH -A b2013028
    #SBATCH -p core
    #SBATCH -n 16
    #SBATCH -t 1-00:00:00

    module load python
    module load bioinfo-tools
    module load trinity
    module load blast/2.2.31+
    module load cd-hit

    cd /proj/b2013028/INBOX/private/pusannotation
    /sw/apps/bioinfo/trinity/2.1.0/milou/util/support_scripts/get_Trinity_gene_to_trans_map.pl /proj/b2013028/INBOX/private/pusannotation/pustrinity51500.fasta > Pus_Trinity.fasta.gene_trans_map
    /proj/b2013028/nobackup/xuyue/gene_annotation/Trinotate-3.0.1/auto/autoTrinotate.pl --Trinotate_sqlite /proj/b2013028/nobackup/xuyue/gene_annotation/Trinotate.sqlite\
     --transcripts /proj/b2013028/INBOX/private/pusannotation/pustrinity51500.fasta --gene_to_trans_map /proj/b2013028/INBOX/private/pusannotation/Pus_Trinity.fasta.gene_trans_map --conf /proj/b2013028/nobackup/xuyue/gene_annotation/conf.txt --CPU 12


Free archive of blast2go only allows you to do everything locally. The idea was to first compare the transcriptome with the D. melanogaster proteome.Than compare those without hits with arthropods database. (use the perl file in trinityunigenes/remove_sequence_in_the_list.pl)

    perl remove_sequence_in_the_list.pl pustrinity51500.fasta listoftranscriptstoremove.txt output.fasta

How to to delete lines in one file from another file

    grep -v -x -f listtodelete.txt wholelist.txt  # to delete lines from listtodelete.txt from wholelist.txt
    Explanation:
    -v to select non-matching lines
    -x to match whole lines only
    -f f2 to get patterns from f2

