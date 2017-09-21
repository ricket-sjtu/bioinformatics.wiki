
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

## 1. `samtools view`
```
Usage: samtools view [options] <in.bam>|<in.sam> [region1 [...]]
默认情况下不加 region，则是输出所有的 region.

Options: -b       output BAM
                  默认下输出是 SAM 格式文件，该参数设置输出 BAM 格式
         -S       input is SAM
                  默认下输入是 BAM 文件，若是输入是 SAM 文件，则最好加该参数，否则有时候会报错。        
         -h       print header for the SAM output
                  默认下输出的 sam 格式文件不带 header，该参数设定输出sam文件时带 header 信息
         -H       print header only (no alignments)
                  只输出header部分，不输出比对结果
         -u       uncompressed BAM output (force -b)
                  该参数的使用需要有-b参数，能节约时间，但是需要更多磁盘空间。
         -c       Instead of printing the alignments, only count them and print the 
                  total number. All filter options, such as ‘-f’, ‘-F’ and ‘-q’ , 
                  are taken into account.
                  只输出比对的数量。如果用了过滤选项，只计算符合条件的比对结果
         -1       fast compression (force -b)
                  快速压缩
         -x       output FLAG in HEX (samtools-C specific)
                  输出的FLAG用十六进制表示
         -X       output FLAG in string (samtools-C specific)
                  输出的FLAG用字符串表示
         -c       print only the count of matching records
                  只输出匹配的记录数
         -L FILE  output alignments overlapping the input BED FILE [null]
                  输出与输入BED文件具有overlapping的比对结果
         -t FILE  list of reference names and lengths (force -S) [null]
                  使用一个list文件来作为header的输入
         -T FILE  reference sequence file (force -S) [null]
                  使用序列fasta文件作为header的输入
         -o FILE  output file name [stdout]
                  输出文件名
         -R FILE  list of read groups to be outputted [null]
                  指定需要输出的RG
         -f INT   required flag, 0 for unset [0]
                  只输出符合FLAG的比对结果
         -F INT   filtering flag, 0 for unset [0]
                  过滤掉符合FLAG的结果 
                  Skip alignments with bits present in INT [0]
                  数字4代表该序列没有比对到参考序列上
                  数字8代表该序列的mate序列没有比对到参考序列上
         -q INT   minimum mapping quality [0]
                  最小比对质量分数
         -l STR   only output reads in library STR [null]
                  只输出某个库中的reads
         -r STR   only output reads in read group STR [null]
                  只输出某个RG中的reads
         -s FLOAT fraction of templates to subsample; integer part as seed [-1]
                  用于采样的模板的比例，整数部分作为seed，如1234.60表示的是采样比例是0.60，而seed=1234
         -?       longer help
```
#### $\S$示例
```
1. 将sam文件转换成bam文件
$ samtools view -bS abc.sam > abc.bam
$ samtools view -b -S abc.sam -o abc.bam

2. 提取比对到参考序列上的比对结果
$ samtools view -bF 4 abc.bam > abc.F.bam

3. 提取paired-end reads中两条reads都比对到reference的比对结果，只需要把两个4+8的值12作为过滤参数即可
$ samtools view -bF 12 abc.bam > abc.F12.bam

4. 提取没有比对到reference的比对结果
$ samtools view -bf 4 abc.bam > abc.f.bam

5. 提取bam文件中比对到caffold1上的比对结果，并保存到sam文件格式
$ samtools view abc.bam scaffold1 > scaffold1.sam

6. 提取scaffold1上能比对到30k到100k区域的比对结果
$ samtools view abc.bam scaffold1:30000-100000 $gt; scaffold1_30k-100k.sam

7. 根据fasta文件模板，将 header 加入到 sam 或 bam 文件中
$ samtools view -T genome.fasta -h scaffold1.sam > scaffold1.h.sam
```
## 2. 