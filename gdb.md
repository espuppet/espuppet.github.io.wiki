# Gdb

## 调试 segment fault

### segment fault错误原因

* 内存访问越界

* 多线程程序使用了线程不安全的函数

* 多线程读写的数据未加锁保护

* 非法指针

* 堆栈溢出

### 配置产生core文件

    ulimit -c unlimited

### 用gdb查看core文件

    gdb [exec file] [core file]
    
然后用bt查看调用堆栈
