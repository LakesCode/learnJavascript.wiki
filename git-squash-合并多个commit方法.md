Git squash (合并多个commit) ，我理解目的是为了保持目标分支commit信息的精简，能够有一个清晰的主线表示这个目标分支提交的记录，防止子分支的不必要的commit信息合入进来。

在检视完合入前做下面操作：

##### Git log

找到最近mr目标分支的commit 记录id

红色就是目标分支上的 commit log，绿色是当前自己分支的commit log

##### git reset 

此命令将当前分支重置到目标分支的最后的mr

##### git stash
储存当前分支的修改

##### git checkout 
切换到目标分支

##### git pull
拉去最新代码

##### git checkout 
切换回自己的分支

##### git merge --ff 
合并目标分支到自己的分支

##### git stash apply 
取出刚才储存的修改，此时可能会有冲突，需处理下

这条命令可以参考这里学习
https://git-scm.com/book/zh/v1/Git-%E5%B7%A5%E5%85%B7-%E5%82%A8%E8%97%8F%EF%BC%88Stashing%EF%BC%89

#### git add .
添加所有修改到本地仓库

##### git commit -m "message"

提交
git push -f origin 
Push到远程分支，-f 表示强制执行