# SLE AT指令指南

3.1 SLE AT指令一览表

3.2 SLE AT指令描述指令 描述

### 3.1 SLE AT指令一览表

#### 3.1.1 设备管理

##### 3.1.1.1 设备使能

<table>
<colgroup><col style="width:78.2%"><col style="width:21.8%"></colgroup>
<tbody>
<tr><td>指令</td><td>描述</td></tr>
<tr><td>AT+SLEENABLE</td><td>设置节点使能</td></tr>
</tbody>
</table>

##### 3.1.1.2 MESH初始化

<table>
<colgroup><col style="width:78.2%"><col style="width:21.8%"></colgroup>
<tbody>
<tr><td>指令</td><td>描述</td></tr>
<tr><td>AT+SLEMESH=AT^GM_MESH_INIT,&lt;node_cap&gt;:&lt;addr_type&gt;:&lt;route_cap&gt;:&lt;auth_algo&gt;:&lt;complete_algo&gt;:&lt;key_consult_algo&gt;:&lt;key_derive_algo&gt;</td><td>设置mesh初始化</td></tr>
</tbody>
</table>

##### 3.1.1.3 网络参数

<table>
<colgroup><col style="width:78.2%"><col style="width:21.8%"></colgroup>
<tbody>
<tr><td>指令</td><td>描述</td></tr>
<tr><td>AT+SLESETADDR=&lt;addr_type&gt;,&lt;mac_addr&gt;</td><td>设置节点网络地址</td></tr>
<tr><td>AT+SLEMESH=AT^GM_MESH_START,&lt;net_id&gt;:&lt;role&gt;:&lt;name&gt;:&lt;net_max_ttl&gt;</td><td>设置节点网络属性</td></tr>
</tbody>
</table>

##### 3.1.1.4 NV存储加密

<table>
<colgroup><col style="width:8.0%"><col style="width:92.0%"></colgroup>
<tbody>
<tr><td>格式</td><td>AT+SLEMESH=AT^GM_ENABLE_NV_ENCRYPT,&lt;enable&gt;</td></tr>
<tr><td>描述</td><td>设置NV存储是否加密</td></tr>
<tr><td>响应</td><td>OK/ERROR</td></tr>
<tr><td>参数说明</td><td>enable:是否使能NV存储加密<br>0：禁用nv存储加密；1：使能nv存储加密；</td></tr>
<tr><td>示例</td><td>AT+SLEMESH=AT^GM_ENABLE_NV_ENCRYPT,0</td></tr>
</tbody>
</table>

##### 3.1.1.5 日志级别

<table>
<colgroup><col style="width:78.2%"><col style="width:21.8%"></colgroup>
<tbody>
<tr><td>指令</td><td>描述</td></tr>
<tr><td>AT+SLEMESH=AT^GM_SET_LOG_LEVEL,&lt;log_level&gt;</td><td>设置日志打印级别</td></tr>
</tbody>
</table>

#### 3.1.2 网络管理

<table>
<colgroup><col style="width:78.2%"><col style="width:21.8%"></colgroup>
<tbody>
<tr><td>指令</td><td>描述</td></tr>
<tr><td>AT+SLEMESH=AT^GM_SET_CTRL_POLICY,&lt;policy&gt;</td><td>入网模式控制功能</td></tr>
<tr><td>AT+SLEMESH=AT^GM_FILTER_SET_MODE,&lt;filter_mode&gt;</td><td>过滤器工作模式控制功能</td></tr>
<tr><td>AT+SLEMESH=AT^GM_WHITE_LIST_ADD,&lt;num&gt;:&lt;addr&gt;</td><td>添加白名单列表</td></tr>
<tr><td>AT+SLEMESH=AT^GM_FILTER_LIST_ADD,&lt;num&gt;:&lt;addr&gt;</td><td>添加过滤器名单</td></tr>
<tr><td>AT+SLEMESH=AT^GM_FILTER_LIST_DEL,&lt;num&gt;:&lt;addr&gt;</td><td>删除过滤器名单</td></tr>
<tr><td>AT+SLEMESH=AT^GM_WHITE_LIST_DEL,&lt;num&gt;:&lt;addr&gt;</td><td>删除白名单列表</td></tr>
<tr><td>AT+SLEMESH=AT^GM_MESH_MF_MT_EXIT</td><td>节点退网（非MA节点）</td></tr>
<tr><td>AT+SLEMESH=AT^GM_MESH_MA_DEL_NODE,&lt;mac_addr&gt;</td><td>删除节点</td></tr>
<tr><td>AT+SLEMESH=AT^GM_GET_NET_NODE_NUM</td><td>获取网内节点个数</td></tr>
<tr><td>AT+SLEMESH=AT^GM_GET_NET_HOP_CNT</td><td>获取网络最大层数</td></tr>
<tr><td>AT+SLEMESH=AT^GM_FILTER_LIST_SET,&lt;num&gt;:&lt;addr&gt;</td><td>过滤器设置</td></tr>
<tr><td>AT+SLEMESH=AT^GM_MESH_LAST_OFF_GRID_REASON</td><td>查询节点离网原因</td></tr>
<tr><td>AT+SLEMESH=AT^GM_MESH_SET_ROLE_SWITCH_TIME,&lt;time&gt;</td><td>设置节点身份切换时间</td></tr>
<tr><td>AT+SLEMESH=AT^GM_PRINT,&lt;print_list&gt;</td><td>维测打印</td></tr>
<tr><td>AT+SLEMESH=AT^GM_RX_TX_PRINT_SWITCH,&lt;switch&gt;</td><td>报文打印开关设置</td></tr>
<tr><td>AT+SLEMESH=AT^GM_MESH_EXIT_ALL_NETWORK_NODES,&lt;ma_addr&gt;</td><td>所有节点离网</td></tr>
<tr><td>AT+SLEMESH=AT^GM_SET_MF_LOCK_PROXY,&lt;lock_proxy&gt;</td><td>MT节点设置漫游策略</td></tr>
</tbody>
</table>

#### 3.1.3 传输管理

<table>
<colgroup><col style="width:78.2%"><col style="width:21.8%"></colgroup>
<tbody>
<tr><td>指令</td><td>描述</td></tr>
<tr><td>AT+SLEMESH=AT^GM_MESH_PING,&lt;frame_dest&gt;:&lt;priority&gt;:&lt;send_mode&gt;:&lt;payload_pattern&gt;:&lt;payload_len&gt;:&lt;frame_ttl&gt;:&lt;frame_num&gt;:&lt;frame_intvl&gt;</td><td>mesh ping功能</td></tr>
<tr><td>AT+SLEMESH=AT^GM_MESH_LWCTP_START,&lt;port&gt;:&lt;dest_mesh_id&gt;:&lt;ttl&gt;:&lt;data_len&gt;:&lt;data&gt;</td><td>lwctp可靠传输启动</td></tr>
<tr><td>AT+SLEMESH=AT^GM_MESH_LWCTP_SEND_DATA,&lt;port&gt;:&lt;dest_mesh_id&gt;:&lt;ttl&gt;:&lt;data_len&gt;:&lt;data&gt;</td><td>lwctp可靠传输数据</td></tr>
<tr><td>AT+SLEMESH=AT^GM_MESH_LWCTP_STOP,&lt;port&gt;:&lt;dest_mesh_id&gt;:&lt;ttl&gt;:&lt;data_len&gt;:&lt;data&gt;</td><td>lwctp可靠传输关闭</td></tr>
<tr><td>AT+SLEMESH=AT^GM_TM_RECV_CBK_REG,&lt;app_id&gt;</td><td>传输注册APP_ID</td></tr>
<tr><td>AT+SLEMESH=AT^GM_TM_SEND,&lt;src_port&gt;:&lt;dest_port&gt;:&lt;dest_mesh_id&gt;:&lt;data_len&gt;:&lt;ttl&gt;:&lt;data&gt;</td><td>数据传输</td></tr>
<tr><td>AT+SLEMESH=AT^GM_TM_RECV_CBK_REG,&lt;app_id&gt;</td><td>传输注册</td></tr>
</tbody>
</table>

#### 3.1.4 密钥管理

<table>
<colgroup><col style="width:78.2%"><col style="width:21.8%"></colgroup>
<tbody>
<tr><td>指令</td><td>描述</td></tr>
<tr><td>AT+SLEMESH=AT^GM_NET_KEY_PRT</td><td>查看当前NETKEY</td></tr>
<tr><td>AT+SLEMESH=AT^GM_NET_KEY_SET,&lt;data_str&gt;</td><td>设置NETKEY</td></tr>
<tr><td>AT+SLEMESH=AT^GM_MESH_NET_KEY_PERIODIC_UPDATE,&lt;time&gt;</td><td>设置NETKEY更新周期</td></tr>
<tr><td>AT+SLEMESH=AT^GM_NET_KEY_UPDATE</td><td>MA配置密钥更新</td></tr>
</tbody>
</table>

#### 3.1.5 场景管理

<table>
<colgroup><col style="width:78.2%"><col style="width:21.8%"></colgroup>
<tbody>
<tr><td>指令</td><td>描述</td></tr>
<tr><td>AT+SLEMESH=AT^GM_SCENE_INIT</td><td>场景初始化</td></tr>
<tr><td>AT+SLEMESH=AT^GM_SCENE_TRIG_ADD，&lt;scene_id&gt;:&lt;mesh_id&gt;:&lt;uuid&gt;:&lt;instance&gt;:&lt;property_uuid&gt;:&lt;threshold&gt;:&lt;trigger_cond&gt;</td><td>场景添加</td></tr>
<tr><td>AT+SLEMESH=AT^GM_SCENE_TRIG_DEL，&lt;scene_id&gt;:&lt;mesh_id&gt;:&lt;uuid&gt;:&lt;instance&gt;:&lt;property_uuid&gt;</td><td>场景删除</td></tr>
<tr><td>AT+SLEMESH=AT^GM_SCENE_RESP_ADD，&lt;scene_id&gt;:&lt;mesh_id&gt;:&lt;uuid&gt;:&lt;instance&gt;:&lt;property_uuid&gt;:&lt;threshold&gt;</td><td>场景增加响应</td></tr>
<tr><td>AT+SLEMESH=AT^GM_SCENE_RESP_DEL，&lt;scene_id&gt;:&lt;mesh_id&gt;:&lt;uuid&gt;:&lt;instance&gt;:&lt;property_uuid&gt;</td><td>场景删除响应</td></tr>
<tr><td>AT+SLEMESH=AT^GM_SCENE_UNINIT，&lt;scene_id&gt;</td><td>场景释放</td></tr>
<tr><td>AT+SLEMESH=AT^GM_SCENE_TRIG_MSG_SEND，&lt;scene_id&gt;</td><td>场景消息发送</td></tr>
</tbody>
</table>

#### 3.1.6 服务管理

<table>
<colgroup><col style="width:78.2%"><col style="width:21.8%"></colgroup>
<tbody>
<tr><td>指令</td><td>描述</td></tr>
<tr><td>AT+SLEMESH=AT^GM_REGISTER_INSTANCE,&lt;uuid&gt;:&lt;type&gt;:&lt;description&gt;:&lt;property_num&gt;:&lt;property_uuid&gt;:&lt;type&gt;:&lt;value_type&gt;:&lt;value&gt;:&lt;value_min&gt;:&lt;value_max&gt;</td><td>创建服务实例和属性并添加到实例列表中</td></tr>
<tr><td>AT+SLEMESH=AT^GM_CREATE_SUBSCRIBE_GROUP,&lt;group_name&gt;</td><td>创建应用事件组</td></tr>
<tr><td>AT+SLEMESH=AT^GM_RELEASE_SUBSCRIBE_GROUP,&lt;group_id&gt;</td><td>释放应用事件组</td></tr>
<tr><td>AT+SLEMESH=AT^GM_ADD_GROUP_INSTANCE,&lt;group_id&gt;:&lt;mesh_id&gt;:&lt;uuid&gt;:&lt;instance&gt;</td><td>增加应用事件组实例</td></tr>
<tr><td>AT+SLEMESH=AT^GM_DEL_GROUP_INSTANCE,&lt;group_id&gt;:&lt;mesh_id&gt;:&lt;uuid&gt;:&lt;instance&gt;</td><td>删除应用事件组实例</td></tr>
<tr><td>AT+SLEMESH=AT^GM_PRINT,&lt;subscribe_group_list&gt;</td><td>查询应用事件组列表</td></tr>
<tr><td>AT+SLEMESH=AT^GM_SUBSCRIBE_GROUP_INIT</td><td>非管理节点初始化订阅组回调</td></tr>
<tr><td>AT+SLEMESH=AT^GM_SUBSCRIBE_GROUP_ALL_EXECUTED_CMD,&lt;group_name&gt;:&lt;mesh_id&gt;:&lt;uuid&gt;:&lt;instance&gt;</td><td>非管理节点执行一整套流程指令处理接口</td></tr>
<tr><td>AT+SLEMESH=AT^GM_NET_SUBSCRIBE_GROUP_CREATE,&lt;group_name&gt;</td><td>非管理节点创建服务订阅组</td></tr>
<tr><td>AT+SLEMESH=AT^GM_NET_SUBSCRIBE_GROUP_RELEASE,&lt;group_id&gt;</td><td>非管理节点释放服务订阅组</td></tr>
<tr><td>AT+SLEMESH=AT^GM_NET_SUBSCRIBE_INSTANCE_ADD,&lt;group_id&gt;:&lt;mesh_id&gt;:&lt;uuid&gt;:&lt;instance&gt;</td><td>非管理节点向订阅组添加成员实例</td></tr>
<tr><td>AT+SLEMESH=AT^GM_NET_SUBSCRIBE_INSTANCE_DEL,&lt;group_id&gt;:&lt;mesh_id&gt;:&lt;uuid&gt;:&lt;instance&gt;</td><td>非管理节点从订阅组删除成员实例</td></tr>
<tr><td>AT+SLEMESH=AT^GM_NET_SUBSCRIBE_INSTANCE_QUERY,&lt;group_id&gt;</td><td>非管理节点查询指定订阅组下实例信息</td></tr>
<tr><td>AT+SLEMESH=AT^GM_SUBSCRIBE_PROPERTY_CHANGE,&lt;uuid&gt;:&lt;instance&gt;:&lt;property_uuid&gt;:&lt;value_type&gt;:&lt;property_value&gt;</td><td>服务实例属性值变更</td></tr>
<tr><td>AT+SLEMESH=AT^GM_SEND_CHANGE_UNICAST,&lt;mesh_id&gt;:&lt;uuid&gt;:&lt;instance&gt;:&lt;property_uuid&gt;:&lt;value_type&gt;:&lt;value&gt;</td><td>服务实例属性值变更单播</td></tr>
<tr><td>AT+SLEMESH=AT^GM_SEND_CHANGE_MULTICAST,&lt;group_id&gt;:&lt;property_uuid&gt;:&lt;value_type&gt;:&lt;property_value&gt;</td><td>服务实例属性值变更组播</td></tr>
<tr><td>AT+SLEMESH=AT^GM_SUBSCRIBE_PUBLISH_UNICAST,&lt;dest_mesh_id&gt;:&lt;dest_uuid&gt;:&lt;dest_instance&gt;:&lt;src_mesh_id&gt;:&lt;src_uuid&gt;:&lt;src_instance&gt;</td><td>配置单播服务发布、订阅关系</td></tr>
<tr><td>AT+SLEMESH=AT^GM_SUBSCRIBE_PUBLISH_MULTICAST,&lt;mesh_id&gt;:&lt;uuid&gt;:&lt;instance&gt;:&lt;group_id&gt;</td><td>配置组播服务发布、订阅关系</td></tr>
<tr><td>AT+SLEMESH=AT^GM_SERVICE_QUERY,&lt;mesh_id&gt;</td><td>查询服务信息</td></tr>
<tr><td>AT+SLEMESH=AT^GM_SERVICE_CBK_REG</td><td>注册服务订阅组相关回调</td></tr>
</tbody>
</table>

#### 3.1.7 OTA升级

<table>
<colgroup><col style="width:78.2%"><col style="width:21.8%"></colgroup>
<tbody>
<tr><td>指令</td><td>描述</td></tr>
<tr><td>AT+SLEMESH=AT^GM_MESH_SET_OTA_SIZE,&lt;ota_size&gt;</td><td>设置OTA镜像包大小</td></tr>
<tr><td>AT+SLEMESH=AT^GM_MESH_GET_OTA_INFO,&lt;switch_cmd&gt;</td><td>将全网节点加入到待升级节点列表中</td></tr>
<tr><td>AT+SLEMESH=AT^GM_MESH_ADD_OTA_ITEM,&lt;dest_mesh_id&gt;</td><td>将目标节点加入到待升级节点列表中</td></tr>
<tr><td>AT+SLEMESH=AT^GM_MESH_SET_OTA_START,&lt;switch_cmd&gt;</td><td>启动OTA升级</td></tr>
<tr><td>AT+SLEMESH=AT^GM_MESH_CHECK_OTA_VER</td><td>查询OTA版本号</td></tr>
<tr><td>AT+SLEMESH=AT^GM_MESH_SET_OTA_PREPARE, &lt;ota_size&gt;</td><td>MA节点进行升级准备</td></tr>
<tr><td>AT+SLEMESH=AT^GM_MESH_GET_OTA_STATE</td><td>查询OTA升级状态</td></tr>
<tr><td>AT+SLEMESH=AT^GM_MESH_SET_OTA_STOP</td><td>停止OTA升级</td></tr>
</tbody>
</table>

#### 3.1.8 路由管理

<table>
<colgroup><col style="width:78.2%"><col style="width:21.8%"></colgroup>
<tbody>
<tr><td>指令</td><td>描述</td></tr>
<tr><td>AT+SLEMESH=AT^GM_DR_GET_NET_MAX_HOP</td><td>获取动态路由网络最大跳数</td></tr>
<tr><td>AT+SLEMESH=AT^GM_DR_SET_NET_MAX_HOP,&lt;hop&gt;</td><td>设置网络最大跳数</td></tr>
<tr><td>AT+SLEMESH=AT^GM_SR_ADD,&lt;dest_mesh_id&gt;:&lt;next_hop&gt;</td><td>添加静态路由表项</td></tr>
<tr><td>AT+SLEMESH=AT^GM_SR_DEL,&lt;dest_mesh_id&gt;</td><td>删除节点静态路由表项</td></tr>
<tr><td>AT+SLEMESH=AT^GM_SR_DEL_ALL</td><td>删除所有网内节点静态路由表项</td></tr>
<tr><td>AT+SLEMESH=AT^GM_SR_FND,&lt;dest_mesh_id&gt;</td><td>查找节点静态路由表项</td></tr>
<tr><td>AT+SLEMESH=AT^GM_SR_GET_COUNT</td><td>获取静态路由表项个数</td></tr>
<tr><td>AT+SLEMESH=AT^GM_SR_INIT</td><td>静态路由初始化</td></tr>
<tr><td>AT+SLEMESH=AT^GM_SR_MODIFY,&lt;dest_mesh_id&gt;:&lt;next_hop&gt;</td><td>修改节点静态路由表项</td></tr>
<tr><td>AT+SLEMESH=AT^GM_SR_UPDATE_STATE,&lt;dest_mesh_id&gt;:&lt;state&gt;</td><td>刷新节点静态路由表项状态</td></tr>
<tr><td>AT+SLEMESH=AT^GM_DR_SET_INACT_THRESHOLD,&lt;threshold_val&gt;</td><td>设置动态路由老化门限</td></tr>
<tr><td>AT+SLEMESH=AT^GM_DR_GET_INACT_THRESHOLD</td><td>获取动态路由老化门限</td></tr>
</tbody>
</table>

#### 3.1.9 DFX查询

<table>
<colgroup><col style="width:78.2%"><col style="width:21.8%"></colgroup>
<tbody>
<tr><td>指令</td><td>描述</td></tr>
<tr><td>AT+SLEMESH=AT^GM_DFX_QUERY,&lt;dest_mesh_id&gt;:&lt;module&gt;</td><td>查询dfx计数（仅MA节点下发）</td></tr>
</tbody>
</table>

### 3.2 SLE AT指令描述

#### 3.2.1 设备管理

##### 3.2.1.1 设备使能

3.2.1.1.1 AT+SLEENABLE 设备使能

<table>
<colgroup><col style="width:8.0%"><col style="width:92.0%"></colgroup>
<tbody>
<tr><td>格式</td><td>AT+SLEENABLE</td></tr>
<tr><td>描述</td><td>设置节点使能</td></tr>
<tr><td>响应</td><td>OK/ERROR</td></tr>
<tr><td>参数说明</td><td>无</td></tr>
<tr><td>示例</td><td>AT+SLEENABLE</td></tr>
</tbody>
</table>

##### 3.2.1.2 设备初始化

3.2.1.2.1 AT+SLEMESH=AT^GM_MESH_INIT 设备初始化

<table>
<colgroup><col style="width:8.0%"><col style="width:92.0%"></colgroup>
<tbody>
<tr><td>格式</td><td>AT+SLEMESH=AT^GM_MESH_INIT,&lt;node_cap&gt;:&lt;addr_type&gt;:&lt;route_cap&gt;:&lt;auth_algo&gt;:&lt;complete_algo&gt;:&lt;key_consult_algo&gt;:&lt;key_derive_algo&gt;</td></tr>
<tr><td>描述</td><td>设置mesh初始化</td></tr>
<tr><td>响应</td><td>OK/ERROR</td></tr>
<tr><td>参数说明</td><td>&lt;node_cap&gt;:节点能力,[1,31]<br>&lt;addr_type&gt;:地址类型,[0,1]<br>&lt;route_cap&gt;:路由能力,位图[1,2,4,8]<br>&lt;auth_algo&gt;:认证加密算法,[1,2]<br>&lt;complete_algo&gt;:完整性算法,[1,2]<br>&lt;key_consult_algo&gt;:秘钥协商算法,[1,2]<br>&lt;key_derive_algo&gt;:秘钥派生算法,[1,2]</td></tr>
<tr><td>示例</td><td>AT+SLEMESH=AT^GM_MESH_INIT,31:1:8:2:2:2:2</td></tr>
</tbody>
</table>

##### 3.2.1.3 网络参数

3.2.1.3.1 AT+SLESETADDR 设置地址

<table>
<colgroup><col style="width:8.0%"><col style="width:92.0%"></colgroup>
<tbody>
<tr><td>格式</td><td>AT+SLESETADDR=&lt;type&gt;,&lt;mac_addr&gt;</td></tr>
<tr><td>描述</td><td>设置节点网络地址</td></tr>
<tr><td>响应</td><td>OK/ERROR</td></tr>
<tr><td>参数说明</td><td>Type:类型（sle只支持定值0，public类型）<br>mac_addr：设置的节点网络地址，(定长：6)</td></tr>
<tr><td>示例</td><td>AT+SLESETADDR=0,0xAB2233445515</td></tr>
</tbody>
</table>

3.2.1.3.2 AT+SLEMESH=AT^GM_MESH_START 设置网络属性

<table>
<colgroup><col style="width:8.0%"><col style="width:92.0%"></colgroup>
<tbody>
<tr><td>格式</td><td>AT+SLEMESH=AT^GM_MESH_START,&lt;net_id&gt;:&lt;role&gt;:&lt;name&gt;:&lt;net_max_ttl&gt;</td></tr>
<tr><td>描述</td><td>设置节点网络属性</td></tr>
<tr><td>响应</td><td>OK/ERROR</td></tr>
<tr><td>参数</td><td>net_id:节点网络ID<br>MA：[1-15]<br>MF：[0-15]<br>MT：[0-15]<br>role:节点角色属性，(属性角色：MA|MF|MT)name:节点命名，(命名长度：1-11)<br>net_max_ttl:最大网络跳数，[1-15]，在MA执行的时候需要设置此参数</td></tr>
<tr><td>示例</td><td>AT+SLEMESH=AT^GM_MESH_START,14:MA:ma:2</td></tr>
</tbody>
</table>

##### 3.2.1.4 日志级别

3.2.1.4.1 AT+GM_SET_LOG_LEVEL 设置日志级别

<table>
<colgroup><col style="width:8.0%"><col style="width:92.0%"></colgroup>
<tbody>
<tr><td>格式</td><td>AT+SLEMESH=AT^GM_SET_LOG_LEVEL,&lt;log_level&gt;</td></tr>
<tr><td>描述</td><td>设置日志打印级别，目前默认为DEBUG级别</td></tr>
<tr><td>响应</td><td>OK/ERROR</td></tr>
<tr><td>参数</td><td>log_level:日志打印级别1：DEBUG2：INFO；3：WARN4：ERROR</td></tr>
<tr><td>示例</td><td>AT+SLEMESH=AT^GM_SET_LOG_LEVEL,1</td></tr>
</tbody>
</table>

#### 3.2.2 网络管理

##### 3.2.2.1 AT+SLEMESH=AT^GM_SET_CTRL_POLICY 入网模式控制

<table>
<colgroup><col style="width:8.0%"><col style="width:92.0%"></colgroup>
<tbody>
<tr><td>格式</td><td>AT+SLEMESH=AT^GM_SET_CTRL_POLICY,&lt;policy&gt;</td></tr>
<tr><td>描述</td><td>入网模式控制</td></tr>
<tr><td>响应</td><td>OK/ERROR</td></tr>
<tr><td>参数说明</td><td>policy:入网模式：自动，远程，定制, 取值范围[0-2]</td></tr>
<tr><td>示例</td><td>AT+SLEMESH=AT^GM_SET_CTRL_POLICY,1</td></tr>
</tbody>
</table>

##### 3.2.2.2 AT+SLEMESH=AT^GM_FILTER_SET_MODE 过滤器工作模式控制

<table>
<colgroup><col style="width:8.0%"><col style="width:92.0%"></colgroup>
<tbody>
<tr><td>格式</td><td>AT+SLEMESH=AT^GM_FILTER_SET_MODE,&lt;filter_mode&gt;</td></tr>
<tr><td>描述</td><td>过滤器工作模式设置</td></tr>
<tr><td>响应</td><td>OK/ERROR</td></tr>
<tr><td>参数</td><td>filter_mode:过滤器工作模式：旁路模式，白名单模式，黑名单模式, 取值范围[0-2]</td></tr>
<tr><td>示例</td><td>AT+SLEMESH=AT^GM_FILTER_SET_MODE,1</td></tr>
</tbody>
</table>

##### 3.2.2.3 AT+SLEMESH=AT^GM_WHITE_LIST_ADD 添加白名单

<table>
<colgroup><col style="width:8.0%"><col style="width:92.0%"></colgroup>
<tbody>
<tr><td>格式</td><td>AT+SLEMESH=AT^GM_WHITE_LIST_ADD,&lt;num&gt;:&lt;addr&gt;</td></tr>
<tr><td>描述</td><td>白名单设置</td></tr>
<tr><td>响应</td><td>OK/ERROR</td></tr>
<tr><td>参数说明</td><td>num:白名单个数，取值范围 [1, 19]<br>addr白名单地址（设备mac地址列表）多个MAC地址之间用:分隔</td></tr>
<tr><td>示例</td><td>AT+SLEMESH=AT^GM_WHITE_LIST_ADD,2:042233445516:042233445517</td></tr>
</tbody>
</table>

##### 3.2.2.4 AT+SLEMESH=AT^GM_FILTER_LIST_ADD 添加过滤器名单

<table>
<colgroup><col style="width:8.0%"><col style="width:92.0%"></colgroup>
<tbody>
<tr><td>格式</td><td>AT+SLEMESH=AT^GM_FILTER_LIST_ADD,&lt;num&gt;:&lt;addr&gt;</td></tr>
<tr><td>描述</td><td>过滤器设置（追加设置）</td></tr>
<tr><td>响应</td><td>OK/ERROR</td></tr>
<tr><td>参数说明</td><td>num:过滤器个数，取值范围[1, 19]<br>addr：过滤器地址（设备mac地址列表）</td></tr>
<tr><td>示例</td><td>AT+SLEMESH=AT^GM_FILTER_LIST_ADD,1:042233445518</td></tr>
</tbody>
</table>

##### 3.2.2.5 AT+SLEMESH=AT^GM_FILTER_LIST_DEL 删除过滤器名单

<table>
<colgroup><col style="width:8.0%"><col style="width:92.0%"></colgroup>
<tbody>
<tr><td>格式</td><td>AT+SLEMESH=AT^GM_FILTER_LIST_DEL,&lt;num&gt;:&lt;addr&gt;</td></tr>
<tr><td>描述</td><td>过滤器设置</td></tr>
<tr><td>响应</td><td>OK/ERROR</td></tr>
<tr><td>参数说明</td><td>num:过滤器个数,取值范围 [1, 19]<br>addr：过滤器地址（设备mac地址列表）</td></tr>
<tr><td>示例</td><td>AT+SLEMESH=AT^GM_FILTER_LIST_DEL,1:112233445518</td></tr>
</tbody>
</table>

##### 3.2.2.6 AT+SLEMESH=AT^GM_WHITE_LIST_DEL 删除白名单

<table>
<colgroup><col style="width:8.0%"><col style="width:92.0%"></colgroup>
<tbody>
<tr><td>格式</td><td>AT+SLEMESH=AT^GM_WHITE_LIST_DEL,&lt;num&gt;:&lt;addr&gt;</td></tr>
<tr><td>描述</td><td>白名单设置</td></tr>
<tr><td>响应</td><td>OK/ERROR</td></tr>
<tr><td>参数说明</td><td>num:过滤器个数,取值范围 [1, 19]<br>addr：过滤器地址（设备mac地址列表）</td></tr>
<tr><td>示例</td><td>AT+SLEMESH=AT^GM_WHITE_LIST_DEL,1:112233445518</td></tr>
</tbody>
</table>

##### 3.2.2.7 AT+SLEMESH=AT^GM_MESH_MF_MT_EXIT 节点退网

<table>
<colgroup><col style="width:8.0%"><col style="width:92.0%"></colgroup>
<tbody>
<tr><td>格式</td><td>AT+SLEMESH=AT^GM_MESH_MF_MT_EXIT</td></tr>
<tr><td>描述</td><td>节点退网</td></tr>
<tr><td>响应</td><td>OK/ERROR</td></tr>
<tr><td>参数说明</td><td>无，非管理节点执行</td></tr>
<tr><td>示例</td><td>AT+SLEMESH=AT^GM_MESH_MF_MT_EXIT</td></tr>
</tbody>
</table>

##### 3.2.2.8 AT+SLEMESH=AT^GM_GET_NET_NODE_NUM 获取网内节点个数

<table>
<colgroup><col style="width:8.0%"><col style="width:92.0%"></colgroup>
<tbody>
<tr><td>格式</td><td>AT+SLEMESH=AT^GM_GET_NET_NODE_NUM</td></tr>
<tr><td>描述</td><td>MA获取网内节点个数</td></tr>
<tr><td>响应</td><td>OK/ERROR</td></tr>
<tr><td>参数说明</td><td>无</td></tr>
<tr><td>示例</td><td>AT+SLEMESH=AT^GM_GET_NET_NODE_NUM</td></tr>
</tbody>
</table>

##### 3.2.2.9 AT+SLEMESH=AT^GM_GET_NET_HOP_CNT 获取网络最大层数

<table>
<colgroup><col style="width:8.0%"><col style="width:92.0%"></colgroup>
<tbody>
<tr><td>格式</td><td>AT+SLEMESH=AT^GM_GET_NET_HOP_CNT</td></tr>
<tr><td>描述</td><td>获取网络最大层数</td></tr>
<tr><td>响应</td><td>OK/ERROR</td></tr>
<tr><td>参数说明</td><td>无</td></tr>
<tr><td>示例</td><td>AT+SLEMESH=AT^GM_GET_NET_HOP_CNT</td></tr>
</tbody>
</table>

##### 3.2.2.10 AT+SLEMESH=AT^GM_FILTER_LIST_SET 过滤器设置

<table>
<colgroup><col style="width:8.0%"><col style="width:92.0%"></colgroup>
<tbody>
<tr><td>格式</td><td>AT+SLEMESH=AT^GM_FILTER_LIST_SET,&lt;num&gt;:&lt;addr&gt;</td></tr>
<tr><td>描述</td><td>设置过滤器（先清空当前过滤器列表，再进行设置新的过滤器）</td></tr>
<tr><td>响应</td><td>OK/ERROR</td></tr>
<tr><td>参数说明</td><td>num:过滤器个数,取值范围 [1, 19]<br>addr：过滤器地址（设备mac地址列表）</td></tr>
<tr><td>示例</td><td>AT+SLEMESH=AT^GM_FILTER_LIST_SET,1:112233445518</td></tr>
</tbody>
</table>

##### 3.2.2.11 AT+SLEMESH=AT^GM_MESH_LAST_OFF_GRID_REASON 节点离网原因查询

<table>
<colgroup><col style="width:8.0%"><col style="width:92.0%"></colgroup>
<tbody>
<tr><td>格式</td><td>AT+SLEMESH=AT^GM_MESH_LAST_OFF_GRID_REASON,&lt;func_code&gt;:&lt;mac_addr&gt;</td></tr>
<tr><td>描述</td><td>查询节点离网原因</td></tr>
<tr><td>响应</td><td>OK/ERROR</td></tr>
<tr><td>参数说明</td><td>&lt;func_code&gt;:功能标识（0000：查找目标节点离网原因；0001：查找全网节点离网原因）<br>&lt;mac_addr&gt;:查找目标节点时的目标mac地址</td></tr>
<tr><td>示例</td><td>AT+SLEMESH=AT^GM_MESH_LAST_OFF_GRID_REASON,0000:112233445503AT+SLEMESH=AT^GM_MESH_LAST_OFF_GRID_REASON,0001</td></tr>
</tbody>
</table>

##### 3.2.2.12 AT+SLEMESH=AT^GM_MESH_MA_DEL_NODE 删除网络节点

<table>
<colgroup><col style="width:8.0%"><col style="width:92.0%"></colgroup>
<tbody>
<tr><td>格式</td><td>AT+SLEMESH= AT^GM_MESH_MA_DEL_NODE,&lt;mac_addr&gt;</td></tr>
<tr><td>描述</td><td>删除网络节点</td></tr>
<tr><td>响应</td><td>OK/ERROR</td></tr>
<tr><td>参数说明</td><td>&lt;mac_addr&gt;:设备网络地址</td></tr>
<tr><td>示例</td><td>AT+SLEMESH=AT^GM_MESH_MA_DEL_NODE,112233445516</td></tr>
</tbody>
</table>

##### 3.2.2.13 AT+SLEMESH=AT^GM_MESH_SET_ROLE_SWITCH_TIME 节点身份切换时间设置

<table>
<colgroup><col style="width:8.0%"><col style="width:92.0%"></colgroup>
<tbody>
<tr><td>格式</td><td>AT+SLEMESH=AT^GM_MESH_SET_ROLE_SWITCH_TIME,&lt;time&gt;</td></tr>
<tr><td>描述</td><td>设置节点身份切换时间</td></tr>
<tr><td>响应</td><td>OK/ERROR</td></tr>
<tr><td>参数说明</td><td>&lt;time&gt;:身份切换的时间, [1, 60] 单位：分钟</td></tr>
<tr><td>示例</td><td>AT+SLEMESH=AT^GM_MESH_SET_ROLE_SWITCH_TIME,10</td></tr>
</tbody>
</table>

##### 3.2.2.14 AT+SLEMESH=AT^GM_PRINT 维测打印

<table>
<colgroup><col style="width:8.0%"><col style="width:92.0%"></colgroup>
<tbody>
<tr><td>格式</td><td>AT+SLEMESH=AT^GM_PRINT,&lt;print_list&gt;</td></tr>
<tr><td>描述</td><td>维测打印信息</td></tr>
<tr><td>响应</td><td>OK/ERROR</td></tr>
<tr><td>参数说明</td><td>&lt;print_list&gt;:测试打印的list，参数包括：mt_list、mesh_mt_list、<br>route_list、node_info、neighbor_list、tree_info、all_node_info</td></tr>
<tr><td>示例</td><td>AT+SLEMESH=AT^GM_PRINT,mf_list</td></tr>
</tbody>
</table>

##### 3.2.2.15 AT+SLEMESH=AT^GM_RX_TX_PRINT_SWITCH 置报文打印开关设

<table>
<colgroup><col style="width:8.0%"><col style="width:92.0%"></colgroup>
<tbody>
<tr><td>格式</td><td>AT+SLEMESH=AT^GM_RX_TX_PRINT_SWITCH,&lt;switch&gt;</td></tr>
<tr><td>描述</td><td>报文开关打印</td></tr>
<tr><td>响应</td><td>OK/ERROR</td></tr>
<tr><td>参数说明</td><td>&lt;switch&gt;:报文打印开关[0, 1]</td></tr>
<tr><td>示例</td><td>AT+SLEMESH=AT^GM_RX_TX_PRINT_SWITCH,1</td></tr>
</tbody>
</table>

##### 3.2.2.16 AT+SLEMESH=AT^GM_MESH_EXIT_ALL_NETWORK_NODES 所有节点离网

<table>
<colgroup><col style="width:8.0%"><col style="width:92.0%"></colgroup>
<tbody>
<tr><td>格式</td><td>AT+SLEMESH=AT^GM_MESH_EXIT_ALL_NETWORK_NODES,&lt;mesh_id&gt;</td></tr>
<tr><td>描述</td><td>所有节点离网</td></tr>
<tr><td>响应</td><td>OK/ERROR</td></tr>
</tbody>
</table>

<table>
<colgroup><col style="width:8.0%"><col style="width:92.0%"></colgroup>
<tbody>
<tr><td>参数说明</td><td>&lt;mesh_id&gt;:固定值：0001</td></tr>
<tr><td>示例</td><td>AT+SLEMESH=AT^GM_MESH_EXIT_ALL_NETWORK_NODES,0001</td></tr>
</tbody>
</table>

##### 3.2.2.17 AT+SLEMESH=AT^GM_SET_MF_LOCK_PROXY MT节点设置漫游策略

<table>
<colgroup><col style="width:8.0%"><col style="width:92.0%"></colgroup>
<tbody>
<tr><td>格式</td><td>AT+SLEMESH=AT^GM_SET_MF_LOCK_PROXY,&lt;lock_proxy&gt;</td></tr>
<tr><td>描述</td><td>MT节点设置漫游策略（MT节点通过中继MF节点接入，若设置为不允许漫游，意味着MT回连时只能通过该MF接入）</td></tr>
<tr><td>响应</td><td>OK/ERROR</td></tr>
<tr><td>参数说明</td><td>说&lt;lock_proxy&gt;：取值范围[0, 1]，0：允许漫游，1：不允许漫游</td></tr>
<tr><td>示例</td><td>AT+SLEMESH=AT^GM_SET_MF_LOCK_PROXY,1</td></tr>
</tbody>
</table>

#### 3.2.3 传输管理

##### 3.2.3.1 AT+SLEMESH=AT^GM_MESH_PING mesh PING功能

<table>
<colgroup><col style="width:8.0%"><col style="width:92.0%"></colgroup>
<tbody>
<tr><td>格式</td><td>AT+SLEMESH=AT^GM_MESH_PING,&lt;frame_dest&gt;:&lt;priority&gt;:&lt;send_mode&gt;:&lt;payload_pattern&gt;:&lt;payload_len&gt;:&lt;frame_ttl&gt;:&lt;frame_num&gt;:&lt;frame_intvl&gt;</td></tr>
<tr><td>描述</td><td>mesh ping功能</td></tr>
<tr><td>响应</td><td>OK/ERROR</td></tr>
<tr><td>参数说明</td><td>frame_dest:ping目标mesh_id,[0,65535]<br>priority:数据优先级[0,7]，数值越大优先级越高<br>send_mode:取值范围：[0,1]，0：基于广播，1：基于链路<br>payload_pattern:携带数据,(0-all0,1-all1,2-all 0xa5, 3-payload isincremental, 4-payload is decremental 范围[0-4])<br>payload_len：数据长度[0，210]，超出范围将发生不可预期行为<br>frame_ttl:跳数,[1-15]<br>frame_num:ping包数量 [1，32767]<br>frame_intvl:ping包间隔 [100-60000]单位：ms</td></tr>
<tr><td>示例</td><td>AT+SLEMESH=AT^GM_MESH_PING,128:05:01:00:0008:04:50:2000</td></tr>
</tbody>
</table>

##### 3.2.3.2 AT+SLEMESH=AT^GM_MESH_LWCTP_START 启动可靠传输

<table>
<colgroup><col style="width:8.0%"><col style="width:92.0%"></colgroup>
<tbody>
<tr><td>格式</td><td>AT+SLEMESH=AT^GM_MESH_LWCTP_START,&lt;port&gt;:&lt;dest_mesh_id&gt;:&lt;ttl&gt;:&lt;data_len&gt;:&lt;data&gt;</td></tr>
<tr><td>描述</td><td>lwctp可靠传输启动</td></tr>
<tr><td>响应</td><td>OK/ERROR</td></tr>
<tr><td>参数说明</td><td>port:port口，[0-65535]<br>dest_mesh_id:目标mesh_id<br>ttl:跳数，[1, 15]<br>data_len：数据长度[0, 100]，START可以选择带数据传输或者不带数据传输，不携带数据传输时候，data_len为0，不携带data数据<br>data:数据</td></tr>
<tr><td>示例</td><td>AT+SLEMESH=AT^GM_MESH_LWCTP_START,0:0400:15:10:aabbccddee0102030405</td></tr>
</tbody>
</table>

##### 3.2.3.3 AT+SLEMESH=AT^GM_MESH_LWCTP_SEND_DATA 可靠传输数据发送

<table>
<colgroup><col style="width:8.0%"><col style="width:92.0%"></colgroup>
<tbody>
<tr><td>格式</td><td>AT+SLEMESH=AT^GM_MESH_LWCTP_SEND_DATA,&lt;port&gt;:&lt;dest_mesh_id&gt;:&lt;ttl&gt;:&lt;data_len&gt;:&lt;data&gt;</td></tr>
<tr><td>描述</td><td>lwctp可靠传输数据</td></tr>
<tr><td>响应</td><td>OK/ERROR</td></tr>
<tr><td>参数说明</td><td>port:port口,[0, 65535]<br>dest_mesh_id:目标mesh_id<br>ttl:跳数，[1, 15]<br>data_len：数据长度[1, 100]，SEND传输数据的时候，必须要携带数据<br>data:数据</td></tr>
<tr><td>示例</td><td>AT+SLEMESH=AT^GM_MESH_LWCTP_SEND_DATA,0:0400:15:10:1a2b3c4d5e6f7a8b9c0f</td></tr>
</tbody>
</table>

##### 3.2.3.4 AT+SLEMESH=AT^GM_MESH_LWCTP_STOP 可靠传输通道关闭

<table>
<colgroup><col style="width:8.0%"><col style="width:92.0%"></colgroup>
<tbody>
<tr><td>格式</td><td>AT+SLEMESH=AT^GM_MESH_LWCTP_STOP,&lt;port&gt;:&lt;dest_mesh_id&gt;:&lt;ttl&gt;:&lt;data_len&gt;:&lt;data&gt;</td></tr>
<tr><td>描述</td><td>lwctp可靠传输关闭</td></tr>
<tr><td>响应</td><td>OK/ERROR</td></tr>
<tr><td>参数说明</td><td>port:port口,[0, 65535]<br>dest_mesh_id:目标mesh_id<br>ttl:跳数，[1, 15]<br>data_len：数据长度[0, 100]，STOP可以选择带数据传输或者不带数据传输，不携带数据传输时候，data_len为0，不携带data数据<br>data:数据</td></tr>
<tr><td>示例</td><td>AT+SLEMESH=AT^GM_MESH_LWCTP_STOP,0:0400:15:10:aabbccddee0504030201</td></tr>
</tbody>
</table>

##### 3.2.3.5 AT+SLEMESH=AT^GM_TM_SEND 普通数据传输

<table>
<colgroup><col style="width:8.0%"><col style="width:92.0%"></colgroup>
<tbody>
<tr><td>格式</td><td>AT+SLEMESH=AT^GM_TM_SEND,&lt;src_port&gt;:&lt;dest_port&gt;:&lt;dest_mesh_id&gt;:&lt;data_len&gt;:&lt;ttl&gt;:&lt;data&gt;</td></tr>
<tr><td>描述</td><td>数据传输</td></tr>
<tr><td>响应</td><td>OK/ERROR</td></tr>
<tr><td>参数说明</td><td>&lt;src_port&gt;：源端口，从0-0xA0FF,即[0, 41215]<br>&lt;dest_port&gt;：目标端口，从0-0xA0FF,即[0, 41215]<br>&lt;dest_mesh_id&gt;：目标mesh_id<br>&lt;data_len&gt;：数据长度[1, 100]<br>&lt;ttl&gt;：跳数[1, 15]<br>&lt;data&gt;：数据字符串，字符串取值范围：[0,9]、[a,f]或[A,F]</td></tr>
<tr><td>示例</td><td>AT+SLEMESH=AT^GM_TM_SEND,1:1:1024:5:1:0102030406</td></tr>
</tbody>
</table>

##### 3.2.3.6 AT+SLEMESH=AT^GM_TM_RECV_CBK_REG 传输注册

<table>
<colgroup><col style="width:8.0%"><col style="width:92.0%"></colgroup>
<tbody>
<tr><td>格式</td><td>AT+SLEMESH=AT^GM_TM_RECV_CBK_REG,&lt;app_id&gt;</td></tr>
<tr><td>描述</td><td>注册传输app_id</td></tr>
<tr><td>响应</td><td>OK/ERROR</td></tr>
<tr><td>参数说明</td><td>&lt;app_id&gt;:用于传输注册的应用ID [1, 3]</td></tr>
<tr><td>示例</td><td>AT+SLEMESH=AT^GM_TM_RECV_CBK_REG,1</td></tr>
</tbody>
</table>

#### 3.2.4 密钥管理

##### 3.2.4.1 AT+SLEMESH=AT^GM_NET_KEY_PRT 查看当前NETKEY

<table>
<colgroup><col style="width:8.0%"><col style="width:92.0%"></colgroup>
<tbody>
<tr><td>格式</td><td>AT+SLEMESH=AT^GM_NET_KEY_PRT</td></tr>
<tr><td>描述</td><td>查看当前netkey</td></tr>
<tr><td>响应</td><td>OK/ERROR</td></tr>
<tr><td>参数说明</td><td>无</td></tr>
<tr><td>示例</td><td>AT+SLEMESH=AT^GM_NET_KEY_PRT</td></tr>
</tbody>
</table>

##### 3.2.4.2 AT+SLEMESH=AT^GM_NET_KEY_SET 设置NETKEY

<table>
<colgroup><col style="width:8.0%"><col style="width:92.0%"></colgroup>
<tbody>
<tr><td>格式</td><td>AT+SLEMESH=AT^GM_NET_KEY_SET,&lt;data_str&gt;</td></tr>
<tr><td>描述</td><td>查看NETKEY</td></tr>
<tr><td>响应</td><td>OK/ERROR</td></tr>
<tr><td>参数说明</td><td>&lt;data_str&gt;：十六进制字符串，固定 32 个字符，字符取值范围：0~9、a~f</td></tr>
<tr><td>示例</td><td>AT+SLEMESH=AT^GM_NET_KEY_SET,85cdb901b7255e7604b64cdb800f28b1</td></tr>
</tbody>
</table>

##### 3.2.4.3 AT+SLEMESH=AT^GM_MESH_NET_KEY_PERIODIC_UPDATE 设置NETKEY更新周期

<table>
<colgroup><col style="width:8.0%"><col style="width:92.0%"></colgroup>
<tbody>
<tr><td>格式</td><td>AT+SLEMESH=AT^GM_MESH_NET_KEY_PERIODIC_UPDATE,&lt;time&gt;</td></tr>
<tr><td>描述</td><td>设置netkey更新周期</td></tr>
<tr><td>响应</td><td>OK/ERROR</td></tr>
<tr><td>参数说明</td><td>&lt;time&gt;:更新周期，范围[1,60]，单位：分钟</td></tr>
<tr><td>示例</td><td>AT+SLEMESH=AT^GM_MESH_NET_KEY_PERIODIC_UPDATE,1</td></tr>
</tbody>
</table>

##### 3.2.4.4 AT+SLEMESH=AT^GM_NET_KEY_UPDATE MA配置密钥更新

<table>
<colgroup><col style="width:8.0%"><col style="width:92.0%"></colgroup>
<tbody>
<tr><td>格式</td><td>AT+SLEMESH=AT^GM_NET_KEY_UPDATE</td></tr>
<tr><td>描述</td><td>设置MA配置密钥更新</td></tr>
<tr><td>响应</td><td>OK/ERROR</td></tr>
<tr><td>参数说明</td><td>无</td></tr>
<tr><td>示例</td><td>AT+SLEMESH=AT^GM_NET_KEY_UPDATE</td></tr>
</tbody>
</table>

#### 3.2.5 场景管理

##### 3.2.5.1 AT+SLEMESH=AT^GM_SCENE_INIT 场景初始化

<table>
<colgroup><col style="width:8.0%"><col style="width:92.0%"></colgroup>
<tbody>
<tr><td>格式</td><td>AT+SLEMESH=AT^GM_SCENE_INIT</td></tr>
<tr><td>描述</td><td>MA场景初始化</td></tr>
</tbody>
</table>

<table>
<colgroup><col style="width:8.0%"><col style="width:92.0%"></colgroup>
<tbody>
<tr><td>说明</td><td></td></tr>
<tr><td>示例</td><td>AT+SLEMESH=AT^GM_SCENE_INIT</td></tr>
</tbody>
</table>

##### 3.2.5.2 AT+SLEMESH=AT^GM_SCENE_TRIG_ADD 场景添加

<table>
<colgroup><col style="width:8.0%"><col style="width:92.0%"></colgroup>
<tbody>
<tr><td>格式</td><td>AT+SLEMESH=AT^GM_SCENE_TRIG_ADD,&lt;scene_id&gt;:&lt;mesh_id&gt;:&lt;uuid&gt;:&lt;instance&gt;:&lt;property_uuid&gt;:&lt;threshold&gt;:&lt;trigger_cond&gt;</td></tr>
<tr><td>描述</td><td>MA场景触发注册</td></tr>
<tr><td>响应</td><td>OK/ERROR</td></tr>
<tr><td>参数说明</td><td>&lt;scene_id&gt;：场景ID（uint16_t类型，十六进制），取值范围[8100, 81FF]<br>&lt;mesh_id&gt;：mesh_id（uint16_t类型，十六进制）<br>&lt;uuid&gt;：服务唯一标识（uint16_t类型，十六进制，取值范围[0000,FFFF]），（array类型，十六进制，取值范围[00000000000000000000000000000000，FFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFF]）<br>&lt;instance&gt;：实例号（uint8_t类型，十六进制），取值范围[1, 4]<br>&lt;property_uuid&gt;：属性标识（uint16_t类型，十六进制，取值范围[0000，FFFF]），（array类型，十六进制，取值范围[00000000000000000000000000000000，FFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFF]）触发值（uint32_t类型，十进制），取值范围[0, 4294967295]<br>&lt;trigger_cond&gt;：触发条件（uint8_t类型，十六进制），取值范围[00，04]，00大于01小于02等于03大于等于04小于等于</td></tr>
<tr><td>示例</td><td>AT+SLEMESH=AT^GM_SCENE_TRIG_ADD,8100:0080:0609:01:0302:5:00</td></tr>
</tbody>
</table>

##### 3.2.5.3 AT+SLEMESH=AT^GM_SCENE_TRIG_DEL 场景删除

<table>
<colgroup><col style="width:8.0%"><col style="width:92.0%"></colgroup>
<tbody>
<tr><td>格式</td><td>AT+SLEMESH=AT^GM_SCENE_TRIG_DEL,&lt;scene_id&gt;:&lt;mesh_id&gt;:&lt;uuid&gt;:&lt;instance&gt;:&lt;property_uuid&gt;</td></tr>
<tr><td>描述</td><td>MA场景注册删除</td></tr>
<tr><td>响应</td><td>OK/ERROR</td></tr>
<tr><td>参数说明</td><td>&lt;scene_id&gt;：场景ID（uint16_t类型，十六进制），取值范围[8100，81FF]<br>&lt;mesh_id&gt;：mesh id（uint16_t类型，十六进制）<br>&lt;uuid&gt;：服务唯一标识（uint16_t类型，十六进制，取值范围[0000，FFFF]），（array类型，取值范围[00000000000000000000000000000000，FFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFF]）<br>&lt;instance&gt;：实例号（uint8_t类型，十六进制），取值范围[1，4]<br>&lt;property_uuid&gt;：属性标识（uint16_t类型，十六进制，取值范围[0000，FFFF]），（array类型，十六进制，取值范围[00000000000000000000000000000000，FFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFF]）</td></tr>
<tr><td>示例</td><td>AT+SLEMESH=AT^GM_SCENE_TRIG_DEL,8100:0080:0609:01:0302</td></tr>
</tbody>
</table>

##### 3.2.5.4 AT+SLEMESH=AT^GM_SCENE_RESP_ADD 场景增加响应

<table>
<colgroup><col style="width:8.0%"><col style="width:92.0%"></colgroup>
<tbody>
<tr><td>格式</td><td>AT+SLEMESH=AT^GM_SCENE_RESP_ADD,&lt;scene_id&gt;:&lt;mesh_id&gt;:&lt;uuid&gt;:&lt;instance&gt;:&lt;property_uuid&gt;:&lt;threshold&gt;</td></tr>
<tr><td>描述</td><td>MA场景响应注册</td></tr>
<tr><td>响应</td><td>OK/ERROR</td></tr>
<tr><td>参数说明</td><td>&lt;scene_id&gt;：场景ID（uint16_t类型，十六进制），取值范围[8100，81FF]<br>&lt;mesh_id&gt;：mesh id（uint16_t类型）<br>&lt;uuid&gt;：服务唯一标识（uint16_t类型，十六进制，取值范围[0000，FFFF]），（array类型，十六进制，取值范围[00000000000000000000000000000000，FFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFF]）<br>&lt;instance&gt;：实例号（uint8_t类型，十六进制）取值范围[1，4]<br>&lt;property_uuid&gt;：属性标识（uint16_t类型，十六进制，取值范围[0000，FFFF]），（array类型，十六进制，取值范围[00000000000000000000000000000000，FFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFF]）<br>&lt;threshold&gt;：触发更改值（uint32_t类型，十六进制）</td></tr>
<tr><td>示例</td><td>AT+SLEMESH=AT^GM_SCENE_RESP_ADD,8100:0080:0609:01:0302:2</td></tr>
</tbody>
</table>

##### 3.2.5.5 AT+SLEMESH=AT^GM_SCENE_RESP_DEL 场景删除响应

<table>
<colgroup><col style="width:8.0%"><col style="width:92.0%"></colgroup>
<tbody>
<tr><td>格式</td><td>AT+SLEMESH=AT^GM_SCENE_RESP_DEL,&lt;scene_id&gt;:&lt;mesh_id&gt;:&lt;uuid&gt;:&lt;instance&gt;:&lt;property_uuid&gt;</td></tr>
<tr><td>描述</td><td>MA场景响应删除</td></tr>
<tr><td>响应</td><td>OK/ERROR</td></tr>
<tr><td>参数说明</td><td>&lt;scene_id&gt;：场景ID（uint16_t类型，十六进制），取值范围[8100，81FF]<br>&lt;mesh_id&gt;：星闪mesh网内地址（uint16_t类型）<br>&lt;uuid&gt;：服务唯一标识（uint16_t类型，十六进制，取值范围[0000，FFFF]），（array类型，十六进制，取值范围[00000000000000000000000000000000，FFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFF]）<br>&lt;instance&gt;：场景实例（uint8_t类型，十六进制），取值范围[1，4]<br>&lt;property_uuid&gt;：场景属性唯一标识（uint16_t类型，十六进制，取值范围[0000，FFFF]），（array类型，十六进制，取值范围[00000000000000000000000000000000，FFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFF]）</td></tr>
<tr><td>示例</td><td>AT+SLEMESH=AT^GM_SCENE_RESP_DEL,8100:0080:0609:01:0302</td></tr>
</tbody>
</table>

##### 3.2.5.6 AT+SLEMESH=AT^GM_SCENE_UNINIT 场景释放

<table>
<colgroup><col style="width:8.0%"><col style="width:92.0%"></colgroup>
<tbody>
<tr><td>格式</td><td>AT+SLEMESH=AT^GM_SCENE_UNINIT,&lt;scene_id&gt;MA</td></tr>
<tr><td>描述</td><td>场景释放</td></tr>
<tr><td>响应</td><td>OK/ERROR</td></tr>
<tr><td>参数说明</td><td>&lt;scene_id&gt;：场景ID（uint16_t类型，十六进制），取值范围[0x8100，<br>0x81FF]</td></tr>
<tr><td>示例</td><td>AT+SLEMESH=AT^GM_SCENE_UNINIT,8100</td></tr>
</tbody>
</table>

##### 3.2.5.7 AT+SLEMESH=AT^GM_SCENE_TRIG_MSG_SEND 场景消息发送

<table>
<colgroup><col style="width:8.0%"><col style="width:92.0%"></colgroup>
<tbody>
<tr><td>格式</td><td>AT+SLEMESH=AT^GM_SCENE_TRIG_MSG_SEND,&lt;scene_id&gt;:&lt;time&gt;</td></tr>
<tr><td>描述</td><td>场景消息发送</td></tr>
<tr><td>响应</td><td>OK/ERROR</td></tr>
<tr><td>参数说明</td><td>&lt;scene_id&gt;：场景ID（uint16_t类型，十六进制），取值范围[8100，81FF]<br>&lt;time&gt;：场景消息在多少毫秒后发送(uint32_t 类型，取值范围[0,4294967295])</td></tr>
<tr><td>示例</td><td>AT+SLEMESH=AT^GM_SCENE_TRIG_MSG_SEND,8100:0</td></tr>
</tbody>
</table>

#### 3.2.6 服务管理

##### 3.2.6.1 AT+SLEMESH=AT^GM_REGISTER_INSTANCE 注册服务实例和属性

<table>
<colgroup><col style="width:8.0%"><col style="width:92.0%"></colgroup>
<tbody>
<tr><td>格式</td><td>AT+SLEMESH=AT^GM_REGISTER_INSTANCE,&lt;uuid&gt;:&lt;type&gt;:&lt;description&gt;:&lt;property_num&gt;:&lt;property_uuid&gt;:&lt;value_type&gt;:&lt;value&gt;:&lt;value_min&gt;:&lt;value_max&gt;</td></tr>
<tr><td>描述</td><td>节点创建服务实例和属性并添加到实例列表中</td></tr>
<tr><td>响应</td><td>OK/ERROR</td></tr>
<tr><td>参数说明</td><td>&lt;uuid&gt;：服务唯一标识（uint16_t类型或array类型，十六进制输入），（uint16_t类型，取值范围[0000，FFFF]），（array类型，取值范围[00000000000000000000000000000000，FFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFF]）<br>&lt;type&gt;：服务控制类型（uint8_t类型，控制=0，受控=1）<br>&lt;description&gt;：服务实例描述（char*数组类型，支持中文、英文、数字、特殊符号，命名长度范围[1，50]）<br>&lt;property_num&gt;：服务包含的属性总数（uint8_t类型，十进制输入，取值范围[1，8]）<br>&lt;property_uuid&gt;：属性标识（uint16_t类型或array类型，十六进制输入），（uint16_t类型，取值范围[0000，FFFF]），（array类型，取值范围[00000000000000000000000000000000，FFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFF]）<br>&lt;value_type&gt;：服务属性类型（uint8_t类型，0表示value为uint32_t类型，1表示value为array类型）<br>&lt;value&gt;：服务属性数值（uint8_t *类型），value_type为uint32_t类型时十进制输入，有效范围[0，4294967295]），value_type为array类型时十六进制输入，长度范围[1，50]）<br>&lt;value_min&gt;：服务属性数值的最小值（uint32_t类型，十进制输入，有效范围[0，4294967295]，仅value_type为uint32_t类型时有效）<br>&lt;value_max&gt;：服务属性数值的最大值（uint32_t类型，十进制输入，有效范围[0，4294967295]，仅value_type为uint32_t类型时有效）</td></tr>
<tr><td>示例</td><td>value_type为uint16_t类型：AT+SLEMESH=AT^GM_REGISTER_INSTANCE,0609:1:this islight:1:0301:0:0:0:10<br>value_type为array类型：AT+SLEMESH=AT^GM_REGISTER_INSTANCE,0609:1:this islight:1:0301:1:FFFF:0:10<br>uuid为array类型：AT+SLEMESH=AT^GM_REGISTER_INSTANCE,AABBCCDDEEFF11223344556677889900:1:this is light:1:0301:0:1:0:10</td></tr>
</tbody>
</table>

##### 3.2.6.2 AT+SLEMESH=AT^GM_CREATE_SUBSCRIBE_GROUP 事件组创建应用

<table>
<colgroup><col style="width:8.0%"><col style="width:92.0%"></colgroup>
<tbody>
<tr><td>格式</td><td>AT+SLEMESH=AT^GM_CREATE_SUBSCRIBE_GROUP,&lt;group_name&gt;</td></tr>
<tr><td>描述</td><td>MA创建应用事件组</td></tr>
<tr><td>响应</td><td>OK/ERROR</td></tr>
<tr><td>参数说明</td><td>&lt;group_name&gt;：应用事件组名称（char*类型，支持中文、英文、数字、特殊符号，命名长度范围[1，20]）</td></tr>
<tr><td>示例</td><td>订阅组名称输入字符串类型，如下两个示例：<br>• AT+SLEMESH=AT^GM_CREATE_SUBSCRIBE_GROUP,8100<br>• AT+SLEMESH=AT^GM_CREATE_SUBSCRIBE_GROUP,a</td></tr>
</tbody>
</table>

##### 3.2.6.3 AT+SLEMESH=AT^GM_RELEASE_SUBSCRIBE_GROUP 释放应用事件组

<table>
<colgroup><col style="width:8.0%"><col style="width:92.0%"></colgroup>
<tbody>
<tr><td>格式</td><td>AT+SLEMESH=AT^GM_RELEASE_SUBSCRIBE_GROUP,&lt;group_id&gt;</td></tr>
<tr><td>描述</td><td>MA释放应用事件组</td></tr>
<tr><td>响应</td><td>OK/ERROR</td></tr>
<tr><td>参数说明</td><td>&lt;group_id&gt;：应用事件组ID（uint16_t类型，十六进制输入，取值范围[8100，81FE]）</td></tr>
<tr><td>示例</td><td>AT+SLEMESH=AT^GM_RELEASE_SUBSCRIBE_GROUP,8100</td></tr>
</tbody>
</table>

##### 3.2.6.4 AT+SLEMESH=AT^GM_ADD_GROUP_INSTANCE 增加应用事件组实例

<table>
<colgroup><col style="width:8.0%"><col style="width:92.0%"></colgroup>
<tbody>
<tr><td>格式</td><td>AT+SLEMESH=AT^GM_ADD_GROUP_INSTANCE,&lt;group_id&gt;:&lt;mesh_id&gt;:&lt;uuid&gt;:&lt;instance&gt;</td></tr>
<tr><td>描述</td><td>MA增加应用事件组实例</td></tr>
<tr><td>响应</td><td>OK/ERROR</td></tr>
</tbody>
</table>

<table>
<colgroup><col style="width:8.0%"><col style="width:92.0%"></colgroup>
<tbody>
<tr><td>参数说明</td><td>&lt;group_id&gt;：应用事件组ID（uint16_t类型，十六进制输入，取值范围[8100，81FE]）<br>&lt;mesh_id&gt;：节点mesh id（uint16_t类型，十六进制输入）<br>&lt;uuid&gt;：服务唯一标识（uint16_t类型或array类型，十六进制输入）（uint16_t类型，取值范围[0000，FFFF]），（array类型，取值范围[00000000000000000000000000000000，FFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFF]）<br>&lt;instance&gt;：实例ID（uint8_t类型，十六进制输入，取值范围[01，04]）</td></tr>
<tr><td>示例</td><td>AT+SLEMESH=AT^GM_ADD_GROUP_INSTANCE,8100:0080:0609:01</td></tr>
</tbody>
</table>

##### 3.2.6.5 AT+SLEMESH=AT^GM_DEL_GROUP_INSTANCE 删除应用事件组实例

<table>
<colgroup><col style="width:8.0%"><col style="width:92.0%"></colgroup>
<tbody>
<tr><td>格式</td><td>AT+SLEMESH=AT^GM_DEL_GROUP_INSTANCE,&lt;group_id&gt;:&lt;mesh_id&gt;:&lt;uuid&gt;:&lt;instance&gt;</td></tr>
<tr><td>描述</td><td>MA删除应用事件组实例</td></tr>
<tr><td>响应</td><td>OK/ERROR</td></tr>
<tr><td>参数说明</td><td>&lt;group_id&gt;：应用事件组ID（uint16_t类型，十六进制输入，取值范围[8100，81FE]）<br>&lt;mesh_id&gt;：节点mesh id（uint16_t类型，十六进制输入）<br>&lt;uuid&gt;：服务唯一标识（uint16_t类型或array类型，十六进制输入），（uint16_t类型，取值范围[0000，FFFF]），（array类型，取值范围[00000000000000000000000000000000，FFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFF]）<br>&lt;instance&gt;：实例ID（uint8_t类型，十六进制输入，取值范围[01，04]）</td></tr>
<tr><td>示例</td><td>AT+SLEMESH=AT^GM_DEL_GROUP_INSTANCE,8100:0080:0609:01</td></tr>
</tbody>
</table>

##### 3.2.6.6 AT+SLEMESH=AT^GM_PRINT 查询应用事件组列表

<table>
<colgroup><col style="width:8.0%"><col style="width:92.0%"></colgroup>
<tbody>
<tr><td>格式</td><td>AT+SLEMESH=AT^GM_PRINT,&lt;subscribe_group_list&gt;</td></tr>
<tr><td>描述</td><td>MA应用事件组查询（固定格式）</td></tr>
<tr><td>响应</td><td>OK/ERROR</td></tr>
<tr><td>参数说明</td><td>subscribe_group_list：应用事件组列表，固定字符串，不能使用其他字符串。</td></tr>
<tr><td>示例</td><td>AT+SLEMESH=AT^GM_PRINT,subscribe_group_list</td></tr>
</tbody>
</table>

##### 3.2.6.7 AT+SLEMESH=AT^GM_SUBSCRIBE_GROUP_INIT 初始化应用事件组回调

<table>
<colgroup><col style="width:8.0%"><col style="width:92.0%"></colgroup>
<tbody>
<tr><td>格式</td><td>AT+SLEMESH=AT^GM_SUBSCRIBE_GROUP_INIT</td></tr>
<tr><td>描述</td><td>MF/MT初始化创建应用事件组、释放应用事件组、增加应用事件组实例、删除应用事件组实例的回调函数</td></tr>
<tr><td>响应</td><td>OK/ERROR</td></tr>
<tr><td>参数说明</td><td>NA</td></tr>
<tr><td>示例</td><td>AT+SLEMESH=AT^GM_SUBSCRIBE_GROUP_INIT</td></tr>
</tbody>
</table>

##### 3.2.6.8 AT+SLEMESH=AT^GM_SUBSCRIBE_GROUP_ALL_EXECUTED_CMD 节点注册释放应用

##### 事件组一键执行

<table>
<colgroup><col style="width:8.0%"><col style="width:92.0%"></colgroup>
<tbody>
<tr><td>格式</td><td>AT+SLEMESH=AT^GM_SUBSCRIBE_GROUP_ALL_EXECUTED_CMD,&lt;group_name&gt;:&lt;mesh_id&gt;:&lt;uuid&gt;:&lt;instance&gt;</td></tr>
<tr><td>描述</td><td>MF/MT执行创建应用事件组、增加应用事件组实例、删除应用事件组实例、释放应用事件组等操作</td></tr>
</tbody>
</table>

<table>
<colgroup><col style="width:8.0%"><col style="width:92.0%"></colgroup>
<tbody>
<tr><td>响应</td><td>OK/ERROR</td></tr>
<tr><td>参数说明</td><td>&lt;group_name&gt;：应用事件组名称（char*类型，支持中文、英文、数字、特殊符号，命名长度范围[1，20]）<br>&lt;mesh_id&gt;：节点mesh id（uint16_t类型，十六进制输入）<br>&lt;uuid&gt;：服务唯一标识（uint16_t类型或array类型，十六进制输入），（uint16_t类型，取值范围[0000，FFFF]），（array类型，取值范围[00000000000000000000000000000000，FFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFF]）<br>&lt;instance&gt;：实例ID（uint8_t类型，十六进制输入，取值范围[01，04]）</td></tr>
<tr><td>示例</td><td>AT+SLEMESH=AT^GM_SUBSCRIBE_GROUP_ALL_EXECUTED_CMD, group_1:0080:0609:02</td></tr>
</tbody>
</table>

##### 3.2.6.9 AT+SLEMESH=AT^GM_NET_SUBSCRIBE_GROUP_CREATE 应用事件组创建

<table>
<colgroup><col style="width:8.0%"><col style="width:92.0%"></colgroup>
<tbody>
<tr><td>格式</td><td>AT+SLEMESH=AT^GM_NET_SUBSCRIBE_GROUP_CREATE,&lt;group_name&gt;</td></tr>
<tr><td>描述</td><td>MF/MT创建应用事件组</td></tr>
<tr><td>响应</td><td>OK/ERROR</td></tr>
<tr><td>参数说明</td><td>&lt;group_name&gt;：应用事件组名称（char*类型，支持中文、英文、数字、特殊符号，命名长度范围[1，20]）</td></tr>
<tr><td>示例</td><td>AT+SLEMESH=AT^GM_NET_SUBSCRIBE_GROUP_CREATE,group_1</td></tr>
</tbody>
</table>

##### 3.2.6.10 AT+SLEMESH=AT^GM_NET_SUBSCRIBE_GROUP_RELEASE 释放应用事件组

<table>
<colgroup><col style="width:8.0%"><col style="width:92.0%"></colgroup>
<tbody>
<tr><td>格式</td><td>AT+SLEMESH=AT^GM_NET_SUBSCRIBE_GROUP_RELEASE,group_id</td></tr>
<tr><td>描述</td><td>MF/MT释放应用事件组</td></tr>
</tbody>
</table>

<table>
<colgroup><col style="width:8.0%"><col style="width:92.0%"></colgroup>
<tbody>
<tr><td>响应</td><td>OK/ERROR</td></tr>
<tr><td>参数说明</td><td>&lt;group_id&gt;：应用事件组ID，即组播地址（uint16_t类型，十六进制输入，取值范围[8100，81FE]）</td></tr>
<tr><td>示例</td><td>AT+SLEMESH=AT^GM_NET_SUBSCRIBE_GROUP_RELEASE,8100</td></tr>
</tbody>
</table>

##### 3.2.6.11 AT+SLEMESH=AT^GM_NET_SUBSCRIBE_INSTANCE_ADD 用事件组添加成员向应

<table>
<colgroup><col style="width:8.0%"><col style="width:92.0%"></colgroup>
<tbody>
<tr><td>格式</td><td>AT+SLEMESH=AT^GM_NET_SUBSCRIBE_INSTANCE_ADD,&lt;group_id&gt;:&lt;mesh_id&gt;:&lt;uuid&gt;:&lt;instance&gt;</td></tr>
<tr><td>描述</td><td>MF/MT增加应用事件组成员</td></tr>
<tr><td>响应</td><td>OK/ERROR</td></tr>
<tr><td>参数说明</td><td>&lt;group_id&gt;：应用事件组id，即组播地址（uint16_t类型，十六进制输入，取值范围[8100，81FE]）<br>&lt;mesh_id&gt;：节点mesh id（uint16_t类型，十六进制输入）<br>&lt;uuid&gt;：服务唯一标识（uint16_t类型或array类型，十六进制输入），（uint16_t类型，取值范围[0000，FFFF]），（array类型，取值范围[00000000000000000000000000000000，FFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFF]）<br>&lt;instance&gt;：实例ID（uint8_t类型，十六进制输入，取值范围[01，04]）</td></tr>
<tr><td>示例</td><td>AT+SLEMESH=AT^GM_NET_SUBSCRIBE_INSTANCE_ADD,8100:0080:0609:01</td></tr>
</tbody>
</table>

##### 3.2.6.12 AT+SLEMESH=AT^GM_NET_SUBSCRIBE_INSTANCE_DEL 从服务订阅组删除成员

<table>
<colgroup><col style="width:8.0%"><col style="width:92.0%"></colgroup>
<tbody>
<tr><td>格式</td><td>AT+SLEMESH=AT^GM_NET_SUBSCRIBE_INSTANCE_DEL,&lt;group_id&gt;:&lt;mesh_id&gt;:&lt;uuid&gt;:&lt;instance&gt;</td></tr>
<tr><td>描述</td><td>MF/MT删除应用事件组成员</td></tr>
<tr><td>响应</td><td>OK/ERROR</td></tr>
<tr><td>参数说明</td><td>&lt;group_id&gt;：应用事件组ID，即组播地址（uint16_t类型，取值范围[8100，81FE]）<br>&lt;mesh_id&gt;：节点mesh id（uint16_t类型，十六进制输入）<br>&lt;uuid&gt;：服务唯一标识（uint16_t类型或array类型，十六进制输入），（uint16_t类型，取值范围[0000，FFFF]），（array类型，取值范围[00000000000000000000000000000000，FFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFF]）<br>&lt;instance&gt;：实例ID（uint8_t类型，十六进制输入，取值范围[01，04]）</td></tr>
<tr><td>示例</td><td>AT+SLEMESH=AT^GM_NET_SUBSCRIBE_INSTANCE_DEL,8100:0080:0609:01</td></tr>
</tbody>
</table>

##### 3.2.6.13 AT+SLEMESH=AT^GM_NET_SUBSCRIBE_INSTANCE_QUERY 查询指定订阅组下实例信息

<table>
<colgroup><col style="width:8.0%"><col style="width:92.0%"></colgroup>
<tbody>
<tr><td>格式</td><td>AT+SLEMESH=AT^GM_NET_SUBSCRIBE_INSTANCE_QUERY,&lt;group_id&gt;</td></tr>
<tr><td>描述</td><td>MF/MT获取应用事件组成员信息</td></tr>
<tr><td>响应</td><td>OK/ERROR</td></tr>
<tr><td>参数说明</td><td>&lt;group_id&gt;：订阅组ID，即组播地址（uint16_t类型，十六进制输入），取值范围[8100，81FE]</td></tr>
<tr><td>示例</td><td>AT+SLEMESH=AT^GM_NET_SUBSCRIBE_INSTANCE_QUERY,8100</td></tr>
</tbody>
</table>

##### 3.2.6.14 AT+SLEMESH=AT^GM_SUBSCRIBE_PROPERTY_CHANGE 实例属性值变更服务

<table>
<colgroup><col style="width:8.0%"><col style="width:92.0%"></colgroup>
<tbody>
<tr><td>格式</td><td>AT+SLEMESH=AT^GM_SUBSCRIBE_PROPERTY_CHANGE,&lt;u</td></tr>
<tr><td>描述</td><td>控制节点上服务实例属性变更；修改本节点uuid下instance中的property_uuid的属性值property_value，若value_type匹配则触发修改；触发控制节点与受控节点交互，可通过cbk检查修改和交互是否正常。</td></tr>
<tr><td>响应</td><td>OK/ERROR</td></tr>
<tr><td>参数说明</td><td>&lt;uuid&gt;：服务标识（uint16_t类型或array类型，十六进制输入），（uint16_t类型，取值范围[0000，FFFF]），（array类型，取值范围[00000000000000000000000000000000，FFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFF]）<br>&lt;instance&gt;：实例ID（uint8_t类型，十六进制输入，取值范围[01，04]）<br>&lt;property_uuid&gt;：属性标识（uint16_t类型或array类型，十六进制输入），（uint16_t类型，取值范围[0000，FFFF]），（array类型，取值范围[00000000000000000000000000000000，FFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFF]）<br>&lt;value_type&gt;：服务属性类型（uint8_t类型，0表示value为uint32_t类型，1表示value为array类型）<br>&lt;value&gt;：服务属性数值（uint8_t *类型），value_type为uint32_t类型时十进制输入，有效范围[0，4294967295]），value_type为array类型时十六进制输入，长度范围[1，50]）</td></tr>
<tr><td>示例</td><td>AT+SLEMESH=AT^GM_SUBSCRIBE_PROPERTY_CHANGE,0609:01:0302:0:1</td></tr>
</tbody>
</table>

##### 3.2.6.15 AT+SLEMESH=AT^GM_SEND_CHANGE_UNICAST 值变更单播服务实例属性

<table>
<colgroup><col style="width:8.0%"><col style="width:92.0%"></colgroup>
<tbody>
<tr><td>格式</td><td>AT+SLEMESH=AT^GM_SEND_CHANGE_UNICAST,&lt;mesh_id&gt;:&lt;</td></tr>
<tr><td>描述</td><td>服务实例属性变更单播；修改mesh_id节点uuid上instance中的property_uuid的属性值property_value，若value_type匹配则触发修改；发送节点不修改自身的属性，直接发送单播消息；</td></tr>
<tr><td>响应</td><td>OK/ERROR</td></tr>
<tr><td>参数说明</td><td>&lt;mesh_id&gt;：目标节点mesh id（uint16_t类型，十六进制输入）<br>&lt;uuid&gt;：服务唯一标识（uint16_t类型或array类型，十六进制输入），（uint16_t类型，取值范围[0000，FFFF]），（array类型，取值范围[00000000000000000000000000000000，FFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFF]）<br>&lt;instance&gt;：服务的实例ID（uint8_t类型，十六进制输入，取值范围[01，04]）<br>&lt;property_uuid&gt;：属性标识（uint16_t类型或array类型，十六进制输入），（uint16_t类型，取值范围[0000，FFFF]），（array类型，取值范围[00000000000000000000000000000000，FFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFF]）<br>&lt;value_type&gt;：服务属性类型（uint8_t类型，0表示value为uint32_t类型，1表示value为array类型）<br>&lt;value&gt;：服务属性数值（uint8_t *类型），value_type为uint32_t类型时十进制输入，有效范围[0，4294967295]，value_type为array类型时十六进制字符串输入，长度范围[2，50]，偶数个16进制字符串</td></tr>
<tr><td>示例</td><td>AT+SLEMESH=AT^GM_SEND_CHANGE_UNICAST,0080:0609:01:0302:0:0</td></tr>
</tbody>
</table>

##### 3.2.6.16 AT+SLEMESH=AT^GM_SEND_CHANGE_MULTICAST 性值变更组播服务实例属

<table>
<colgroup><col style="width:8.0%"><col style="width:92.0%"></colgroup>
<tbody>
<tr><td>格式</td><td>AT+SLEMESH=AT^GM_SEND_CHANGE_MULTICAST,&lt;group_id&gt;:&lt;property_uuid&gt;:&lt;value_type&gt;:&lt;property_value&gt;</td></tr>
<tr><td>描述</td><td>服务实例属性变更组播；修改订阅了group_id的实例（instance）中的property_uuid的属性值property_value，若value_type匹配则触发修改；发送节点不修改自身的属性，直接发送组播消息；</td></tr>
<tr><td>响应</td><td>OK/ERROR</td></tr>
<tr><td>参数说明</td><td>&lt;group_id&gt;：应用事件组ID（uint16_t类型，十六进制输入，取值范围[8000，FFFF]）<br>&lt;property_uuid&gt;：属性标识（uint16_t类型或array类型，十六进制输入），（uint16_t类型，取值范围[0000，FFFF]），（array类型，取值范围[00000000000000000000000000000000，FFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFF]）<br>&lt;value_type&gt;：服务属性类型（uint8_t类型，0表示value为uint32_t类型，1表示value为array类型）<br>&lt;value&gt;：服务属性数值（uint8_t *类型），value_type为uint32_t类型时十进制输入，有效范围[0，4294967295]，value_type为array类型时十六进制字符串输入，长度范围[2，50]，偶数个16进制字符串</td></tr>
<tr><td>示例</td><td>AT+SLEMESH=AT^GM_SEND_CHANGE_MULTICAST,8100:0302:0:0</td></tr>
</tbody>
</table>

##### 3.2.6.17 AT+SLEMESH=AT^GM_SUBSCRIBE_PUBLISH_UNICAST 播服务发布、订阅关系配置单

<table>
<colgroup><col style="width:8.0%"><col style="width:92.0%"></colgroup>
<tbody>
<tr><td>格式</td><td>AT+SLEMESH=AT^GM_SUBSCRIBE_PUBLISH_UNICAST,&lt;dest_mesh_id&gt;:&lt;dest_uuid&gt;:&lt;dest_instance&gt;:&lt;src_mesh_id&gt;:&lt;src_uuid&gt;:&lt;src_instance&gt;</td></tr>
<tr><td>描述</td><td>MA配置src_mesh_id节点上src_uuid的src_instance的发布元信息为dest_mesh_id节点的dest_uuid的dest_instance</td></tr>
<tr><td>响应</td><td>OK/ERROR</td></tr>
<tr><td>参数说明</td><td>&lt;dest_mesh_id&gt;：目的节点mesh id（uint16_t类型，十六进制输入）<br>&lt;dest_uuid&gt;：目的服务标识（uint16_t类型或array类型，十六进制输入），（uint16_t类型，取值范围[0000，FFFF]），（array类型，取值范围[00000000000000000000000000000000，FFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFF]）<br>&lt;dest_instance&gt;：目的instance（uint8_t类型，十六进制输入, 取值范围[01，04]）<br>&lt;src_mesh_id&gt;：源mesh id（uint16_t类型，十六进制输入）<br>&lt;src_uuid&gt;：源服务标识（uint16_t类型或array类型，十六进制输入），（uint16_t类型，取值范围[0000，FFFF]），（array类型，取值范围[00000000000000000000000000000000，FFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFF]）<br>&lt;src_instance&gt;：源instance（uint8_t类型，十六进制输入, 取值范围[01，04]）</td></tr>
<tr><td>示例</td><td>AT+SLEMESH=AT^GM_SUBSCRIBE_PUBLISH_UNICAST,0080:0609:01:00c0:0610:02</td></tr>
</tbody>
</table>

##### 3.2.6.18 AT+SLEMESH=AT^GM_SUBSCRIBE_PUBLISH_MULTICAST 配置组播服务发布、订阅关系

<table>
<colgroup><col style="width:8.0%"><col style="width:92.0%"></colgroup>
<tbody>
<tr><td>格式</td><td>AT+SLEMESH=AT^GM_SUBSCRIBE_PUBLISH_MULTICAST,&lt;mesh_id&gt;:&lt;uuid&gt;:&lt;instance&gt;:&lt;publish_group_id&gt;</td></tr>
<tr><td>描述</td><td>MA配置mesh_id节点上uuid的instance的发布元信息为<br>publish_group_id</td></tr>
<tr><td>响应</td><td>OK/ERROR</td></tr>
<tr><td>参数说明</td><td>&lt;mesh_id&gt;：节点mesh id（uint16_t类型，十六进制输入）&lt;uuid&gt;：服务标识（uint16_t类型或array类型，十六进制输入），（uint16_t类型，取值范围[0000，FFFF]），（array类型，取值范围[00000000000000000000000000000000，FFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFF]）<br>&lt;instance&gt;：实例ID（uint8_t类型，十六进制输入，取值范围[01，04]）<br>&lt;publish_group_id&gt;：应用事件组ID（uint16_t类型，十六进制输入，取值范围[8100，81FE]）</td></tr>
<tr><td>示例</td><td>AT+SLEMESH=AT^GM_SUBSCRIBE_PUBLISH_MULTICAST,0080:0609:01:8100</td></tr>
</tbody>
</table>

##### 3.2.6.19 AT+SLEMESH=AT^GM_SERVICE_QUERY 查询服务信息

<table>
<colgroup><col style="width:8.0%"><col style="width:92.0%"></colgroup>
<tbody>
<tr><td>格式</td><td>AT+SLEMESH=AT^GM_SUBSCRIBE_PUBLISH_UNICAST,&lt;mesh_id&gt;</td></tr>
<tr><td>描述</td><td>MA查询节点服务信息</td></tr>
<tr><td>响应</td><td>OK/ERROR</td></tr>
<tr><td>参数说明</td><td>&lt;mesh_id&gt;：节点mesh id（uint16_t类型，十六进制输入）</td></tr>
<tr><td>示例</td><td>AT+SLEMESH=AT^GM_SERVICE_QUERY,0080</td></tr>
</tbody>
</table>

##### 3.2.6.20 AT+SLEMESH=AT^GM_SERVICE_CBK_REG 回调注册服务订阅组相关

<table>
<colgroup><col style="width:8.0%"><col style="width:92.0%"></colgroup>
<tbody>
<tr><td>格式</td><td>AT+SLEMESH=AT^GM_SERVICE_CBK_REG</td></tr>
<tr><td>描述</td><td>注册服务订阅组相关回调</td></tr>
<tr><td>响应</td><td>OK/ERROR</td></tr>
<tr><td>参数说明</td><td>无</td></tr>
<tr><td>示例</td><td>AT+SLEMESH=AT^GM_SERVICE_CBK_REG</td></tr>
</tbody>
</table>

#### 3.2.7 OTA升级

##### 3.2.7.1 AT+SLEMESH=AT^GM_MESH_CHECK_OTA_VER 号查询OTA版本

<table>
<colgroup><col style="width:8.0%"><col style="width:92.0%"></colgroup>
<tbody>
<tr><td>格式</td><td>AT+SLEMESH=AT^GM_MESH_CHECK_OTA_VER</td></tr>
<tr><td>描述</td><td>查询OTA版本号</td></tr>
<tr><td>响应</td><td>OK/ERROR</td></tr>
<tr><td>参数说明</td><td>无</td></tr>
<tr><td>示例</td><td>AT+SLEMESH=AT^GM_MESH_CHECK_OTA_VER</td></tr>
</tbody>
</table>

##### 3.2.7.2 AT+SLEMESH=AT^GM_MESH_SET_OTA_SIZE 设置OTA镜像包大小

<table>
<colgroup><col style="width:8.0%"><col style="width:92.0%"></colgroup>
<tbody>
<tr><td>格式</td><td>AT+SLEMESH=AT^GM_MESH_SET_OTA_SIZE,&lt;ota_size&gt;</td></tr>
<tr><td>描述</td><td>设置OTA数据大小</td></tr>
<tr><td>响应</td><td>OK/ERROR</td></tr>
<tr><td>参数说明</td><td>size:ota数据包大小 [0, 1400000]</td></tr>
<tr><td>示例</td><td>AT+SLEMESH=AT^GM_MESH_SET_OTA_SIZE,500</td></tr>
</tbody>
</table>

##### 3.2.7.3 AT+SLEMESH=AT^GM_MESH_GET_OTA_INFO 信息获取网内节点OTA

<table>
<colgroup><col style="width:8.0%"><col style="width:92.0%"></colgroup>
<tbody>
<tr><td>格式</td><td>AT+SLEMESH=AT^GM_MESH_GET_OTA_INFO,&lt;switch_cmd&gt;</td></tr>
<tr><td>描述</td><td>将全网节点加入到待升级节点列表中</td></tr>
<tr><td>响应</td><td>OK/ERROR</td></tr>
<tr><td>参数说明</td><td>switch_cmd:开关状态[0, 1]</td></tr>
<tr><td>示例</td><td>AT+SLEMESH=AT^GM_MESH_GET_OTA_INFO,1</td></tr>
</tbody>
</table>

##### 3.2.7.4 AT+SLEMESH=AT^GM_MESH_ADD_OTA_ITEM 添加待升级节点

<table>
<colgroup><col style="width:8.0%"><col style="width:92.0%"></colgroup>
<tbody>
<tr><td>格式</td><td>AT+SLEMESH=AT^GM_MESH_ADD_OTA_ITEM,&lt;dest_mesh_id&gt;</td></tr>
<tr><td>描述</td><td>将目标节点加入到待升级节点列表中</td></tr>
<tr><td>响应</td><td>OK/ERROR</td></tr>
<tr><td>参数说明</td><td>dest_mesh_id:待加入的节点mesh_id，取值范围:[2, 32767]</td></tr>
<tr><td>示例</td><td>AT+SLEMESH=AT^GM_MESH_ADD_OTA_ITEM,1024</td></tr>
</tbody>
</table>

##### 3.2.7.5 AT+SLEMESH=AT^GM_MESH_SET_OTA_START 启动OTA升级

<table>
<colgroup><col style="width:8.0%"><col style="width:92.0%"></colgroup>
<tbody>
<tr><td>格式</td><td>AT+SLEMESH=AT^GM_MESH_SET_OTA_START,&lt;switch_cmd&gt;</td></tr>
<tr><td>描述</td><td>启动OTA升级</td></tr>
<tr><td>响应</td><td>OK/ERROR</td></tr>
<tr><td>参数说明</td><td>switch_cmd:开关状态，取值范围：[0，1]，0：关，1：开</td></tr>
<tr><td>示例</td><td>AT+SLEMESH=AT^GM_MESH_SET_OTA_START,1</td></tr>
</tbody>
</table>

##### 3.2.7.6 AT+SLEMESH=AT^GM_MESH_SET_OTA_PREPARE MA 进行升级准备

<table>
<colgroup><col style="width:8.0%"><col style="width:92.0%"></colgroup>
<tbody>
<tr><td>格式</td><td>AT+SLEMESH=AT^GM_MESH_SET_OTA_PREPARE,&lt;ota_size&gt;</td></tr>
<tr><td>描述</td><td>MA进行升级准备</td></tr>
<tr><td>响应</td><td>OK/ERROR</td></tr>
<tr><td>参数说明</td><td>ota_size:升级包大小[0，1400000]，单位：字节</td></tr>
<tr><td>示例</td><td>AT+SLEMESH=AT^GM_MESH_SET_OTA_PREPARE,1000000</td></tr>
</tbody>
</table>

##### 3.2.7.7 AT+SLEMESH=AT^GM_MESH_GET_OTA_STATE 查询OTA状态

<table>
<colgroup><col style="width:8.0%"><col style="width:92.0%"></colgroup>
<tbody>
<tr><td>格式</td><td>AT+SLEMESH=AT^GM_MESH_GET_OTA_STATE</td></tr>
<tr><td>描述</td><td>各节点查询升级状态，MA查询整体升级状态，其他节点查询自身升级状态。</td></tr>
<tr><td>响应</td><td>OK/ERROR</td></tr>
<tr><td>说明</td><td>升级状态查询，结果说明：<br>当前升级状态：OTA State：&lt;state value&gt;<br>当前升级进度：OTA Progress : &lt;progress value&gt; %<br>升级结果：OTA Result：&lt;result value&gt;<br>目标版本号：OTA Version：&lt;upgrade version&gt;</td></tr>
<tr><td>参数说明</td><td>&lt;state value&gt; 取值范围：[0,8] 含义： 0: 空闲，1：等待升级，2：获取升级信息，3：加入升级组，4：配置升级信息，5：升级中，6：升级中止，7：升级完成，8：升级失败；<br>&lt;progress value&gt; 取值范围：[0,100]，百分比制；<br>&lt;result value&gt; 取值范围：[0,7] 含义：0：升级成功，1：响应超时，2：存储空间不足，3：升级镜像校验失败，4：固件不匹配，5：升级被拒绝，6：目标繁忙，7：固件传输超时；<br>&lt;upgrade version&gt; 取值范围：字符串，最大长度：18字节，字符串内容：[0,9]、[A,F]或[a,f]、空格、下划线等特殊字符；</td></tr>
<tr><td>示例</td><td>AT+SLEMESH=AT^GM_MESH_GET_OTA_STATE</td></tr>
</tbody>
</table>

##### 3.2.7.8 AT+SLEMESH=AT^GM_MESH_SET_OTA_STOP MA终止OTA升级

<table>
<colgroup><col style="width:8.0%"><col style="width:92.0%"></colgroup>
<tbody>
<tr><td>格式</td><td>AT+SLEMESH=AT^GM_MESH_SET_OTA_STOP</td></tr>
<tr><td>描述</td><td>MA终止OTA升级任务。</td></tr>
<tr><td>响应</td><td>OK/ERROR</td></tr>
<tr><td>参数说明</td><td>无</td></tr>
<tr><td>示例</td><td>AT+SLEMESH=AT^GM_MESH_SET_OTA_STOP</td></tr>
</tbody>
</table>

#### 3.2.8 路由管理

##### 3.2.8.1 AT+SLEMESH=AT^GM_DR_GET_NET_MAX_HOP 络最大跳数获取动态路由网

<table>
<colgroup><col style="width:8.0%"><col style="width:92.0%"></colgroup>
<tbody>
<tr><td>格式</td><td>AT+SLEMESH= AT^GM_DR_GET_NET_MAX_HOP</td></tr>
<tr><td>描述</td><td>获取动态路由网络最大跳数</td></tr>
<tr><td>响应</td><td>OK/ERROR</td></tr>
<tr><td>参数说明</td><td>无</td></tr>
<tr><td>示例</td><td>AT+SLEMESH=AT^GM_DR_GET_NET_MAX_HOP</td></tr>
</tbody>
</table>

##### 3.2.8.2 AT+SLEMESH=AT^GM_DR_SET_NET_MAX_HOP 设置网络最大跳数

<table>
<colgroup><col style="width:8.0%"><col style="width:92.0%"></colgroup>
<tbody>
<tr><td>格式</td><td>AT+SLEMESH=AT^GM_DR_SET_NET_MAX_HOP,&lt;hop&gt;</td></tr>
<tr><td>描述</td><td>设置网络最大跳数，仅管理节点执行</td></tr>
<tr><td>响应</td><td>OK/ERROR</td></tr>
<tr><td>参数说明</td><td>&lt;hop&gt;:设置网络最大跳数[1，15]</td></tr>
<tr><td>示例</td><td>AT+SLEMESH=AT^GM_DR_SET_NET_MAX_HOP,1</td></tr>
</tbody>
</table>

##### 3.2.8.3 AT+SLEMESH=AT^GM_SR_ADD 添加静态路由表项

<table>
<colgroup><col style="width:8.0%"><col style="width:92.0%"></colgroup>
<tbody>
<tr><td>格式</td><td>AT+SLEMESH=AT^GM_SR_ADD,&lt;dest_mesh_id&gt;:&lt;next_hop&gt;</td></tr>
<tr><td>描述</td><td>添加静态路由表项</td></tr>
<tr><td>响应</td><td>OK/ERROR</td></tr>
<tr><td>参数说明</td><td>&lt;dest_mesh_id&gt;：目标地址，需要合法的有路由能力的mesh_id[2,</td></tr>
<tr><td>示例</td><td>AT+SLEMESH=AT^GM_SR_ADD,128:128</td></tr>
</tbody>
</table>

##### 3.2.8.4 AT+SLEMESH=AT^GM_SR_DEL 删除节点静态路由表项

<table>
<colgroup><col style="width:8.0%"><col style="width:92.0%"></colgroup>
<tbody>
<tr><td>格式</td><td>AT+SLEMESH=AT^GM_SR_DEL, &lt;dest_mesh_id&gt;</td></tr>
<tr><td>描述</td><td>删除节点静态路由表项</td></tr>
<tr><td>响应</td><td>OK/ERROR</td></tr>
<tr><td>参数说明</td><td>&lt;dest_mesh_id&gt;：目标地址，之前添加过的静态路由表项，需要合法的有路由能力的mesh_id[2, 32704]</td></tr>
<tr><td>示例</td><td>AT+SLEMESH=AT^GM_SR_DEL,128</td></tr>
</tbody>
</table>

##### 3.2.8.5 AT+SLEMESH=AT^GM_SR_DEL_ALL 删除所有网内节点静态路由表项

<table>
<colgroup><col style="width:8.0%"><col style="width:92.0%"></colgroup>
<tbody>
<tr><td>格式</td><td>AT+SLEMESH=AT^GM_SR_DEL_ALL</td></tr>
<tr><td>描述</td><td>删除所有网内节点静态路由表项</td></tr>
<tr><td>响应</td><td>OK/ERROR</td></tr>
<tr><td>参数说明</td><td>无</td></tr>
<tr><td>示例</td><td>AT+SLEMESH=AT^GM_SR_DEL_ALL</td></tr>
</tbody>
</table>

##### 3.2.8.6 AT+SLEMESH=AT^GM_SR_FND 查找节点静态路由表项

<table>
<colgroup><col style="width:8.0%"><col style="width:92.0%"></colgroup>
<tbody>
<tr><td>格式</td><td>AT+SLEMESH=AT^GM_SR_FND, &lt;dest_mesh_id&gt;</td></tr>
<tr><td>描述</td><td>查找节点静态路由表项</td></tr>
<tr><td>响应</td><td>OK/ERROR</td></tr>
</tbody>
</table>

<table>
<colgroup><col style="width:8.0%"><col style="width:92.0%"></colgroup>
<tbody>
<tr><td>参数说明</td><td>&lt;dest_mesh_id&gt;：目标地址，之前添加过的静态路由表项，需要合法的有路由能力的mesh_id[2, 32704]</td></tr>
<tr><td>示例</td><td>AT+SLEMESH=AT^GM_SR_FND,128</td></tr>
</tbody>
</table>

##### 3.2.8.7 AT+SLEMESH=AT^GM_SR_GET_COUNT 获取静态路由表项数目

<table>
<colgroup><col style="width:8.0%"><col style="width:92.0%"></colgroup>
<tbody>
<tr><td>格式</td><td>AT+SLEMESH=AT^GM_SR_GET_COUNT</td></tr>
<tr><td>描述</td><td>获取静态路由表项个数</td></tr>
<tr><td>响应</td><td>OK/ERROR</td></tr>
<tr><td>参数说明</td><td>无</td></tr>
<tr><td>示例</td><td>AT+SLEMESH=AT^GM_SR_GET_COUNT</td></tr>
</tbody>
</table>

##### 3.2.8.8 AT+SLEMESH=AT^GM_SR_INIT 静态路由初始化

<table>
<colgroup><col style="width:8.0%"><col style="width:92.0%"></colgroup>
<tbody>
<tr><td>格式</td><td>AT+SLEMESH=AT^GM_SR_INIT</td></tr>
<tr><td>描述</td><td>静态路由初始化</td></tr>
<tr><td>响应</td><td>OK/ERROR</td></tr>
<tr><td>参数说明</td><td>无</td></tr>
<tr><td>示例</td><td>AT+SLEMESH=AT^GM_SR_INIT</td></tr>
</tbody>
</table>

##### 3.2.8.9 AT+SLEMESH=AT^GM_SR_MODIFY 修改节点静态路由表项

<table>
<colgroup><col style="width:8.0%"><col style="width:92.0%"></colgroup>
<tbody>
<tr><td>格式</td><td>AT+SLEMESH=AT^GM_SR_MODIFY,&lt;dest_mesh_id&gt;:&lt;next_hop&gt;</td></tr>
<tr><td>描述</td><td>修改节点静态路由表项</td></tr>
<tr><td>响应</td><td>OK/ERROR</td></tr>
<tr><td>参数说明</td><td>&lt;dest_mesh_id&gt;：目标地址，之前添加过的静态路由表项，需要合法的有路由能力的mesh_id[2, 32704]<br>&lt;next_hop&gt;：下一跳地址，需要合法的有路由能力的mesh_id即[2, 32704]</td></tr>
<tr><td>示例</td><td>AT+SLEMESH=AT^GM_SR_MODIFY,128:128</td></tr>
</tbody>
</table>

##### 3.2.8.10 AT+SLEMESH=AT^GM_SR_UPDATE_STATE 态刷新节点路由表现状

<table>
<colgroup><col style="width:8.0%"><col style="width:92.0%"></colgroup>
<tbody>
<tr><td>格式</td><td>AT+SLEMESH=AT^GM_SR_UPDATE_STATE,&lt;dest_mesh_id&gt;:&lt;state&gt;</td></tr>
<tr><td>描述</td><td>刷新节点静态路由表项状态</td></tr>
<tr><td>响应</td><td>OK/ERROR</td></tr>
<tr><td>参数说明</td><td>&lt;dest_mesh_id&gt;：目标地址，之前添加过的静态路由表项，需要合法的有路由能力的mesh_id[2, 32704]<br>&lt;state&gt;：路由状态[0, 2]</td></tr>
<tr><td>示例</td><td>AT+SLEMESH=AT^GM_SR_UPDATE_STATE,128:2</td></tr>
</tbody>
</table>

##### 3.2.8.11 AT+SLEMESH=AT^GM_DR_SET_INACT_THRESHOLD 设置动态路由老化门限

<table>
<colgroup><col style="width:8.0%"><col style="width:92.0%"></colgroup>
<tbody>
<tr><td>格式</td><td>AT+SLEMESH=AT^GM_DR_SET_INACT_THRESHOLD,&lt;threshold_val&gt;</td></tr>
<tr><td>描述</td><td>设置动态路由老化门限时间，门限时间计算为 threshold_val * 5秒</td></tr>
<tr><td>响应</td><td>OK/ERROR</td></tr>
<tr><td>参数说明</td><td>&lt;threshold_val&gt;：老化门限时间，老化门限时间计算为threshold_val * 5秒，取值范围是[1,15]</td></tr>
<tr><td>示例</td><td>AT+SLEMESH=AT^GM_DR_SET_INACT_THRESHOLD,3</td></tr>
</tbody>
</table>

##### 3.2.8.12 AT+SLEMESH=AT^GM_DR_GET_INACT_THRESHOLD 路由老化门限获取动态

<table>
<colgroup><col style="width:8.0%"><col style="width:92.0%"></colgroup>
<tbody>
<tr><td>描述</td><td>获取动态路由老化门限时间, 返回值在串口日志打印[GET_DR_INACT_THRESHOLD]mesh_route_get_inact_threshold_cmd_proc 后</td></tr>
<tr><td>响应</td><td>OK/ERROR</td></tr>
<tr><td>参数说明</td><td>NA</td></tr>
<tr><td>示例</td><td>AT+SLEMESH=AT^GM_DR_GET_INACT_THRESHOLD</td></tr>
</tbody>
</table>

#### 3.2.9 DFX查询

<table>
<colgroup><col style="width:8.0%"><col style="width:92.0%"></colgroup>
<tbody>
<tr><td>格式</td><td>AT+SLEMESH=AT^GM_DFX_QUERY, &lt;dest_mesh_id&gt;:&lt;module&gt;</td></tr>
<tr><td>描述</td><td>查询指定网内节点的指定模块dfx计数情况（仅MA节点下发）</td></tr>
<tr><td>响应</td><td>OK/ERROR</td></tr>
<tr><td>参数说明</td><td>dest_mesh_id: 目标节点mesh_id，十进制输入，取值范围：[0, 65535]；<br>module：查询模块id，十进制输入，取值范围：[0, 2]，含义：0：OTA模块，1：服务管理模块，2：网络管理</td></tr>
<tr><td>示例</td><td>AT+SLEMESH=AT^GM_DFX_QUERY,128:0</td></tr>
</tbody>
</table>
