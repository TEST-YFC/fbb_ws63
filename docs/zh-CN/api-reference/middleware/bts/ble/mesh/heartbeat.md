# BLE Mesh Heartbeat

BLE Mesh Heartbeat 模块提供 BLE Mesh 心跳消息的管理接口，覆盖心跳回调注册、心跳发布参数的设置与获取、心跳发布地址查询与心跳启动。

**模块公共头文件**

```c
#include "include/middleware/services/bts/ble_mesh/ble_mesh_heartbeat.h"
```

## 接口清单

| 接口名称 | 功能简述 |
| -------- | -------- |
| [ble_mesh_heartbeat_callbacks](#ble_mesh_heartbeat_callbacks) | 注册心跳回调函数 |
| [ble_mesh_set_heartbeat_pub](#ble_mesh_set_heartbeat_pub) | 设置心跳参数 |
| [ble_mesh_get_heartbeat_pub](#ble_mesh_get_heartbeat_pub) | 获取心跳参数 |
| [ble_mesh_get_heartbeat_pub_addr](#ble_mesh_get_heartbeat_pub_addr) | 获取心跳地址 |
| [ble_mesh_start_heartbeat](#ble_mesh_start_heartbeat) | 心跳启动 |

## Functions

### ble_mesh_heartbeat_callbacks <a id="ble_mesh_heartbeat_callbacks"></a>

```c
errcode_t ble_mesh_heartbeat_callbacks(const ble_mesh_heartbeat_callbacks_t *func)
```

**声明头文件**

```c
#include "include/middleware/services/bts/ble_mesh/ble_mesh_heartbeat.h"
```

**功能说明**

- 注册心跳回调函数，心跳消息到达时通过回调通知应用。

**前置条件**

- 本接口须在通过[ble_mesh_heartbeat_callbacks](#ble_mesh_heartbeat_callbacks)成功注册之前、且重复注册会被拒绝时先行规划：已注册回调的情况下再次注册将返回参数错误。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| func | const ble_mesh_heartbeat_callbacks_t * | 心跳的回调函数接口定义 | 不为NULL；回调未被注册过 |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| ERRCODE_BLE_MESH_SUCCESS：0 | 执行成功 | 回调注册成功 |
| ERRCODE_BLE_MESH_PARAM_ERR：0x80006B02 | 参数错误 | func 为NULL，或回调已被注册 |

### ble_mesh_set_heartbeat_pub <a id="ble_mesh_set_heartbeat_pub"></a>

```c
errcode_t ble_mesh_set_heartbeat_pub(const ble_mesh_heartbeat_pub_t *pub)
```

**声明头文件**

```c
#include "include/middleware/services/bts/ble_mesh/ble_mesh_heartbeat.h"
```

**功能说明**

- 设置心跳发布参数，包括发布目的地址、发布数量、TTL、触发特性位图、网络索引与发布周期。

**前置条件**

- Mesh协议栈已通过 ble_mesh_enable 使能。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| pub | const [ble_mesh_heartbeat_pub_t](#struct_ble_mesh_heartbeat_pub_t) * | 心跳发布参数 | 不为NULL；dst 非虚拟地址；count 不大于0xFF 或等于0xFF；period 不大于最大周期值；ttl 不大于最大TTL 或等于默认TTL；net_idx 不大于0xFFF |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| ERRCODE_BLE_MESH_SUCCESS：0 | 执行成功 | 心跳发布参数设置成功 |
| ERRCODE_BLE_MESH_NOT_READY：0x80006B01 | 执行状态未就绪 | Mesh协议栈未使能 |
| ERRCODE_BLE_MESH_PARAM_ERR：0x80006B02 | 参数错误 | pub 为NULL，或 dst/count/period/net_idx 取值非法 |
| ERRCODE_BLE_MESH_TTL_NOT_INVALID：0x80006B0E | TTL不合法 | ttl 大于最大TTL 且不等于默认TTL |
| Other | 其他错误码，参考 errcode_ble_mesh_t | 协议栈底层设置失败 |

### ble_mesh_get_heartbeat_pub <a id="ble_mesh_get_heartbeat_pub"></a>

```c
errcode_t ble_mesh_get_heartbeat_pub(ble_mesh_heartbeat_pub_t *pub)
```

**声明头文件**

```c
#include "include/middleware/services/bts/ble_mesh/ble_mesh_heartbeat.h"
```

**功能说明**

- 获取当前心跳发布参数。

**前置条件**

- Mesh协议栈已通过 ble_mesh_enable 使能。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| pub | [ble_mesh_heartbeat_pub_t](#struct_ble_mesh_heartbeat_pub_t) * | 心跳发布参数出参指针 | 不为NULL |

**出参**

| 名称 | 数据类型 | 输出说明 |
| ---- | ---- | ---- |
| pub | ble_mesh_heartbeat_pub_t * | 当前心跳发布参数 |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| ERRCODE_BLE_MESH_SUCCESS：0 | 执行成功 | 查询成功 |
| ERRCODE_BLE_MESH_PARAM_ERR：0x80006B02 | 参数错误 | pub 为NULL |

### ble_mesh_get_heartbeat_pub_addr <a id="ble_mesh_get_heartbeat_pub_addr"></a>

```c
uint16_t ble_mesh_get_heartbeat_pub_addr(void)
```

**声明头文件**

```c
#include "include/middleware/services/bts/ble_mesh/ble_mesh_heartbeat.h"
```

**功能说明**

- 获取当前心跳发布的目的地址。

**前置条件**

- Mesh协议栈已通过 ble_mesh_enable 使能。

**返回值**

- 返回类型：uint16_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| - | 当前心跳发布目的地址 | - |

### ble_mesh_start_heartbeat <a id="ble_mesh_start_heartbeat"></a>

```c
errcode_t ble_mesh_start_heartbeat(void)
```

**声明头文件**

```c
#include "include/middleware/services/bts/ble_mesh/ble_mesh_heartbeat.h"
```

**功能说明**

- 启动心跳消息发布。

**前置条件**

- Mesh协议栈已通过 ble_mesh_enable 使能。

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| ERRCODE_BLE_MESH_SUCCESS：0 | 执行成功 | 心跳启动成功 |
| ERRCODE_BLE_MESH_NOT_READY：0x80006B01 | 执行状态未就绪 | Mesh协议栈未使能 |
| Other | 其他错误码，参考 errcode_ble_mesh_t | 启动失败 |

## Structures

### ble_mesh_heartbeat_sub_t <a id="struct_ble_mesh_heartbeat_sub_t"></a>

```c
typedef struct ble_mesh_heartbeat_sub {
    uint32_t period;
    uint32_t remaining;
    uint16_t src;
    uint16_t dst;
    uint16_t count;
    uint8_t min_hops;
    uint8_t max_hops;
} ble_mesh_heartbeat_sub_t;
```

**成员说明**

| 成员名称 | 数据类型 | 描述 |
| ------- | ------- | ---- |
| period | uint32_t | 订阅周期（秒） |
| remaining | uint32_t | 剩余订阅时间（秒） |
| src | uint16_t | 接收心跳消息的源地址 |
| dst | uint16_t | 接收心跳消息的目的地址 |
| count | uint16_t | 接收到的心跳消息数量 |
| min_hops | uint8_t | 接收到的消息中的最小跳数 |
| max_hops | uint8_t | 接收到的消息中的最大跳数 |

### ble_mesh_heartbeat_pub_t <a id="struct_ble_mesh_heartbeat_pub_t"></a>

```c
typedef struct ble_mesh_heartbeat_pub {
    uint16_t dst;
    uint16_t count;
    uint8_t ttl;
    uint16_t feature;
    uint16_t net_idx;
    uint32_t period;
} ble_mesh_heartbeat_pub_t;
```

**成员说明**

| 成员名称 | 数据类型 | 描述 |
| ------- | ------- | ---- |
| dst | uint16_t | 心跳消息发布的目的地址 |
| count | uint16_t | 心跳发布消息数量：0x00 不进行心跳消息发布；0x01–0x11 待发布的心跳消息数为2(n-1)；0xff 周期性心跳消息无限期发布 |
| ttl | uint8_t | 心跳发布消息的TTL |
| feature | uint16_t | 触发心跳发布的特性位图 |
| net_idx | uint16_t | 心跳发布的网络索引 |
| period | uint32_t | 心跳发布周期，该值表示为2(n-1)秒 |

### ble_mesh_heartbeat_callbacks_t <a id="struct_ble_mesh_heartbeat_callbacks_t"></a>

```c
typedef struct ble_mesh_heartbeat_callbacks {
    ble_mesh_heartbeat_cb_t heartbeat_recv_cb;
} ble_mesh_heartbeat_callbacks_t;
```

**成员说明**

| 成员名称 | 数据类型 | 描述 |
| ------- | ------- | ---- |
| heartbeat_recv_cb | ble_mesh_heartbeat_cb_t | 心跳消息接收回调函数 |
