# hp_annotate

Stages to annotate consensus sequence(s). Use -h after any command for a list of options.

### hp_pairwise_align
Align amplicons to reference.

*Output files:* <br> 

*Input/Output Arguments:* 

Option        | Description
------------- |-------------
--amplicons_fa         |Fasta file with assembled amplicons
--ref_fa         |Reference fasta file
--ref_gtf         |GTF format file containing amplicon regions. Primary and alternate coding regions should be provided in the attribute field (for amino acid alignment).
--outdir      |Output directory, default is current directory

*Settings:*

Option        | Description
------------- |-------------
--keep_tmp | Keep temporary directory (default: False)
--quiet       |Do not write output to console (silence stdout and stderr) (default: False)
--logfile     |Append console output to this file.
--debug       |Print commands but do not run (default: False)

### hp_post_assembly

### hp_extract_pairwise

### hp_annotate_from_ref