#虚拟机镜像制作方法

## 一、介绍
对于恶意软件的分析，推荐使用虚拟机进行分析，这样首先能够保证恶意软件运行在安全可控的环境中，其次也方便运行环境的初始化。
本文介绍了如何使用VirtualBox[1]虚拟机制作用于恶意软件分析的Linux镜像。

## 二、制作方法
首先制作思路是在Ubuntu 1404 LTS 基础上通过apt-get安装需要的分析工具。这里推荐REMnux[2] 的镜像文件作为基础文件，因为此镜像是专业的Linux反病毒分析镜像，然后通过运行项目自带的升级脚本进行升级。

1．下载镜像文件

从REMnux 官网上下载最新版的OVA 镜像文件[3]. 然后验证文件完整性。

```
Sha256: C26BE9831CA414F5A4D908D793E0B8934470B3887C48CFE82F86943236968AE6
Md5: 606159d4be7da3df0505592a09af6ba3
```

2．导入镜像文件

使用VirtualBox 虚拟机软件导入镜像文件。这里推荐安装最新版的VirtualBox 5.1.如图所示，建议修改CPU 个数和虚拟机名称，导入预计5 分钟。

![png7](https://cloud.githubusercontent.com/assets/717403/21883317/7458aa6a-d8e9-11e6-8d3a-19f65a7ca50a.png)

3．设置虚拟机

虚拟机网络默认是NAT 模式，为了使用ssh 登录，这里需要配置端口转发，参数请见下图：

![png8](https://cloud.githubusercontent.com/assets/717403/21883351/a7d4b38e-d8e9-11e6-9855-16dd5992c19b.png)

为了同步代码和样本，推荐配置文件共享，参数如图。配置后需要安装VirtualBox 插件才可以使用共享文件夹。

![png9](https://cloud.githubusercontent.com/assets/717403/21883371/c12d90ee-d8e9-11e6-9cc8-b7f3a764ec6e.png)

为了安装虚拟机插件，需要新增一个光驱设备，如图

![png10](https://cloud.githubusercontent.com/assets/717403/21883391/d98997a0-d8e9-11e6-93ef-0adb02da0d3a.png)

配置完成后建议保存虚拟机快照，便于恢复。

4．更新虚拟机

首先进入root模式，并开启ssh服务。


## 三、参考资料
1. https://www.virtualbox.org/
2. https://remnux.org/
3. https://docs.google.com/uc?id=0B6fULLT_NpxMampUWlBCQXVJZzA&export=download