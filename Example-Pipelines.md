# Example Pipelines
The example pipelines are written in bash scripting language. The reference files used in both examples are included in the demo data. To run in haphpipe, execute one of the following lines:
```
haphpipe_assemble_01 read1.fq.gz read2.fq.gz ../refs/HIV_B.K03455.HXB2.fasta ../refs/HIV_B.K03455.HXB2.gtf sampleID

haphpipe_assemble_02 read1.fq.gz read2.fq.gz ../refs/HIV_B.K03455.HXB2.amplicons.fasta sampleID
```

## hp_assemble_01

This pipeline implements denovo assembly. Reads are first trimmed (_trim_reads_) and used as input for denovo assembly (_assemble_denovo_). The denovo assembly stage automatically performs error detection, but trimmed reads are also error corrected (_ec_reads_). The assembled contigs are used as input for amplicon assembly (_assemble_amplicons_) along with reference FASTA and GTF files. The assembly is then iteratively refined up to five times (_refine_assembly_) by mapping corrected reads to the assembled FASTA file and lastly finalized (_finalize_assembly_), resulting in a FASTA file with final consensus sequences, final VCF, and aligned BAM file.

![haphpipe_01](https://github.com/gwcbi/haphpipe/blob/master/haphpipe_01.png)

## hp_assemble_02

This pipeline implements reference-based mapping assembly. Reads are first trimmed (_trim_reads_) and error-corrected (_ec_reads_). The corrected reads are used as input for reference-based mapping assembly (_refine_assembly_) for up to five iterations. Lastly, the assembly is finalized (_finalize_assembly_) by mapping reads onto the refined reference sequence. The final output is a FASTA file with final consensus sequences, final VCF, and aligned BAM file.

(insert Figure 2 here)