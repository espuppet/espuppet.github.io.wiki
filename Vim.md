# 编译安装Vim7.4

`./configure --with-features=huge --enable-pythoninterp=yes --enable-gui --enable-cscope --enable-fontset  --with-python-config-dir=/usr/lib/python2.6/config `

## Config Tips

    set scrolloff=3

显示光标所在行之上/之下3行

    set insearch

即时搜索

## 优秀的配置

[spf13-vim](https://github.com/spf13/spf13-vim)

[zaiste/vimfiled](https://github.com/zaiste/vimified)

[maximum-awesome](https://github.com/square/maximum-awesome)

## YCM配置

先确认包完整性

`git submodule update --init --recursive`

安装编译依赖

`pacman -S base-devel cmake`

进入目录(`~/.vim/bundle/YouCompleteMe/`)编译

`./install.sh --clang-completer`

arch下缺少libtinfo库

    yoaurt -S libtinfo