| Module | Input Format | Output File Names |
|---|---|---|
| **sample_reads**  | ._fastq_._gz_ or <br> _.fastq_ or <br> _.fq_  | _sample_1.fastq_ <br> _sample_2.fastq_  |
| **trim_reads**  | ._fastq_._gz_ or <br> _.fastq_ or <br> _.fq_  | _trimmed_1.fastq_ <br> _trimmed_2.fastq_ <br> _trimmed_U.fastq_ <br> _trimmomatic_summary.out_  |
| **join_reads**  | ._fastq_._gz_ or <br> _.fastq_ or <br> _.fq_   | _joined.fastq_ <br> _notjoined_1.fastq_ <br> _notjoined_2.fastq_ |
| **ec_reads**| ._fastq_._gz_ or <br> _.fastq_ or <br> _.fq_ | _corrected_1.fastq_ <br> _corrected_2.fastq_ <br> _corrected_U.fastq_ |
| **assemble_denovo**|  ._fastq_._gz_ or <br> _.fastq_ or <br> _.fq_ | _denovo_contigs.fna_ <br> _denovo_summary.txt_ |
| **hp_assemble_amplicons** | _.fna_ or <br> _.fasta_ or <br> _.fa_ and <br> _.gtf_| _amplicon_assembly.fna_ |
| **hp_assemble_scaffold** | _.fna_ or <br> _.fasta_ or <br> _.fa_ | _scaffold_aligned.fa_ <br> _scaffold_assembly.fa_ <br> _scaffold_imputed.fa_ <br> _scaffold_padded.out_ |
| **align_reads** | ._fastq_._gz_ or <br> _.fastq_ or <br> _.fq_ and <br> _.fna_ or <br> _.fasta_ or <br> _.fa_ | _aligned.bam_ <br> _aligned.bt2.out_ |
| **call_variants** | _.bam_ and <br> _.fna_ or <br> _.fasta_ or <br> _.fa_| _variants.vcf.gz_ |
| **hp_vcf_to_consensus** |_.vcf_ | _consensus.fna_ |
| **hp_refine_assembly** |._fastq_._gz_ or <br> _.fastq_ or <br> _.fq_ and <br> _.fna_ or <br> _.fasta_ or <br> _.fa_ | _refined.fna_ |
| **finalize_assembly** |._fastq_._gz_ or <br> _.fastq_ or <br> _.fq_ and <br> _.fna_ or <br> _.fasta_ or <br> _.fa_ | _final.fna_ and <br> _final.bam_ and <br> _final.vcf.gz_ |
| **predict_haplo** |._fastq_._gz_ or <br> _.fastq_ or <br> _.fq_ and <br> _.fna_ or <br> _.fasta_ or <br> _.fa_ | _best.fa_ |
| **ph_parser** |_.fas_| _ph_summary.txt_ and <br> _ph_haplotypes.fna_|
| **pairwise_align**|_.fna_ or <br> _.fasta_ or <br> _.fa_ and <br> _.gtf_|_pairwise_aligned.json_|
| **extract_pairwise**|_.json_|_stdout.fast_|
| **annotate_from_ref**|_.json_ and <br> _.gtf_||