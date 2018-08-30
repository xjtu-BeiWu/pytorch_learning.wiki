Welcome to the pytorch_learning wiki!
# **pytorch installation**
## CUDA
**1. 首先通过按照[说明](https://docs.nvidia.com/cuda/cuda-installation-guide-linux/index.html)找到需要安装对应版本；**  
***
* &emsp;&emsp; $ uname -m && cat /etc/*release  

* &emsp;&emsp; $ gcc --version  

* &emsp;&emsp; $ uname -r 
***
**2. [CUDA官网](https://developer.nvidia.com/cuda-downloads)下载对应的CUDA版本及其补丁并安装；**  

&emsp;&emsp; Ubuntu 推荐使用 runfile(local)  

&emsp;&emsp; 安装过程中注意（例如）：
***
* &emsp;&emsp; $ sudo sh cuda_9.2.148_396.37_linux.run  //该过程中不要使用自带驱动，重新从[NVIDIA网站](https://www.geforce.cn/drivers/results/137427)下载驱动安装并在cuda安装过程中驱动选择n  

* &emsp;&emsp; $ sudo sh cuda_9.2.148.1_linux.run  &emsp;&emsp; &emsp;&emsp; //补丁安装  

* &emsp;&emsp; 检查安装是否成功 $ nvcc -V           &emsp;&emsp; &emsp;&emsp; &emsp;&emsp; //注意V大写

* &emsp;&emsp; 编译Samples例子

 &emsp;&emsp; &emsp;&emsp; 进入sample安装目录，输入make（等待10分钟左右）；

 &emsp;&emsp; &emsp;&emsp; 可以在Samples里面找到bin/x86_64/linux/release/目录，并切换到该目录；

&emsp;&emsp; &emsp;&emsp; $ sudo ./deviceQuery    &emsp;&emsp;&emsp;&emsp;&emsp; &emsp;&emsp;// 运行deviceQuery程序，显示结果为PASS表示通过测试；

&emsp;&emsp; &emsp;&emsp; $ sudo ./bandwidthTest    &emsp;&emsp;&emsp;&emsp;&emsp; &emsp;&emsp;// 运行bandwidthTest程序，显示结果为PASS表示通过测试。
***
## Pytorch
### Anaconda
1. 到[国内清华镜像](https://mirrors.tuna.tsinghua.edu.cn/help/anaconda/)找对应版本下载；(或者到[官网](https://www.anaconda.com/download/))  

2. 找到并进入下载安装包目录进行安装
***
* &emsp;&emsp; $ bash Anaconda<...>.sh; //我用的sudo bash Anaconda<...>.sh;

**注意，如果之前没有配置环境变量的话，在这里要配置环境变量**

* &emsp;&emsp; $ echo 'export PATH="\~/anaconda3/bin:$PATH"' >> \~/.bashrc  &emsp;&emsp;&emsp;&emsp; //将anaconda的bin目录加入PATH，根据版本不同，也可能是~/anaconda2/bin

* &emsp;&emsp; $ source ~/.bashrc  &emsp;&emsp;&emsp;&emsp; &emsp;&emsp;&emsp;&emsp; //更新bashrc以立即生效

**补充：卸载用rm -rf \~/anaconda3**
***
### torch和torchvision
1. 到[pytorch官网](https://pytorch.org/)找对应版本，按照对应要求安装（例如：linux/conda/3.5/9.2）
***
* &emsp;&emsp; $ conda install pytorch torchvision cuda92 -c pytorch

或者

* &emsp;&emsp; 用清华TUNA镜像源，包含Anaconda仓库的镜像，将其加入conda的配置，配置如下，在终端分别输入以下两条命令：

&emsp;&emsp;&emsp;&emsp; $ conda config --add channels https://mirrors.tuna.tsinghua.edu.cn/anaconda/pkgs/free/

&emsp;&emsp;&emsp;&emsp; $ conda config --set show_channel_urls yes

* &emsp;&emsp; 同时需要在~/.condarc中把- defaults那行删除，这样每次安装新的软件包就会从TUNA镜像下载。然后再输入安装命令即可（conda install pytorch torchvision cuda80 -c soumith）。

**注意：如果anaconda采用的是sudo安装方式，则当前用户安装pytorch时会提示权限不够，因为anaconda文件夹及其子文件（夹）的所有者和组都是root。这时需要修改：**

&emsp;&emsp;&emsp;&emsp; $ sudo chown -R 用户 anaconda3/

&emsp;&emsp;&emsp;&emsp; $ sudo chgrp -R 用户 anaconda3/ &emsp;&emsp;&emsp;&emsp;//用户为自己用户名，我只用了第一条

**然后再安装就可以了！**
***

