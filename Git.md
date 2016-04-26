##简明教程

[git - 简明指南](http://rogerdudler.github.io/git-guide/index.zh.html)

##下载安装
* 能够在命令行运行`git`命令

##创建一个新的仓库
* 在github上创建一个新的仓库
* 将该仓库`clone`到本地

##基本的提交操作
* 创建文件`文件1.txt`,`文件2.txt`
* 将`文件1.txt`生成一次提交，命名为“增加文件1”
* 将`文件2.txt`生成一次提交，命名为“增加文件2”

##基本的分支操作
* 创建新的分支`develop`
* 在新分支中类似上述，创建提交“增加文件3”
* 在`master`分支中类似上述，创建提交“增加文件4”

##基本的分支合并操作
* 合并分支`develop`进入`master`并生成新提交“合并develop分支”
* 删除本地与服务器上的`develop`分支

##基本的pull-request
* fork本仓库，修改自己文件夹中的内容
* 提交pull-request
