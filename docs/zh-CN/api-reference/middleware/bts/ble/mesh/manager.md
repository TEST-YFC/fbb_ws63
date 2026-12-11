# BLE Mesh Manager

BLE Mesh Manager 模块提供 BLE Mesh 协议栈的使能、去使能与状态查询接口，是应用使用 BLE Mesh 功能的入口。

**模块公共头文件**

```c
#include "include/middleware/services/bts/ble_mesh/ble_mesh_manager.h"
```

## 接口清单

| 接口名称 | 功能简述 |
| -------- | -------- |
| [ble_mesh_enable](#ble_mesh_enable) | 使能MESH协议栈 |
| [ble_mesh_disable](#ble_mesh_disable) | 去使能MESH协议栈 |
| [ble_mesh_is_enable](#ble_mesh_is_enable) | 判断Mesh协议栈是否已经使能 |

## Functions

### ble_mesh_enable <a id="ble_mesh_enable"></a>

```c
errcode_t ble_mesh_enable(uint8_t uuid[BLE_MESH_UUID_LEN], const ble_mesh_prov_t *prov, ble_mesh_prov_bearer_t bearers)
```

**声明头文件**

```c
#include "include/middleware/services/bts/ble_mesh/ble_mesh_manager.h"
```

**功能说明**

- 初始化并使能BLE Mesh协议栈。
- 完成协议栈适配层、模型与配网管理模块的初始化，并按传入的承载类型开启配网。

**前置条件**

- BLE协议栈已使能。
- 当前Mesh协议栈未处于使能状态（已使能时返回状态错误）。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| uuid | uint8_t[BLE_MESH_UUID_LEN] | 设备UUID（Universally Unique Identifier），用于配网流程 | 长度 BLE_MESH_UUID_LEN（16）字节的数组 |
| prov | const ble_mesh_prov_t * | 配网流程信息 | 不为NULL |
| bearers | ble_mesh_prov_bearer_t | 配网承载类型 | BLE_MESH_PROV_ADV：BIT(0)；<br>BLE_MESH_PROV_GATT：BIT(1)。 |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| ERRCODE_BLE_MESH_SUCCESS：0 | 执行成功 | Mesh协议栈使能成功 |
| Other | 其他错误码，参考 errcode_ble_mesh_t | 执行失败 |

**参考案例**

- `src/application/samples/bt/ble/mesh/mesh_device/src/ble_mesh_sample_init.c`
- `src/application/samples/bt/ble/mesh/provisioner_adv/src/ble_mesh_sample_init.c`

### ble_mesh_disable <a id="ble_mesh_disable"></a>

```c
errcode_t ble_mesh_disable(void)
```

**声明头文件**

```c
#include "include/middleware/services/bts/ble_mesh/ble_mesh_manager.h"
```

**功能说明**

- 去使能BLE Mesh协议栈。
- 关闭配网流程并释放协议栈初始化时申请的资源。

**前置条件**

- BLE协议栈已使能。

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| ERRCODE_BLE_MESH_SUCCESS：0 | 执行成功 | Mesh协议栈去使能成功；协议栈未使能时直接返回成功 |
| Other | 其他错误码，参考 errcode_ble_mesh_t | 执行失败 |

**参考案例**

- `src/application/samples/bt/ble/mesh/mesh_device/src/ble_mesh_sample_init.c`

### ble_mesh_is_enable <a id="ble_mesh_is_enable"></a>

```c
bool ble_mesh_is_enable(void)
```

**声明头文件**

```c
#include "include/middleware/services/bts/ble_mesh/ble_mesh_manager.h"
```

**功能说明**

- 查询BLE Mesh协议栈当前的使能状态。

**前置条件**

- BLE协议栈已使能。

**返回值**

- 返回类型：bool

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| true | Mesh协议栈已经使能 | 已通过[ble_mesh_enable](#ble_mesh_enable)使能成功 |
| false | Mesh协议栈未使能 | 尚未使能或已通过[ble_mesh_disable](#ble_mesh_disable)去使能 |
