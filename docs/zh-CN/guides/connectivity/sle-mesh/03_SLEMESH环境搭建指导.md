# SLEMESH环境搭建指导

### 4.1 概述

使用到的命令如下：

表4-1 使能及初始化

<table>
<colgroup><col style="width:78.2%"><col style="width:21.8%"></colgroup>
<tbody>
<tr><td>指令</td><td>描述</td></tr>
<tr><td>AT+SLEENABLE</td><td>设置节点使能</td></tr>
<tr><td>AT+SLEMESH=AT^GM_MESH_INIT,&lt;node_cap&gt;:&lt;addr_type&gt;:&lt;route_cap&gt;:&lt;auth_algo&gt;:&lt;complete_algo&gt;:&lt;key_nego_algo&gt;:&lt;key_derivate_algo&gt;</td><td>设置mesh初始化</td></tr>
</tbody>
</table>

表4-2 设置节点地址及节点属性

<table>
<colgroup><col style="width:78.2%"><col style="width:21.8%"></colgroup>
<tbody>
<tr><td>指令</td><td>描述</td></tr>
<tr><td>AT+SLESETADDR=0,&lt;mac_addr&gt;</td><td>设置节点网络地址</td></tr>
<tr><td>AT+SLEMESH=AT^GM_MESH_START,&lt;net_id&gt;:&lt;role&gt;:&lt;name&gt;</td><td>设置节点网络属性</td></tr>
</tbody>
</table>

### 4.2 编译

编译前准备：

1. linux环境a. 推荐使用ubuntu linux。

b. 安装python3.8及以上版本。

2. windows环境a. 下载并安装python3.8及以上版本。

b. 使用python对应的pip安装cmake、ninja、kconfiglib、pycparser、

windows_curses，并添加至环境变量中。

例如：

![](assets/p075_005.png)

c. 使用windows的命令行（cmd）执行命令。

以下示例是在linux环境下：

步骤 1 解压缩sle-mesh sdk源码包，解压缩码后，sle-mesh sdk源码目录如下。

![](assets/p075_006.png)

步骤 2 在sle-mesh sdk目录下，执行命令：python3 build.py ws63 -c执行编译脚本，我们选择8，ws63-liteos-app-mesh，然后回车，执行编译命令，等待编译结果。

![](assets/p076_007.png)

步骤 3 编译结束后，提示成功。

![](assets/p076_008.png)

编译产物为“sdk/output/ws63/fwpkg/ws63-liteos-app-mesh”路径下的“ws63-liteos-app-mesh_all.fwpkg”。

![](assets/p076_009.png)

----结束打开烧录工具burnTool。

### 4.3 烧录

步骤 1 配置操作，选择切换芯片。

![](assets/p077_010.png)

芯片列表选择WS63后单击确认。

![](assets/p078_011.png)

步骤 2 选择设备端口。

![](assets/p078_012.png)

![](assets/p079_013.png)

步骤 3 选择烧录的镜像文件单击选择文件，选择编译生成的sle-mesh软件镜像（刚刚编译阶段保存到本地的软件镜像）。

勾选自动烧写，勾选烧写完成后断开连接。

![](assets/p080_014.png)

步骤 4 配置波特率。

选择设置，波特率选择921600，选择OK。

![](assets/p081_015.png)

步骤 5 进行烧录。配置好以上步骤后，选择connect。

![](assets/p082_016.png)

单击设备的复位键按钮，进行烧录，即可成功。

----结束步骤 1 参考“4.3 烧录”，对两块mesh单板完成烧录，例如单板1端口是COM14，单板2端口是COM91。

### 4.4 验证

步骤 2 对COM14单板进行参数设置，使其作为MA节点。

重启COM14单板，按照如下步骤进行：

1. 发送AT命令：AT+SLEENABLE使其设备使能2. 发送AT命令：AT+SLESETADDR=0,0x112233441112设置设备地址3. 发送AT命令：AT+SLEMESH=AT^GM_MESH_INIT,31:1:8:2:2:2:2设置设备初始化

![](assets/p083_017.png)

![](assets/p083_018.png)

![](assets/p084_019.png)

4. 发送AT命令：AT+SLEMESH=AT^GM_MESH_START,8:MA:ma:2设置节点角色属性，网络参数

![](assets/p084_020.png)

步骤 3 对COM91单板进行设置，使其作为MF节点。

重启COM91单板，发送如下命令1. 发送AT命令：AT+SLEENABLE使其设备使能2. 发送AT命令：AT+SLESETADDR=0,0x112233441113设置设备地址3. 发送AT命令：AT+SLEMESH=AT^GM_MESH_INIT,31:1:8:2:2:2:2设置设备初始化

![](assets/p085_021.png)

![](assets/p085_022.png)

![](assets/p086_023.png)

4. 发送AT命令：AT+SLEMESH=AT^GM_MESH_START,8:MF:mf:2设置节点角色属性，网络参数。

![](assets/p087_024.png)

步骤 4 建立mesh链路。在COM14 MA节点上面会出现建立链接的打印。

![](assets/p087_025.png)

在MA节点上面发送AT命令：AT+SLEMESH=AT^GM_PRINT,mf_list打印mf_list，可以看到COM91节点的信息。

![](assets/p087_026.png)

----结束
