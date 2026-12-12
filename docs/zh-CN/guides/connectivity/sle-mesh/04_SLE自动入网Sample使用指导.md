# SLE自动入网Sample使用指导

### 5.1 概述

通过自动入网Sample，可以实现星闪mesh网络节点自动入网和基础功能控制。

### 5.2 编译

编译前准备：参考“4.2 编译”章节。

步骤 1 解压缩sle-mesh sdk源码包，解压缩码后，sle-mesh sdk源码目录如下。

![](assets/p088_027.png)

其中sample源码路径为:sdk\application\samples\bt\sle\mesh\one_touch_start

![](assets/p089_028.png)

步骤 2 在sle-mesh sdk目录下编译版本。按照角色一共编译两个版本，分别是MA角色版本、

MF角色版本。

在sle-mesh sdk目录下，执行命令 ：python3 build.py ws63 menuconfig，选择8，

ws63-liteos-app-mesh，然后回车，出现configuration配置界面：

![](assets/p089_029.png)

使用键盘方向键，选中Application --->，回车确认：出现如下configuration页面：

![](assets/p089_030.png)

选中Sample (Support Mesh.) --->，回车确认出现如下页面：

![](assets/p089_031.png)

选中Support Sle Mesh Sample Configuration --->，回车确认出现如下页面

![](assets/p090_032.png)

选中Support Sle Mesh one touch start sample，回车确认出现如下页面：

![](assets/p090_033.png)

选中Support Sle Mesh one touch start Sample Configuration --->，回车确认出现如下页面：

![](assets/p090_034.png)

当前规划了5个宏，选中宏“Support SLE Mesh Demo”代表开启demo，在此基础上再分别选中宏“Support SLE Mesh One Touch Start Ma”或“Support SLE MeshOne Touch Start Mf”，即可运行基本入网功能。宏“Support SLE Mesh Led Ctrl”与宏“Support SLE Mesh Ota”代表灯控功能与OTA升级功能，这两个功能都是在基本入网功能基础上运行。

举例说明：若要验证灯控功能，MA需要选中的宏如下。

![](assets/p090_035.png)

选中需要的宏后一直按ESC进行保存退出，如下所示。

![](assets/p090_036.png)

输入键盘上的"Y"，即可自动完成保存并退出。

接着在sle-mesh sdk目录下，执行命令 ：python3 build.py ws63 -c，选择8，ws63-liteos-app-mesh，然后回车

步骤 3 编译结束后，会提示成功编译产物为sdk/output/ws63/fwpkg/ws63-liteos-app-mesh路径下的ws63-liteos-app-mesh_all.fwpkg上面的步骤是编译MA角色，编译MF角色时参考步骤2，只需将最后的MF“Support SLE Mesh One Touch Start Mf”选项打开，MA“Support SLE Mesh OneTouch Start Ma”选项关闭，如下所示：

![](assets/p091_037.png)

![](assets/p091_038.png)

![](assets/p091_039.png)

其他步骤不变，即可编译出MF角色镜像产物。

----结束参考“4.3 烧录”，与4.3烧录步骤完全相同。

### 5.3 烧录

### 5.4 验证

参考“4.3 烧录”，对两块单板完成烧录，例如单板1端口是COM14，单板2端口是COM91。

烧录完成，立即打开单板，不用发送任何命令，即可看到两块单板自主运行，最终完成配网并发送灯控。

MA日志截图：

![](assets/p092_040.png)

MF日志截图：

![](assets/p092_041.png)

从日志截图中可看到双端心跳包收发正常，带有 [SERVICE][SEQ xxx] 字样的日志可看到MA发送控制消息正常，MF接收控制消息正常。
