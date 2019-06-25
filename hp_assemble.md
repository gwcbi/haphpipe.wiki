# hp_assemble

Stages to assemble consensus sequence(s). Use -h after any command for a list of options.

### hp_assemble_denovo
Assemble reads using denovo assembly.

*Output files:* <br> denovo_contigs.fna <br> denovo_summary.txt

*Input/Output Arguments:* 

Option        | Description
------------- |-------------
--fq1         |Fastq file with read 1
--fq2         |Fastq file with read 2
--fqU         |Fastq file with unpaired reads
--outdir      |Output directory, default is current directory

*Assembly Options:*

Option                   | Description
-------------------------|-------------
--no_error_correction| Do not perform error correction (default: False)
--subsample |Use a subsample of reads for assembly
--seed                   |Seed for random number generator (ignored if not subsampling)

*Settings:*

Option        | Description
------------- |-------------
--ncpu | Number of CPU to use (default: 1)
--keep_tmp | Keep temporary directory (default: False)
--quiet       |Do not write output to console (silence stdout and stderr) (default: False)
--logfile     |Append console output to this file.
--debug       |Print commands but do not run (default: False)

### hp_assemble_amplicons

### hp_assemble_scaffold

Scaffold contigs using reference sequence.

*Output files:* <br> scaffold_aligned.fa <br> scaffold_assembly.fa <br> scaffold_imputed.fa <br> scaffold_padded.out

*Input/Output Arguments:* 

Option        | Description
------------- |-------------
--contigs_fa         |Fasta file with assembled contigs
--ref_fa       |Fasta file with reference genome to scaffold against
--outdir      |Output directory, default is current directory

*Scaffold Options:*

Option                   | Description
-------------------------|-------------
--seqname           |Name to append to scaffold sequence (default: sample01)

*Settings:*

Option        | Description
------------- |-------------
--keep_tmp        |Additional options (default: False).
--quiet       |Do not write output to console (silence stdout and stderr) (default: False).
--logfile     |Append console output to this file.
--debug       |Print commands but do not run, default is False.

### hp_align_reads
### hp_call_variants
### hp_vcf_to_consensus
### hp_refine_assembly