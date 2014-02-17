
- VirtualBox下安装配置Arch遇到的问题

    记得分配一个2M的BOIS启动分区（对GPT而言）
    
    安装grub的时候会报错，加上--force参数直接安装即可。
    
- vim  
    * 删除vi，并使用vim
     
            cd /usr/bin
        
            sudo rm vi
        
            sudo ln -s vim vi
    * python支持
     
        Arch默认的vim不支持python，需要安装gvim。而且gvim与原vim冲突，只需卸载原vim即可。
        
- xterm配置
    * xterm下中文显示问题
 
        安装微黑字体
        
            yaourt -S wqy-microhei
            
        在.Xresources下指定中文字体
        
            xterm*faceNameDoublesize: Wenquanyi Micro Hei:pixelsize=15:antialias=True
            
    * xterm主题
     
        使用[Solarized主题](https://github.com/solarized/xresources)
        
        只需要在.Xresources下将`background`字段加上前缀`xterm`，即改为`xterm*background`即可。若不起作用，在`~/.bashrc`或`~/.zshrc`内加入`xrdb -load ~/.Xresources`。
        
    * xterm下ls颜色配置
     
        参考[Color Bash Prompt](https://wiki.archlinux.org/index.php/）。
        
        最终参考[dircolors](https://github.com/seebi/dircolors-solarized)实现。

        `cp dircolors-solarized/dircolors.256dark ~/.dircolors`

        将
            
            eval `dircolors ~/.dircolors`
        
        添加至`~/.bashrc`或者`~/.zshrc`
        
- 中文输入
 
    使用Rime输入法
    
        yaourt -S ibus librime brise ibus-rime
        
- Octopress配置相关
 
    安装ruby的时候记得在安装rvm之后，安装
    
        rvm pkg install libyaml 
        
- 自启动相关
 
    * 启动时，启动网卡及dhcpcd服务
     
            systemctl enable dhcpcd@enp0s3
    * Xresources加载
     
        启动相关窗口管理器或桌面环境，需要将其写入`.xinitrc`中，Xresources文件的加载需要在exec之前。

- shadowsocks

    shadowsocks出现导入错误：

        sudo pacman -S python2-setuptools

### Tips

- pacman用法

    * 更新软件
    
            pacman -Syu
    
    * 卸载软件
    
            pacman --remove --nosave Software
    
    * 删除软件包和所有依赖的程序
    
            pacman -Rsc package_name
