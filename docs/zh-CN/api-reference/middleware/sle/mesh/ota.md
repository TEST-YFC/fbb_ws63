# SLE Mesh OTA

SLE Mesh OTA 模块提供 SLE Mesh 网络的升级管理接口，覆盖全网固件信息查询、待升级设备管理、升级固件信息初始化、升级的启动与中止、升级状态查询与升级请求应答。

**模块公共头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_sdk_ota.h"
```

## 接口清单

| 接口名称 | 功能简述 |
| -------- | -------- |
| [sle_mesh_ota_get_all_firmware_info](#sle_mesh_ota_get_all_firmware_info) | 星闪mesh查询全网节点固件信息 |
| [sle_mesh_ota_register_callback](#sle_mesh_ota_register_callback) | 注册升级管理回调函数 |
| [sle_mesh_ota_add_dev](#sle_mesh_ota_add_dev) | 添加待升级设备 |
| [sle_mesh_ota_del_dev](#sle_mesh_ota_del_dev) | 删除待升级设备 |
| [sle_mesh_ota_init_image_info](#sle_mesh_ota_init_image_info) | 初始化升级固件信息 |
| [sle_mesh_ota_start](#sle_mesh_ota_start) | 开始升级 |
| [sle_mesh_ota_stop](#sle_mesh_ota_stop) | 中止升级 |
| [sle_mesh_ota_query_status](#sle_mesh_ota_query_status) | 查询当前节点升级状态 |
| [sle_mesh_ota_request_config](#sle_mesh_ota_request_config) | 当前节点是否升级 |
| [sle_mesh_ma_prepare_ota](#sle_mesh_ma_prepare_ota) | 管理节点进行升级准备 |

## Functions

### sle_mesh_ota_get_all_firmware_info <a id="sle_mesh_ota_get_all_firmware_info"></a>

```c
errcode_t sle_mesh_ota_get_all_firmware_info(void)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_sdk_ota.h"
```

**功能说明**

- 星闪mesh查询全网节点固件信息。

**前置条件**

- 管理节点执行，异步请求，结果通过注册的 firmware_cbk 回调上报。

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码，参考 errcode_sle_mesh_t（当前实现位于预编译库，无法获取源码） |

### sle_mesh_ota_register_callback <a id="sle_mesh_ota_register_callback"></a>

```c
errcode_t sle_mesh_ota_register_callback(sle_mesh_ota_callback_t *func)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_sdk_ota.h"
```

**功能说明**

- 注册升级管理回调函数。

**前置条件**

- 任意节点同步执行。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| func | [sle_mesh_ota_callback_t](#struct_sle_mesh_ota_callback_t) * | 回调函数 | 不为NULL |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码，参考 errcode_sle_mesh_t（当前实现位于预编译库，无法获取源码） |

### sle_mesh_ota_add_dev <a id="sle_mesh_ota_add_dev"></a>

```c
errcode_t sle_mesh_ota_add_dev(uint16_t device_num, uint16_t *device_list)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_sdk_ota.h"
```

**功能说明**

- 添加待升级设备。

**前置条件**

- 管理节点同步执行，支持批量添加。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| device_num | uint16_t | 待添加升级设备数 | - |
| device_list | uint16_t * | 待添加升级网络地址列表 | 不为NULL |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码，参考 errcode_sle_mesh_t（当前实现位于预编译库，无法获取源码） |

### sle_mesh_ota_del_dev <a id="sle_mesh_ota_del_dev"></a>

```c
errcode_t sle_mesh_ota_del_dev(uint16_t device_num, uint16_t *device_list)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_sdk_ota.h"
```

**功能说明**

- 删除待升级设备。

**前置条件**

- 管理节点同步执行，支持批量删除。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| device_num | uint16_t | 待删除升级设备数 | - |
| device_list | uint16_t * | 待删除升级网络地址列表 | 不为NULL |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码，参考 errcode_sle_mesh_t（当前实现位于预编译库，无法获取源码） |

### sle_mesh_ota_init_image_info <a id="sle_mesh_ota_init_image_info"></a>

```c
errcode_t sle_mesh_ota_init_image_info(sle_mesh_image_t *img_info)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_sdk_ota.h"
```

**功能说明**

- 初始化升级固件信息。

**前置条件**

- 管理节点同步执行。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| img_info | [sle_mesh_image_t](#struct_sle_mesh_image_t) * | 升级固件信息 | 不为NULL |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码，参考 errcode_sle_mesh_t（当前实现位于预编译库，无法获取源码） |

### sle_mesh_ota_start <a id="sle_mesh_ota_start"></a>

```c
errcode_t sle_mesh_ota_start(void)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_sdk_ota.h"
```

**功能说明**

- 开始升级。

**前置条件**

- 管理节点同步执行。

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码，参考 errcode_sle_mesh_t（当前实现位于预编译库，无法获取源码） |

### sle_mesh_ota_stop <a id="sle_mesh_ota_stop"></a>

```c
errcode_t sle_mesh_ota_stop(void)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_sdk_ota.h"
```

**功能说明**

- 中止升级。

**前置条件**

- 任意节点同步执行。

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码，参考 errcode_sle_mesh_t（当前实现位于预编译库，无法获取源码） |

### sle_mesh_ota_query_status <a id="sle_mesh_ota_query_status"></a>

```c
errcode_t sle_mesh_ota_query_status(sle_mesh_ota_state_t *ota_state)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_sdk_ota.h"
```

**功能说明**

- 查询当前节点升级状态。

**前置条件**

- 任意节点同步执行。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| ota_state | [sle_mesh_ota_state_t](#struct_sle_mesh_ota_state_t) * | 升级状态出参指针 | 不为NULL |

**出参**

| 名称 | 数据类型 | 输出说明 |
| ---- | ---- | ---- |
| ota_state | sle_mesh_ota_state_t * | 当前节点升级状态 |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码，参考 errcode_sle_mesh_t（当前实现位于预编译库，无法获取源码） |

### sle_mesh_ota_request_config <a id="sle_mesh_ota_request_config"></a>

```c
errcode_t sle_mesh_ota_request_config(bool is_allow, sle_mesh_ota_result_t reason)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_sdk_ota.h"
```

**功能说明**

- 应答当前节点是否允许升级。

**前置条件**

- 任意节点同步执行。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| is_allow | bool | 是否允许升级 | true：允许；false：不允许 |
| reason | sle_mesh_ota_result_t | 不允许升级时指明原因 | [sle_mesh_ota_result_t](#enum_sle_mesh_ota_result_t) 全体成员 |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码，参考 errcode_sle_mesh_t（当前实现位于预编译库，无法获取源码） |

### sle_mesh_ma_prepare_ota <a id="sle_mesh_ma_prepare_ota"></a>

```c
errcode_t sle_mesh_ma_prepare_ota(sle_mesh_image_t *img_info)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_sdk_ota.h"
```

**功能说明**

- 管理节点进行升级准备。

**前置条件**

- 仅管理节点执行。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| img_info | [sle_mesh_image_t](#struct_sle_mesh_image_t) * | 升级固件信息 | 不为NULL |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码，参考 errcode_sle_mesh_t（当前实现位于预编译库，无法获取源码） |

## Enumerations

### sle_mesh_upgrade_state_t <a id="enum_sle_mesh_upgrade_state_t"></a>

```c
typedef enum {
    SLE_MESH_OTA_IDLE = 0,
    SLE_MESH_OTA_WAITING = 1,
    SLE_MESH_OTA_GET_INFO = 2,
    SLE_MESH_OTA_ADD_GROUP = 3,
    SLE_MESH_OTA_UPDATE_CFG = 4,
    SLE_MESH_OTA_UPGRADING = 5,
    SLE_MESH_OTA_TERMINATED = 6,
    SLE_MESH_OTA_COMPLETED = 7,
    SLE_MESH_OTA_FAILED = 8,
} sle_mesh_upgrade_state_t;
```

| 枚举成员 | 取值 | 描述 |
| ------- | ---- | ---- |
| SLE_MESH_OTA_IDLE | 0 | 升级空闲 |
| SLE_MESH_OTA_WAITING | 1 | 等待升级 |
| SLE_MESH_OTA_GET_INFO | 2 | 获取升级信息 |
| SLE_MESH_OTA_ADD_GROUP | 3 | 加入升级事件组 |
| SLE_MESH_OTA_UPDATE_CFG | 4 | 配置更新信息 |
| SLE_MESH_OTA_UPGRADING | 5 | 升级中 |
| SLE_MESH_OTA_TERMINATED | 6 | 升级中止 |
| SLE_MESH_OTA_COMPLETED | 7 | 升级完成 |
| SLE_MESH_OTA_FAILED | 8 | 升级失败 |

### sle_mesh_ota_result_t <a id="enum_sle_mesh_ota_result_t"></a>

```c
typedef enum {
    SLE_MESH_OTA_SUCCESS = 0,
    SLE_MESH_OTA_TIMEOUT = 1,
    SLE_MESH_OTA_NO_SPACE = 2,
    SLE_MESH_OTA_SIGN_VERIFY_FAIL = 3,
    SLE_MESH_OTA_NOT_MATCH,
    SLE_MESH_OTA_REFUSE,
    SLE_MESH_OTA_DEVICE_BUSY,
    SLE_MESH_OTA_TRANS_TIMEOUT,
} sle_mesh_ota_result_t;
```

| 枚举成员 | 取值 | 描述 |
| ------- | ---- | ---- |
| SLE_MESH_OTA_SUCCESS | 0 | 升级成功 |
| SLE_MESH_OTA_TIMEOUT | 1 | 响应超时 |
| SLE_MESH_OTA_NO_SPACE | 2 | 存储空间不足 |
| SLE_MESH_OTA_SIGN_VERIFY_FAIL | 3 | 升级镜像签名校验失败 |
| SLE_MESH_OTA_NOT_MATCH | 4 | 固件不匹配 |
| SLE_MESH_OTA_REFUSE | 5 | 升级请求被拒绝 |
| SLE_MESH_OTA_DEVICE_BUSY | 6 | 目标设备繁忙 |
| SLE_MESH_OTA_TRANS_TIMEOUT | 7 | 固件传输超时 |

## Structures

### sle_mesh_ota_state_t <a id="struct_sle_mesh_ota_state_t"></a>

```c
typedef struct {
    uint8_t state;
    uint8_t progress;
    uint8_t result;
    uint8_t resv;
    char version[SLE_MESH_VERSION_LEN];
    uint16_t resv_short;
} sle_mesh_ota_state_t;
```

**成员说明**

| 成员名称 | 数据类型 | 描述 |
| ------- | ------- | ---- |
| state | uint8_t | 升级状态，参考 sle_mesh_upgrade_state_t |
| progress | uint8_t | 升级进度，取值范围：[0,100] |
| result | uint8_t | 升级结果，参考 sle_mesh_ota_result_t |
| resv | uint8_t | 保留字段 |
| version | char[SLE_MESH_VERSION_LEN] | 固件版本号 |
| resv_short | uint16_t | short类型保留字段 |

### sle_mesh_ota_update_state_t <a id="struct_sle_mesh_ota_update_state_t"></a>

```c
typedef struct {
    uint16_t mesh_id;
    uint8_t state;
} sle_mesh_ota_update_state_t;
```

**成员说明**

| 成员名称 | 数据类型 | 描述 |
| ------- | ------- | ---- |
| mesh_id | uint16_t | 星闪网络地址 |
| state | uint8_t | 升级状态，参考 sle_mesh_upgrade_state_t |

### sle_mesh_ota_firmware_t <a id="struct_sle_mesh_ota_firmware_t"></a>

```c
typedef struct {
    uint16_t mesh_id;
    char version[SLE_MESH_VERSION_LEN];
} sle_mesh_ota_firmware_t;
```

**成员说明**

| 成员名称 | 数据类型 | 描述 |
| ------- | ------- | ---- |
| mesh_id | uint16_t | 星闪网络地址 |
| version | char[SLE_MESH_VERSION_LEN] | 固件版本号 |

### sle_mesh_ota_info_t <a id="struct_sle_mesh_ota_info_t"></a>

```c
typedef struct {
    char version[SLE_MESH_VERSION_LEN];
    uint16_t mesh_id;
    uint8_t timeout_num;
    uint8_t ack_id;
    uint8_t hop;
    uint8_t lost_state;
} sle_mesh_ota_info_t;
```

**成员说明**

| 成员名称 | 数据类型 | 描述 |
| ------- | ------- | ---- |
| version | char[SLE_MESH_VERSION_LEN] | 固件版本号 |
| mesh_id | uint16_t | 星闪网络地址 |
| timeout_num | uint8_t | 超时次数 |
| ack_id | uint8_t | 应答ID |
| hop | uint8_t | 跳数 |
| lost_state | uint8_t | 丢失状态 |

### sle_mesh_ota_callback_t <a id="struct_sle_mesh_ota_callback_t"></a>

```c
typedef struct {
    sle_mesh_ota_state_callback state_cbk;
    sle_mesh_ota_firmware_callback firmware_cbk;
    sle_mesh_ota_request_callback request_cbk;
    sle_mesh_ota_overall_state_callback ota_overall_state_cbk;
} sle_mesh_ota_callback_t;
```

**成员说明**

| 成员名称 | 数据类型 | 描述 |
| ------- | ------- | ---- |
| state_cbk | sle_mesh_ota_state_callback | 升级状态变化回调函数 |
| firmware_cbk | sle_mesh_ota_firmware_callback | 固件信息查询结果上报回调函数 |
| request_cbk | sle_mesh_ota_request_callback | 目标节点开始升级请求回调 |
| ota_overall_state_cbk | sle_mesh_ota_overall_state_callback | 总体升级状态上报回调函数 |

### sle_mesh_image_t <a id="struct_sle_mesh_image_t"></a>

```c
typedef struct {
    uint8_t *img_path;
    uint32_t img_size;
    char version[SLE_MESH_VERSION_LEN];
} sle_mesh_image_t;
```

**成员说明**

| 成员名称 | 数据类型 | 描述 |
| ------- | ------- | ---- |
| img_path | uint8_t * | 升级固件位置，Flash地址或路径 |
| img_size | uint32_t | 升级固件大小，单位：Byte |
| version | char[SLE_MESH_VERSION_LEN] | 升级固件版本号 |
