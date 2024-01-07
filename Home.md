Welcome to the micropython_fr8000 wiki!

# 背景

在21年春节时曾经尝试对freqchip 8000，移植过micropython的v1.13版本。但当时因为得到原厂内部支持，有一些代码无法公开。最近又被SZDIY催着要分享，想来就重为冯妇，看是否可以再次使用公开代码进行移植。

## 思路
先使用一个最小的系统，执行到micropython的入口中，我改定义为py_main

## 编译
使用标准的代码进行移植，将需要的文件从原厂的SDK包复制过来。但碰到一个坑，在1.20时引入了QSTR，不在显式定义一个readline_hist。在这里忙活了一个下午，大约5个小时
