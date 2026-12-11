# SLE Mesh Network

SLE Mesh Network 模块提供 SLE Mesh 网络的节点管理接口，覆盖网络回调注册、网内设备数量与节点信息查询、设备发现上报的使能与查询、离网原因查询、角色切换超时设置与节点删除。

**模块公共头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_sdk_network.h"
```

## 接口清单

| 接口名称 | 功能简述 |
| -------- | -------- |
| [sle_mesh_network_register_callback](#sle_mesh_network_register_callback) | 注册网络管理回调函数 |
| [sle_mesh_get_node_num](#sle_mesh_get_node_num) | 获取网内设备总数 |
| [sle_mesh_get_all_node_info](#sle_mesh_get_all_node_info) | 获取全网节点信息 |
| [sle_mesh_enable_discovery_report](#sle_mesh_enable_discovery_report) | 使能设备发现结果上报 |
| [sle_mesh_disable_discovery_report](#sle_mesh_disable_discovery_report) | 禁用设备发现结果上报 |
| [sle_mesh_get_discovery_result](#sle_mesh_get_discovery_result) | 查询设备发现结果 |
| [sle_mesh_get_offline_reason](#sle_mesh_get_offline_reason) | 获取设备离网原因 |
| [sle_mesh_set_role_switch_time](#sle_mesh_set_role_switch_time) | 设置节点角色切换超时时间 |
| [sle_mesh_delete_all_node](#sle_mesh_delete_all_node) | 删除全网所有节点 |
| [sle_mesh_delete_node](#sle_mesh_delete_node) | 删除指定节点 |
| [sle_mesh_get_network_layers](#sle_mesh_get_network_layers) | 获取网络最大层数 |

## Functions

### sle_mesh_network_register_callback <a id="sle_mesh_network_register_callback"></a>

```c
errcode_t sle_mesh_network_register_callback(sle_mesh_network_callback_t *func)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_sdk_network.h"
```

**功能说明**

- 注册网络管理回调函数，覆盖设备发现上报、节点信息查询与设备入网结果三类回调。

**前置条件**

- 管理、转发节点同步请求；回调运行于 SLE Mesh 线程，不能阻塞或长时间等待。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| func | [sle_mesh_network_callback_t](#struct_sle_mesh_network_callback_t) * | 回调函数 | 不为NULL |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码，参考 errcode_sle_mesh_t（当前实现位于预编译库，无法获取源码） |

### sle_mesh_get_node_num <a id="sle_mesh_get_node_num"></a>

```c
errcode_t sle_mesh_get_node_num(uint16_t *node_count)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_sdk_network.h"
```

**功能说明**

- 获取网内设备总数。

**前置条件**

- 管理节点同步执行。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| node_count | uint16_t * | 设备总数出参指针 | 不为NULL |

**出参**

| 名称 | 数据类型 | 输出说明 |
| ---- | ---- | ---- |
| node_count | uint16_t * | 网内设备总数 |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码，参考 errcode_sle_mesh_t（当前实现位于预编译库，无法获取源码） |

### sle_mesh_get_all_node_info <a id="sle_mesh_get_all_node_info"></a>

```c
errcode_t sle_mesh_get_all_node_info(void)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_sdk_network.h"
```

**功能说明**

- 获取全网节点信息。

**前置条件**

- 管理节点异步执行，结果通过注册的 query_cbk 回调分批次多次循环上报。

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码，参考 errcode_sle_mesh_t（当前实现位于预编译库，无法获取源码） |

### sle_mesh_enable_discovery_report <a id="sle_mesh_enable_discovery_report"></a>

```c
errcode_t sle_mesh_enable_discovery_report(uint16_t net_id)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_sdk_network.h"
```

**功能说明**

- 使能设备发现结果上报。

**前置条件**

- 管理、转发节点异步请求，结果通过注册的 disc_cbk 回调上报。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| net_id | uint16_t | 设备发现的网络ID | - |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码，参考 errcode_sle_mesh_t（当前实现位于预编译库，无法获取源码） |

### sle_mesh_disable_discovery_report <a id="sle_mesh_disable_discovery_report"></a>

```c
errcode_t sle_mesh_disable_discovery_report(uint16_t net_id)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_sdk_network.h"
```

**功能说明**

- 禁用设备发现结果上报。

**前置条件**

- 管理、转发节点异步请求。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| net_id | uint16_t | 设备发现的网络ID | - |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码，参考 errcode_sle_mesh_t（当前实现位于预编译库，无法获取源码） |

### sle_mesh_get_discovery_result <a id="sle_mesh_get_discovery_result"></a>

```c
errcode_t sle_mesh_get_discovery_result(uint16_t *device_number, sle_mesh_discovery_result_t *result)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_sdk_network.h"
```

**功能说明**

- 查询设备发现结果。

**前置条件**

- 管理、转发节点同步请求。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| device_number | uint16_t * | 输入时为结果列表容量，输出时为设备数量 | 不为NULL |
| result | [sle_mesh_discovery_result_t](#struct_sle_mesh_discovery_result_t) * | 设备信息列表出参指针 | 不为NULL |

**出参**

| 名称 | 数据类型 | 输出说明 |
| ---- | ---- | ---- |
| device_number | uint16_t * | 设备发现结果的设备数量 |
| result | sle_mesh_discovery_result_t * | 设备发现结果列表 |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码，参考 errcode_sle_mesh_t（当前实现位于预编译库，无法获取源码） |

### sle_mesh_get_offline_reason <a id="sle_mesh_get_offline_reason"></a>

```c
errcode_t sle_mesh_get_offline_reason(uint16_t mesh_id, uint8_t *reason)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_sdk_network.h"
```

**功能说明**

- 获取设备离网原因。

**前置条件**

- 管理节点异步执行。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| mesh_id | uint16_t | 目标设备网络地址 | - |
| reason | uint8_t * | 目标设备离网原因出参指针 | 不为NULL |

**出参**

| 名称 | 数据类型 | 输出说明 |
| ---- | ---- | ---- |
| reason | uint8_t * | 目标设备离网原因 |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码，参考 errcode_sle_mesh_t（当前实现位于预编译库，无法获取源码） |

### sle_mesh_set_role_switch_time <a id="sle_mesh_set_role_switch_time"></a>

```c
errcode_t sle_mesh_set_role_switch_time(uint8_t time)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_sdk_network.h"
```

**功能说明**

- 设置节点角色切换超时时间。

**前置条件**

- 管理节点同步执行。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| time | uint8_t | 节点角色切换超时时间，单位：分钟 | 1 ~ 60 |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码，参考 errcode_sle_mesh_t（当前实现位于预编译库，无法获取源码） |

### sle_mesh_delete_all_node <a id="sle_mesh_delete_all_node"></a>

```c
errcode_t sle_mesh_delete_all_node(void)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_sdk_network.h"
```

**功能说明**

- 删除全网所有节点，网络内所有 Mesh 节点将离网。

**前置条件**

- 在管理节点（MA）上执行；请谨慎执行。

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码，参考 errcode_sle_mesh_t（当前实现位于预编译库，无法获取源码） |

### sle_mesh_delete_node <a id="sle_mesh_delete_node"></a>

```c
errcode_t sle_mesh_delete_node(uint8_t addr[SLE_ADDR_LEN], uint8_t addr_len)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_sdk_network.h"
```

**功能说明**

- 删除指定节点，指定节点将离网。

**前置条件**

- 在管理节点（MA）上执行；请谨慎执行。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| addr | uint8_t[SLE_ADDR_LEN] | 待删除节点的MAC地址 | - |
| addr_len | uint8_t | MAC地址长度 | - |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码，参考 errcode_sle_mesh_t（当前实现位于预编译库，无法获取源码） |

### sle_mesh_get_network_layers <a id="sle_mesh_get_network_layers"></a>

```c
errcode_t sle_mesh_get_network_layers(uint8_t *max_layer)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_sdk_network.h"
```

**功能说明**

- 获取网络最大层数。

**前置条件**

- 管理节点同步执行。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| max_layer | uint8_t * | 网络最大层数出参指针 | 不为NULL |

**出参**

| 名称 | 数据类型 | 输出说明 |
| ---- | ---- | ---- |
| max_layer | uint8_t * | 网络最大层数 |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码，参考 errcode_sle_mesh_t（当前实现位于预编译库，无法获取源码） |

## Enumerations

### sle_mesh_node_state_t <a id="enum_sle_mesh_node_state_t"></a>

```c
typedef enum {
    SLE_MESH_NODE_STATE_INIT,
    SLE_MESH_NODE_STATE_UNCONNECTED,
    SLE_MESH_NODE_STATE_CONNECTING,
    SLE_MESH_NODE_STATE_CONNECTED,
    SLE_MESH_NODE_STATE_ONLINE,
    SLE_MESH_NODE_STATE_OFFLINE,
    SLE_MESH_NODE_STATE_DISCONNECTING,
    SLE_MESH_NODE_STATE_DISCONNECTED,
    SLE_MESH_NODE_STATE_BUTT,
} sle_mesh_node_state_t;
```

| 枚举成员 | 取值 | 描述 |
| ------- | ---- | ---- |
| SLE_MESH_NODE_STATE_INIT | 0 | 初始态 |
| SLE_MESH_NODE_STATE_UNCONNECTED | 1 | 未连接态 |
| SLE_MESH_NODE_STATE_CONNECTING | 2 | 正在连接 |
| SLE_MESH_NODE_STATE_CONNECTED | 3 | 已连接 |
| SLE_MESH_NODE_STATE_ONLINE | 4 | 已在网激活 |
| SLE_MESH_NODE_STATE_OFFLINE | 5 | 离线状态 |
| SLE_MESH_NODE_STATE_DISCONNECTING | 6 | 连接正在断开状态 |
| SLE_MESH_NODE_STATE_DISCONNECTED | 7 | 连接断开 |
| SLE_MESH_NODE_STATE_BUTT | 8 | 结点状态边界 |

### sle_mesh_address_assign_t <a id="enum_sle_mesh_address_assign_t"></a>

```c
typedef enum {
    SLE_MESH_ADDRESS_ASSIGN_DYNC = 1,
    SLE_MESH_ADDRESS_ASSIGN_STATIC = 2,
    SLE_MESH_ADDRESS_ASSIGN_TREE = 4,
} sle_mesh_address_assign_t;
```

| 枚举成员 | 取值 | 描述 |
| ------- | ---- | ---- |
| SLE_MESH_ADDRESS_ASSIGN_DYNC | 1 | 动态地址分配 |
| SLE_MESH_ADDRESS_ASSIGN_STATIC | 2 | 静态地址分配 |
| SLE_MESH_ADDRESS_ASSIGN_TREE | 4 | 树形地址分配 |

### sle_mesh_access_reason_t <a id="enum_sle_mesh_access_reason_t"></a>

```c
typedef enum {
    SLE_MESH_ENROLL_SUCCESS = 0,
    SLE_MESH_ENROLL_NO_RESOURCE = 1,
    SLE_MESH_ENROLL_ENROLLING = 2,
    SLE_MESH_ENROLL_ALREADY_ONLINE = 3,
    SLE_MESH_ENROLL_INTERNAL_ERROR = 4,
    SLE_MESH_ENROLL_MESH_ID_CONFLICT = 5,
    SLE_MESH_ENROLL_MESH_UNAUTH = 6,
    SLE_MESH_ENROLL_MESH_TIMEOUT = 7,
    SLE_MESH_ENROLL_OFFLINE = 8,
    SLE_MESH_ENROLL_SAME_ADDR_DENIED = 9,
    SLE_MESH_ENROLL_CREATE_LINK_TIMEOUT = 0xA,
    SLE_MESH_ENROLL_SECURITY_AUTH_TIMEOUT = 0xB,
    SLE_MESH_ENROLL_CREATE_LINK_FAIL = 0xC,
} sle_mesh_access_reason_t;
```

| 枚举成员 | 取值 | 描述 |
| ------- | ---- | ---- |
| SLE_MESH_ENROLL_SUCCESS | 0 | 入网成功 |
| SLE_MESH_ENROLL_NO_RESOURCE | 1 | 网络地址资源不足 |
| SLE_MESH_ENROLL_ENROLLING | 2 | 正在入网 |
| SLE_MESH_ENROLL_ALREADY_ONLINE | 3 | 设备已在网 |
| SLE_MESH_ENROLL_INTERNAL_ERROR | 4 | 内部错误 |
| SLE_MESH_ENROLL_MESH_ID_CONFLICT | 5 | 网络地址冲突 |
| SLE_MESH_ENROLL_MESH_UNAUTH | 6 | 设备未鉴权 |
| SLE_MESH_ENROLL_MESH_TIMEOUT | 7 | 入网处理超时 |
| SLE_MESH_ENROLL_OFFLINE | 8 | 设备离网 |
| SLE_MESH_ENROLL_SAME_ADDR_DENIED | 9 | 结点入网过程发现相同mac地址结点禁止入网 |
| SLE_MESH_ENROLL_CREATE_LINK_TIMEOUT | 0xA | 结点入网过程中连接超时 |
| SLE_MESH_ENROLL_SECURITY_AUTH_TIMEOUT | 0xB | 结点入网过程中安全校验超时 |
| SLE_MESH_ENROLL_CREATE_LINK_FAIL | 0xC | 结点入网过程中建连失败 |

## Structures

### sle_mesh_discovery_result_t <a id="struct_sle_mesh_discovery_result_t"></a>

```c
typedef struct {
    uint8_t addr[SLE_ADDR_LEN];
    uint8_t role;
    int8_t rssi;
} sle_mesh_discovery_result_t;
```

**成员说明**

| 成员名称 | 数据类型 | 描述 |
| ------- | ------- | ---- |
| addr | uint8_t[SLE_ADDR_LEN] | 设备MAC地址 |
| role | uint8_t | 设备角色 |
| rssi | int8_t | 设备RSSI |

### sle_mesh_node_info_t <a id="struct_sle_mesh_node_info_t"></a>

```c
typedef struct {
    uint16_t mesh_id;
    uint16_t net_id;
    uint8_t addr[SLE_ADDR_LEN];
    sle_uuid_t uuid;
    uint8_t role;
    uint8_t state;
    uint8_t connect_cap;
    uint32_t node_cap;
    uint8_t name[SLE_MESH_DEVICE_NAME_LEN];
    uint8_t address_assign;
    uint8_t neighbor_count;
    uint16_t *neighbor_list;
    uint8_t group_count;
    uint16_t *group_list;
} sle_mesh_node_info_t;
```

**成员说明**

| 成员名称 | 数据类型 | 描述 |
| ------- | ------- | ---- |
| mesh_id | uint16_t | 节点网络地址 |
| net_id | uint16_t | 节点所在网络ID |
| addr | uint8_t[SLE_ADDR_LEN] | 节点MAC地址 |
| uuid | sle_uuid_t | 节点UUID |
| role | uint8_t | 节点角色 |
| state | uint8_t | SLE mesh节点状态，参考 sle_mesh_node_state_t |
| connect_cap | uint8_t | SLE mesh节点连接能力位图，参考 sle_mesh_connect_capability_t |
| node_cap | uint32_t | 网络节点能力 |
| name | uint8_t[SLE_MESH_DEVICE_NAME_LEN] | 节点名称 |
| address_assign | uint8_t | 地址分配方式，参考 sle_mesh_address_assign_t |
| neighbor_count | uint8_t | 邻居节点数量 |
| neighbor_list | uint16_t * | 邻居节点地址列表 |
| group_count | uint8_t | 组播组数量 |
| group_list | uint16_t * | 组播组列表 |

### sle_mesh_network_callback_t <a id="struct_sle_mesh_network_callback_t"></a>

```c
typedef struct {
    sle_mesh_discovery_callback disc_cbk;
    sle_mesh_query_node_callback query_cbk;
    sle_mesh_access_callback access_cbk;
} sle_mesh_network_callback_t;
```

**成员说明**

| 成员名称 | 数据类型 | 描述 |
| ------- | ------- | ---- |
| disc_cbk | sle_mesh_discovery_callback | 设备发现结果上报回调；回调运行于 SLE Mesh 线程，不能阻塞或长时间等待，指针由 SLE Mesh 申请并释放 |
| query_cbk | sle_mesh_query_node_callback | 网内设备信息查询结果上报回调；数据分批次、多次循环上报 |
| access_cbk | sle_mesh_access_callback | 设备入网结果回调 |
