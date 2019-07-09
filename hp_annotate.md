# hp_annotate

Stages to annotate consensus sequence(s). Use -h after any command for a list of options.

### pairwise_align
Align amplicons to reference.

*Output files:* <br> 
pairwise_aligned.json

*Input/Output Arguments:* 

Option        | Description
------------- |-------------
--amplicons_fa         |Fasta file with assembled amplicons.
--ref_fa         |Reference fasta file.
--ref_gtf         |GTF format file containing amplicon regions. Primary and alternate coding regions should be provided in the attribute field (for amino acid alignment).
--outdir      |Output directory (default: False).

*Settings:*

Option        | Description
------------- |-------------
--keep_tmp | Keep temporary directory (default: False).
--quiet       |Do not write output to console (silence stdout and stderr) (default: False).
--logfile     |Append console output to this file.
--debug       |Print commands but do not run (default: False).


### extract_pairwise
Extract sequence regions from pairwise alignment.

*Output files:* <br> 
stdout.fasta

*Input/Output Arguments:* 

Option        | Description
------------- |-------------
--align_json         |JSON file describing alignment (output of _pairwise_align_ stage).
--outfile         |Output file (default: stdout).

*Options:*

Option        | Description
------------- |-------------
--outfmt       |Format for output: nuc_fa, aln_fa, amp_gtf, ost, or prot_fa (default: nuc_fa).
--refreg |Reference region. String format is ref:start-stop. For example, the region string to extract pol when aligned to HXB2 is HIV_B.K03455.HXB2:2085-5096.

*Settings:*

Option        | Description
------------- |-------------
--debug       |Print commands but do not run (default: False).


### hp_annotate_from_ref
Extract sequence regions from pairwise alignment.

*Output files:* <br> 

*Input/Output Arguments:* 

Option        | Description
------------- |-------------
--align_json         |JSON file describing alignment (output of _pairwise_align_ stage).
--ref_gtf         |GTF format file containing amplicon regions. 
--outfile         |Output file (default: stdout).

*Settings:*

Option        | Description
------------- |-------------
--debug       |Print commands but do not run (default: False).


