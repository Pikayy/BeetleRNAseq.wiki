For Illumina data, the later cycles of the sequencing process have a lower average quality than the earliest cycles. Therefore, low quality bases from the 3' must be filtered until the quality reaches a certain quality-threshold. On the other hand, partial adapter sequences can be found within sequenced reads. Removing adapters can also significantly increase the aligned read proportion. Both issues can be seen in the FastQC report generated on the quality control phase. In our case, we do not have a reference genome, which makes it rather important to do quality trimming and adapter removal for the raw reads. Clean reads after filtering will be used for de-novo assembly and mapping.

Manuals for using Trimmomatic:

https://github.com/biomendi/QUICK-GUIDE-TO-BUILD-DE-NOVO-ASSEMBLIES/wiki/Quality-trimming-&-adapter-removal

If you do your sequencing in other institutions, contact them for the fasta file of adapters, or create a fasta file by yourself. 

Alternatively, you can run all the steps above in your de-novo assembly scripts by adding --trimmomatic
and --quality_trimming_params to change parameters, more details see the next page: De novo assembly