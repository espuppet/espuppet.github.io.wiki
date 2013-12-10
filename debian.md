# Debian使用
 
## 命令行下自动配置Source

    apt-get install apt-spy
         
    apt-spy -d stable -a North-America/Asia
                 
## ShadowSocks安装

* gevent安装

        apt-get install libevent-dev python-pip

        pip install gevent

* 报错addrtype unkown

    1.注意检查密码

    2.指定加密方式

        nohup ./server -m table > log &

## pandoc使用

    pandoc -f markdown -t html --ascii *.md -o *.html
    
## 非特权用户无法使用ifconfig

在shell配置文件中加入
            
   export PATH=$PATH:/sbin

## 双系统时间不同步

在注册表项：`HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\TimeZoneInformation\`下中添加一项数据类型为`REG_DWORD`，名称为`RealTimeIsUniversal`，值设为`1`的键值，使Windows使用UTC时间。

详情见[Time(简体中文)-ArchWiki](https://wiki.archlinux.org/index.php/Time_%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29)

## 安装flux

[Installing F.lux on Debian Squeeze](http://okomestudio.net/biboroku/?p=1131)

Update:貌似Ubuntu 13.10和Linux Mint 16下F.lux有些问题，可以使用[redshift](https://github.com/jonls/redshift)替代。安装方法见项目的`HACKING`文件

## 指纹识别

[fingerprint-GUI project](https://launchpad.net/~fingerprint/+archive/fingerprint-gui)

## Steam安装

* 安装Nvidia闭源驱动：`apt-add-repository ppa:xorg-edger/ppa`,`apt-get update`,`apt-get install nvidia-current nvidia-settings-current`

* 如果是Intel的集成CPU，可能还需要安装Bumblebe:`apt-get install bumblebee bumblebee-nvidia`

* 利用`nvidia-xconfig`生成`xorg.conf`，注意对此文件进行修改，否则可能无法进入图形界面

* 如果机子是x86_64，还需要安装32位virtualgl兼容库，地址在[这里](http://sourceforge.net/projects/virtualgl/files/VirtualGL/)。

## Longene Wine QQ缺少`libgtk-x11-2.0`

安装`ia32-libs-gtk`