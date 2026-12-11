# SLE Mesh Equip

SLE Mesh Equip 模块提供 SLE Mesh 网络的设备管理接口，覆盖网络启动与退出、网络参数设置与查询、网络策略与节点能力管理、入网白名单与 MAC 地址过滤器管理、设备邀请入网与回调注册。

**模块公共头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_sdk_equip.h"
```

## 接口清单

| 接口名称 | 功能简述 |
| -------- | -------- |
| [sle_mesh_set_policy](#sle_mesh_set_policy) | 设置网络策略 |
| [sle_mesh_get_capability](#sle_mesh_get_capability) | 获取网络节点能力 |
| [sle_mesh_equip_register_callback](#sle_mesh_equip_register_callback) | 注册mesh设备管理回调函数 |
| [sle_mesh_add_white_list](#sle_mesh_add_white_list) | 添加入网设备白名单 |
| [sle_mesh_del_white_list](#sle_mesh_del_white_list) | 删除入网设备白名单 |
| [sle_mesh_query_white_list](#sle_mesh_query_white_list) | 查询入网设备白名单 |
| [sle_mesh_reset_white_list](#sle_mesh_reset_white_list) | 重置入网设备白名单 |
| [sle_mesh_add_filter_list](#sle_mesh_add_filter_list) | 添加设备MAC地址过滤器 |
| [sle_mesh_del_filter_list](#sle_mesh_del_filter_list) | 删除设备MAC地址过滤器 |
| [sle_mesh_query_filter_list](#sle_mesh_query_filter_list) | 查询过滤器设备MAC地址列表 |
| [sle_mesh_reset_filter_list](#sle_mesh_reset_filter_list) | 重置设备MAC地址过滤器 |
| [sle_mesh_set_filter_work_mode](#sle_mesh_set_filter_work_mode) | 设置MAC地址过滤器工作模式 |
| [sle_mesh_invite_join](#sle_mesh_invite_join) | 邀请新设备入网 |
| [sle_mesh_start](#sle_mesh_start) | 启动星闪mesh网络 |
| [sle_mesh_get_net_param](#sle_mesh_get_net_param) | 获取星闪mesh网络参数 |
| [sle_mesh_exit](#sle_mesh_exit) | 退出星闪mesh网络 |

## Functions

### sle_mesh_set_policy <a id="sle_mesh_set_policy"></a>

```c
errcode_t sle_mesh_set_policy(sle_mesh_policy_t *policy)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_sdk_equip.h"
```

**功能说明**

- 设置节点网络策略。

**前置条件**

- 任意节点同步执行。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| policy | [sle_mesh_policy_t](#struct_sle_mesh_policy_t) * | 节点网络策略 | 不为NULL |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码，参考 errcode_sle_mesh_t（当前实现位于预编译库，无法获取源码） |

### sle_mesh_get_capability <a id="sle_mesh_get_capability"></a>

```c
errcode_t sle_mesh_get_capability(sle_mesh_capability_t *node_cap)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_sdk_equip.h"
```

**功能说明**

- 获取网络节点能力。

**前置条件**

- 任意节点同步执行。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| node_cap | [sle_mesh_capability_t](#struct_sle_mesh_capability_t) * | 网络节点能力出参指针 | 不为NULL |

**出参**

| 名称 | 数据类型 | 输出说明 |
| ---- | ---- | ---- |
| node_cap | sle_mesh_capability_t * | 网络节点能力 |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码，参考 errcode_sle_mesh_t（当前实现位于预编译库，无法获取源码） |

### sle_mesh_equip_register_callback <a id="sle_mesh_equip_register_callback"></a>

```c
errcode_t sle_mesh_equip_register_callback(sle_mesh_equip_callback_t *func)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_sdk_equip.h"
```

**功能说明**

- 注册mesh设备管理回调函数，覆盖网络启动结果与 Flash 启动结果两类回调。

**前置条件**

- 任意节点同步执行；回调运行于 SLE Mesh 线程，不能阻塞或长时间等待。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| func | [sle_mesh_equip_callback_t](#struct_sle_mesh_equip_callback_t) * | 回调函数 | 不为NULL |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码，参考 errcode_sle_mesh_t（当前实现位于预编译库，无法获取源码） |

### sle_mesh_add_white_list <a id="sle_mesh_add_white_list"></a>

```c
errcode_t sle_mesh_add_white_list(uint16_t device_num, sle_addr_t *device_list)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_sdk_equip.h"
```

**功能说明**

- 添加入网设备白名单。

**前置条件**

- 任意节点同步执行。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| device_num | uint16_t | 入网白名单设备数 | - |
| device_list | sle_addr_t * | 入网白名单设备地址列表 | 不为NULL |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码，参考 errcode_sle_mesh_t（当前实现位于预编译库，无法获取源码） |

### sle_mesh_del_white_list <a id="sle_mesh_del_white_list"></a>

```c
errcode_t sle_mesh_del_white_list(uint16_t device_num, sle_addr_t *device_list)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_sdk_equip.h"
```

**功能说明**

- 删除入网设备白名单。

**前置条件**

- 任意节点同步执行。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| device_num | uint16_t | 待删除入网白名单设备数 | - |
| device_list | sle_addr_t * | 待删除入网白名单设备地址列表 | 不为NULL |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码，参考 errcode_sle_mesh_t（当前实现位于预编译库，无法获取源码） |

### sle_mesh_query_white_list <a id="sle_mesh_query_white_list"></a>

```c
errcode_t sle_mesh_query_white_list(uint16_t *device_num, sle_addr_t *device_list)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_sdk_equip.h"
```

**功能说明**

- 查询入网设备白名单。

**前置条件**

- 任意节点同步执行。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| device_num | uint16_t * | 入网白名单设备数查询结果出参指针 | 不为NULL |
| device_list | sle_addr_t * | 入网白名单设备地址列表查询结果出参指针 | 不为NULL |

**出参**

| 名称 | 数据类型 | 输出说明 |
| ---- | ---- | ---- |
| device_num | uint16_t * | 入网白名单设备数 |
| device_list | sle_addr_t * | 入网白名单设备地址列表 |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码，参考 errcode_sle_mesh_t（当前实现位于预编译库，无法获取源码） |

### sle_mesh_reset_white_list <a id="sle_mesh_reset_white_list"></a>

```c
errcode_t sle_mesh_reset_white_list(uint16_t device_num, sle_addr_t *device_list)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_sdk_equip.h"
```

**功能说明**

- 重置入网设备白名单。

**前置条件**

- 任意节点同步执行。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| device_num | uint16_t | 入网白名单设备数 | - |
| device_list | sle_addr_t * | 入网白名单设备地址列表 | 不为NULL |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码，参考 errcode_sle_mesh_t（当前实现位于预编译库，无法获取源码） |

### sle_mesh_add_filter_list <a id="sle_mesh_add_filter_list"></a>

```c
errcode_t sle_mesh_add_filter_list(uint16_t device_num, sle_addr_t *device_list)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_sdk_equip.h"
```

**功能说明**

- 添加设备MAC地址过滤器。

**前置条件**

- 任意节点同步执行。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| device_num | uint16_t | 待添加设备数 | - |
| device_list | sle_addr_t * | 待添加设备MAC地址列表 | 不为NULL |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码，参考 errcode_sle_mesh_t（当前实现位于预编译库，无法获取源码） |

### sle_mesh_del_filter_list <a id="sle_mesh_del_filter_list"></a>

```c
errcode_t sle_mesh_del_filter_list(uint16_t device_num, sle_addr_t *device_list)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_sdk_equip.h"
```

**功能说明**

- 删除设备MAC地址过滤器。

**前置条件**

- 任意节点同步执行。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| device_num | uint16_t | 待删除设备数 | - |
| device_list | sle_addr_t * | 待删除设备MAC地址列表 | 不为NULL |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码，参考 errcode_sle_mesh_t（当前实现位于预编译库，无法获取源码） |

### sle_mesh_query_filter_list <a id="sle_mesh_query_filter_list"></a>

```c
errcode_t sle_mesh_query_filter_list(uint16_t *device_num, sle_addr_t *device_list)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_sdk_equip.h"
```

**功能说明**

- 查询过滤器设备MAC地址列表。

**前置条件**

- 任意节点同步执行。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| device_num | uint16_t * | 设备数出参指针 | 不为NULL |
| device_list | sle_addr_t * | 设备MAC地址列表出参指针 | 不为NULL |

**出参**

| 名称 | 数据类型 | 输出说明 |
| ---- | ---- | ---- |
| device_num | uint16_t * | 过滤器设备数 |
| device_list | sle_addr_t * | 过滤器设备MAC地址列表 |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码，参考 errcode_sle_mesh_t（当前实现位于预编译库，无法获取源码） |

### sle_mesh_reset_filter_list <a id="sle_mesh_reset_filter_list"></a>

```c
errcode_t sle_mesh_reset_filter_list(uint16_t device_num, sle_addr_t *device_list)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_sdk_equip.h"
```

**功能说明**

- 重置设备MAC地址过滤器。

**前置条件**

- 管理节点同步执行。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| device_num | uint16_t | 待重置设备数 | - |
| device_list | sle_addr_t * | 待重置设备MAC地址列表 | 不为NULL |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码，参考 errcode_sle_mesh_t（当前实现位于预编译库，无法获取源码） |

### sle_mesh_set_filter_work_mode <a id="sle_mesh_set_filter_work_mode"></a>

```c
errcode_t sle_mesh_set_filter_work_mode(uint8_t mode)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_sdk_equip.h"
```

**功能说明**

- 设置MAC地址过滤器工作模式。

**前置条件**

- 管理节点同步执行。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| mode | uint8_t | 地址过滤器工作模式 | [sle_mesh_filter_work_mode_t](#enum_sle_mesh_filter_work_mode_t) 全体成员 |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码，参考 errcode_sle_mesh_t（当前实现位于预编译库，无法获取源码） |

### sle_mesh_invite_join <a id="sle_mesh_invite_join"></a>

```c
errcode_t sle_mesh_invite_join(uint16_t device_num, sle_addr_t *device_list)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_sdk_equip.h"
```

**功能说明**

- 邀请新设备入网。

**前置条件**

- 管理节点同步执行。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| device_num | uint16_t | 待邀请设备数 | - |
| device_list | sle_addr_t * | 待邀请设备MAC地址列表 | 不为NULL |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码，参考 errcode_sle_mesh_t（当前实现位于预编译库，无法获取源码） |

### sle_mesh_start <a id="sle_mesh_start"></a>

```c
errcode_t sle_mesh_start(sle_mesh_net_param_t *net_param)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_sdk_equip.h"
```

**功能说明**

- 启动星闪mesh网络。

**前置条件**

- 任意节点同步执行；启动结果通过注册的 action_cbk 回调上报。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| net_param | [sle_mesh_net_param_t](#struct_sle_mesh_net_param_t) * | 星闪mesh网络参数 | 不为NULL |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码，参考 errcode_sle_mesh_t（当前实现位于预编译库，无法获取源码） |

### sle_mesh_get_net_param <a id="sle_mesh_get_net_param"></a>

```c
errcode_t sle_mesh_get_net_param(sle_mesh_net_param_t *net_param)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_sdk_equip.h"
```

**功能说明**

- 获取星闪mesh网络参数。

**前置条件**

- 任意节点同步执行。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| net_param | [sle_mesh_net_param_t](#struct_sle_mesh_net_param_t) * | 星闪mesh网络参数出参指针 | 不为NULL |

**出参**

| 名称 | 数据类型 | 输出说明 |
| ---- | ---- | ---- |
| net_param | sle_mesh_net_param_t * | 星闪mesh网络参数 |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码，参考 errcode_sle_mesh_t（当前实现位于预编译库，无法获取源码） |

### sle_mesh_exit <a id="sle_mesh_exit"></a>

```c
errcode_t sle_mesh_exit(void)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_sdk_equip.h"
```

**功能说明**

- 退出星闪mesh网络。

**前置条件**

- 任意节点同步执行。

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码，参考 errcode_sle_mesh_t（当前实现位于预编译库，无法获取源码） |

## Enumerations

### sle_mesh_role_type_t <a id="enum_sle_mesh_role_type_t"></a>

```c
typedef enum {
    SLE_MESH_ROLE_TYPE_MT = 0,
    SLE_MESH_ROLE_TYPE_MF = 1,
    SLE_MESH_ROLE_TYPE_MA = 2,
    SLE_MESH_ROLE_TYPE_INVALID = 3,
} sle_mesh_role_type_t;
```

| 枚举成员 | 取值 | 描述 |
| ------- | ---- | ---- |
| SLE_MESH_ROLE_TYPE_MT | 0 | mesh网络角色：终端类设备 |
| SLE_MESH_ROLE_TYPE_MF | 1 | mesh网络角色：中继转发类设备 |
| SLE_MESH_ROLE_TYPE_MA | 2 | mesh网络角色：管理类设备 |
| SLE_MESH_ROLE_TYPE_INVALID | 3 | mesh网络角色：非法角色 |

### sle_mesh_net_access_policy_t <a id="enum_sle_mesh_net_access_policy_t"></a>

```c
typedef enum {
    SLE_MESH_NET_SELF_ACCESS_POLICY = 0x1,
    SLE_MESH_NET_REQUEST_ACCESS_POLICY = 0x02,
    SLE_MESH_NET_CENTRALIZED_CONTROL_ACCESS_POLICY = 0x03,
    SLE_MESH_NET_ACCESS_POLICY_BUTT,
} sle_mesh_net_access_policy_t;
```

| 枚举成员 | 取值 | 描述 |
| ------- | ---- | ---- |
| SLE_MESH_NET_SELF_ACCESS_POLICY | 0x1 | 节点自主入网方式 |
| SLE_MESH_NET_REQUEST_ACCESS_POLICY | 0x02 | 节点请求入网方式 |
| SLE_MESH_NET_CENTRALIZED_CONTROL_ACCESS_POLICY | 0x03 | 节点集中控制入网方式 |
| SLE_MESH_NET_ACCESS_POLICY_BUTT | 0x04 | 策略边界值 |

### sle_mesh_net_topo_type_t <a id="enum_sle_mesh_net_topo_type_t"></a>

```c
typedef enum {
    SLE_MESH_NET_STAR_TOPOLOGY_TYPE = 0x1,
    SLE_MESH_NET_TREE_TOPOLOGY_TYPE = 0x02,
    SLE_MESH_NET_NET_TOPOLOGY_TYPE = 0x03,
    SLE_MESH_NET_TOPOLOGY_TYPE_BUTT,
} sle_mesh_net_topo_type_t;
```

| 枚举成员 | 取值 | 描述 |
| ------- | ---- | ---- |
| SLE_MESH_NET_STAR_TOPOLOGY_TYPE | 0x1 | 星形拓扑网络类型 |
| SLE_MESH_NET_TREE_TOPOLOGY_TYPE | 0x02 | 树形拓扑网络类型 |
| SLE_MESH_NET_NET_TOPOLOGY_TYPE | 0x03 | 网状拓扑网络类型 |
| SLE_MESH_NET_TOPOLOGY_TYPE_BUTT | 0x04 | 拓扑类型边界值 |

### sle_mesh_access_lock_t <a id="enum_sle_mesh_access_lock_t"></a>

```c
typedef enum {
    SLE_MESH_NETWORK_ACCESS_POINT_UNLOCK = 0,
    SLE_MESH_NETWORK_ACCESS_POINT_LOCK = 1,
} sle_mesh_access_lock_t;
```

| 枚举成员 | 取值 | 描述 |
| ------- | ---- | ---- |
| SLE_MESH_NETWORK_ACCESS_POINT_UNLOCK | 0 | 入网节点未锁定 |
| SLE_MESH_NETWORK_ACCESS_POINT_LOCK | 1 | 入网节点锁定 |

### sle_mesh_access_ctrl_type_t <a id="enum_sle_mesh_access_ctrl_type_t"></a>

```c
typedef enum {
    SLE_MESH_ACCESS_CTRL_MA_AUTO = 0,
    SLE_MESH_ACCESS_CTRL_REMOTE = 1,
    SLE_MESH_ACCESS_CTRL_CUSTOM = 2,
} sle_mesh_access_ctrl_type_t;
```

| 枚举成员 | 取值 | 描述 |
| ------- | ---- | ---- |
| SLE_MESH_ACCESS_CTRL_MA_AUTO | 0 | 管理节点控制自动入网 |
| SLE_MESH_ACCESS_CTRL_REMOTE | 1 | 远程鉴权控制入网 |
| SLE_MESH_ACCESS_CTRL_CUSTOM | 2 | 定制入网控制策略 |

### sle_mesh_startup_result_t <a id="enum_sle_mesh_startup_result_t"></a>

```c
typedef enum {
    SLE_MESH_START_SUCCESS = 0,
    SLE_MESH_START_FAILED = 1,
} sle_mesh_startup_result_t;
```

| 枚举成员 | 取值 | 描述 |
| ------- | ---- | ---- |
| SLE_MESH_START_SUCCESS | 0 | mesh启动成功 |
| SLE_MESH_START_FAILED | 1 | mesh启动失败 |

### sle_mesh_filter_work_mode_t <a id="enum_sle_mesh_filter_work_mode_t"></a>

```c
typedef enum {
    SLE_MESH_FILTER_MODE_BYPASS = 0,
    SLE_MESH_FILTER_MODE_WHITELIST = 1,
    SLE_MESH_FILTER_MODE_BLACKLIST = 2,
} sle_mesh_filter_work_mode_t;
```

| 枚举成员 | 取值 | 描述 |
| ------- | ---- | ---- |
| SLE_MESH_FILTER_MODE_BYPASS | 0 | 旁路模式，不进行地址过滤 |
| SLE_MESH_FILTER_MODE_WHITELIST | 1 | 白名单模式 |
| SLE_MESH_FILTER_MODE_BLACKLIST | 2 | 黑名单模式 |

## Structures

### sle_mesh_net_param_t <a id="struct_sle_mesh_net_param_t"></a>

```c
typedef struct {
    uint16_t net_id;
    uint8_t role;
    char name[SLE_MESH_DEVICE_NAME_LEN];
    uint8_t net_max_hop;
    uint8_t net_access_policy;
    uint8_t net_topo_type;
    uint8_t net_auth_algo;
    uint8_t net_complete_algo;
    uint8_t net_con_mode;
} sle_mesh_net_param_t;
```

**成员说明**

| 成员名称 | 数据类型 | 描述 |
| ------- | ------- | ---- |
| net_id | uint16_t | mesh网络ID，取值0-65535 |
| role | uint8_t | mesh网络角色，参考 sle_mesh_role_type_t |
| name | char[SLE_MESH_DEVICE_NAME_LEN] | 网络设备名称 |
| net_max_hop | uint8_t | 网络最大层数 |
| net_access_policy | uint8_t | 未入网节点接入网络策略，参考 sle_mesh_net_access_policy_t |
| net_topo_type | uint8_t | 网络组网拓扑结构，参考 sle_mesh_net_topo_type_t |
| net_auth_algo | uint8_t | 网络认证解密算法，参考 sle_mesh_auth_algo_t |
| net_complete_algo | uint8_t | 网络数据包完成性保护算法，参考 sle_mesh_complete_algo_t |
| net_con_mode | uint8_t | 网络内节点连接方式，参考 sle_mesh_con_mode_t |

### sle_mesh_policy_t <a id="struct_sle_mesh_policy_t"></a>

```c
typedef struct {
    uint8_t access_ctrl;
    uint8_t access_lock;
} sle_mesh_policy_t;
```

**成员说明**

| 成员名称 | 数据类型 | 描述 |
| ------- | ------- | ---- |
| access_ctrl | uint8_t | 入网控制策略，参考 sle_mesh_access_ctrl_type_t |
| access_lock | uint8_t | 入网点锁定（MF/MT），参考 sle_mesh_access_lock_t |

### sle_mesh_capability_t <a id="struct_sle_mesh_capability_t"></a>

```c
typedef struct {
    uint8_t access_ctrl;
    uint32_t node_capability;
    uint16_t route_capability;
    uint8_t addr_type;
} sle_mesh_capability_t;
```

**成员说明**

| 成员名称 | 数据类型 | 描述 |
| ------- | ------- | ---- |
| access_ctrl | uint8_t | 入网控制策略，参考 sle_mesh_access_ctrl_type_t |
| node_capability | uint32_t | 网络节点能力 |
| route_capability | uint16_t | 网络路由能力，参考 sle_mesh_route_capability_t |
| addr_type | uint8_t | 网络地址类型，参考 sle_mesh_network_addr_type_t |

### sle_mesh_equip_callback_t <a id="struct_sle_mesh_equip_callback_t"></a>

```c
typedef struct {
    sle_mesh_action_callback action_cbk;
    sle_nv_cache_ready_callback nv_cbk;
} sle_mesh_equip_callback_t;
```

**成员说明**

| 成员名称 | 数据类型 | 描述 |
| ------- | ------- | ---- |
| action_cbk | sle_mesh_action_callback | mesh网络启动结果回调；回调运行于 SLE Mesh 线程，不能阻塞或长时间等待 |
| nv_cbk | sle_nv_cache_ready_callback | Flash启动结果回调；回调运行于 SLE Mesh 线程，不能阻塞或长时间等待 |
