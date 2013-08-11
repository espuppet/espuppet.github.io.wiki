# Git

## 解决Windows下Push时输入username和password而不是ssh-key

Github有两种git push方式：SSH方式和HTTPS方式。

两者配置的url格式分别为:

    SSH: git@github.com:username/projectname.git
    HTTPS: https://username@github.com/username/projectname.git

当建立了本机密钥之后，使用ssh方式是不需要认证的，而https则每次需要输入密码

修改项目目录下的.git/config文件即可更改。

## 多人合作

[Git错误non-fast-forward后的冲突解决](http://blog.csdn.net/chain2012/article/details/7476493)

## git-svn

参考[Git与Subversion](http://git-scm.com/book/zh/Git-%E4%B8%8E%E5%85%B6%E4%BB%96%E7%B3%BB%E7%BB%9F-Git-%E4%B8%8E-Subversion)

使用svnsync时需要允许所有用户修改revprop，Windows下需要建立的文件是pre-revprop-change.bat，不是pre-revprop-change。

目的地址的写法为file:///g:/some/file，否则会出现无法打开URL错误

## 忽略文件

如果想要git忽略某些文件，在工作根目录下添加.gitignore文件，添加忽略文件名即可
