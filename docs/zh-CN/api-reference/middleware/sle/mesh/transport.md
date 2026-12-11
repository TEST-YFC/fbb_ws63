# SLE Mesh Transport

SLE Mesh Transport 模块提供 SLE Mesh 网络的数据传输通道管理接口，覆盖数据传输回调注册、普通数据发送、可靠通道的创建与销毁、可靠数据发送。

**模块公共头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_transport.h"
```

## 接口清单

| 接口名称 | 功能简述 |
| -------- | -------- |
| [sle_mesh_transport_register_callback](#sle_mesh_transport_register_callback) | 注册数据传输回调函数 |
| [sle_mesh_transport_send](#sle_mesh_transport_send) | 通过数据传输发送数据 |
| [sle_mesh_transport_send_credible_data](#sle_mesh_transport_send_credible_data) | 通过可靠通道发送数据 |
| [sle_mesh_transport_create_credible_channel](#sle_mesh_transport_create_credible_channel) | 创建可靠数据传输通道 |
| [sle_mesh_transport_destroy_credible_channel](#sle_mesh_transport_destroy_credible_channel) | 销毁可靠数据传输通道 |

## Functions

### sle_mesh_transport_register_callback <a id="sle_mesh_transport_register_callback"></a>

```c
errcode_t sle_mesh_transport_register_callback(uint16_t port, sle_mesh_transport_callback_t *cbk)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_transport.h"
```

**功能说明**

- 注册数据传输回调函数，收到对应端口的数据后通过回调上报。

**前置条件**

- 回调运行于 SLE Mesh 线程，不能阻塞或长时间等待；回调中的数据指针由 SLE Mesh 申请并释放，回调内不应释放。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| port | uint16_t | 数据传输端口 | - |
| cbk | sle_mesh_transport_callback_t * | 数据传输回调函数 | 不为NULL |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码，参考 errcode_sle_mesh_t（当前实现位于预编译库，无法获取源码） |

### sle_mesh_transport_send <a id="sle_mesh_transport_send"></a>

```c
errcode_t sle_mesh_transport_send(sle_mesh_transport_par_t *par)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_transport.h"
```

**功能说明**

- 通过数据传输通道发送数据。

**前置条件**

- 任意节点同步执行。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| par | [sle_mesh_transport_par_t](#struct_sle_mesh_transport_par_t) * | 数据传输参数 | 不为NULL |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码，参考 errcode_sle_mesh_t（当前实现位于预编译库，无法获取源码） |

### sle_mesh_transport_send_credible_data <a id="sle_mesh_transport_send_credible_data"></a>

```c
errcode_t sle_mesh_transport_send_credible_data(sle_mesh_transport_credible_t *param)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_transport.h"
```

**功能说明**

- 通过可靠通道发送数据。

**前置条件**

- 任意节点同步执行；可靠通道已通过[sle_mesh_transport_create_credible_channel](#sle_mesh_transport_create_credible_channel)创建。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| param | [sle_mesh_transport_credible_t](#struct_sle_mesh_transport_credible_t) * | 可靠数据传输参数 | 不为NULL |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码，参考 errcode_sle_mesh_t（当前实现位于预编译库，无法获取源码） |

### sle_mesh_transport_create_credible_channel <a id="sle_mesh_transport_create_credible_channel"></a>

```c
errcode_t sle_mesh_transport_create_credible_channel(sle_mesh_transport_credible_t *param)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_transport.h"
```

**功能说明**

- 创建可靠数据传输通道。

**前置条件**

- 任意节点同步执行。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| param | [sle_mesh_transport_credible_t](#struct_sle_mesh_transport_credible_t) * | 可靠数据传输参数 | 不为NULL |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码，参考 errcode_sle_mesh_t（当前实现位于预编译库，无法获取源码） |

### sle_mesh_transport_destroy_credible_channel <a id="sle_mesh_transport_destroy_credible_channel"></a>

```c
errcode_t sle_mesh_transport_destroy_credible_channel(sle_mesh_transport_credible_t *param)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_transport.h"
```

**功能说明**

- 销毁可靠数据传输通道。

**前置条件**

- 任意节点同步执行；通道已通过[sle_mesh_transport_create_credible_channel](#sle_mesh_transport_create_credible_channel)创建。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| param | [sle_mesh_transport_credible_t](#struct_sle_mesh_transport_credible_t) * | 可靠数据传输参数 | 不为NULL |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码，参考 errcode_sle_mesh_t（当前实现位于预编译库，无法获取源码） |

## Enumerations

### sle_mesh_transport_protocol_t <a id="enum_sle_mesh_transport_protocol_t"></a>

```c
typedef enum {
    SLE_MESH_CLTP_TRANSPORT_PROTOCOL,
    SLE_MESH_LWCTP_TRANSPORT_PROTOCOL,
    SLE_MESH_TRANSPORT_PROTOCOL_BUTT,
} sle_mesh_transport_protocol_t;
```

| 枚举成员 | 取值 | 描述 |
| ------- | ---- | ---- |
| SLE_MESH_CLTP_TRANSPORT_PROTOCOL | 0 | 使用cltp协议进行传输 |
| SLE_MESH_LWCTP_TRANSPORT_PROTOCOL | 1 | 使用lwcltp协议进行传输 |
| SLE_MESH_TRANSPORT_PROTOCOL_BUTT | 2 | 协议类型边界值 |

### sle_mesh_transport_control_parameters_t <a id="enum_sle_mesh_transport_control_parameters_t"></a>

```c
typedef enum {
    SLE_MESH_TRANSPORT_SEND_MSG = 0,
    SLE_MESH_TRANSPORT_START_SEND = 1,
    SLE_MESH_TRANSPORT_START_SEND_RSP = 3,
    SLE_MESH_TRANSPORT_END_SEND = 4,
    SLE_MESH_TRANSPORT_END_SEND_RSP = 8,
    SLE_MESH_TRANSPORT_RESET_LINK = 16,
} sle_mesh_transport_control_parameters_t;
```

| 枚举成员 | 取值 | 描述 |
| ------- | ---- | ---- |
| SLE_MESH_TRANSPORT_SEND_MSG | 0 | 发送消息 |
| SLE_MESH_TRANSPORT_START_SEND | 1 | 开始传输 |
| SLE_MESH_TRANSPORT_START_SEND_RSP | 3 | 启动响应 |
| SLE_MESH_TRANSPORT_END_SEND | 4 | 结束传输 |
| SLE_MESH_TRANSPORT_END_SEND_RSP | 8 | 结束响应 |
| SLE_MESH_TRANSPORT_RESET_LINK | 16 | 重置链接 |

## Structures

### sle_mesh_transport_par_t <a id="struct_sle_mesh_transport_par_t"></a>

```c
typedef struct {
    sle_mesh_transport_protocol_t  trans_protocol;
    uint16_t                       src_port;
    uint16_t                       dest_port;
    uint16_t                       dest_mesh_id;
    uint16_t                       data_len;
    uint8_t                        ttl_val;
    uint8_t                        data[0];
} sle_mesh_transport_par_t;
```

**成员说明**

| 成员名称 | 数据类型 | 描述 |
| ------- | ------- | ---- |
| trans_protocol | sle_mesh_transport_protocol_t | 数据传输协议 |
| src_port | uint16_t | 数据传输源端口，用户自定义port端口范围：[1, 41216)；mesh 内部使用端口范围：[41216,65535] |
| dest_port | uint16_t | 数据传输目的端口，用户自定义port端口范围：[1, 41216)；mesh 内部使用端口范围：[41216,65535] |
| dest_mesh_id | uint16_t | 数据发送目的路由地址 |
| data_len | uint16_t | 发送数据长度 |
| ttl_val | uint8_t | 数据发送路由跳数 |
| data | uint8_t[0] | 发送数据 |

### sle_mesh_transport_credible_t <a id="struct_sle_mesh_transport_credible_t"></a>

```c
typedef struct {
    sle_mesh_transport_control_parameters_t  trans_ctrl;
    uint16_t                                 src_port;
    uint16_t                                 dest_port;
    uint16_t                                 dest_mesh_id;
    uint16_t                                 data_len;
    uint8_t                                  ttl_val;
    uint8_t                                  data[0];
} sle_mesh_transport_credible_t;
```

**成员说明**

| 成员名称 | 数据类型 | 描述 |
| ------- | ------- | ---- |
| trans_ctrl | sle_mesh_transport_control_parameters_t | 控制参数 |
| src_port | uint16_t | 数据传输源端口 |
| dest_port | uint16_t | 数据传输目的端口 |
| dest_mesh_id | uint16_t | 数据发送目的路由地址 |
| data_len | uint16_t | 发送数据长度 |
| ttl_val | uint8_t | 数据发送路由跳数 |
| data | uint8_t[0] | 发送数据 |

### sle_mesh_transport_callback_t <a id="struct_sle_mesh_transport_callback_t"></a>

```c
typedef struct {
    sle_mesh_transport_recv_callback  recv_cbk;
} sle_mesh_transport_callback_t;
```

**成员说明**

| 成员名称 | 数据类型 | 描述 |
| ------- | ------- | ---- |
| recv_cbk | sle_mesh_transport_recv_callback | 数据接收回调函数；回调运行于 SLE Mesh 线程，不能阻塞或长时间等待，回调中的数据指针由 SLE Mesh 申请并释放 |
