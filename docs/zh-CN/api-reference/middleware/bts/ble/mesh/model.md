# BLE Mesh Model

BLE Mesh Model 模块提供 BLE Mesh 模型信息管理接口，覆盖设备模型信息的获取与 Composition 数据版本信息的更新。

**模块公共头文件**

```c
#include "include/middleware/services/bts/ble_mesh/ble_mesh_model.h"
```

## 接口清单

| 接口名称 | 功能简述 |
| -------- | -------- |
| [ble_mesh_mod_get_composition](#ble_mesh_mod_get_composition) | 获取指定设备的模型信息 |
| [ble_mesh_mod_update_vid](#ble_mesh_mod_update_vid) | 更新注册到composition中的版本信息 |

## Functions

### ble_mesh_mod_get_composition <a id="ble_mesh_mod_get_composition"></a>

```c
errcode_t ble_mesh_mod_get_composition(const ble_mesh_prov_net_info_t *net_info,
                                       ble_mesh_composition_callback func, uint8_t *status)
```

**声明头文件**

```c
#include "include/middleware/services/bts/ble_mesh/ble_mesh_model.h"
```

**功能说明**

- 获取指定设备的模型信息，模型信息通过注册的回调函数异步返回。

**前置条件**

- Mesh协议栈已通过 ble_mesh_enable 使能。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| net_info | const ble_mesh_prov_net_info_t * | mesh应用密钥信息 | 不为NULL |
| func | ble_mesh_composition_callback | 模型信息处理函数 | 回调内不能修改 comp 内容；协议栈调用完回调后会回收 comp 内容 |
| status | uint8_t * | 执行状态出参指针 | 不为NULL |

**出参**

| 名称 | 数据类型 | 输出说明 |
| ---- | ---- | ---- |
| status | uint8_t * | 执行状态 |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| ERRCODE_BLE_MESH_SUCCESS：0 | 执行成功 | 请求发起成功，模型信息经回调返回 |
| Other | 其他错误码，参考 errcode_ble_mesh_t | 请求发起失败 |

### ble_mesh_mod_update_vid <a id="ble_mesh_mod_update_vid"></a>

```c
void ble_mesh_mod_update_vid(uint16_t vid)
```

**声明头文件**

```c
#include "include/middleware/services/bts/ble_mesh/ble_mesh_model.h"
```

**功能说明**

- 更新注册到 Composition 数据中的产品软件版本信息。

**前置条件**

- Mesh协议栈已通过 ble_mesh_enable 使能。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| vid | uint16_t | 产品软件版本 | - |

## Type definitions

### ble_mesh_composition_callback <a id="typedef_ble_mesh_composition_callback"></a>

```c
typedef void (*ble_mesh_composition_callback)(ble_mesh_net_buff_t *comp);
```

**使用说明**

模型信息处理回调函数类型。Mesh 协议栈获取到模型信息后调用，应用在回调内解析 comp 载荷；回调返回后协议栈回收 comp 内容。
