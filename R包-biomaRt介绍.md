
## 1. 安装
```
source("http://bioconductor.org/biocLite.R")
biocLite("biomaRt")
```

## 2. 有哪些marts
```
listMarts(host="www.ensembl.org")
#               biomart               version
#1 ENSEMBL_MART_ENSEMBL      Ensembl Genes 90
#2   ENSEMBL_MART_MOUSE      Mouse strains 90
#3     ENSEMBL_MART_SNP  Ensembl Variation 90
#4 ENSEMBL_MART_FUNCGEN Ensembl Regulation 90
```