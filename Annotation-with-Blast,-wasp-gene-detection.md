In this chapter we will first annotate the denovo assembly using Drosophila database. Next we will blast the assmbly against Nasonia and Tribolium to detect wasp genes in the beetle transcriptome


### Blast against drosophila

for each species, first we perform blast against drosophila proteome for that drosophila is well annotated and is quite close to our beetles. 


### Blast against Nasonia and Tribolium to detect wasp genes in the beetle transcriptome

Nasonia (most close to the wasp) and Tribolium (most close to the beetle) proteome were used to (hopefully) detect wasp genes in the assembly. 


### Scripts for blast, taking Calmariensis as an example


    cd /proj/b2013028/nobackup/xuyue2/blastcalm_nasoniaandtribolium

    #make database

    /sw/apps/bioinfo/blast/2.2.31+/milou/bin/makeblastdb -in /proj/b2013028/nobackup/xuyue2/blastcalm_nasoniaandtribolium/Nasonia_vitripennis.fasta -dbtype prot

    /sw/apps/bioinfo/blast/2.2.31+/milou/bin/makeblastdb -in /proj/b2013028/nobackup/xuyue2/blastcalm_nasoniaandtribolium/drosoph.fasta -dbtype prot

    /sw/apps/bioinfo/blast/2.2.31+/milou/bin/makeblastdb -in /proj/b2013028/nobackup/xuyue2/blast_honeybeeandtribolium/Tribolium_proteome -dbtype prot

    #run blast (write a for loop if there are too many reference databases)

    /sw/apps/bioinfo/blast/2.2.31+/milou/bin//blastx -query /proj/b2013028/INBOX/private/rsemevalcalm/calmf_0421.fasta -db /proj/b2013028/nobackup/xuyue2/blastcalm_nasoniaandtribolium/Nasonia_vitripennis.fasta -out calmblastnasonia.out6 -evalue 1e-5 -num_threads 8 -max_target_seqs 1 -outfmt 6

    /sw/apps/bioinfo/blast/2.2.31+/milou/bin//blastx -query /proj/b2013028/INBOX/private/rsemevalcalm/calmf_0421.fasta -db /proj/b2013028/nobackup/xuyue2/blastcalm_nasoniaandtribolium/drosoph.fasta -out calmblastdroso.out6 -evalue 1e-5 -num_threads 8 -max_target_seqs 1 -outfmt 6

    /sw/apps/bioinfo/blast/2.2.31+/milou/bin//blastx -query /proj/b2013028/INBOX/private/rsemevalcalm/calmf_0421.fasta -db /proj/b2013028/nobackup/xuyue2/blastcalm_nasoniaandtribolium/Tribolium_proteome -out calmblasttribo.out6 -evalue 1e-5 -num_threads 8 -max_target_seqs 1 -outfmt 6
 


After blast, out format 6 results looks like this:

    TRINITY_DN100008_c0_g1_i1	tr|D6X2E6|D6X2E6_TRICA	60.49	81	32	0	3	245	69	149	9e-35	119
    TRINITY_DN100019_c0_g1_i1	tr|D6WXD7|D6WXD7_TRICA	30.00	200	111	9	271	795	236	431	2e-06	48.1
    TRINITY_DN100036_c0_g1_i1	tr|D2A375|D2A375_TRICA	29.49	78	55	0	1	234	146	223	6e-09	52.0


In order to get more information of all the blast hits, typically coverage, gene names and length.

    /sw/apps/bioinfo/trinity/2.1.0/milou/util/analyze_blastPlus_topHit_coverage.pl /proj/b2013028/nobackup/xuyue2/blastcalm_nasoniaandtribolium/calmdroso.out6 /proj/b2013028/INBOX/private/rsemevalcalm/calmf_0421.fasta /proj/b2013028/nobackup/xuyue2/blastcalm_nasoniaandtribolium/drosoph.fasta

print out the following format which includes all the information we need (name.out6.w_pct_hit_length), pct_hit_len_aligned is the coverage.

    #qseqid	sseqid	pident	length	mismatch	gapopen	qstart	qend	sstart	send	evalue	bitscore	db_hit_len	pct_hit_len_aligned	hit_descr
    TRINITY_DN48025_c0_g1_i1	gi|7295806|gb|AAF51108.1|	51.92	52	25	0	49	204	1	52	3e-15	68.9	52	20.55	(AE003579) CG12795 gene product [Drosophila melanogaster]
    TRINITY_DN74563_c1_g1_i10	gi|7297794|gb|AAF53044.1|	34.35	131	83	1	2180	1797	90	220	3e-13	70.1	131	49.43	(AE003630) CG12253 gene product [Drosophila melanogaster]
    TRINITY_DN80918_c3_g1_i5	gi|7302122|gb|AAF57221.1|	64.29	84	30	0	513	764	150	233	8e-29	121	84	16.97	(AE003781) CG2201 gene product [Drosophila melanogaster]
    TRINITY_DN80415_c2_g3_i1	gi|7298039|gb|AAF53280.1|	58.85	192	66	4	43	579	465	656	2e-63	213	192	18.15	(AE003639) CG6263 gene product [Drosophila melanogaster]
    TRINITY_DN80616_c0_g1_i5	gi|7296030|gb|AAF51327.1|	56.64	858	306	13	7136	4725	24	869	0.0	971	846	35.98	(AE003584) CG7337 gene product [Drosophila melanogaster]


### Extract unique transcripts in wasps (coverage threshold 99.5%)
    #go to /proj/b2013028/nobackup/xuyue2/blastcalm_nasoniaandtribolium
    awk '$14 > 99.5' calmblasttribo.out6.w_pct_hit_length | awk '{print $1}' > tribo99.5id
    awk '$14 > 99.5' calmblastnasonia.out6.w_pct_hit_length  | awk '{print $1}' > nasonia99.5id
    grep -F -x -v -f tribo99.5id nasonia99.5id > uniquenasonia99.5
    perl /proj/b2013028/nobackup/xuyue2/blastpus_honeybeeandtribolium/get_sequences.pl /proj/b2013028/INBOX/private/rsemevalcalm/calmf_0421.fasta /proj/b2013028/nobackup/xuyue2/blastcalm_nasoniaandtribolium/uniquenasonia99.5 waspgenecalm.fasta


### Quantification using Salmon

    #build index for quasi-mapping
#/proj/b2013028/INBOX/private/salmonpus/Salmon-latest_linux_x86_64/bin/salmon index -t /proj/b2013028/nobackup/xuyue2/blastcalm_nasoniaandtribolium/waspgenecalm.fasta -i transcriptswaspcalm_index --type quasi -k 31

    #run salmon, with both wasp genes detected by calm and pus

    for i in control_1h_rep1 control_1h_rep2 control_1h_rep3 control_1h_rep4 control_1h_rep5 control_1h_rep6 treat_1h_rep1 treat_1h_rep2 treat_1h_rep3 treat_1h_rep4 treat_1h_rep5 treat_1h_rep6 control_4h_rep1 control_4h_rep2 control_4h_rep3 control_4h_rep4 treat_4h_rep1 treat_4h_rep2 control_12h_rep1 control_12h_rep2 treat_12h_rep1 treat_12h_rep2 control_24h_rep1 control_24h_rep2 control_24h_rep3 control_24h_rep4 treat_24h_rep1 treat_24h_rep2

    do

    /proj/b2013028/INBOX/private/salmonpus/Salmon-latest_linux_x86_64/bin/salmon quant -i /proj/b2013028/nobackup/xuyue2/blastcalm_nasoniaandtribolium/transcriptswaspcalm_index -l A -1 /proj/b2013028/INBOX/private/denocalm/"$i"_non_rRNA_1.fq.gz -2 /proj/b2013028/INBOX/private/denocalm/"$i"_non_rRNA_2.fq.gz --gcBias -o /proj/b2013028/nobackup/xuyue2/blastcalm_nasoniaandtribolium/"$i"_waspfilteredcalm_quant

    /proj/b2013028/INBOX/private/salmonpus/Salmon-latest_linux_x86_64/bin/salmon quant -i /proj/b2013028/nobackup/xuyue2/salmonwasppus/transcriptspus_index -l A -1 /proj/b2013028/INBOX/private/denocalm/"$i"_non_rRNA_1.fq.gz -2 /proj/b2013028/INBOX/private/denocalm/"$i"_non_rRNA_2.fq.gz --gcBias -o /proj/b2013028/nobackup/xuyue2/blastcalm_nasoniaandtribolium/"$i"_waspfilteredcalmmaptopus_quant


    done

#Try with raw data


    for i in control_1h_rep1 control_1h_rep2 control_1h_rep3 control_1h_rep4 control_1h_rep5 control_1h_rep6 control_1h_rep7 treat_1h_rep1 treat_1h_rep2 treat_1h_rep3 treat_1h_rep4 treat_1h_rep5 treat_1h_rep6 treat_1h_rep7 control_4h_rep1 control_4h_rep2 control_4h_rep3 control_4h_rep4 control_4h_rep5 treat_4h_rep1 treat_4h_rep2 treat_4h_rep3 treat_4h_rep4 control_12h_rep1 control_12h_rep2 treat_12h_rep1 treat_12h_rep2 control_24h_rep1 control_24h_rep2 control_24h_rep3 control_24h_rep4 treat_24h_rep1 treat_24h_rep2 treat_24h_rep3

do
/proj/b2013028/INBOX/private/salmonpus/Salmon-latest_linux_x86_64/bin/salmon quant -i /proj/b2013028/nobackup/xuyue2/blastcalm_nasoniaandtribolium/transcriptswaspcalm_index -l A -1 
/proj/b2013028/INBOX/private/rawdatasoftlinkcalm/"$i".1.fastq.gz -2 
/proj/b2013028/INBOX/private/rawdatasoftlinkcalm/"$i".2.fastq.gz --gcBias -o /proj/b2013028/nobackup/xuyue2/blastcalm_nasoniaandtribolium/"$i"_rawwaspfilteredcalm_quant

done

/proj/b2013028/INBOX/private/rawdatasoftlinkcalm