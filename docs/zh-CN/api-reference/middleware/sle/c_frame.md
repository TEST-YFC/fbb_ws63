# SLE C Frame

SLE C Frame 模块提供 C 帧网络的组网与数据传输管理接口，覆盖 G 节点创建网络、T 节点入网请求、节点添加与链路删除、数据收发、系统时钟获取与 PHY（Physical Layer）参数设置。

**模块公共头文件**

```c
#include "include/middleware/services/bts/sle/sle_c_frame.h"
```
## 接口清单

| 接口名称 | 功能简述 |
| -------- | -------- |
| [sle_c_frame_g_create_param](#sle_c_frame_g_create_param) | G节点创建C帧网络 |
| [sle_c_frame_t_add_g_req](#sle_c_frame_t_add_g_req) | T节点请求加入C帧网络 |
| [sle_c_frame_g_add_t](#sle_c_frame_g_add_t) | G节点添加T节点入网 |
| [sle_c_frame_delete_channel](#sle_c_frame_delete_channel) | G/T节点删除链路 |
| [sle_c_frame_destroy_g](#sle_c_frame_destroy_g) | 销毁G端C帧网络 |
| [sle_c_frame_send_data](#sle_c_frame_send_data) | 通过C帧网络发送数据 |
| [sle_c_frame_get_sys_time](#sle_c_frame_get_sys_time) | 获取MA当前时钟 |
| [sle_c_frame_set_phy](#sle_c_frame_set_phy) | 设置phy参数 |
| [sle_c_frame_private_set_adv_data](#sle_c_frame_private_set_adv_data) | 设置私有广播数据 |
| [sle_c_frame_register_g_cbk](#sle_c_frame_register_g_cbk) | 注册C帧G端回调 |
| [sle_c_frame_register_t_cbk](#sle_c_frame_register_t_cbk) | 注册C帧T端回调 |

## Functions

### sle_c_frame_g_create_param <a id="sle_c_frame_g_create_param"></a>

```c
errcode_t sle_c_frame_g_create_param(const sle_c_frame_g_create_param_t *param)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle/sle_c_frame.h"
```

**功能说明**

- G节点创建C帧网络。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| param | const sle_c_frame_g_create_param_t * | C帧网络参数 | 不为NULL |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码（当前实现位于预编译库，无法获取源码） |

### sle_c_frame_t_add_g_req <a id="sle_c_frame_t_add_g_req"></a>

```c
errcode_t sle_c_frame_t_add_g_req(const sle_c_frame_t_add_g_req_t *param)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle/sle_c_frame.h"
```

**功能说明**

- T节点请求加入C帧网络。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| param | const sle_c_frame_t_add_g_req_t * | T节点请求加入C帧网络参数 | 不为NULL |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码（当前实现位于预编译库，无法获取源码） |

### sle_c_frame_g_add_t <a id="sle_c_frame_g_add_t"></a>

```c
errcode_t sle_c_frame_g_add_t(const sle_c_frame_g_add_t_t *param)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle/sle_c_frame.h"
```

**功能说明**

- G节点添加T节点入网。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| param | const sle_c_frame_g_add_t_t * | G节点添加T节点入网参数 | 不为NULL |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码（当前实现位于预编译库，无法获取源码） |

### sle_c_frame_delete_channel <a id="sle_c_frame_delete_channel"></a>

```c
errcode_t sle_c_frame_delete_channel(const sle_c_frame_delete_channel_t *param)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle/sle_c_frame.h"
```

**功能说明**

- G/T节点删除链路。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| param | const sle_c_frame_delete_channel_t * | G/T节点删除链路参数 | 不为NULL |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码（当前实现位于预编译库，无法获取源码） |

### sle_c_frame_destroy_g <a id="sle_c_frame_destroy_g"></a>

```c
errcode_t sle_c_frame_destroy_g(uint16_t c_frame_id)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle/sle_c_frame.h"
```

**功能说明**

- 销毁G端C帧网络。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| c_frame_id | uint16_t | G端hdl | - |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码（当前实现位于预编译库，无法获取源码） |

### sle_c_frame_send_data <a id="sle_c_frame_send_data"></a>

```c
errcode_t sle_c_frame_send_data(const sle_c_frame_send_data_t *param)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle/sle_c_frame.h"
```

**功能说明**

- 通过C帧网络发送数据。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| param | const sle_c_frame_send_data_t * | 通过C帧网络发送数据参数 | 不为NULL |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码（当前实现位于预编译库，无法获取源码） |

### sle_c_frame_get_sys_time <a id="sle_c_frame_get_sys_time"></a>

```c
errcode_t sle_c_frame_get_sys_time(uint32_t *sys_time)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle/sle_c_frame.h"
```

**功能说明**

- 获取MA当前时钟。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| sys_time | uint32_t * | 获取的当前系统时钟值出参指针 | 不为NULL |

**出参**

| 名称 | 数据类型 | 输出说明 |
| ---- | ---- | ---- |
| sys_time | uint32_t * | MA当前时钟值 |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码（当前实现位于预编译库，无法获取源码） |

### sle_c_frame_set_phy <a id="sle_c_frame_set_phy"></a>

```c
errcode_t sle_c_frame_set_phy(const sle_c_frame_set_phy_param_t *param)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle/sle_c_frame.h"
```

**功能说明**

- 设置phy参数。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| param | const sle_c_frame_set_phy_param_t * | 设置phy参数 | 不为NULL |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码（当前实现位于预编译库，无法获取源码） |

### sle_c_frame_private_set_adv_data <a id="sle_c_frame_private_set_adv_data"></a>

```c
errcode_t sle_c_frame_private_set_adv_data(const sle_announce_data_t *adv_data, uint8_t adv_hdl)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle/sle_c_frame.h"
```

**功能说明**

- 设置私有广播数据。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| adv_data | const sle_announce_data_t * | 私有广播数据 | 不为NULL |
| adv_hdl | uint8_t | 广播句柄 | - |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码（当前实现位于预编译库，无法获取源码） |

### sle_c_frame_register_g_cbk <a id="sle_c_frame_register_g_cbk"></a>

```c
errcode_t sle_c_frame_register_g_cbk(const sle_c_frame_g_callbacks_t *func)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle/sle_c_frame.h"
```

**功能说明**

- 注册C帧G端回调。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| func | const sle_c_frame_g_callbacks_t * | C帧G端回调参数 | 不为NULL |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码（当前实现位于预编译库，无法获取源码） |

### sle_c_frame_register_t_cbk <a id="sle_c_frame_register_t_cbk"></a>

```c
errcode_t sle_c_frame_register_t_cbk(const sle_c_frame_t_callbacks_t *func)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle/sle_c_frame.h"
```

**功能说明**

- 注册C帧T端回调。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| func | const sle_c_frame_t_callbacks_t * | C帧T端回调参数 | 不为NULL |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码（当前实现位于预编译库，无法获取源码） |

## Structures

### sle_c_frame_g_create_param_t <a id="struct_sle_c_frame_g_create_param_t"></a>

```c
typedef struct {
    uint16_t duration;
    uint16_t interval;
    uint8_t adv_hdl;
    uint8_t max_slot;
    uint8_t g_retrans_num;
    uint8_t preemption_num;
    uint8_t local_addr_type;
    uint8_t local_addr[SLE_ADDR_LEN];
} sle_c_frame_g_create_param_t;
```

**成员说明**

| 成员名称 | 数据类型 | 描述 |
| ------- | ------- | ---- |
| duration | uint16_t | 调度执行时长，slot为单位 |
| interval | uint16_t | 系统管理帧间隔，20 <= Interval <= 0xFFFF |
| adv_hdl | uint8_t | 关联的广播句柄 |
| max_slot | uint8_t | 最大时隙个数 |
| g_retrans_num | uint8_t | G节点TX时隙个数 |
| preemption_num | uint8_t | 抢占时隙个数 |
| local_addr_type | uint8_t | 本机地址类型 |
| local_addr | uint8_t[SLE_ADDR_LEN] | 本机地址 |

### sle_c_frame_t_add_g_req_t <a id="struct_sle_c_frame_t_add_g_req_t"></a>

```c
typedef struct {
    uint16_t duration;
    uint16_t interval;
    uint8_t local_addr_type;
    uint8_t local_addr[SLE_ADDR_LEN];
    uint8_t peer_addr_type;
    uint8_t peer_addr[SLE_ADDR_LEN];
    uint8_t join_req_data_len;
    uint8_t *join_req_data;
} sle_c_frame_t_add_g_req_t;
```

**成员说明**

| 成员名称 | 数据类型 | 描述 |
| ------- | ------- | ---- |
| duration | uint16_t | 调度执行时长，slot为单位 |
| interval | uint16_t | 系统管理帧间隔，20 <= Interval <= 0xFFFF |
| local_addr_type | uint8_t | 本机地址类型 |
| local_addr | uint8_t[SLE_ADDR_LEN] | 本机地址 |
| peer_addr_type | uint8_t | 远端地址类型 |
| peer_addr | uint8_t[SLE_ADDR_LEN] | 远端地址 |
| join_req_data_len | uint8_t | 入网请求数据长度 |
| join_req_data | uint8_t * | 入网请求数据 |

### sle_c_frame_g_add_t_t <a id="struct_sle_c_frame_g_add_t_t"></a>

```c
typedef struct {
    uint16_t c_frame_id;
    uint8_t peer_addr_type;
    uint8_t peer_addr[SLE_ADDR_LEN];
} sle_c_frame_g_add_t_t;
```

**成员说明**

| 成员名称 | 数据类型 | 描述 |
| ------- | ------- | ---- |
| c_frame_id | uint16_t | C帧网络id |
| peer_addr_type | uint8_t | 远端地址类型 |
| peer_addr | uint8_t[SLE_ADDR_LEN] | 远端地址 |

### sle_c_frame_delete_channel_t <a id="struct_sle_c_frame_delete_channel_t"></a>

```c
typedef struct {
    uint16_t c_frame_id;
    uint8_t peer_addr_type;
    uint8_t peer_addr[SLE_ADDR_LEN];
} sle_c_frame_delete_channel_t;
```

**成员说明**

| 成员名称 | 数据类型 | 描述 |
| ------- | ------- | ---- |
| c_frame_id | uint16_t | C帧网络id |
| peer_addr_type | uint8_t | 远端地址类型 |
| peer_addr | uint8_t[SLE_ADDR_LEN] | 远端地址 |

### sle_c_frame_send_data_t <a id="struct_sle_c_frame_send_data_t"></a>

```c
typedef struct {
    uint16_t c_frame_id;
    uint8_t send_times;
    uint8_t dst_addr_type;
    uint8_t dst_addr[SLE_ADDR_LEN];
    uint8_t data_len;
    uint8_t *data;
} sle_c_frame_send_data_t;
```

**成员说明**

| 成员名称 | 数据类型 | 描述 |
| ------- | ------- | ---- |
| c_frame_id | uint16_t | C帧网络id |
| send_times | uint8_t | 发送次数 |
| dst_addr_type | uint8_t | 目的地址类型 |
| dst_addr | uint8_t[SLE_ADDR_LEN] | 目的地址 |
| data_len | uint8_t | 发送数据长度 |
| data | uint8_t * | 发送数据内容 |

### sle_c_frame_set_phy_param_t <a id="struct_sle_c_frame_set_phy_param_t"></a>

```c
typedef struct {
    uint8_t frame_format;
    uint8_t phy;
    uint8_t pilot;
    uint8_t mcs;
} sle_c_frame_set_phy_param_t;
```

**成员说明**

| 成员名称 | 数据类型 | 描述 |
| ------- | ------- | ---- |
| frame_format | uint8_t | 帧格式，0：帧1；1：帧2，T此值无效 |
| phy | uint8_t | 带宽，0：1M带宽；1：2M带宽；2：4M带宽，T此值无效 |
| pilot | uint8_t | 导频密度，0：4:1；1：8:1；2：16:1；3：无导频，T此值无效 |
| mcs | uint8_t | 调制编码，帧4支持MCS0-5，帧2支持MCS6-12和MCS16-18，T此值无效 |

### sle_c_frame_g_recv_t_add_req_t <a id="struct_sle_c_frame_g_recv_t_add_req_t"></a>

```c
typedef struct {
    uint16_t c_frame_id;
    uint8_t peer_addr_type;
    uint8_t peer_addr[SLE_ADDR_LEN];
    uint8_t data_len;
    uint8_t *data;
} sle_c_frame_g_recv_t_add_req_t;
```

**成员说明**

| 成员名称 | 数据类型 | 描述 |
| ------- | ------- | ---- |
| c_frame_id | uint16_t | C帧网络id |
| peer_addr_type | uint8_t | 远端地址类型 |
| peer_addr | uint8_t[SLE_ADDR_LEN] | 远端地址 |
| data_len | uint8_t | 入网请求数据长度 |
| data | uint8_t * | 入网请求数据 |

### sle_c_frame_add_completed_result_t <a id="struct_sle_c_frame_add_completed_result_t"></a>

```c
typedef struct {
    uint16_t c_frame_id;
    uint8_t t_node_id;
    uint8_t peer_addr_type;
    uint8_t peer_addr[SLE_ADDR_LEN];
} sle_c_frame_add_completed_result_t;
```

**成员说明**

| 成员名称 | 数据类型 | 描述 |
| ------- | ------- | ---- |
| c_frame_id | uint16_t | C帧网络id |
| t_node_id | uint8_t | 分配的节点id |
| peer_addr_type | uint8_t | 远端地址类型 |
| peer_addr | uint8_t[SLE_ADDR_LEN] | 远端地址 |

### sle_c_frame_recv_data_result_t <a id="struct_sle_c_frame_recv_data_result_t"></a>

```c
typedef struct {
    uint16_t c_frame_id;
    uint8_t peer_addr_type;
    uint8_t peer_addr[SLE_ADDR_LEN];
    uint8_t data_len;
    uint8_t *data;
} sle_c_frame_recv_data_result_t;
```

**成员说明**

| 成员名称 | 数据类型 | 描述 |
| ------- | ------- | ---- |
| c_frame_id | uint16_t | C帧网络id |
| peer_addr_type | uint8_t | 远端地址类型 |
| peer_addr | uint8_t[SLE_ADDR_LEN] | 远端地址 |
| data_len | uint8_t | 收到的数据长度 |
| data | uint8_t * | 收到的数据内容 |

### sle_c_frame_delete_channel_result_t <a id="struct_sle_c_frame_delete_channel_result_t"></a>

```c
typedef struct {
    uint16_t c_frame_id;
    uint8_t peer_addr_type;
    uint8_t peer_addr[SLE_ADDR_LEN];
} sle_c_frame_delete_channel_result_t;
```

**成员说明**

| 成员名称 | 数据类型 | 描述 |
| ------- | ------- | ---- |
| c_frame_id | uint16_t | C帧网络id |
| peer_addr_type | uint8_t | 删除的远端地址类型 |
| peer_addr | uint8_t[SLE_ADDR_LEN] | 删除的远端地址 |

### sle_c_frame_g_callbacks_t <a id="struct_sle_c_frame_g_callbacks_t"></a>

```c
typedef struct {
    sle_c_frame_g_create_callback g_create_cb;
    sle_c_frame_add_req_callback add_req_cb;
    sle_c_frame_add_complete_callback add_completed_cb;
    sle_c_frame_recv_data_callback recv_data_cb;
    sle_c_frame_g_destroy_c_callback g_destroy_c_cb;
    sle_c_frame_delete_callback delete_channel_cb;
} sle_c_frame_g_callbacks_t;
```

**成员说明**

| 成员名称 | 数据类型 | 描述 |
| ------- | ------- | ---- |
| g_create_cb | sle_c_frame_g_create_callback | 创建C帧网络结果回调函数 |
| add_req_cb | sle_c_frame_add_req_callback | 收到入网请求回调函数 |
| add_completed_cb | sle_c_frame_add_complete_callback | 添加节点入网完成回调函数 |
| recv_data_cb | sle_c_frame_recv_data_callback | 收到数据回调函数 |
| g_destroy_c_cb | sle_c_frame_g_destroy_c_callback | 删除C帧网络结果回调函数 |
| delete_channel_cb | sle_c_frame_delete_callback | 删除C帧链路结果回调函数 |

### sle_c_frame_t_callbacks_t <a id="struct_sle_c_frame_t_callbacks_t"></a>

```c
typedef struct {
    sle_c_frame_t_add_g_callback t_add_g_cb;
    sle_c_frame_add_complete_callback add_completed_cb;
    sle_c_frame_recv_data_callback recv_data_cb;
    sle_c_frame_delete_callback delete_channel_cb;
} sle_c_frame_t_callbacks_t;
```

**成员说明**

| 成员名称 | 数据类型 | 描述 |
| ------- | ------- | ---- |
| t_add_g_cb | sle_c_frame_t_add_g_callback | T加入C帧网络结果回调函数 |
| add_completed_cb | sle_c_frame_add_complete_callback | T加入C帧网络完成回调函数 |
| recv_data_cb | sle_c_frame_recv_data_callback | 收到数据回调函数 |
| delete_channel_cb | sle_c_frame_delete_callback | 删除C帧链路结果回调函数 |
