# BLE Mesh Message

BLE Mesh Message 模块提供 BLE Mesh 消息的收发管理接口，覆盖 Mesh 消息发送、beacon 报文发送、配网广播发送、远程配网消息上报、消息缓存队列管理与消息回调注册。

**模块公共头文件**

```c
#include "include/middleware/services/bts/ble_mesh/ble_mesh_message.h"
```

## 接口清单

| 接口名称 | 功能简述 |
| -------- | -------- |
| [ble_mesh_msg_send](#ble_mesh_msg_send) | 发送mesh消息 |
| [ble_mesh_beacon_send](#ble_mesh_beacon_send) | 发送mesh beacon报文 |
| [ble_mesh_prov_adv_send](#ble_mesh_prov_adv_send) | 发送配网消息 |
| [ble_mesh_rmt_prov_pdu_report](#ble_mesh_rmt_prov_pdu_report) | 远程配网服务节点上报未入网节点的配网消息 |
| [ble_mesh_clear_msg_buff](#ble_mesh_clear_msg_buff) | 清除待发送的消息缓存队列 |
| [ble_mesh_get_msg_buff_count](#ble_mesh_get_msg_buff_count) | 获取待发送的消息缓存个数 |
| [ble_mesh_msg_register_callbacks](#ble_mesh_msg_register_callbacks) | 注册消息模块回调函数 |
| [ble_mesh_set_extend_segment_adv](#ble_mesh_set_extend_segment_adv) | 设置是否使能广播分片扩展能力 |

## Functions

### ble_mesh_msg_send <a id="ble_mesh_msg_send"></a>

```c
errcode_t ble_mesh_msg_send(const ble_mesh_msg_header_t *ctx, const uint8_t *data, uint16_t len)
```

**声明头文件**

```c
#include "include/middleware/services/bts/ble_mesh/ble_mesh_message.h"
```

**功能说明**

- 按消息上下文发送 Mesh 消息。

**前置条件**

- Mesh协议栈已通过 ble_mesh_enable 使能。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| ctx | const [ble_mesh_msg_header_t](#struct_ble_mesh_msg_header_t) * | mesh消息上下文结构 | 不为NULL |
| data | const uint8_t * | 用户数据 | 不为NULL |
| len | uint16_t | 用户数据长度 | 大于0 |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| ERRCODE_BLE_MESH_SUCCESS：0 | 执行成功 | 消息发送成功 |
| ERRCODE_BLE_MESH_NOT_READY：0x80006B01 | 执行状态未就绪 | Mesh协议栈未使能 |
| ERRCODE_BLE_MESH_PARAM_ERR：0x80006B02 | 参数错误 | data 为NULL或 len 为0 |
| Other | 其他错误码，参考 errcode_ble_mesh_t | 发送失败 |

### ble_mesh_beacon_send <a id="ble_mesh_beacon_send"></a>

```c
errcode_t ble_mesh_beacon_send(uint8_t trans_count, uint8_t interval, const uint8_t *data, uint8_t len)
```

**声明头文件**

```c
#include "include/middleware/services/bts/ble_mesh/ble_mesh_message.h"
```

**功能说明**

- 发送 mesh beacon 报文。

**前置条件**

- Mesh协议栈已通过 ble_mesh_enable 使能。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| trans_count | uint8_t | 发送次数 | - |
| interval | uint8_t | 发送间隔 | - |
| data | const uint8_t * | beacon 报文数据 | 不为NULL |
| len | uint8_t | beacon 报文长度 | 大于0 |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| ERRCODE_BLE_MESH_SUCCESS：0 | 执行成功 | beacon 报文发送成功 |
| ERRCODE_BLE_MESH_NOT_READY：0x80006B01 | 执行状态未就绪 | Mesh协议栈未使能 |
| ERRCODE_BLE_MESH_PARAM_ERR：0x80006B02 | 参数错误 | data 为NULL或 len 为0 |
| Other | 其他错误码，参考 errcode_ble_mesh_t | 发送失败 |

### ble_mesh_prov_adv_send <a id="ble_mesh_prov_adv_send"></a>

```c
errcode_t ble_mesh_prov_adv_send(const uint8_t *data, uint16_t len)
```

**声明头文件**

```c
#include "include/middleware/services/bts/ble_mesh/ble_mesh_message.h"
```

**功能说明**

- 发送配网类型的广播消息。

**前置条件**

- Mesh协议栈已通过 ble_mesh_enable 使能。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| data | const uint8_t * | 配网广播数据 | 不为NULL |
| len | uint16_t | 配网广播数据长度 | 大于0 |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| ERRCODE_BLE_MESH_SUCCESS：0 | 执行成功 | 配网消息发送成功 |
| ERRCODE_BLE_MESH_NOT_READY：0x80006B01 | 执行状态未就绪 | Mesh协议栈未使能 |
| ERRCODE_BLE_MESH_PARAM_ERR：0x80006B02 | 参数错误 | data 为NULL或 len 为0 |
| Other | 其他错误码，参考 errcode_ble_mesh_t | 发送失败 |

### ble_mesh_rmt_prov_pdu_report <a id="ble_mesh_rmt_prov_pdu_report"></a>

```c
errcode_t ble_mesh_rmt_prov_pdu_report(bool send_rel, const uint8_t *data, uint16_t len)
```

**声明头文件**

```c
#include "include/middleware/services/bts/ble_mesh/ble_mesh_message.h"
```

**功能说明**

- 在远程配网服务节点，上报收到的未入网节点的配网消息。

**前置条件**

- 本机作为远程配网服务节点。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| send_rel | bool | 是否强制可靠发送（分片确认） | true：可靠发送；false：普通发送 |
| data | const uint8_t * | 配网消息数据 | 不为NULL |
| len | uint16_t | 配网消息数据长度 | 大于0 |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| ERRCODE_BLE_MESH_SUCCESS：0 | 执行成功 | 配网消息上报成功 |
| ERRCODE_BLE_MESH_PARAM_ERR：0x80006B02 | 参数错误 | data 为NULL或 len 为0 |
| Other | 其他错误码，参考 errcode_ble_mesh_t | 上报失败 |

### ble_mesh_clear_msg_buff <a id="ble_mesh_clear_msg_buff"></a>

```c
errcode_t ble_mesh_clear_msg_buff(void)
```

**声明头文件**

```c
#include "include/middleware/services/bts/ble_mesh/ble_mesh_message.h"
```

**功能说明**

- 清除待发送的消息缓存队列。

**前置条件**

- Mesh协议栈已通过 ble_mesh_enable 使能。

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| ERRCODE_BLE_MESH_SUCCESS：0 | 执行成功 | 消息缓存队列清除成功 |
| ERRCODE_BLE_MESH_NOT_READY：0x80006B01 | 执行状态未就绪 | Mesh协议栈未使能 |

### ble_mesh_get_msg_buff_count <a id="ble_mesh_get_msg_buff_count"></a>

```c
errcode_t ble_mesh_get_msg_buff_count(uint8_t *count)
```

**声明头文件**

```c
#include "include/middleware/services/bts/ble_mesh/ble_mesh_message.h"
```

**功能说明**

- 获取待发送的消息缓存个数。

**前置条件**

- Mesh协议栈已通过 ble_mesh_enable 使能。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| count | uint8_t * | 消息缓存个数出参指针 | 不为NULL |

**出参**

| 名称 | 数据类型 | 输出说明 |
| ---- | ---- | ---- |
| count | uint8_t * | 待发送的消息缓存个数 |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| ERRCODE_BLE_MESH_SUCCESS：0 | 执行成功 | 查询成功 |
| ERRCODE_BLE_MESH_NOT_READY：0x80006B01 | 执行状态未就绪 | Mesh协议栈未使能 |
| ERRCODE_BLE_MESH_PARAM_ERR：0x80006B02 | 参数错误 | count 为NULL |

### ble_mesh_msg_register_callbacks <a id="ble_mesh_msg_register_callbacks"></a>

```c
errcode_t ble_mesh_msg_register_callbacks(const ble_mesh_msg_callbacks_t *func)
```

**声明头文件**

```c
#include "include/middleware/services/bts/ble_mesh/ble_mesh_message.h"
```

**功能说明**

- 注册消息模块回调函数，覆盖接收消息、接收用户自定义 beacon、接收配网广播与接收远程配网广播四类回调。

**前置条件**

- 建议在 Mesh协议栈使能前注册，保证消息不丢失。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| func | const [ble_mesh_msg_callbacks_t](#struct_ble_mesh_msg_callbacks_t) * | mesh消息处理的回调函数接口定义 | 不为NULL |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| ERRCODE_BLE_MESH_SUCCESS：0 | 执行成功 | 回调注册成功 |
| ERRCODE_BLE_MESH_PARAM_ERR：0x80006B02 | 参数错误 | func 为NULL |

### ble_mesh_set_extend_segment_adv <a id="ble_mesh_set_extend_segment_adv"></a>

```c
errcode_t ble_mesh_set_extend_segment_adv(bool flag)
```

**声明头文件**

```c
#include "include/middleware/services/bts/ble_mesh/ble_mesh_message.h"
```

**功能说明**

- 设置是否使能广播分片扩展能力。

**前置条件**

- Mesh协议栈已通过 ble_mesh_enable 使能。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| flag | bool | 是否使能广播分片扩展 | true：使能；false：去使能 |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| ERRCODE_BLE_MESH_SUCCESS：0 | 执行成功 | 设置成功 |
| ERRCODE_BLE_MESH_NOT_READY：0x80006B01 | 执行状态未就绪 | Mesh协议栈未使能 |

## Structures

### ble_mesh_msg_header_t <a id="struct_ble_mesh_msg_header_t"></a>

```c
typedef struct ble_mesh_msg_header {
    uint16_t net_idx;
    uint16_t app_idx;
    uint16_t src_addr;
    uint16_t dest_addr;
    uint8_t send_rel;
    uint8_t send_ttl;
    int8_t  recv_rssi;
    uint8_t  recv_ttl;
    uint32_t recv_op;
} ble_mesh_msg_header_t;
```

**成员说明**

| 成员名称 | 数据类型 | 描述 |
| ------- | ------- | ---- |
| net_idx | uint16_t | 网络索引 |
| app_idx | uint16_t | app密钥索引 |
| src_addr | uint16_t | 源地址 |
| dest_addr | uint16_t | 目的地址 |
| send_rel | uint8_t | 强制分片发送 |
| send_ttl | uint8_t | TTL |
| recv_rssi | int8_t | rssi值 |
| recv_ttl | uint8_t | 接收到的TTL值 |
| recv_op | uint32_t | 接收到的消息码 |

### ble_mesh_msg_callbacks_t <a id="struct_ble_mesh_msg_callbacks_t"></a>

```c
typedef struct ble_mesh_msg_callbacks {
    ble_mesh_access_callback            access_cb;
    ble_mesh_beacon_recv_callback       beacon_recv_cb;
    ble_mesh_prov_adv_recv_callback     pb_adv_recv_cb;
    ble_mesh_rmt_prov_adv_recv_callback rmt_pb_adv_recv_cb;
} ble_mesh_msg_callbacks_t;
```

**成员说明**

| 成员名称 | 数据类型 | 描述 |
| ------- | ------- | ---- |
| access_cb | ble_mesh_access_callback | 处理接收消息回调函数 |
| beacon_recv_cb | ble_mesh_beacon_recv_callback | 接收用户自定义beacon数据 |
| pb_adv_recv_cb | ble_mesh_prov_adv_recv_callback | 接收配网广播数据 |
| rmt_pb_adv_recv_cb | ble_mesh_rmt_prov_adv_recv_callback | 接收远程配网广播数据 |
