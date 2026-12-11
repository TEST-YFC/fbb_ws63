# SLE Mesh DFX

SLE Mesh DFX 模块提供 SLE Mesh 网络的 DFX（Diagnostic & Feedback）打点统计查询接口，覆盖查询指定节点的 DFX 打点信息与查询回调注册，并定义 OTA、服务管理与网络管理模块的统计项。

**模块公共头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_sdk_dfx.h"
```

## 接口清单

| 接口名称 | 功能简述 |
| -------- | -------- |
| [sle_mesh_query_dfx_info](#sle_mesh_query_dfx_info) | 查询指定节点的DFX打点信息 |
| [sle_mesh_dfx_register_callback](#sle_mesh_dfx_register_callback) | 注册DFX查询结果回调函数 |

## Functions

### sle_mesh_query_dfx_info <a id="sle_mesh_query_dfx_info"></a>

```c
errcode_t sle_mesh_query_dfx_info(uint16_t mesh_id, sle_mesh_dfx_module_t module)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_sdk_dfx.h"
```

**功能说明**

- 查询指定节点的DFX打点信息。

**前置条件**

- 管理节点异步执行，查询结果通过注册的 dfx_query_cbk 回调上报。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| mesh_id | uint16_t | 目标设备网络地址 | - |
| module | sle_mesh_dfx_module_t | 查询的模块ID | [sle_mesh_dfx_module_t](#enum_sle_mesh_dfx_module_t) 全体成员 |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码，参考 errcode_sle_mesh_t（当前实现位于预编译库，无法获取源码） |

### sle_mesh_dfx_register_callback <a id="sle_mesh_dfx_register_callback"></a>

```c
errcode_t sle_mesh_dfx_register_callback(const sle_mesh_dfx_callback_t *func)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_sdk_dfx.h"
```

**功能说明**

- 注册DFX查询结果回调函数。

**前置条件**

- 管理节点下发；回调运行于 SLE Mesh 线程，不能阻塞或长时间等待。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| func | const [sle_mesh_dfx_callback_t](#struct_sle_mesh_dfx_callback_t) * | 回调函数 | 不为NULL |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码，参考 errcode_sle_mesh_t（当前实现位于预编译库，无法获取源码） |

## Enumerations

### sle_mesh_dfx_module_t <a id="enum_sle_mesh_dfx_module_t"></a>

```c
typedef enum {
    SLE_MESH_DFX_OTA = 0x00,
    SLE_MESH_DFX_SERVICE = 0x01,
    SLE_MESH_DFX_NM = 0x02,
    SLE_MESH_DFX_MODULE_BUTT,
} sle_mesh_dfx_module_t;
```

| 枚举成员 | 取值 | 描述 |
| ------- | ---- | ---- |
| SLE_MESH_DFX_OTA | 0x00 | OTA |
| SLE_MESH_DFX_SERVICE | 0x01 | 服务管理 |
| SLE_MESH_DFX_NM | 0x02 | 网络管理 |
| SLE_MESH_DFX_MODULE_BUTT | 0x03 | 模块边界值 |

### sle_mesh_dfx_ota_item_t <a id="enum_sle_mesh_dfx_ota_item_t"></a>

```c
typedef enum {
    DFX_OTA_ABNORMAL_STOP = 0x00,
    DFX_OTA_HIGH_PACKET_LOSS = 0x01,
    DFX_OTA_BUTT,
} sle_mesh_dfx_ota_item_t;
```

| 枚举成员 | 取值 | 描述 |
| ------- | ---- | ---- |
| DFX_OTA_ABNORMAL_STOP | 0x00 | OTA异常终止 |
| DFX_OTA_HIGH_PACKET_LOSS | 0x01 | 丢包数过高统计（超过100包） |
| DFX_OTA_BUTT | 0x02 | 统计项边界值 |

### sle_mesh_dfx_service_item_t <a id="enum_sle_mesh_dfx_service_item_t"></a>

```c
typedef enum {
    DFX_SERVICE_SUBCRIBE_MALLOC_ERROR = 0x00,
    DFX_SERVICE_PROPERTY_CHANGE_MALLOC_ERROR = 0x01,
    DFX_SERVICE_REPORT_MALLOC_ERROR = 0x02,
    DFX_SERVICE_SUBCRIBE_INVALID_PARAM = 0x03,
    DFX_SERVICE_PROPERTY_CHANGE_INVALID_PARAM = 0x04,
    DFX_SERVICE_UNICASAT_INVALID_PARAM = 0x05,
    DFX_SERVICE_MULITCAST_INVALID_PARAM = 0x06,
    DFX_SERVICE_UNICASAT_PUBLISH_INVALID_PARAM = 0x07,
    DFX_SERVICE_MULITCAST_PUBLISH_INVALID_PARAM = 0x08,
} sle_mesh_dfx_service_item_t;
```

| 枚举成员 | 取值 | 描述 |
| ------- | ---- | ---- |
| DFX_SERVICE_SUBCRIBE_MALLOC_ERROR | 0x00 | 服务订阅内存申请失败 |
| DFX_SERVICE_PROPERTY_CHANGE_MALLOC_ERROR | 0x01 | 属性变更内存申请失败 |
| DFX_SERVICE_REPORT_MALLOC_ERROR | 0x02 | 服务信息上报内存申请失败 |
| DFX_SERVICE_SUBCRIBE_INVALID_PARAM | 0x03 | 订阅参数非法 |
| DFX_SERVICE_PROPERTY_CHANGE_INVALID_PARAM | 0x04 | 属性变更参数非法 |
| DFX_SERVICE_UNICASAT_INVALID_PARAM | 0x05 | 单播地址非法 |
| DFX_SERVICE_MULITCAST_INVALID_PARAM | 0x06 | 组播地址非法 |
| DFX_SERVICE_UNICASAT_PUBLISH_INVALID_PARAM | 0x07 | 单播发布参数非法 |
| DFX_SERVICE_MULITCAST_PUBLISH_INVALID_PARAM | 0x08 | 组播发布参数非法 |

### sle_mesh_dfx_nm_item_t <a id="enum_sle_mesh_dfx_nm_item_t"></a>

```c
typedef enum {
    DFX_NM_ACCESS_POINT_LOSS = 0x00,
    DFX_NM_ACCESS_NET_SUCCESS = 0x01,
} sle_mesh_dfx_nm_item_t;
```

| 枚举成员 | 取值 | 描述 |
| ------- | ---- | ---- |
| DFX_NM_ACCESS_POINT_LOSS | 0x00 | 接入点连接断开 |
| DFX_NM_ACCESS_NET_SUCCESS | 0x01 | 网络接入成功 |

## Structures

### sle_mesh_dfx_callback_t <a id="struct_sle_mesh_dfx_callback_t"></a>

```c
typedef struct {
    sle_mesh_query_dfx_callback dfx_query_cbk;
} sle_mesh_dfx_callback_t;
```

**成员说明**

| 成员名称 | 数据类型 | 描述 |
| ------- | ------- | ---- |
| dfx_query_cbk | sle_mesh_query_dfx_callback | DFX 打点信息查询回调；回调运行于 SLE Mesh 线程，不能阻塞或长时间等待，回调中的数据指针由 SLE Mesh 申请并释放 |
