# 启用MacType后Firefox中字迹模糊

关闭Firefox中的硬件加速：

打开`about:config`：将`gfx.direct2d.disabled`置为`true`并将`gfx.direct2d.force-enabled`置为`false`

# 去除右键菜单中的git相关条目

从命令行中切换到`C:\Program Files (x86)\Git\git-cheetah`后输入`regsvr32 /u git_shell_ext64.dll`（32位系统切换到Program Files中即可）