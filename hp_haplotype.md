# hp_haplotype

Assembly stages.

### predict_haplo 
Assemble haplotypes with PredictHaplo.

*Output files:* <br> 
best.fa

*Input/Output Arguments:* 

Option        | Description
------------- |-------------
--fq1 |Fastq file with read 1.
--fq2 |Fastq file with read 2.
--ref_fa |Reference sequence used to align reads (Fasta).
--interval_txt|File with intervals to perform haplotype reconstruction.
--outdir|Output directory (default: current directory).

*Options:*

Option        | Description
------------- |-------------
--min_readlength | Minimum read length passed to PredictHaplo (default: 36).

*Settings:*

Option        | Description
------------- |-------------
--keep_tmp | Keep temporary directory (default: False).
--quiet       |Do not write output to console (silence stdout and stderr) (default: False).
--logfile     |Append console output to this file.
--debug       |Print commands but do not run (default: False).

### ph_parser 
Parse output from PredictHaplo.

*Output files:* <br> 
ph_summary.txt <br>
ph_haplotypes.fna

*Input/Output Arguments:* 

Option        | Description
------------- |-------------
--haplotypes_fa |Haplotype file created by PredictHaplo.
--outdir|Output directory (default: current directory).

*Options:*

Option        | Description
------------- |-------------
--prefix | Prefix to add to sequence names.
--keep_gaps| Do not remove gaps from alignment (default: False).

*Settings:*

Option        | Description
------------- |-------------
--quiet       |Do not write output to console (silence stdout and stderr) (default: False).
--logfile     |Append console output to this file.

