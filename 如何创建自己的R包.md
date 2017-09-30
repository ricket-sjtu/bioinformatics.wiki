
R在我们的统计学分析和统计学工具的开发中的作用是不言而喻的，有时候我们需要将我们的一些工作、代码组织成一个R包，以便重复使用，那么，如何去创建自己的R包呢？这里，我们给出R包创建的几个关键步骤：

### 1. 准备好你的R函数以及示例的数据集（Prepare your R functions and the example data set）

### 2. 用函数`base::package.skeleton()`创建R包的基本结构（Build R package structure）
一个标准的R包包含以下一些文件和目录：
- `DESCRIPTION`
- `NAMESPACE`
- `Read-and-delete-me`
- `man`目录包含包的帮助文档
- `R`目录包含R代码
- `data`目录存放数据集
- `inst`目录存放一些杂项和类似`vignette`的东西
- `src`目录存放一些用C或者其他语言编写的源代码
#### $\S$创建R包`mypkg`
```
tmpdir <- "tmp"
if (file.exists(tmpdir)) unlink(tmpdir, recursive=TRUE)
dir.create(tmpdir)
source("./pkgFiles/myfunctions.R")
mydata <- read.table("./pkgFiles/mydata.txt", header=TRUE)
namespace <- c("linmodEst", "mydata")
package.skeleton(name="mypkg", namespace.path=tmpdir, force=TRUE)
```

### 3. 编写`DESCRIPTION`文件

### 4. 编写`NAMESPACE`文件

### 5. 在`man`目录中编写帮助文件`*.Rd`

### 6. 编写介绍R包的小短文（vignette）

### 7. 用`R CMD BUILD`建立和安装R包

### 8. 用`R CMD check`检查R包