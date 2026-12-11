# BLE Mesh OTA

BLE Mesh OTA 模块提供 BLE Mesh OTA（Over-The-Air）固件升级的管理接口，覆盖升级标记管理、重启检查、metadata 校验、固件信息管理、目标固件 ID 设置、升级状态查询与回调注册。

**模块公共头文件**

```c
#include "include/middleware/services/bts/ble_mesh/ble_mesh_ota.h"
```

## 接口清单

| 接口名称 | 功能简述 |
| -------- | -------- |
| [ble_mesh_ota_get_upgrade_flag](#ble_mesh_ota_get_upgrade_flag) | 获取OTA升级标记 |
| [ble_mesh_ota_clear_upgrade_flag](#ble_mesh_ota_clear_upgrade_flag) | 清除OTA升级标记 |
| [ble_mesh_ota_add_firmware](#ble_mesh_ota_add_firmware) | 添加OTA固件信息 |
| [ble_mesh_ota_del_all_firmware](#ble_mesh_ota_del_all_firmware) | 删除已添加OTA固件信息 |
| [ble_mesh_ota_set_target_fwid](#ble_mesh_ota_set_target_fwid) | 设置目标节点的固件ID |
| [ble_mesh_ota_get_firmware_update_status](#ble_mesh_ota_get_firmware_update_status) | 获取目标节点固件升级的状态 |
| [ble_mesh_ota_register_callbacks](#ble_mesh_ota_register_callbacks) | 注册OTA回调接口 |

## Functions

### ble_mesh_ota_get_upgrade_flag <a id="ble_mesh_ota_get_upgrade_flag"></a>

```c
errcode_t ble_mesh_ota_get_upgrade_flag(uint8_t *upg_flag)
```

**声明头文件**

```c
#include "include/middleware/services/bts/ble_mesh/ble_mesh_ota.h"
```

**功能说明**

- 获取OTA升级标记，用于判断设备是否执行过OTA升级。

**前置条件**

- Mesh协议栈已通过 ble_mesh_enable 使能。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| upg_flag | uint8_t * | OTA升级标记出参指针 | 不为NULL |

**出参**

| 名称 | 数据类型 | 输出说明 |
| ---- | ---- | ---- |
| upg_flag | uint8_t * | OTA升级标记：0 表示未执行过OTA升级；1 表示已执行过OTA升级 |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| ERRCODE_BLE_MESH_SUCCESS：0 | 执行成功 | 查询成功 |
| Other | 其他错误码，参考 errcode_ble_mesh_t | 查询失败 |

### ble_mesh_ota_clear_upgrade_flag <a id="ble_mesh_ota_clear_upgrade_flag"></a>

```c
errcode_t ble_mesh_ota_clear_upgrade_flag(void)
```

**声明头文件**

```c
#include "include/middleware/services/bts/ble_mesh/ble_mesh_ota.h"
```

**功能说明**

- 清除OTA升级标记。

**前置条件**

- Mesh协议栈已通过 ble_mesh_enable 使能。

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| ERRCODE_BLE_MESH_SUCCESS：0 | 执行成功 | 升级标记清除成功 |
| Other | 其他错误码，参考 errcode_ble_mesh_t | 清除失败 |

### ble_mesh_ota_add_firmware <a id="ble_mesh_ota_add_firmware"></a>

```c
errcode_t ble_mesh_ota_add_firmware(const ble_mesh_dfu_firmware_info_t *fw_info)
```

**声明头文件**

```c
#include "include/middleware/services/bts/ble_mesh/ble_mesh_ota.h"
```

**功能说明**

- 添加OTA固件信息，作为分发方登记待升级固件的描述。

**前置条件**

- Mesh协议栈已通过 ble_mesh_enable 使能。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| fw_info | const ble_mesh_dfu_firmware_info_t * | OTA固件信息 | 不为NULL |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| ERRCODE_BLE_MESH_SUCCESS：0 | 执行成功 | 固件信息添加成功 |
| Other | 其他错误码，参考 errcode_ble_mesh_t | 添加失败 |

### ble_mesh_ota_del_all_firmware <a id="ble_mesh_ota_del_all_firmware"></a>

```c
errcode_t ble_mesh_ota_del_all_firmware(void)
```

**声明头文件**

```c
#include "include/middleware/services/bts/ble_mesh/ble_mesh_ota.h"
```

**功能说明**

- 删除已添加的全部OTA固件信息。

**前置条件**

- Mesh协议栈已通过 ble_mesh_enable 使能。

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| ERRCODE_BLE_MESH_SUCCESS：0 | 执行成功 | 固件信息删除成功 |
| Other | 其他错误码，参考 errcode_ble_mesh_t | 删除失败 |

### ble_mesh_ota_set_target_fwid <a id="ble_mesh_ota_set_target_fwid"></a>

```c
errcode_t ble_mesh_ota_set_target_fwid(const uint8_t *fwid, uint8_t fwid_len)
```

**声明头文件**

```c
#include "include/middleware/services/bts/ble_mesh/ble_mesh_ota.h"
```

**功能说明**

- 设置目标节点自身的固件ID，用于升级分发时的匹配。

**前置条件**

- Mesh协议栈已通过 ble_mesh_enable 使能。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| fwid | const uint8_t * | 目标节点固件ID | 不为NULL |
| fwid_len | uint8_t | 固件ID长度，单位：Bytes | 不大于 BLE_MESH_OTA_FWID_MAX_LEN（16） |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| ERRCODE_BLE_MESH_SUCCESS：0 | 执行成功 | 固件ID设置成功 |
| Other | 其他错误码，参考 errcode_ble_mesh_t | 设置失败 |

### ble_mesh_ota_get_firmware_update_status <a id="ble_mesh_ota_get_firmware_update_status"></a>

```c
ble_mesh_firmware_update_phase_t ble_mesh_ota_get_firmware_update_status(void)
```

**声明头文件**

```c
#include "include/middleware/services/bts/ble_mesh/ble_mesh_ota.h"
```

**功能说明**

- 获取目标节点当前固件升级的状态。

**前置条件**

- Mesh协议栈已通过 ble_mesh_enable 使能。

**返回值**

- 返回类型：ble_mesh_firmware_update_phase_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| BLE_MESH_FIRMWARE_UPDATE_IDLE：0x00 | 空闲状态 | 当前无固件升级 |
| BLE_MESH_FIRMWARE_UPDATE_TRANSFER_ERR：0x01 | BLOB传输失败 | 固件传输过程失败 |
| BLE_MESH_FIRMWARE_UPDATE_TRANSFER_ACTIVE：0x02 | BLOB传输中 | 正在接收固件 |
| BLE_MESH_FIRMWARE_UPDATE_VERIFY：0x03 | 升级校验中 | 固件校验过程执行中 |
| BLE_MESH_FIRMWARE_UPDATE_VERIFY_OK：0x04 | 升级校验完成 | 固件校验通过 |
| BLE_MESH_FIRMWARE_UPDATE_VERIFY_FAIL：0x05 | 升级校验失败 | 固件校验未通过 |
| BLE_MESH_FIRMWARE_UPDATE_APPLYING：0x06 | 固件生效中 | 新固件生效过程执行中 |
| BLE_MESH_FIRMWARE_UPDATE_RFU：0x07 | 预留 | 保留值 |

### ble_mesh_ota_register_callbacks <a id="ble_mesh_ota_register_callbacks"></a>

```c
errcode_t ble_mesh_ota_register_callbacks(const ble_mesh_ota_register_callbacks_t *func)
```

**声明头文件**

```c
#include "include/middleware/services/bts/ble_mesh/ble_mesh_ota.h"
```

**功能说明**

- 注册OTA回调接口，覆盖升级检查、metadata检查与升级状态上报三类回调。

**前置条件**

- 建议在 Mesh协议栈使能前注册，保证升级事件不丢失。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| func | const ble_mesh_ota_register_callbacks_t * | OTA相关回调接口注册结构体 | 不为NULL |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| ERRCODE_BLE_MESH_SUCCESS：0 | 执行成功 | 回调注册成功 |
| Other | 其他错误码，参考 errcode_ble_mesh_t | 注册失败 |

## Enumerations

### ble_mesh_firmware_update_phase_t <a id="enum_ble_mesh_firmware_update_phase_t"></a>

```c
typedef enum {
    BLE_MESH_FIRMWARE_UPDATE_IDLE              = 0x00,
    BLE_MESH_FIRMWARE_UPDATE_TRANSFER_ERR      = 0x01,
    BLE_MESH_FIRMWARE_UPDATE_TRANSFER_ACTIVE   = 0x02,
    BLE_MESH_FIRMWARE_UPDATE_VERIFY            = 0x03,
    BLE_MESH_FIRMWARE_UPDATE_VERIFY_OK         = 0x04,
    BLE_MESH_FIRMWARE_UPDATE_VERIFY_FAIL       = 0x05,
    BLE_MESH_FIRMWARE_UPDATE_APPLYING          = 0x06,
    BLE_MESH_FIRMWARE_UPDATE_RFU               = 0x07,
} ble_mesh_firmware_update_phase_t;
```

| 枚举成员 | 取值 | 描述 |
| ------- | ---- | ---- |
| BLE_MESH_FIRMWARE_UPDATE_IDLE | 0x00 | 空闲状态 |
| BLE_MESH_FIRMWARE_UPDATE_TRANSFER_ERR | 0x01 | BLOB传输失败 |
| BLE_MESH_FIRMWARE_UPDATE_TRANSFER_ACTIVE | 0x02 | BLOB传输中 |
| BLE_MESH_FIRMWARE_UPDATE_VERIFY | 0x03 | 升级校验中 |
| BLE_MESH_FIRMWARE_UPDATE_VERIFY_OK | 0x04 | 升级校验完成 |
| BLE_MESH_FIRMWARE_UPDATE_VERIFY_FAIL | 0x05 | 升级校验失败 |
| BLE_MESH_FIRMWARE_UPDATE_APPLYING | 0x06 | 固件生效中 |
| BLE_MESH_FIRMWARE_UPDATE_RFU | 0x07 | 预留 |

### ble_mesh_ota_upgrade_status_t <a id="enum_ble_mesh_ota_upgrade_status_t"></a>

```c
typedef enum {
    OTA_UPGRADE_START = 0x01,
    TRANSFER_START = 0x02,
    TRANSFER_END = 0x03,
    OTA_UPGRADE_END = 0x04,
} ble_mesh_ota_upgrade_status_t;
```

| 枚举成员 | 取值 | 描述 |
| ------- | ---- | ---- |
| OTA_UPGRADE_START | 0x01 | OTA升级开始 |
| TRANSFER_START | 0x02 | BLOCK传输开始 |
| TRANSFER_END | 0x03 | BLOCK传输结束 |
| OTA_UPGRADE_END | 0x04 | OTA升级结束 |

## Structures

### ble_mesh_dfu_firmware_info_t <a id="struct_ble_mesh_dfu_firmware_info_t"></a>

```c
typedef struct ble_mesh_dfu_firmware_info {
    uint32_t size;
    uint32_t fwid_len;
    uint32_t metadata_len;
    uint8_t fwid[BLE_MESH_OTA_FWID_MAX_LEN];
    uint8_t metadata[BLE_MESH_OTA_METADATA_MAX_LEN];
} ble_mesh_dfu_firmware_info_t;
```

**成员说明**

| 成员名称 | 数据类型 | 描述 |
| ------- | ------- | ---- |
| size | uint32_t | 固件大小 |
| fwid_len | uint32_t | 固件ID长度 |
| metadata_len | uint32_t | 固件metadata长度 |
| fwid | uint8_t[BLE_MESH_OTA_FWID_MAX_LEN] | 固件ID |
| metadata | uint8_t[BLE_MESH_OTA_METADATA_MAX_LEN] | 固件metadata |

### ble_mesh_ota_register_callbacks_t <a id="struct_ble_mesh_ota_register_callbacks_t"></a>

```c
typedef struct ble_mesh_ota_register_callbacks {
    ble_mesh_ota_upgrade_check_callback  upgrade_check_cb;
    ble_mesh_ota_metadata_check_callback metadata_check_cb;
    ble_mesh_ota_upgrade_status_callback ota_upgrade_status_cb;
} ble_mesh_ota_register_callbacks_t;
```

**成员说明**

| 成员名称 | 数据类型 | 描述 |
| ------- | ------- | ---- |
| upgrade_check_cb | ble_mesh_ota_upgrade_check_callback | 升级检查回调：返回 true 重启设备使新固件生效，返回 false 不重启 |
| metadata_check_cb | ble_mesh_ota_metadata_check_callback | metadata检查回调：返回 true 表示 metadata 检查合法，返回 false 表示检查不合法 |
| ota_upgrade_status_cb | ble_mesh_ota_upgrade_status_callback | OTA升级状态上报回调 |

## Macros

### BLE_MESH_OTA_FWID_MAX_LEN <a id="BLE_MESH_OTA_FWID_MAX_LEN"></a>

```c
#define BLE_MESH_OTA_FWID_MAX_LEN 16
```

### BLE_MESH_OTA_METADATA_MAX_LEN <a id="BLE_MESH_OTA_METADATA_MAX_LEN"></a>

```c
#define BLE_MESH_OTA_METADATA_MAX_LEN 32
```
