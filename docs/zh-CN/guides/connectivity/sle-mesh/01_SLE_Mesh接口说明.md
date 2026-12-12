# SLE Mesh接口说明

SLE Mesh各模块对外接口描述如以下小节。

表2-1 SLE Mesh错误码

<table>
<colgroup><col style="width:56.3%"><col style="width:26.0%"><col style="width:17.7%"></colgroup>
<tbody>
<tr><td>定义</td><td>实际数值</td><td>描述</td></tr>
<tr><td>ERRCODE_SLE_MESH_SUCCESS</td><td>0X0</td><td>执行成功</td></tr>
<tr><td>ERRCODE_SLE_MESH_PARAM_ERR</td><td>0X8000F000</td><td>参数错误</td></tr>
<tr><td>ERRCODE_SLE_MESH_UNSUPPORTED</td><td>0X8000F001</td><td>功能不支持</td></tr>
<tr><td>ERRCODE_SLE_MESH_INITIALIZED</td><td>0X8000F002</td><td>系统已经初始化</td></tr>
<tr><td>ERRCODE_SLE_MESH_UNINITIALIZED</td><td>0X8000F003</td><td>系统未初始化</td></tr>
<tr><td>ERRCODE_SLE_MESH_EXCEEDS_MAX_LEN</td><td>0X8000F004</td><td>超出最大长度</td></tr>
<tr><td>ERRCODE_SLE_MESH_STATUS_ERR</td><td>0X8000F005</td><td>状态错误</td></tr>
<tr><td>ERRCODE_SLE_MESH_ITEM_NOT_FOUND</td><td>0X8000F006</td><td>Mesh结点未找到</td></tr>
<tr><td>ERRCODE_SLE_MESH_MALLOC_FAILED</td><td>0X8000F007</td><td>内存申请失败</td></tr>
<tr><td>ERRCODE_SLE_MESH_MEMCPY_FAILED</td><td>0X8000F008</td><td>内存拷贝失败</td></tr>
<tr><td>ERRCODE_SLE_MESH_ACCESS_DENIED</td><td>0X8000F009</td><td>拒绝访问，角色非法</td></tr>
<tr><td>ERRCODE_SLE_MESH_TRANS_BUSY</td><td>0X8000F00A</td><td>传输通道繁忙</td></tr>
<tr><td>ERRCODE_SLE_MESH_FAIL</td><td>0XFFFFFFFF</td><td>未定义错误码</td></tr>
</tbody>
</table>

### 2.1 SLE Mesh使能和初始化

<table>
<colgroup><col style="width:31.3%"><col style="width:12.6%"><col style="width:33.9%"><col style="width:22.2%"></colgroup>
<tbody>
<tr><td>接口名称</td><td>描述</td><td>参数说明</td><td>返回信息说明</td></tr>
<tr><td>sle_mesh_init</td><td>sle_mesh系统初始化</td><td>node_cap:节点能力<br>addr_type:地址类型<br>route_cap:路由能力<br>auth_algo:认证加密算法<br>complete_algo:完整性保护算法<br>key_nego_algo:秘钥协商算法类型<br>key_derivate_algo:秘钥派生算法类型</td><td>接口返回值：成功或者执行结果错误码</td></tr>
</tbody>
</table>

### 2.2 设备管理

<table>
<colgroup><col style="width:31.3%"><col style="width:12.6%"><col style="width:33.9%"><col style="width:22.2%"></colgroup>
<tbody>
<tr><td>接口名称</td><td>描述</td><td>参数说明</td><td>返回信息说明</td></tr>
<tr><td>sle_mesh_register_action_callback</td><td>注册Mesh设备管理回调</td><td>sle_mesh_action_callback action_cbk：Mesh网络启动结果回调<br>sle_mesh_access_callback access_cbk：设备入网结果回调<br>sle_nv_cache_ready_cbk nv_cbk：nv启动结果回调</td><td>接口返回值：成功或者执行结果错误码</td></tr>
<tr><td>sle_mesh_add_white_list</td><td>添加白名单设备</td><td>addr：白名单地址列表<br>num：白名单设备数目</td><td>接口返回值：成功或者执行结果错误码</td></tr>
<tr><td>sle_mesh_del_white_list</td><td>删除白名单设备</td><td>addr：待删除白名单地址列表<br>num：待删除白名单设备数目</td><td>接口返回值：成功或者执行结果错误码</td></tr>
<tr><td>sle_mesh_query_white_list</td><td>查询入网白名单</td><td>num：[in]白名单地址最大数量;[out]白名单地址返回数量<br>add：入网白名单设备地址列表查询结果</td><td>接口返回值：成功或者执行结果错误码</td></tr>
<tr><td>sle_mesh_reset_white_list</td><td>设置白名单</td><td>num：白名单设备数<br>addr：白名单设备地址列表</td><td>接口返回值：成功或者执行结果错误码</td></tr>
<tr><td>sle_mesh_add_filter_list</td><td>添加过滤器</td><td>num：待添加设备数<br>addr：待添加设备MAC地址列表</td><td>接口返回值：成功或者执行结果错误码</td></tr>
<tr><td>sle_mesh_del_filter_list</td><td>删除过滤器</td><td>num：待删除设备数<br>addr：待删除设备MAC地址列表</td><td>接口返回值：成功或者执行结果错误码</td></tr>
<tr><td>sle_mesh_reset_filter_list</td><td>设置过滤器</td><td>num：待添加设备数<br>addr：待添加设备MAC地址列表</td><td>接口返回值：成功或者执行结果错误码</td></tr>
<tr><td>sle_mesh_query_filter_list</td><td>查询过滤器</td><td>num：[in] 过滤器地址最大数量；[out] 过滤器地址返回数量<br>addr：过滤器查询结果</td><td>接口返回值：成功或者执行结果错误码</td></tr>
<tr><td>sle_mesh_invite_join</td><td>设置未鉴权设备通过鉴权</td><td>num：待邀请入网设备数<br>addr：待邀请设备MAC地址列表</td><td>接口返回值：成功或者执行结果错误码</td></tr>
<tr><td>sle_mesh_get_capability</td><td>获取节点能力</td><td>access_ctrl：入网控制策略<br>node_capability：节点能力<br>route_capability：路由能力<br>addr_type：地址类型</td><td>接口返回值：成功或者执行结果错误码</td></tr>
<tr><td>sle_mesh_set_policy</td><td>设备网络策略</td><td>access_ctrl：入网控制策略<br>access_lock：入网锁定控制</td><td>接口返回值：成功或者执行结果错误码</td></tr>
<tr><td>sle_mesh_start</td><td>启动Mesh服务</td><td>net_id：网络ID<br>role：网内角色<br>name：设备名称<br>net_max_hop：网络最大层数<br>net_access_policy：未入网节点接入网络策略<br>net_topo_type：网络组网拓扑结构<br>net_auth_algo：网络认证解密算法<br>net_complete_algo：网络数据包完成性保护算法<br>net_con_mode： 网络内节点连接方式</td><td>接口返回值：成功或者执行结果错误码</td></tr>
<tr><td>sle_mesh_exit</td><td>退出Mesh服务</td><td>无</td><td>接口返回值：成功或者执行结果错误码</td></tr>
</tbody>
</table>

### 2.3 网络管理

<table>
<colgroup><col style="width:31.3%"><col style="width:12.6%"><col style="width:33.9%"><col style="width:22.2%"></colgroup>
<tbody>
<tr><td>接口名称</td><td>描述</td><td>参数说明</td><td>返回信息说明</td></tr>
<tr><td>sle_mesh_dev_discovery_callback_register</td><td>设备发现注册回调接口</td><td>sle_mesh_dev_discovery_callback dis_cbk：设备发现结果上报回调</td><td>接口返回值：成功或者执行结果错误码</td></tr>
<tr><td>sle_mesh_enable_discovery_report</td><td>使能设备发现结果上报</td><td>net_id：网络ID</td><td>接口返回值：成功或者执行结果错误码</td></tr>
<tr><td>sle_mesh_disable_discovery_report</td><td>禁用设备发现结果上报</td><td>net_id：网络ID</td><td>接口返回值：成功或者执行</td></tr>
<tr><td>sle_mesh_get_discovery_result</td><td>查询设备发现结果</td><td>dev_list：设备发现列表<br>number：[out]设备数量</td><td>接口返回值：成功或者执行结果错误码</td></tr>
<tr><td>sle_mesh_set_netkey_periodic_update</td><td>MA周期更新全网密钥</td><td>update_time：更新网络秘钥周期（分钟）<br>generate_policy：密钥生成策略<br>sle_mesh_generate_netkeyupdate_cbk：网络秘钥回调函数</td><td>接口返回值：成功或者执行结果错误码</td></tr>
<tr><td>sle_mesh_update_netkey</td><td>更新网络秘钥</td><td>key：网络秘钥<br>key_len：网络秘钥长度（定长，16Byte）</td><td>接口返回值：成功或者执行结果错误码</td></tr>
<tr><td>sle_mesh_node_info_read</td><td>获取网内节点信息</td><td>index：读取节点下标，第一次调用必须传0，后续每次调用前增加前次读取节点数<br>packet：[out]单个数据包</td><td>接口返回值：成功或者执行结果错误码</td></tr>
<tr><td>sle_mesh_get_node_num</td><td>获取网内设备总数</td><td>无</td><td>网内所有节点数量</td></tr>
<tr><td>sle_mesh_set_role_switch_time</td><td>MA设置节点身份切换超时时间</td><td>time：超时时间（[1,60]）单位：分钟</td><td>接口返回值：成功或者执行结果错误码</td></tr>
</tbody>
</table>

### 2.4 场景管理

<table>
<colgroup><col style="width:31.3%"><col style="width:12.6%"><col style="width:33.9%"><col style="width:22.2%"></colgroup>
<tbody>
<tr><td>接口名称</td><td>描述</td><td>参数说明</td><td>返回信息说明</td></tr>
<tr><td>sle_mesh_scene_callback_register</td><td>注册场景管理回调</td><td>sle_mesh_scene_register_callback：场景注册结果回调<br>sle_mesh_scene_delete_callback：场景删除回调<br>sle_mesh_scene_trigger_callback：场景触发回调<br>sle_mesh_scene_respond_callback：场景响应回调</td><td>接口返回值：成功或者执行结果错误码</td></tr>
<tr><td>sle_mesh_scene_trigger_register</td><td>注册场景触发</td><td>scene_info：场景信息<br>trigger_mode：场景触发模式<br>trigger_threshold：场景触发阈值<br>reserved：保留字段</td><td>接口返回值：成功或者执行结果错误码</td></tr>
<tr><td>sle_mesh_scene_respond_register</td><td>注册场景响应</td><td>scene_info：场景信息<br>expected：场景响应预值</td><td>接口返回值：成功或者执行结果错误码</td></tr>
<tr><td>sle_mesh_scene_trigger_active</td><td>场景激活</td><td>scene_id：场景ID<br>scene_trigger_time：从当前时刻开始<br>scene_trigger_time：时间以后触发场景,单位毫秒</td><td>接口返回值：成功或者执行结果错误码</td></tr>
<tr><td>sle_mesh_scene_add_default_trigger</td><td>增加缺省场景触发</td><td>scene_trigger：场景触发信息</td><td>接口返回值：成功或者执行结果错误码</td></tr>
<tr><td>sle_mesh_scene_add_default_respond</td><td>增加缺省场景响应</td><td>scene_resp：场景响应信息</td><td>接口返回值：成功或者执行结果错误码</td></tr>
<tr><td>sle_mesh_scene_delete</td><td>场景删除</td><td>scene_info：场景信息</td><td>接口返回值：成功或者执行结果错误码</td></tr>
<tr><td>sle_mesh_scene_query_trigger</td><td>查询场景触发表</td><td>trigger_table：场景触发表<br>table_size：[in/out]场景触发表大小，查询完成后返回实际大小</td><td>接口返回值：成功或者执行结果错误码</td></tr>
<tr><td>sle_mesh_scene_query_respond</td><td>查询场景响应表</td><td>resp_table：场景响应表<br>table_size：[in/out]场景响应表大小，查询完成后返回实际大小</td><td>接口返回值：成功或者执行结果错误码</td></tr>
<tr><td>sle_mesh_scene_init</td><td>场景初始化</td><td>scene_id：[out]场景ID</td><td>接口返回值：成功或者执行结果错误码</td></tr>
<tr><td>sle_mesh_scene_deinit</td><td>场景去初始化</td><td>scene_id：场景ID</td><td>接口返回值：成功或者执行结果错误码</td></tr>
</tbody>
</table>

### 2.5 服务管理

<table>
<colgroup><col style="width:31.3%"><col style="width:12.6%"><col style="width:33.9%"><col style="width:22.2%"></colgroup>
<tbody>
<tr><td>接口名称</td><td>描述</td><td>参数说明</td><td>返回信息说明</td></tr>
<tr><td>sle_mesh_register_service_instance</td><td>注册服务实例</td><td>uuid：服务标识ID<br>description：服务实例描述<br>ckb_fun：服务实例回调函数<br>ctrl_type：服务控制类型<br>property_num：服务属性总数<br>property_list：服务属性列表</td><td>接口返回值：成功或者执行结果错误码</td></tr>
<tr><td>sle_mesh_create_subscribe_group</td><td>创建服务订阅组</td><td>group_name：订阅组名称<br>cfg_mesh_id：配置订阅的节点网络地址</td><td>接口返回值：成功或者执行结果错误码</td></tr>
<tr><td>sle_mesh_release_subscribe_group</td><td>释放服务订阅组</td><td>group_id：订阅组ID<br>cfg_mesh_id：配置订阅的节点网络地址</td><td>接口返回值：成功或者执行结果错误码</td></tr>
<tr><td>sle_mesh_add_subscribe_member</td><td>订阅组添加成员</td><td>group_id：订阅组ID<br>subscribe：订阅信息<br>cfg_mesh_id：配置订阅的节点网络地址</td><td>接口返回值：成功或者执行结果错误码</td></tr>
<tr><td>sle_mesh_del_subscribe_member</td><td>订阅组删除成员</td><td>group_id：订阅组ID<br>subscribe：订阅信息<br>cfg_mesh_id：配置订阅的节点网络地址</td><td>接口返回值：成功或者执行结果错误码</td></tr>
<tr><td>sle_mesh_service_property_write</td><td>服务实例属性变更</td><td>instance：服务实例ID<br>service：服务实例标识<br>property：待写入的服务属性值</td><td>接口返回值：成功或者执行结果错误码</td></tr>
<tr><td>sle_mesh_property_change_unicast</td><td>服务实例属性值变更单播消息</td><td>mesh_id：目的设备网络地址<br>instance：服务实例ID<br>service：服务实例标识<br>property：待变更的服务属性</td><td>接口返回值：成功或者执行结果错误码</td></tr>
<tr><td>sle_mesh_property_change_multicast</td><td>服务实例属性值变更组播消息</td><td>group_id：订阅组ID<br>property：待变更的服务属性</td><td>接口返回值：成功或者执行结果错误码</td></tr>
<tr><td>sle_mesh_publish_config_unicast</td><td>配置单播服务发布，订阅关系</td><td>sub：服务订阅信息<br>pub：服务发布信息</td><td>接口返回值：成功或者执行结果错误码</td></tr>
<tr><td>sle_mesh_publish_config_multicast</td><td>配置组播服务发布，订阅关系</td><td>group_id：订阅组ID<br>publish：服务发布信息</td><td>接口返回值：成功或者执行结果错误码</td></tr>
<tr><td>sle_mesh_sdk_service_query</td><td>查询服务信息</td><td>mesh_id：查询目标设备网络地址</td><td>接口返回值：成功或者执行结果错误码</td></tr>
<tr><td>sle_mesh_sdk_service_callback_register</td><td>注册服务订阅组相关回调</td><td>cbk：服务订阅相关回调</td><td>接口返回值：成功或者执行结果错误码</td></tr>
</tbody>
</table>

### 2.6 OTA管理

<table>
<colgroup><col style="width:31.3%"><col style="width:12.6%"><col style="width:33.9%"><col style="width:22.2%"></colgroup>
<tbody>
<tr><td>接口名称</td><td>描述</td><td>参数说明</td><td>返回信息说明</td></tr>
<tr><td>sle_mesh_ota_register_callback</td><td>注册升级管理回调函数</td><td>sle_mesh_ota_state_callback：升级状态变化回调<br>sle_mesh_ota_firmware_callback：固件信息查询结果上报回调<br>sle_mesh_ota_request：目标节点开始升级请求回调</td><td>接口返回值：成功或者执行结果错误码</td></tr>
<tr><td>sle_mesh_ota_get_all_firmware_info</td><td>查询全网节点固件信息</td><td>无</td><td>接口返回值：成功或者执行结果错误码</td></tr>
<tr><td>sle_mesh_ota_add_dev</td><td>添加待升级节点</td><td>device_num：设备数目<br>device_list：设备列表</td><td>接口返回值：成功或者执行结果错误码</td></tr>
<tr><td>sle_mesh_ota_del_dev</td><td>删除待升级设备</td><td>device_num：待删除升级设备数<br>device_list：待删除升级网络地址列表</td><td>接口返回值：成功或者执行结果错误码</td></tr>
<tr><td>sle_mesh_ota_init_image_info</td><td>初始化升级固件信息</td><td>img_path：升级固件位置<br>img_size：升级固件大小<br>version：升级版本号</td><td>接口返回值：成功或者执行结果错误码</td></tr>
<tr><td>sle_mesh_ota_start</td><td>启动升级</td><td>无</td><td>接口返回值：成功或者执行结果错误码</td></tr>
<tr><td>sle_mesh_ota_stop</td><td>中止升级</td><td>无</td><td>接口返回值：成功或者执行结果错误码</td></tr>
<tr><td>sle_mesh_ota_query_status</td><td>查询当前节点升级升级状态</td><td>ota_state：升级状态信息</td><td>接口返回值：成功或者执行结果错误码</td></tr>
<tr><td>sle_mesh_ota_request_config</td><td>决策是否允许升级</td><td>is_allow：允许或者不允许<br>reason：不允许原因值</td><td>无</td></tr>
<tr><td>sle_mesh_ma_prepare_ota</td><td>管理节点进行升级准备</td><td>img_path：升级固件位置<br>img_size：升级固件大小<br>version：升级版本号</td><td>接口返回值：成功或者执行结果错误码</td></tr>
</tbody>
</table>

### 2.7 路由管理

<table>
<colgroup><col style="width:31.3%"><col style="width:12.6%"><col style="width:33.9%"><col style="width:22.2%"></colgroup>
<tbody>
<tr><td>接口名称</td><td>描述</td><td>参数说明</td><td>返回信息说明</td></tr>
<tr><td>sle_mesh_static_route_init</td><td>初始化星闪静态路由</td><td>无</td><td>接口返回值：成功或者执行结果错误码</td></tr>
<tr><td>sle_mesh_static_route_deinit</td><td>去初始化星闪静态路由</td><td>无</td><td>接口返回值：成功或者执行结果错误码</td></tr>
<tr><td>sle_mesh_static_route_add</td><td>添加静态路由表项</td><td>mesh_id：mesh设备网络地址<br>next_hop：下一跳设备网络地址</td><td>接口返回值：成功或者执行结果错误码</td></tr>
<tr><td>sle_mesh_static_route_remove</td><td>删除单个静态路由表项</td><td>mesh_id：mesh设备网络地址</td><td>接口返回值：成功或者执行结果错误码</td></tr>
<tr><td>sle_mesh_static_route_remove_all</td><td>删除所有静态路由表项</td><td>无</td><td>接口返回值：成功或者执行结果错误码</td></tr>
<tr><td>sle_mesh_static_route_modify</td><td>修改静态路由表项</td><td>mesh_id：mesh设备网络地址<br>next_hop：下一跳设备网络地址</td><td>接口返回值：成功或者执行结果错误码</td></tr>
<tr><td>sle_mesh_static_route_update_state</td><td>刷新节点静态路由表</td><td>mesh_id：mesh设备网络地址<br>state_route_state：路由状态</td><td>接口返回值：成功或者执行结果错误码</td></tr>
<tr><td>sle_mesh_static_route_get_count</td><td>获取静态路由表表项数量</td><td>无</td><td>静态路由表表项数量</td></tr>
<tr><td>sle_mesh_static_route_find</td><td>查找目的地址是mesh_id的静态路由表项</td><td>mesh_id：[in]mesh设备网络地址<br>state_route_state：[out]路由状态</td><td>接口返回值：成功或者执行结果错误码</td></tr>
<tr><td>sle_mesh_route_set_net_max_hop</td><td>设置动态路由网络最大跳数</td><td>net_max_hop：网络最大跳数值</td><td>接口返回值：成功或者执行结果错误码</td></tr>
<tr><td>sle_mesh_set_num_net_layers</td><td>设置网络最大层数</td><td>net_max_hop：最大层数</td><td>接口返回值：成功或者执行结果错误码</td></tr>
<tr><td>sle_mesh_route_get_net_max_hop</td><td>获取动态路由网络最大跳数</td><td>无</td><td>动态路由网络最大跳数</td></tr>
<tr><td>sle_mesh_get_num_net_layers</td><td>获取网络最大层数</td><td>无</td><td>网络最大层数</td></tr>
<tr><td>sle_mesh_set_route_inact_threshold</td><td>设置动态路由老化时间，单位threshold_val * 5秒， threshold_val范围是[1,15]</td><td>threshold_val 老化时间值，threshold_val范围是[1,15]</td><td>接口返回值：成功或者执行结果</td></tr>
<tr><td>sle_mesh_get_route_inact_threshold</td><td>获取动态路由老化时间</td><td>[OUT]threshold_val 老化时间值，threshold_val范围是[1,15]</td><td>接口返回值：成功或者执行结果错误码</td></tr>
</tbody>
</table>

### 2.8 传输管理

<table>
<colgroup><col style="width:31.3%"><col style="width:12.6%"><col style="width:33.9%"><col style="width:22.2%"></colgroup>
<tbody>
<tr><td>接口名称</td><td>描述</td><td>参数说明</td><td>返回信息说明</td></tr>
<tr><td>sle_mesh_transport_reg_cbk</td><td>注册数据接收函数</td><td>port：端口号<br>sle_mesh_transport_recv_cbk：数据接收回调函数</td><td>接口返回值：成功或者执行结果错误码</td></tr>
<tr><td>sle_mesh_transport_send</td><td>普通数据发送</td><td>trans_protocol：数据传输协议<br>src_port：数据源端口<br>dest_port：数据传输目的端口<br>dest_mesh_id：数据发送目标设备网络地址<br>data_len：数据长度<br>ttl_val：数据发送路由跳数<br>data：待发送数据</td><td>接口返回值：成功或者执行结果错误码</td></tr>
<tr><td>sle_mesh_transport_create_credible_channel</td><td>创建可靠数据通道</td><td>trans_ctrl：控制参数<br>src_port：数据源端口<br>dest_port：数据传输目的端口<br>dest_mesh_id：数据发送目标设备网络地址<br>data_len：数据长度<br>ttl_val：数据发送路由跳数<br>data：待发送数据</td><td>接口返回值：成功或者执行结果错误码</td></tr>
<tr><td>sle_mesh_transport_send_credible_data</td><td>可靠数据发送</td><td>trans_ctrl：控制参数<br>src_port：数据源端口<br>dest_port：数据传输目的端口<br>dest_mesh_id：数据发送目标设备网络地址<br>data_len：数据长度<br>ttl_val：数据发送路由跳数<br>data：待发送数据</td><td>接口返回值：成功或者执行结果错误码</td></tr>
<tr><td>sle_mesh_transport_destroy_credible_channel</td><td>销毁可靠数据通道</td><td>trans_ctrl：控制参数<br>src_port：数据源端口<br>dest_port：数据传输目的端口<br>dest_mesh_id：数据发送目标设备网络地址<br>data_len：数据长度<br>ttl_val：数据发送路由跳数<br>data：待发送数据</td><td>接口返回值：成功或者执行结果错误码</td></tr>
</tbody>
</table>
