1. git add + 需要添加的文件名 或者git add --all 将所有的文件全部添加，我这里是git add test.txt，然后再次git status 查看状态，可以发现test.txt变成了绿色，这时候文件就已经添加到本地仓库了.
1. git commit -m “修改说明”。-m后面添加的是对本次操作的说明，加入你修改了代码或者重新上传了什么东西都做个简单说明，别人看了就知道是怎么回事了
1. git remote add origin https://github.com/nie/mygit2.git 如果关联出现错误则执行下列语句后再进行关联： git remote rm origin
1. 通过如下命令进行代码合并git pull --rebase origin master  注：pull=fetch+merge   或者git pull origin master  git push -u origin master
1. git push -u origin master  以后push就不需要再加-u参数 $ git push origin master
