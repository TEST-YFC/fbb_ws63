# BLE Mesh SM

BLE Mesh SM 模块提供 BLE Mesh 密钥安全管理接口，覆盖应用密钥的添加、模型的应用密钥绑定（标准模型与厂商模型）、本地应用密钥设置与设备密钥更新。

**模块公共头文件**

```c
#include "include/middleware/services/bts/ble_mesh/ble_mesh_sm.h"
```

## 接口清单

| 接口名称 | 功能简述 |
| -------- | -------- |
| [ble_mesh_cfg_add_app_key](#ble_mesh_cfg_add_app_key) | 给mesh设备添加应用密钥 |
| [ble_mesh_cfg_mod_bind_app_key](#ble_mesh_cfg_mod_bind_app_key) | 给mesh设备指定标准模型绑定应用密钥 |
| [ble_mesh_cfg_vnd_mod_bind_app_key](#ble_mesh_cfg_vnd_mod_bind_app_key) | 给mesh设备指定vnd模型绑定应用密钥 |
| [ble_mesh_cfg_add_local_app_key](#ble_mesh_cfg_add_local_app_key) | 设置设备的本地应用密钥 |
| [ble_mesh_cfg_update_dev_key](#ble_mesh_cfg_update_dev_key) | 更新设备密钥 |

## Functions

### ble_mesh_cfg_add_app_key <a id="ble_mesh_cfg_add_app_key"></a>

```c
errcode_t ble_mesh_cfg_add_app_key(const ble_mesh_prov_net_info_t *net_info, uint8_t *status)
```

**声明头文件**

```c
#include "include/middleware/services/bts/ble_mesh/ble_mesh_sm.h"
```

**功能说明**

- 给 mesh 设备添加应用密钥。

**前置条件**

- Mesh协议栈已通过 ble_mesh_enable 使能。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| net_info | const ble_mesh_prov_net_info_t * | mesh应用密钥信息 | 不为NULL |

**出参**

| 名称 | 数据类型 | 输出说明 |
| ---- | ---- | ---- |
| status | uint8_t * | 执行状态 |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| ERRCODE_BLE_MESH_SUCCESS：0 | 执行成功 | 应用密钥添加成功 |
| Other | 其他错误码，参考 errcode_ble_mesh_t | 添加失败 |

### ble_mesh_cfg_mod_bind_app_key <a id="ble_mesh_cfg_mod_bind_app_key"></a>

```c
errcode_t ble_mesh_cfg_mod_bind_app_key(const ble_mesh_prov_net_info_t *net_info, uint16_t mod_id, uint8_t *status)
```

**声明头文件**

```c
#include "include/middleware/services/bts/ble_mesh/ble_mesh_sm.h"
```

**功能说明**

- 给 mesh 设备指定标准模型绑定应用密钥。

**前置条件**

- Mesh协议栈已通过 ble_mesh_enable 使能。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| net_info | const ble_mesh_prov_net_info_t * | mesh应用密钥信息 | 不为NULL |
| mod_id | uint16_t | mesh模型ID | - |

**出参**

| 名称 | 数据类型 | 输出说明 |
| ---- | ---- | ---- |
| status | uint8_t * | 执行状态 |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| ERRCODE_BLE_MESH_SUCCESS：0 | 执行成功 | 应用密钥绑定成功 |
| Other | 其他错误码，参考 errcode_ble_mesh_t | 绑定失败 |

### ble_mesh_cfg_vnd_mod_bind_app_key <a id="ble_mesh_cfg_vnd_mod_bind_app_key"></a>

```c
errcode_t ble_mesh_cfg_vnd_mod_bind_app_key(const ble_mesh_prov_net_info_t *net_info, uint16_t mod_id,
                                            uint16_t cid, uint8_t *status)
```

**声明头文件**

```c
#include "include/middleware/services/bts/ble_mesh/ble_mesh_sm.h"
```

**功能说明**

- 给 mesh 设备指定厂商模型绑定应用密钥。

**前置条件**

- Mesh协议栈已通过 ble_mesh_enable 使能。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| net_info | const ble_mesh_prov_net_info_t * | mesh应用密钥信息 | 不为NULL |
| mod_id | uint16_t | mesh模型ID | - |
| cid | uint16_t | mesh厂商ID | - |

**出参**

| 名称 | 数据类型 | 输出说明 |
| ---- | ---- | ---- |
| status | uint8_t * | 执行状态 |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| ERRCODE_BLE_MESH_SUCCESS：0 | 执行成功 | 应用密钥绑定成功 |
| Other | 其他错误码，参考 errcode_ble_mesh_t | 绑定失败 |

### ble_mesh_cfg_add_local_app_key <a id="ble_mesh_cfg_add_local_app_key"></a>

```c
errcode_t ble_mesh_cfg_add_local_app_key(uint16_t app_idx, uint16_t net_idx,
                                         const uint8_t app_key[BLE_MESH_APP_KEY_LEN])
```

**声明头文件**

```c
#include "include/middleware/services/bts/ble_mesh/ble_mesh_sm.h"
```

**功能说明**

- 设置设备的本地应用密钥。

**前置条件**

- Mesh协议栈已通过 ble_mesh_enable 使能。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| app_idx | uint16_t | 应用密钥索引 | - |
| net_idx | uint16_t | 网络密钥索引 | - |
| app_key | const uint8_t[BLE_MESH_APP_KEY_LEN] | 应用密钥 | 长度 BLE_MESH_APP_KEY_LEN（16）字节 |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| ERRCODE_BLE_MESH_SUCCESS：0 | 执行成功 | 本地应用密钥设置成功 |
| Other | 其他错误码，参考 errcode_ble_mesh_t | 设置失败 |

### ble_mesh_cfg_update_dev_key <a id="ble_mesh_cfg_update_dev_key"></a>

```c
errcode_t ble_mesh_cfg_update_dev_key(const uint8_t dev_key[BLE_MESH_DEV_KEY_LEN], bool active)
```

**声明头文件**

```c
#include "include/middleware/services/bts/ble_mesh/ble_mesh_sm.h"
```

**功能说明**

- 更新设备密钥。

**前置条件**

- Mesh协议栈已通过 ble_mesh_enable 使能。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| dev_key | const uint8_t[BLE_MESH_DEV_KEY_LEN] | 设备密钥 | 长度 BLE_MESH_DEV_KEY_LEN（16）字节 |
| active | bool | 是否立即生效 | true：立即生效；false：暂不生效 |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| ERRCODE_BLE_MESH_SUCCESS：0 | 执行成功 | 设备密钥更新成功 |
| Other | 其他错误码，参考 errcode_ble_mesh_t | 更新失败 |
