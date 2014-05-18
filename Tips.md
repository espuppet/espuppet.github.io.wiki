# Tips

## 账户密码遗忘

在出现grub画面时，选择linux引导项，然后按e键；

选择以kernel开头的一行，再按e 键，在此行的末尾，按空格键后输入single，以回车键来退出编辑模

回车返回，然后按b键启动，即可直接进入linux单用户模式

    passwd root
    
## ibus消失

    ibus-daemon -dxr
    
## Mysql密码遗忘

1、停止Mysql服务：service mysql stop

2、使用安全方式启动Mysql:mysqladmin -u root flush-privileges password “newpassword”

3、修改密码：
    
先执行mysql -u root mysql

然后 Update user SET password=PASSWORD(“new password”) Where user=’name’;

## 删除旧内核的启动

查看安装的内核

    dpgk --get-selections | grep linux-image
    
现在正在用的内核

    uname -a
    
删掉旧内核k

    apt-get remove linux-image-2.6.32-24-generic

##启用终端的vi模式

    set -o vi

## shadowsocks部署

安装 autoconf,buildessential,libtool,openssl-devel,gcc

./config && make

