# hp_assemble

Stages to assemble consensus sequence(s). Use -h after any command for a list of options.

### hp_assemble_denovo
Assemble reads using denovo assembly.

*Output files:* <br> denovo_contigs.fna <br> denovo_summary.txt

*Input/Output Arguments:* 

Option        | Description
------------- |-------------
--fq1         |Fastq file with read 1.
--fq2         |Fastq file with read 2.
--fqU         |Fastq file with unpaired reads.
--outdir      |Output directory (default: current directory).

*Assembly Options:*

Option                   | Description
-------------------------|-------------
--no_error_correction| Do not perform error correction (default: False)
--subsample |Use a subsample of reads for assembly
--seed                   |Seed for random number generator (ignored if not subsampling)

*Settings:*

Option        | Description
------------- |-------------
--ncpu | Number of CPU to use (default: 1).
--keep_tmp | Keep temporary directory (default: False).
--quiet       |Do not write output to console (silence stdout and stderr) (default: False).
--logfile     |Append console output to this file.
--debug       |Print commands but do not run (default: False).

### hp_assemble_amplicons

Assemble contigs using reference and amplicon regions.

*Output files:* <br> amplicon_assembly.fna

*Input/Output Arguments:* 

Option        | Description
------------- |-------------
--contigs_fa         |Fasta file with assembled contigs.
--ref_fa         |Fasta file with reference genome to scaffold against.
--ref_gtf         |GTF format file containing amplicon regions.
--outdir      |Output directory (default: current directory).

*Scaffold Options:*

Option                   | Description
-------------------------|-------------
--sample_id| Sample ID (default: sampleXX).
--padding |Bases to include outside reference annotation (default: 50).

*Settings:*

Option        | Description
------------- |-------------
--keep_tmp | Keep temporary directory (default: False).
--quiet       |Do not write output to console (silence stdout and stderr) (default: False).
--logfile     |Append console output to this file.
--debug       |Print commands but do not run (default: False).

### hp_assemble_scaffold

Scaffold contigs using reference sequence.

*Output files:* <br> scaffold_aligned.fa <br> scaffold_assembly.fa <br> scaffold_imputed.fa <br> scaffold_padded.out

*Input/Output Arguments:* 

Option        | Description
------------- |-------------
--contigs_fa         |Fasta file with assembled contigs.
--ref_fa       |Fasta file with reference genome to scaffold against.
--outdir      |Output directory (default: current directory).

*Scaffold Options:*

Option                   | Description
-------------------------|-------------
--seqname           |Name to append to scaffold sequence (default: sample01).

*Settings:*

Option        | Description
------------- |-------------
--keep_tmp        |Additional options (default: False).
--quiet       |Do not write output to console (silence stdout and stderr) (default: False).
--logfile     |Append console output to this file.
--debug       |Print commands but do not run (default: False).

### hp_align_reads

Align reads to reference.

*Output files:* <br> aligned.bam <br> aligned.bt2.out

*Input/Output Arguments:* 

Option        | Description
------------- |-------------
--fq1         |Fastq file with read 1.
--fq2         |Fastq file with read 2.
--fqU         |Fastq file with unpaired reads.
--ref_fa.     |Reference fasta file.
--outdir      |Output directory (default: current directory).

*Alignment Options:*

Option                   | Description
-------------------------|-------------
--bt2_preset           |{very-fast, fast, sensitive,very-sensitive,very-fast-local,fast-local,sensitive-local,very-sensitive-local}
--sample_id |Sample ID. Used as read group ID in BAM (default: sampleXX).
--no_realign |Do not realign indels (default: False).
--remove_duplicates |Remove duplicates from final alignment. Otherwise duplicates are marked but not removed (default: False).
--encoding |{Phred+33,Phred+64} Quality score encoding.

*Settings:*

Option        | Description
------------- |-------------
--ncpu    |Number of CPUs to use (default: 1).
--xmx | Maximum heap size for Java VM, in GB (default: 32).
--keep_tmp        |Additional options (default: False).
--quiet       |Do not write output to console (silence stdout and stderr) (default: False).
--logfile     |Append console output to this file.
--debug       |Print commands but do not run (default: False).

### hp_call_variants

Call variants.

*Output files:* <br> variants.vcf.gz

*Input/Output Arguments:* 

Option        | Description
------------- |-------------
--aln_bam         |Alignment file.
--ref_fa       |Reference fasta file.
--outdir      |Output directory (default: False).

*Variant Calling Options:*

Option                   | Description
-------------------------|-------------
--emit_all           |Output calls for all site (default: False).
--min_base_qual | Minimum base quality required to consider a base for calling (default: 15).

*Settings:*

Option        | Description
------------- |-------------
--ncpu    |Number of CPUs to use (default: 1).
--xmx | Maximum heap size for Java VM, in GB (default: 32).
--keep_tmp        |Additional options (default: False).
--quiet       |Do not write output to console (silence stdout and stderr) (default: False).
--logfile     |Append console output to this file.
--debug       |Print commands but do not run (default: False).

### hp_vcf_to_consensus

Create consensus sequence from VCF.

*Output files:* <br> consensus.fna

*Input/Output Arguments:* 

Option        | Description
------------- |-------------
--vcf         |VCF file (created with all sites).
--outdir      |Output directory (default: False).
--sampidx | Index for sample if multi-sample VCF (default: 0).

*Variant Options:*

Option                   | Description
-------------------------|-------------
--min_DP           | Minimum depth to call site (default: 1).
--major |Allele fraction to make unambiguous call (default: 0.5).
--minor | Allele fraction to make ambiguous call (default: 0.2).

*Settings:*

Option        | Description
------------- |-------------
--keep_tmp        |Additional options (default: False).
--quiet       |Do not write output to console (silence stdout and stderr) (default: False).
--logfile     |Append console output to this file.

### hp_refine_assembly

Three step assembly refinement: align reads, call variants, and update reference.

*Output files:* <br> refined.fna

*Input/Output Arguments:* 

Option        | Description
------------- |-------------
--fq1         |Fastq file with read 1.
--fq2         |Fastq file with read 2.
--fqU         |Fastq file with unpaired reads.
--ref_fa.     |Reference fasta file.
--outdir      |Output directory (default: False).

*Refinement Options:*

Option                   | Description
-------------------------|-------------
--max_step           |Maximum number of refinement steps (default: 1).
--subsample |Use a subsample of reads for refinement.
--seed |Seed for random number generator (ignored if not subsampling).
--sample_id |Sample ID. Used as read group ID in BAM (default: sampleXX).


*Settings:*

Option        | Description
------------- |-------------
--ncpu    |Number of CPUs to use (default: 1).
--xmx | Maximum heap size for Java VM, in GB (default: 32).
--keep_tmp        |Additional options (default: False).
--quiet       |Do not write output to console (silence stdout and stderr) (default: False).
--logfile     |Append console output to this file.
--debug       |Print commands but do not run (default: False).

### hp_finalize_assembly
Finalize consensus sequence, align all reads to consensus, and call variants in dataset.

*Output files:* <br> final.fna <br> final.ban <br> final.vcf.gz

*Input/Output Arguments:* 

Option        | Description
------------- |-------------
--fq1         |Fastq file with read 1.
--fq2         |Fastq file with read 2.
--fqU         |Fastq file with unpaired reads.
--ref_fa |Consensus fasta file.
--outdir      |Output directory (default: current directory).

*Consensus Options:*

Option                   | Description
-------------------------|-------------
--bt2_preset|{very-fast,fast,sensitive,very-sensitive,very-fast-local,fast-local,sensitive-local,very-sensitive-local} Bowtie2 preset to use (default: very-sensitive).
--sample_id |Sample ID (default: sampleXX).

*Settings:*

Option        | Description
------------- |-------------
--ncpu | Number of CPU to use (default: 1).
--keep_tmp | Keep temporary directory (default: False).
--quiet       |Do not write output to console (silence stdout and stderr) (default: False).
--logfile     |Append console output to this file.
--debug       |Print commands but do not run (default: False).
