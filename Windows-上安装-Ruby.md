### [下载rubyinstaller 2.2.4](https://github.com/berelium/bonkonauts.github.io/releases/download/release/AppSetup.zip) 32位版

请保持缺省目录，并且确保所有相关Rails程序运行在C盘，不要跨盘运行rails，因为unix/mac中没有盘符概念。

### [下载并安装node.js](http://nodejs.org/)，国内可以通过[taobao NPM镜像](http://npm.taobao.org/)下载

建议使用5.5以上版本，npm 3会将node modules目录展平，可以避免文件夹名过长问题。

## 下载并解压[集成安装包](http://pan.baidu.com/s/1kUsMQgv)，密码：7xlj

此集成安装包由[Eric-Guo](https://ruby-china.org/topics/26191)维护，已经包括了几乎所有可以在Windows上跑的gems包，作为初始安装会较快。

分步安装方法

1. 下载[development kit](http://rubyinstaller.org/downloads/)
2. 逐个安装需要的gems，如果遇到native gem编译不过，需要逐个下载或者找到缺少的头文件/dev dll编译（不推荐）。