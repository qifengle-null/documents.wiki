Git部署新项目（本地命令行执行）：

git clone;

git init;

git add .;

git commit . -m "commit my project";

git push;

git本地代码回滚：

git reset --hard commit-id



Git项目开发：

git checkout aaa;

git commit;

git push;

git checkout develop;

git pull;

git checkout aaa;

git rebase develop;

git push;

git status;  查看git当前状态

git lga;  git树结构和log日志



git pull --rebase时产生冲突
有三个选项：

git rebase --skip
效果是：抛弃本地的commit，采用远程的commit(慎用因为你本地的修改就会都没有！）

git rebase --abort
效果是：终止这次rebase

git rebase --continue
当你修改完冲突的文件：执行git add .，最后git rebase --continue就可以解决完冲突并合并到分支上了。就可以push了。
