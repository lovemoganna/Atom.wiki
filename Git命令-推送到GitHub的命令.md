## git 推送到GitHub的几个常用命令

```
1. 添加所有文件到暂存区
git add .
2. 添加提交信息
git commit -m "提交信息"
3. 添加远程库
git remote add origin 你的github项目地址
4. 推送到远程库
git push origin master
5. 代码合并
git pull --rebase origin master
事实上,如果你不做这一步,就会提交不上去.你一开始在github创建项目的时候,就会产生一个README文件,跟本地文件数量不一致.
```