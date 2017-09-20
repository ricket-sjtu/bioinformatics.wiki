
## 1. 安装
```
source("http://bioconductor.org/biocLite.R")
biocLite("biomaRt")
library(biomaRt)
```

## 2. 有哪些marts（Marts）
```
marts <- listMarts(host="www.ensembl.org")
#               biomart               version
#1 ENSEMBL_MART_ENSEMBL      Ensembl Genes 90
#2   ENSEMBL_MART_MOUSE      Mouse strains 90
#3     ENSEMBL_MART_SNP  Ensembl Variation 90
#4 ENSEMBL_MART_FUNCGEN Ensembl Regulation 90
```
## 3. 有哪些数据集
```
ensembl <- useMart(host="www.ensembl.org", biomart="ENSEMBL_MART_ENSEMBL")
datasets <- listDatasets(ensembl)
```

## 4. 有哪些信息可以进行过滤（filters）
```
filters <- listFilters(ensembl)
## get the possible filters through keywords
grep(pattern="refseq", x=filters$description, ignore.case=TRUE)
grep(pattern="ucsc", x=filters$description, ignore.case=TRUE)
```

## 4. 有哪些属性（attributes）
```
ensembl <- useMart(host="www.ensembl.org", biomart="ENSEMBL_MART_ENSEMBL", dataset="hsapiens_gene_ensembl")
attributes <- listAttributes(ensembl)
grep(pattern="entrez", x=attributes$description, ignore.case=TRUE)
attributes[grep(pattern="entrez", x=attributes$description, ignore.case=TRUE), ]
```

## 5. 根据filters和attributes返回结果
```
my_chr <- c(1:23, "M", "X", "Y")
my_refseq_mrna <- getBM(mart=ensembl, 
                        filters="chromosome_name", values=my_chr, 
                        attributes="refseq_mrna")
my_entrez_gene <- getBM(mart = ensembl,
                        filters = 'chromosome_name', values = my_chr,
                        attributes = 'entrezgene')
 
my_ucsc_gene <- getBM(mart = ensembl,
                 filters = 'chromosome_name', values = my_chr,
                 attributes = 'ucsc')
 
my_ensembl_gene_id <- getBM(mart = ensembl,
                            filters = 'chromosome_name', values = my_chr,
                            attributes = 'ensembl_gene_id')
```

