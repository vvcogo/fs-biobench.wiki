In this page, we present the workflows already implemented in FS-BioBench:

## w1_genotyping
#### Expected arguments:

> \<num_variations\> \<out_genotyping\>

where \<num_variations\> is the number of variations to be written in the \<out_genotyping\> file.

#### Running example:

`$ python3 fs-biobench.py -w w1_genotyping 960614 out_w1.genotyping`

## w2_sequencing
#### Expected arguments:

> \<num_reads\> \<read_size\> \<out_fastq\>

where \<num_read\> is the number of NGS reads of size \<read_size\> to be written in the \<out_fastq\> file.

#### Running example:

`$ python3 fs-biobench.py -w w2_sequencing 4715311 100 out_w2.fastq`

## w3_prospection
#### Expected arguments:

> \<in_biobanks\> \<in_collections\> \<out_result\>

where \<in_biobanks\> is the MIABIS XML file containing the list of biobanks, \<in_collections\> is the MIABIS XML file containing the list of samples from those biobanks, and the \<out_result\> file is the list of prospected samples.

#### Running example:

`$ python3 fs-biobench.py -w w3_prospection w3_prospection_biobanks.xml w3_prospection_collections.xml out_w3.txt`

## w4_alignment
#### Expected arguments:

> \<in_fastq\> \<out_sam\>

where \<in_fastq\> is the input FASTQ file, and \<out_sam\> is the output SAM file containing all aligned reads.

#### Running example:

`$ python3 fs-biobench.py -w w4_alignment 1g_reads.fastq out_w4.sam`

## w5_assembly
#### Expected arguments:

> \<in_fastq\> \<out_fasta\>

where \<in_fastq\> is the input FASTQ file, and \<out_fasta\> is the output FASTA file containing the contiguous genome sequence obtained from assembling all the reads.

#### Running example:

`$ python3 fs-biobench.py -w w5_assembly 1g_reads.fastq out_w5.fasta`

## w6_gwas
#### Expected arguments:

> \<in_genotyping_1\> \<in_genotyping_N\> \<n_individuals_vcf\> \<out_vcf\> \<out_odds\> \<out_plot\>

where \<in_genotyping_1\> is the first genotyping input file, \<in_genotyping_N\> is the last genotyping input file, and the \<n_individuals_vcf\> is the number of individuals to be added between the first and the last individuals. The \<out_vcf\>, \<out_odds\>, and \<out_plot\> are the output VCF, odds and Manhattan plot files.

#### Running example:

`$ python3 fs-biobench.py -w w6_gwas genotyping_1.txt genotyping_2.txt 100 out_w6.vcf out_w6.odds out_w6.plot`

## w7_annotation
#### Expected arguments:

> \<in_fastq\> \<out_sam\> \<max_num_lines_vcf\> \<out_vcf\> \<out_annotated\>

where \<in_fastq\> is the input FASTQ file, and \<out_sam\> is the output SAM file containing the alignment of all reads. The \<max_num_lines_vcf\> is the maximal number of lines to be written in the VCF file, while the \<out_vcf\> and \<out_annotated\> are the output VCF and annotated VCF files respectively.

#### Running example:

`$ python3 fs-biobench.py -w w7_annotation 1g_reads.fastq out_w7.sam 5600000 out_w7.vcf out_w7_anno.vcf`

## w8_methylation
#### Expected arguments:

> \<in_fastq\> \<out_sam\> \<max_num_lines_bed\> \<out_bed\> \<max_num_lines_diff\> \<out_diff\>

where \<in_fastq\> is the input FASTQ file, and \<out_sam\> is the output SAM file containing the alignment of all reads. The \<max_num_lines_bed\> is the maximal number of lines to be written in the BED file, and the \<out_bed\> is the output BED file. The \<max_num_lines_diff\> is the maximal number of lines in the diff file, and \<out_diff>\ is the output diff file.

#### Running example:

`$ python3 fs-biobench.py -w w8_methylation 1g_reads.fastq out_w8.sam 960000 out_w8.bed 18000 out_w8.diff`