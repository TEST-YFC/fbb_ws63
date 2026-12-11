# BLE Mesh Common

BLE Mesh Common 模块提供 BLE Mesh 的公共常量定义、配网信息与网络缓冲结构，以及网络报文按大端/小端序取多字节数据的工具接口。

**模块公共头文件**

```c
#include "include/middleware/services/bts/ble_mesh/ble_mesh_common.h"
```

## 接口清单

| 接口名称 | 功能简述 |
| -------- | -------- |
| [ble_mesh_net_buf_pull_le16](#ble_mesh_net_buf_pull_le16) | 从网络报文中按照小端序取2字节数据 |
| [ble_mesh_net_buf_pull_be16](#ble_mesh_net_buf_pull_be16) | 从网络报文中按照大端序取2字节数据 |
| [ble_mesh_net_buf_pull_le24](#ble_mesh_net_buf_pull_le24) | 从网络报文中按照小端序取3字节数据 |
| [ble_mesh_net_buf_pull_be32](#ble_mesh_net_buf_pull_be32) | 从网络报文中按照大端序取4字节数据 |
| [ble_mesh_net_buf_pull_le32](#ble_mesh_net_buf_pull_le32) | 从网络报文中按照小端序取4字节数据 |
| [ble_mesh_net_buf_left_len](#ble_mesh_net_buf_left_len) | 返回当前剩余数据长度 |

## Functions

### ble_mesh_net_buf_pull_le16 <a id="ble_mesh_net_buf_pull_le16"></a>

```c
uint16_t ble_mesh_net_buf_pull_le16(ble_mesh_net_buff_t *net_buff)
```

**声明头文件**

```c
#include "include/middleware/services/bts/ble_mesh/ble_mesh_common.h"
```

**功能说明**

- 从网络报文中按照小端序取2字节数据，取出后报文读偏移向后移动2字节。

**前置条件**

- 网络缓冲的 payload 已指向待解析数据。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| net_buff | [ble_mesh_net_buff_t](#struct_ble_mesh_net_buff_t) * | 网络报文信息 | 不为NULL |

**返回值**

- 返回类型：uint16_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| 0xFFFF | 取值失败 | 剩余数据不足2字节 |
| Other | 取出的2字节数据 | 剩余数据充足，按小端序解析 |

### ble_mesh_net_buf_pull_be16 <a id="ble_mesh_net_buf_pull_be16"></a>

```c
uint16_t ble_mesh_net_buf_pull_be16(ble_mesh_net_buff_t *net_buff)
```

**声明头文件**

```c
#include "include/middleware/services/bts/ble_mesh/ble_mesh_common.h"
```

**功能说明**

- 从网络报文中按照大端序取2字节数据，取出后报文读偏移向后移动2字节。

**前置条件**

- 网络缓冲的 payload 已指向待解析数据。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| net_buff | [ble_mesh_net_buff_t](#struct_ble_mesh_net_buff_t) * | 网络报文信息 | 不为NULL |

**返回值**

- 返回类型：uint16_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| 0xFFFF | 取值失败 | 剩余数据不足2字节 |
| Other | 取出的2字节数据 | 剩余数据充足，按大端序解析 |

### ble_mesh_net_buf_pull_le24 <a id="ble_mesh_net_buf_pull_le24"></a>

```c
uint32_t ble_mesh_net_buf_pull_le24(ble_mesh_net_buff_t *net_buff)
```

**声明头文件**

```c
#include "include/middleware/services/bts/ble_mesh/ble_mesh_common.h"
```

**功能说明**

- 从网络报文中按照小端序取3字节数据，取出后报文读偏移向后移动3字节。

**前置条件**

- 网络缓冲的 payload 已指向待解析数据。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| net_buff | [ble_mesh_net_buff_t](#struct_ble_mesh_net_buff_t) * | 网络报文信息 | 不为NULL |

**返回值**

- 返回类型：uint32_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| 0xFFFFFFFF | 取值失败 | 剩余数据不足3字节 |
| Other | 取出的3字节数据 | 剩余数据充足，按小端序解析 |

### ble_mesh_net_buf_pull_be32 <a id="ble_mesh_net_buf_pull_be32"></a>

```c
uint32_t ble_mesh_net_buf_pull_be32(ble_mesh_net_buff_t *net_buff)
```

**声明头文件**

```c
#include "include/middleware/services/bts/ble_mesh/ble_mesh_common.h"
```

**功能说明**

- 从网络报文中按照大端序取4字节数据，取出后报文读偏移向后移动4字节。

**前置条件**

- 网络缓冲的 payload 已指向待解析数据。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| net_buff | [ble_mesh_net_buff_t](#struct_ble_mesh_net_buff_t) * | 网络报文信息 | 不为NULL |

**返回值**

- 返回类型：uint32_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| 0xFFFFFFFF | 取值失败 | 剩余数据不足4字节 |
| Other | 取出的4字节数据 | 剩余数据充足，按大端序解析 |

### ble_mesh_net_buf_pull_le32 <a id="ble_mesh_net_buf_pull_le32"></a>

```c
uint32_t ble_mesh_net_buf_pull_le32(ble_mesh_net_buff_t *net_buff)
```

**声明头文件**

```c
#include "include/middleware/services/bts/ble_mesh/ble_mesh_common.h"
```

**功能说明**

- 从网络报文中按照小端序取4字节数据，取出后报文读偏移向后移动4字节。

**前置条件**

- 网络缓冲的 payload 已指向待解析数据。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| net_buff | [ble_mesh_net_buff_t](#struct_ble_mesh_net_buff_t) * | 网络报文信息 | 不为NULL |

**返回值**

- 返回类型：uint32_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| 0xFFFFFFFF | 取值失败 | 剩余数据不足4字节 |
| Other | 取出的4字节数据 | 剩余数据充足，按小端序解析 |

### ble_mesh_net_buf_left_len <a id="ble_mesh_net_buf_left_len"></a>

```c
uint32_t ble_mesh_net_buf_left_len(ble_mesh_net_buff_t *net_buff)
```

**声明头文件**

```c
#include "include/middleware/services/bts/ble_mesh/ble_mesh_common.h"
```

**功能说明**

- 返回网络报文中尚未读取的剩余数据长度。

**前置条件**

- 网络缓冲的 payload 已指向待解析数据。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| net_buff | [ble_mesh_net_buff_t](#struct_ble_mesh_net_buff_t) * | 网络报文信息 | 不为NULL |

**返回值**

- 返回类型：uint32_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| 0 | 无剩余数据 | 读偏移已到达或超过数据总长度 |
| Other | 剩余数据长度，单位：Bytes | 读偏移小于数据总长度 |

## Structures

### ble_mesh_prov_net_info_t <a id="struct_ble_mesh_prov_net_info_t"></a>

```c
typedef struct ble_mesh_prov_net_info {
    uint16_t net_idx;
    uint16_t addr;
    uint16_t elem_addr;
    uint16_t key_net_idx;
    uint16_t key_app_idx;
    uint8_t app_key[BLE_MESH_APP_KEY_LEN];
} ble_mesh_prov_net_info_t;
```

**成员说明**

| 成员名称 | 数据类型 | 描述 |
| ------- | ------- | ---- |
| net_idx | uint16_t | 网络索引 |
| addr | uint16_t | mesh设备地址 |
| elem_addr | uint16_t | 元素地址 |
| key_net_idx | uint16_t | 网络密钥索引 |
| key_app_idx | uint16_t | 应用密钥索引 |
| app_key | uint8_t[BLE_MESH_APP_KEY_LEN] | 应用密钥 |

### ble_mesh_net_buff_t <a id="struct_ble_mesh_net_buff_t"></a>

```c
typedef struct ble_mesh_net_buff {
    uint16_t len;
    uint16_t off;
    uint8_t *payload;
} ble_mesh_net_buff_t;
```

**成员说明**

| 成员名称 | 数据类型 | 描述 |
| ------- | ------- | ---- |
| len | uint16_t | 数据长度 |
| off | uint16_t | 数据偏移 |
| payload | uint8_t * | 应用数据 |

## Macros

### BLE_MESH_APP_KEY_LEN <a id="BLE_MESH_APP_KEY_LEN"></a>

```c
#define BLE_MESH_APP_KEY_LEN 16
```

### BLE_MESH_UUID_LEN <a id="BLE_MESH_UUID_LEN"></a>

```c
#define BLE_MESH_UUID_LEN 16
```

### BLE_MESH_STATIC_AUTH_LEN <a id="BLE_MESH_STATIC_AUTH_LEN"></a>

```c
#define BLE_MESH_STATIC_AUTH_LEN 32
```

### BLE_MESH_DEV_KEY_LEN <a id="BLE_MESH_DEV_KEY_LEN"></a>

```c
#define BLE_MESH_DEV_KEY_LEN 16
```

### BLE_MESH_NET_KEY_LEN <a id="BLE_MESH_NET_KEY_LEN"></a>

```c
#define BLE_MESH_NET_KEY_LEN 16
```
