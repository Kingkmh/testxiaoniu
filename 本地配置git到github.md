# 本地配置git到github

1、配置本地信息

```
git config --global user.name kongminghui
git config --global user.email kmh0104@163.com
git config --list
```

2、SSH秘钥连接

```
ssh-keygen -t ed25519 -C "kmh0104@163.com"
默认地址
可设置密码
```

3、查看公钥内容（git bash）

```
cat ~/.ssh/id_ed25519.pub
```

4、复制秘钥去github上连接（settings-->SSH and GPGkeys -->New SSH key)

5、测试连接

```
SSH -T git@github.com
```

6、远程仓库建立,提交（在项目地址打开git bash)

```
git inti
git remote add origin git@github.com:Kingkmh/testxiaoniu.git  #添加远程仓库
git branch -M main  #重命名分支为main

git add . #文件添加到暂存区
git commit -m "初始提交"
git push -u origin main
```

7、后续提交（先更新再提交）

```
git pull origin main
git add .
git commit -m "代码变更"
git push origin main
```































































































