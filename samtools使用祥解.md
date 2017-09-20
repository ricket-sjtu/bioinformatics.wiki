
`samtools`是由Heng Li开发的针对序列比对结果标准格式`sam`及其二进制格式`bam`的分析处理工具包：
- `samtools view`：将`sam`与`bam`之间进行相互转换；
- `samtools sort`：对`bam`文件进行排序，可以按照染色体坐标，也可按照基因名等序列标识进行排序；
- `samtools merge`：合并多个排序后的`bam`文件，结果也是排序好的；
- `samtools index`：为排序后的`bam`文件建立索引，索引文件的后缀为`.bai`；
- `samtools faidx`：为FASTA文件建立索引，索引文件的后缀为`.fai`；
- `samtools tview`：将比对结果reads与基因组显示在同一张图中，类似于基因组浏览器；
- `samtools flagstat`：给出`bam`的比对结果；
- `samtools depth`：输出每个位点的测序深度，并输出到`stdout`；
- `samtools mpileup`：输出突变位点的信息，保存为`vcf`或`bcf`