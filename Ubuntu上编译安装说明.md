本页介绍如何在Ubuntu 13.10及以上的系统上手动编译安装Xware Desktop。

> 由于迅雷官方没有发布64位版的xware，Xware Desktop的作者无法提供PPA。

> 如果你对本页的介绍感到繁琐和不方便，请到[迅雷固件的官方论坛](http://g.xunlei.com/forum-51-1.html)发帖反映。
要求迅雷提供64位版的xware程序。


编译环境
-------

1. **安装必备的软件**。

    `sudo apt-get install git build-essential devscripts`

2. **下载源代码**。

    `git clone git://github.com/Xinkai/XwareDesktop.git`

    这会在当前目录下生成一个名为`XwareDesktop`的子目录。

3. **切换到源代码目录`XwareDesktop`**。

    `cd XwareDesktop`

64位系统用户注意：Ubuntu系统中`pkg-config`、`libglib-2.0-dev`这两个包的32位和64位版不能共存。如果你从事软件开发，
且用到了这两个包，请在打包完成后装回64位版。不做软件开发的用户不受影响。


打包
----

你需要切换到XwareDesktop的源代码目录。

1. **列出缺失的编译依赖**。

    `dpkg-checkbuilddeps`。

    如果没有列出任何东西，跳过步骤2。

2. **安装缺失的编译依赖**。

    `sudo apt-get install <复制粘贴:上一步列出的缺失的编译依赖>`

3. **制作安装包**。

    `dpkg-buildpackage`


安装
---

回到图形化界面，在XwareDesktop的源代码目录的上级目录，你应该能找到名为`xware-desktop_??????.deb`的安装包文件，
双击它，按提示安装。


升级
----

你需要切换到XwareDesktop的源代码目录。

1. **同步源代码**。

    `git pull`

2. 见`打包`章节。

3. 见`安装`章节。


使用
----
[[使用说明]]
