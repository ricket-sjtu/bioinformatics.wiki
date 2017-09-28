1. 安装`DESeq2`的时候报错
```
configure: WARNING: Only g++ version 4.7.2 or greater can be used with RcppArmadillo.
configure: error: Please use a different compiler.
```
- 解决方案
  * 安装更高版本的gcc compiler
  * 改装低版本的`RcppArmadillo`：```
install.packages("http://cran.ustc.edu.cn/src/contrib/Archive/RcppArmadillo/RcppArmadillo_0.3.930.1.tar.gz",
                 repos=NULL)
```