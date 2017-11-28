
Nowadays, RNA-seq technology plays a pivotal role in characterizing the transcriptome in a given sample. Quantification of gene/transcript expression, identification of novel transcripts, and detection of fusion transcripts are the three major applications of RNA-Seq.

The RNA-seq data analysis can be grouped into three categories:
- __Model-based approaches__ with both reference genome and transcriptome information.
- __Semi-model approaches__ with only the reference genome information.
- __Non-model approaches__ without reference genome and transcriptome information. 

## 1. ALIGNMENT: Short read mapping

Accurate mapping of RNA-seq reads to the reference genome/transcriptome is the critical step for downstream analysis of transcript assembly, isoform detection, quantification and fusion detection. The running speed, sensitivity and specificity is the three essential metrics for the performance assessment.  

### 1.1 algorithms
- Hash-based
- Burrows-Wheeler-Transform (BWT)-based
- FM-index
- Graph FM-index

### 1.2 Mapping tools

1. Bowtie2
2. TopHat2
3. HISAT2
4. Kallisto
5. Salmon
6. Sailfish
7. SeqMap
8. STAR

## 2. MODEL: Estimation of Gene and transcript expression
1. BitSeq
2. cufflinks
3. htseq
4. IsoEM
5. Kallisto
6. RSEM
7. rSeq
8. Sailfish
9. Salmon
10. STAR
11. Stringtie
12. eXpress

## 3. DEA: Differential Expression Analysis (DEA)
1. Ballgown
2. baySeq
3. BitSeq
4. cuffdiff
5. DESeq2
6. EBseq
7. edgeR: Exact test
8. limma+vst/voom transformation
9. NBPseq
10. NOISeqBIO
11. SAMseq
12. Sleuth

### 4. Fusion Detection
To detect the transcript-level fusion events, we should have a look at both <u>the paired-end reads that aberrantly cross different genomic regions</u>, and also the <u>single reads that span the fusion junction</u>.  

## 4. WORKFLOW

### 4.0 PREPROCESSING
- FastQC
- Trimmomatic
- Cutadapt

### 4.1 tuxedo
- tophat2 + cufflinks + cuffdiff
- hisat2 + Stringtie + ballgown
- bowtie2 + rsem + edgeR
- Kallisto + sleuth

### 4.2 Genome/transcriptome datasets
- [Homo_sapiens genome](ftp://ftp.ensembl.org/pub/release-90/fasta/homo_sapiens/dna/Homo_sapiens.GRCh38.dna_sm.toplevel.fa.gz)
- [Homo_sapiens transcriptome](ftp://ftp.ensembl.org/pub/release-90/gtf/homo_sapiens/Homo_sapiens.GRCh38.90.gtf.gz)
- Build index
- Gapped Alignment
- Estimation of the abundance
- Differential expression analysis
- Enrichment analysis 

### 4.3 RNA-seq data
- [GEO](https://www.ncbi.nlm.nih.gov/geo)
- [SRA](https://www.ncbi.nlm.nih.gov/sra)
- Download the data: `prefetch -v SRR3126346`; `ascp`
- `$ASPERA/bin/ascp -i /root/.aspera/connect/etc/asperaweb_id_dsa.putty -pQTk1 -l 300m dbtest@sra-download.ncbi.nlm.nih.gov:data/sracloud/srapub/SRR3126346 /root/ncbi/public/sra/SRR3126346.sra`

## REFERENCE
- Conesa A. et al. [A survey of best practices for RNA-seq data analysis](https://www.ncbi.nlm.nih.gov/pubmed/26813401). Genome Biol. 2016
- Oshlack A. et al. [From RNA-seq reads to differential expression results](https://www.ncbi.nlm.nih.gov/pubmed/21176179). Genome Biol. 2010
- Dobin A1 and Gingeras TR. [Mapping RNA-seq Reads with STAR](https://www.ncbi.nlm.nih.gov/pubmed/26334920). Curr Protoc Bioinformatics. 2015
- Shailesh Kumar et al. [Comparative assessment of methods for the fusion transcripts detection from RNA-Seq data](https://www.nature.com/articles/srep21597). Sci Rep. 2016