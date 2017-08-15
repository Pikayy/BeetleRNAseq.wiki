after getting the DE list and blastresults, we make a matrix for each transcript。


The output of blastresults is called pusblastdroso.out6.w_pct_hit_length




    bash /Users/macbookpro/Dropbox/beetle20160901/everythingnew/allsh/pus_perl_matrix.sh

output file is called "pus_14_down_001_gomatrix", 1th column gene id, 2th gene name in cg, 3th if it is DEG, 4th if it is immune related. For GO enrichment test, we manually count the number of gene that is
a. not DE not immune
b. Immune, not DE
c. DE, not immnune
d. Both immune and DE



Replace all the gene name with cg id: /Users/macbookpro/Dropbox/beetle20160901/everythingnew/allsh/pus_perl12_changnametocg.sh

Then create a matrix:
/Users/macbookpro/Dropbox/beetle20160901/everythingnew/allsh/pus_perl_matrix.sh 