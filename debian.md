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

