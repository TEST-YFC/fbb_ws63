# SLE Mesh Route

SLE Mesh Route 模块提供 SLE Mesh 网络的路由管理接口，覆盖静态路由的初始化与表项增删改查、路由状态更新、动态路由最大跳数与老化门限设置。

**模块公共头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_sdk_route.h"
```

## 接口清单

| 接口名称 | 功能简述 |
| -------- | -------- |
| [sle_mesh_static_route_init](#sle_mesh_static_route_init) | 初始化星闪Mesh静态路由 |
| [sle_mesh_static_route_deinit](#sle_mesh_static_route_deinit) | 去初始化星闪Mesh静态路由 |
| [sle_mesh_add_static_route](#sle_mesh_add_static_route) | 添加静态路由表项 |
| [sle_mesh_del_all_static_route](#sle_mesh_del_all_static_route) | 删除所有静态路由表项 |
| [sle_mesh_del_static_route](#sle_mesh_del_static_route) | 删除单个静态路由表项 |
| [sle_mesh_modify_static_route](#sle_mesh_modify_static_route) | 修改静态路由表项 |
| [sle_mesh_query_static_route](#sle_mesh_query_static_route) | 查询节点静态路由表 |
| [sle_mesh_get_static_route_count](#sle_mesh_get_static_route_count) | 获取路由表数量 |
| [sle_mesh_static_route_update_state](#sle_mesh_static_route_update_state) | 更新静态路由状态 |
| [sle_mesh_set_dync_route_max_hop](#sle_mesh_set_dync_route_max_hop) | 设置动态路由最大跳数 |
| [sle_mesh_get_dync_route_max_hop](#sle_mesh_get_dync_route_max_hop) | 获取动态路由最大跳数 |
| [sle_mesh_set_route_inact_threshold](#sle_mesh_set_route_inact_threshold) | 设置动态路由老化门限时间 |
| [sle_mesh_get_route_inact_threshold](#sle_mesh_get_route_inact_threshold) | 获取动态路由老化门限时间 |

## Functions

### sle_mesh_static_route_init <a id="sle_mesh_static_route_init"></a>

```c
errcode_t sle_mesh_static_route_init(void)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_sdk_route.h"
```

**功能说明**

- 初始化星闪Mesh静态路由。

**前置条件**

- 管理、转发节点同步执行。

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码，参考 errcode_sle_mesh_t（当前实现位于预编译库，无法获取源码） |

### sle_mesh_static_route_deinit <a id="sle_mesh_static_route_deinit"></a>

```c
errcode_t sle_mesh_static_route_deinit(void)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_sdk_route.h"
```

**功能说明**

- 去初始化星闪Mesh静态路由。

**前置条件**

- 管理、转发节点同步执行。

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码，参考 errcode_sle_mesh_t（当前实现位于预编译库，无法获取源码） |

### sle_mesh_add_static_route <a id="sle_mesh_add_static_route"></a>

```c
errcode_t sle_mesh_add_static_route(uint16_t mesh_id, uint16_t next_hop)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_sdk_route.h"
```

**功能说明**

- 添加静态路由表项。

**前置条件**

- 管理、转发节点同步执行。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| mesh_id | uint16_t | 目的设备网络地址 | - |
| next_hop | uint16_t | 下一跳设备网络地址 | - |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码，参考 errcode_sle_mesh_t（当前实现位于预编译库，无法获取源码） |

### sle_mesh_del_all_static_route <a id="sle_mesh_del_all_static_route"></a>

```c
errcode_t sle_mesh_del_all_static_route(void)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_sdk_route.h"
```

**功能说明**

- 删除所有静态路由表项。

**前置条件**

- 管理、转发节点同步执行。

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码，参考 errcode_sle_mesh_t（当前实现位于预编译库，无法获取源码） |

### sle_mesh_del_static_route <a id="sle_mesh_del_static_route"></a>

```c
errcode_t sle_mesh_del_static_route(uint16_t mesh_id)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_sdk_route.h"
```

**功能说明**

- 删除单个静态路由表项。

**前置条件**

- 管理、转发节点同步执行。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| mesh_id | uint16_t | 目的设备网络地址 | - |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码，参考 errcode_sle_mesh_t（当前实现位于预编译库，无法获取源码） |

### sle_mesh_modify_static_route <a id="sle_mesh_modify_static_route"></a>

```c
errcode_t sle_mesh_modify_static_route(uint16_t mesh_id, uint16_t next_hop)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_sdk_route.h"
```

**功能说明**

- 修改静态路由表项。

**前置条件**

- 管理、转发节点同步执行。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| mesh_id | uint16_t | 目的设备网络地址 | - |
| next_hop | uint16_t | 下一跳设备网络地址 | - |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码，参考 errcode_sle_mesh_t（当前实现位于预编译库，无法获取源码） |

### sle_mesh_query_static_route <a id="sle_mesh_query_static_route"></a>

```c
errcode_t sle_mesh_query_static_route(uint16_t dest_addr, sle_mesh_route_table_t *route_table)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_sdk_route.h"
```

**功能说明**

- 查询节点静态路由表。

**前置条件**

- 管理、转发节点同步执行。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| dest_addr | uint16_t | 目的设备网络地址 | - |
| route_table | [sle_mesh_route_table_t](#struct_sle_mesh_route_table_t) * | 路由表查询结果出参指针 | 不为NULL |

**出参**

| 名称 | 数据类型 | 输出说明 |
| ---- | ---- | ---- |
| route_table | sle_mesh_route_table_t * | 路由表查询结果 |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码，参考 errcode_sle_mesh_t（当前实现位于预编译库，无法获取源码） |

### sle_mesh_get_static_route_count <a id="sle_mesh_get_static_route_count"></a>

```c
errcode_t sle_mesh_get_static_route_count(uint32_t *route_count)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_sdk_route.h"
```

**功能说明**

- 获取路由表数量。

**前置条件**

- 管理、转发节点同步执行。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| route_count | uint32_t * | 路由表数量查询结果出参指针 | 不为NULL |

**出参**

| 名称 | 数据类型 | 输出说明 |
| ---- | ---- | ---- |
| route_count | uint32_t * | 路由表数量 |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码，参考 errcode_sle_mesh_t（当前实现位于预编译库，无法获取源码） |

### sle_mesh_static_route_update_state <a id="sle_mesh_static_route_update_state"></a>

```c
errcode_t sle_mesh_static_route_update_state(uint16_t mesh_id, uint8_t new_state)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_sdk_route.h"
```

**功能说明**

- 更新静态路由状态。

**前置条件**

- 管理、转发节点同步执行。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| mesh_id | uint16_t | 静态路由表项目的地址 | - |
| new_state | uint8_t | 路由表项新状态 | [sle_mesh_route_state_t](#enum_sle_mesh_route_state_t) 全体成员 |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码，参考 errcode_sle_mesh_t（当前实现位于预编译库，无法获取源码） |

### sle_mesh_set_dync_route_max_hop <a id="sle_mesh_set_dync_route_max_hop"></a>

```c
errcode_t sle_mesh_set_dync_route_max_hop(uint8_t max_hop)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_sdk_route.h"
```

**功能说明**

- 设置动态路由最大跳数。

**前置条件**

- 管理、转发节点同步执行。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| max_hop | uint8_t | 动态路由最大跳数 | 1 ~ 15 |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码，参考 errcode_sle_mesh_t（当前实现位于预编译库，无法获取源码） |

### sle_mesh_get_dync_route_max_hop <a id="sle_mesh_get_dync_route_max_hop"></a>

```c
errcode_t sle_mesh_get_dync_route_max_hop(uint8_t *max_hop)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_sdk_route.h"
```

**功能说明**

- 获取动态路由最大跳数。

**前置条件**

- 管理、转发节点同步执行。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| max_hop | uint8_t * | 动态路由最大跳数查询结果出参指针 | 不为NULL |

**出参**

| 名称 | 数据类型 | 输出说明 |
| ---- | ---- | ---- |
| max_hop | uint8_t * | 动态路由最大跳数 |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码，参考 errcode_sle_mesh_t（当前实现位于预编译库，无法获取源码） |

### sle_mesh_set_route_inact_threshold <a id="sle_mesh_set_route_inact_threshold"></a>

```c
errcode_t sle_mesh_set_route_inact_threshold(uint8_t threshold_val)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_sdk_route.h"
```

**功能说明**

- 设置动态路由老化门限时间，实际时间为 threshold_val × 5 秒。

**前置条件**

- 所有节点单独执行。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| threshold_val | uint8_t | 动态路由老化门限值，单位：threshold_val × 5 秒 | 1 ~ 15 |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码，参考 errcode_sle_mesh_t（当前实现位于预编译库，无法获取源码） |

### sle_mesh_get_route_inact_threshold <a id="sle_mesh_get_route_inact_threshold"></a>

```c
errcode_t sle_mesh_get_route_inact_threshold(uint8_t *threshold_val)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_sdk_route.h"
```

**功能说明**

- 获取动态路由老化门限时间。

**前置条件**

- 所有节点单独执行。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| threshold_val | uint8_t * | 动态路由老化门限值查询结果出参指针 | 不为NULL |

**出参**

| 名称 | 数据类型 | 输出说明 |
| ---- | ---- | ---- |
| threshold_val | uint8_t * | 动态路由老化门限值，单位：threshold_val × 5 秒 |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码，参考 errcode_sle_mesh_t（当前实现位于预编译库，无法获取源码） |

## Enumerations

### sle_mesh_route_state_t <a id="enum_sle_mesh_route_state_t"></a>

```c
typedef enum {
    SLE_MESH_ROUTE_STATE_ACTIVE,
    SLE_MESH_ROUTE_STATE_INACT,
    SLE_MESH_ROUTE_STATE_LOSS,
    SLE_MESH_ROUTE_STATE_BUTT
} sle_mesh_route_state_t;
```

| 枚举成员 | 取值 | 描述 |
| ------- | ---- | ---- |
| SLE_MESH_ROUTE_STATE_ACTIVE | 0 | 路由激活状态 |
| SLE_MESH_ROUTE_STATE_INACT | 1 | 路由老化状态 |
| SLE_MESH_ROUTE_STATE_LOSS | 2 | 路由断开状态 |
| SLE_MESH_ROUTE_STATE_BUTT | 3 | 路由状态边界 |

## Structures

### sle_mesh_route_table_t <a id="struct_sle_mesh_route_table_t"></a>

```c
typedef struct {
    uint16_t dest_addr;
    uint16_t next_hop;
    uint8_t state;
    uint8_t reserve;
} sle_mesh_route_table_t;
```

**成员说明**

| 成员名称 | 数据类型 | 描述 |
| ------- | ------- | ---- |
| dest_addr | uint16_t | 路由目的地址 |
| next_hop | uint16_t | 路由下一跳地址 |
| state | uint8_t | 路由状态，参考 sle_mesh_route_state_t |
| reserve | uint8_t | 保留字段 |
