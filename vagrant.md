# Vagrant使用

## 参考

[vagrant](http://www.vagrantup.com/) 

[常用box](http://www.vagrantbox.es/)

[如何制作一个vagrant的base box](http://xuclv.blog.51cto.com/5503169/1239351) 

[vagrant使用简介](http://xuclv.blog.51cto.com/5503169/1239250)

## 使用

下载一个要使用的BOX，然后在目标路径下输入

    vagrant box add NAME LOCATION
        
    vagrant init NAME

    vagrant up
        
然后使用`vagrant ssh`即可接入虚拟机
    
## 配置

可以使用端口映射
    
修改box存放目录：在shell配置文件中添加
    
    export VAGRANT_HOME=''
        
修改完成后，记得检查存放目录下的私钥(insecure_private_key)
    
如果导入的box不对，记得检查VAGRANT_HOME/boxes下是否有重名box

### 更改Vagrant的镜像存储位置

当在Vagrant中添加box是，默认Vagrant会将这些虚拟机模板镜像文件存放在`c:\User\<Username>\.Vagrant.d`里。更改方法是，设置 `VAGRANT_HOME`环境变量指向新的位置即可。