# HAPHPIPE Demos
## Sample1
Sample1 is derived from a mixture of three HIV-1 subtype B references (Genbank accession numbers: AY795905, KP411829, MF373129) in a ratio of 60%, 30%, and 10%, respectively. The FASTA file contains three amplicons (protease and reverse transcriptase, integrase, and gp120) for each sample. Sample1 is processed through haphpipe_assemble_01 and the haplotype stages using the commands shown below. _Note: ensure PredictHaplo is installed prior to running_.
```
# assembly pipeline

haphpipe_assemble_01 \
    sample1/read1.fq.gz \
    sample1/read2.fq.gz \
    refs/HIV_B.K03455.HXB2.fasta \
    refs/HIV_B.K03455.HXB2.simulation.gtf demo_01

# haplotype stages

hp_predict_haplo \
    --fq1 sample1/haphpipe_assemble_01/corrected_1.fastq \
    --fq2 sample1/haphpipe_assemble_01/corrected_2.fastq \
    --ref_fa sample1/haphpipe_assemble_01/final.fna \
    --outdir sample1/haphpipe_assemble_01

hp_ph_parser \
    --haplotypes_fa sample1/haphpipe_assemble_01/PH01/PH01.best_1_1617.fas \
    --outdir sample1/haphpipe_assemble_01/PH01
```

The output files obtained should include: 
```
haphpipe_assemble_01
    final.fna
    final.vcf.gz
    final.vcf.gz.tbi
    final.bam
    final.bam.bai
    final_bt2.out
PH01
    ph_haplotypes.fna
    ph_summary.txt
```