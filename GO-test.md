after getting the DE list and blastresults, we make a matrix for each transcript。


The output of blastresults is called pusblastdroso.out6.w_pct_hit_length

Some genes have the same blast hit in a transcript level. For instance, in calmblastdroso.out6.w_pct_hit_length,
TRINITY_DN103800_c0_g1_i1 and TRINITY_DN103800_c0_g1_i2 might correspond to the same blast hit. We did our DE analysis in the gene level, thus it is recommended that we make the blast results also in a gene level.



cut -f1 calmblastdroso.out6.w_pct_hit_length > calmblastid
cut -f1 calmblastdroso.out6.w_pct_hit_length | awk -Fi '{print $1}' | sed 's/.$//'> output
cut -f2,15,16 calmblastdroso.out6.w_pct_hit_length > remainer

paste output  remainer | sort -u -k1,1 > blastcalmuni


 

###########create the matrix ###########

    bash /Users/macbookpro/Dropbox/beetle20160901/everythingnew/allsh/pus_perl_matrix.sh

output file is called "pus_14_down_001_gomatrix", 1th column gene id, 2th gene name in cg, 3th if it is DEG, 4th if it is immune related. For GO enrichment test, we manually count the number of gene that is
a. not DE not immune
b. Immune, not DE
c. DE, not immnune
d. Both immune and DE


    bash pus_perl12_changecgtoname.sh


Replace all the gene name with cg id: /Users/macbookpro/Dropbox/beetle20160901/everythingnew/allsh/pus_perl12_changnametocg.sh

Then create a matrix:
/Users/macbookpro/Dropbox/beetle20160901/everythingnew/allsh/pus_perl_matrix.sh 