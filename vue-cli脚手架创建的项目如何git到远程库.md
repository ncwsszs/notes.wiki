参考https://segmentfault.com/a/1190000009565961<br/>

***
1. `git init` 初始化仓库
2. `git status`查看当前库的状态
3. `git add .`git 会提示你 把文件提交到暂存区（也就是 git add，提交到库）_(.表是工作区所有的变化，也就是你对项目做了修改的文件，但不包括删除的文件)；_
4. `git commit -m"你对这次提交的说明"`提交到本地库中
5. `git remote add origin https://github.com/ncwsszs/test2.git`关联你的仓库
6. `git push -u origin master`提交到远程库