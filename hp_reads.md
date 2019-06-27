# hp_reads
Stages to manipulate reads. Use -h after any command for a list of options. 

### hp_sample_reads
Subsample reads using seqtk ([seqtk documentation](https://github.com/lh3/seqtk)).

*Output files:* <br> sample_1.fastq <br> sample_2.fastq

*Input/Output Arguments:* 

Option        | Description
------------- |-------------
--fq1         |Fastq file with read 1.
--fq2         |Fastq file with read 2.
--fqU         |Fastq file with unpaired reads.
--outdir      |Output directory (default: current directory).

*Sample Options:*

Option                   | Description
-------------------------|-------------
--nreads                 |Number of reads to sample. If greater than the number of reads in file, all reads will be sampled.
--frac                   |Fraction of reads to sample, between 0 and 1. Each read has [frac] probability of being sampled, so the number of sampled reads is not precisely [frac * number of reads].
--seed                   |Seed for random number generator.

*Settings:*

Option        | Description
------------- |-------------
--quiet       |Do not write output to console (silence stdout and stderr), default is False.
--logfile     |Append console output to this file.
--debug       |Print commands but do not run, default is False.

### hp_trim_reads
Trim reads using Trimmomatic ([Trimmomatic documentation](https://github.com/timflutre/trimmomatic)).

*Output files:* <br> trimmed_1.fastq <br> trimmed_2.fastq <br> trimmed_U.fastq <br> trimmomatic_summary.out

*Input/Output Arguments:* 

Option        | Description
------------- |-------------
--fq1         |Fastq file with read 1.
--fq2         |Fastq file with read 2.
--fqU         |Fastq file with unpaired reads.
--outdir      |Output directory (default: current directory).

*Trimmomatic Options:*

Option                   | Description
-------------------------|-------------
--adapter_file           |Adapter file.
--trimmers               |Trim commands for trimmomatic (default: ['LEADING:3', 'TRAILING:3', 'SLIDINGWINDOW:4:15', 'MINLEN:36']).
--encoding               |Quality score encoding.

*Settings:*

Option        | Description
------------- |-------------
--ncpu        |Number of CPU to use (default: 1).
--quiet       |Do not write output to console (silence stdout and stderr) (default: False).
--logfile     |Append console output to this file.
--debug       |Print commands but do not run (default: False).

### hp_join_reads
Join reads using FLASH ([FLASH documentation](https://github.com/dstreett/FLASH2)).

*Output files:* <br> joined.fastq <br> notjoined_1.fastq <br> notjoined_2.fastq

*Input/Output Arguments:* 

Option        | Description
------------- |-------------
--fq1         |Fastq file with read 1.
--fq2         |Fastq file with read 2.
--outdir      |Output directory (default: current directory).

*FLASH Settings:*

Option                   | Description
-------------------------|-------------
--min_overlap            |The minimum required overlap length between two reads to provide a confident overlap (default: 10).
--max_overlap            |Maximum overlap length expected in approximately 90% of read pairs, longer overlaps are penalized.
--allow_outies           |Also try combining read pairs in the "outie" orientation (default: False).
--encoding               |Quality score encoding.

*Settings:*

Option        | Description
------------- |-------------
--ncpu        |Number of CPU to use (default: 1).
--keep_tmp    |Keep temporary directory (default: False).
--quiet       |Do not write output to console (silence stdout and stderr) (default: False).
--logfile     |Append console output to this file.
--debug       |Print commands but do not run (default: False).

### hp_ec_reads
Error correct reads using spades ([Spades documentation](https://github.com/ablab/spades)).

*Output files:* <br> corrected_1.fastq <br> corrected_2.fastq <br> corrected_U.fastq

*Input/Output Arguments:* 

Option        | Description
------------- |-------------
--fq1         |Fastq file with read 1.
--fq2         |Fastq file with read 2.
--fqU         |Fastq file with unpaired reads.
--outdir      |Output directory (default: current directory).

*Settings:*

Option        | Description
------------- |-------------
--ncpu        |Number of CPU to use (default: 1).
--keep_tmp    |Keep temporary directory (default: False).
--quiet       |Do not write output to console (silence stdout and stderr) (default: False).
--logfile     |Append console output to this file.
--debug       |Print commands but do not run, default is False.