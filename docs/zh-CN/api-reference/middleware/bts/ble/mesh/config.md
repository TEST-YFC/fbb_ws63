# BLE Mesh Config

BLE Mesh Config 模块提供 BLE Mesh 节点的配置管理接口，覆盖默认 TTL（Time To Live）、消息传输参数、中继特性与模型组订阅地址的增删改查。

**模块公共头文件**

```c
#include "include/middleware/services/bts/ble_mesh/ble_mesh_config.h"
```

## 接口清单

| 接口名称 | 功能简述 |
| -------- | -------- |
| [ble_mesh_set_default_ttl](#ble_mesh_set_default_ttl) | 设置默认TTL |
| [ble_mesh_get_default_ttl](#ble_mesh_get_default_ttl) | 获取默认TTL |
| [ble_mesh_set_net_transmit](#ble_mesh_set_net_transmit) | 设置消息传输参数 |
| [ble_mesh_get_net_transmit](#ble_mesh_get_net_transmit) | 获取消息传输参数 |
| [ble_mesh_set_relay](#ble_mesh_set_relay) | 中继参数设置 |
| [ble_mesh_set_relay_state](#ble_mesh_set_relay_state) | 中继使能状态设置 |
| [ble_mesh_get_relay_transmit](#ble_mesh_get_relay_transmit) | 获取中继消息传输参数 |
| [ble_mesh_get_mod_sub_list_count](#ble_mesh_get_mod_sub_list_count) | 获取mod组订阅列表数量 |
| [ble_mesh_get_mod_sub_list](#ble_mesh_get_mod_sub_list) | 获取mod组订阅列表 |
| [ble_mesh_add_mod_sub_by_model_id](#ble_mesh_add_mod_sub_by_model_id) | 根据model id添加组订阅地址 |
| [ble_mesh_add_mod_sub_by_elem](#ble_mesh_add_mod_sub_by_elem) | 为指定元素地址下的所有model添加组订阅地址 |
| [ble_mesh_del_mod_sub_by_model_id](#ble_mesh_del_mod_sub_by_model_id) | 根据model id删除组订阅地址 |
| [ble_mesh_del_mod_sub_by_elem](#ble_mesh_del_mod_sub_by_elem) | 删除指定元素地址下的所有model的组订阅地址 |
| [ble_mesh_overwrite_mod_sub_by_model_id](#ble_mesh_overwrite_mod_sub_by_model_id) | 根据model id重写组订阅地址 |
| [ble_mesh_overwrite_mod_sub_by_elem](#ble_mesh_overwrite_mod_sub_by_elem) | 重写指定元素地址下的所有model的组订阅地址 |

## Functions

### ble_mesh_set_default_ttl <a id="ble_mesh_set_default_ttl"></a>

```c
errcode_t ble_mesh_set_default_ttl(uint8_t default_ttl)
```

**声明头文件**

```c
#include "include/middleware/services/bts/ble_mesh/ble_mesh_config.h"
```

**功能说明**

- 设置BLE Mesh报文的默认TTL（Time To Live）。

**前置条件**

- Mesh协议栈已通过ble_mesh_enable使能。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| default_ttl | uint8_t | 默认TTL | - |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| ERRCODE_BLE_MESH_SUCCESS：0 | 执行成功 | 默认TTL设置成功 |
| ERRCODE_BLE_MESH_NOT_READY：0x80006B01 | 执行状态未就绪 | Mesh协议栈未使能 |
| Other | 其他错误码，参考 errcode_ble_mesh_t | 协议栈底层设置失败 |

### ble_mesh_get_default_ttl <a id="ble_mesh_get_default_ttl"></a>

```c
uint8_t ble_mesh_get_default_ttl(void)
```

**声明头文件**

```c
#include "include/middleware/services/bts/ble_mesh/ble_mesh_config.h"
```

**功能说明**

- 获取BLE Mesh报文的默认TTL。

**前置条件**

- Mesh协议栈已通过ble_mesh_enable使能。

**返回值**

- 返回类型：uint8_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| - | 当前默认TTL值 | - |

### ble_mesh_set_net_transmit <a id="ble_mesh_set_net_transmit"></a>

```c
errcode_t ble_mesh_set_net_transmit(uint8_t count, uint16_t interval)
```

**声明头文件**

```c
#include "include/middleware/services/bts/ble_mesh/ble_mesh_config.h"
```

**功能说明**

- 设置网络消息传输参数，包括传输次数与传输间隔。

**前置条件**

- Mesh协议栈已通过ble_mesh_enable使能。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| count | uint8_t | 消息传输次数 | 0 ~ 7 |
| interval | uint16_t | 消息传输间隔 | - |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| ERRCODE_BLE_MESH_SUCCESS：0 | 执行成功 | 消息传输参数设置成功 |
| ERRCODE_BLE_MESH_NOT_READY：0x80006B01 | 执行状态未就绪 | Mesh协议栈未使能 |
| ERRCODE_BLE_MESH_PARAM_ERR：0x80006B02 | 参数错误 | count 超出取值范围 |

### ble_mesh_get_net_transmit <a id="ble_mesh_get_net_transmit"></a>

```c
errcode_t ble_mesh_get_net_transmit(uint8_t *count, uint16_t *interval)
```

**声明头文件**

```c
#include "include/middleware/services/bts/ble_mesh/ble_mesh_config.h"
```

**功能说明**

- 获取当前网络消息传输参数。

**前置条件**

- Mesh协议栈已通过ble_mesh_enable使能。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| count | uint8_t * | 消息传输次数出参指针 | 不为NULL |
| interval | uint16_t * | 消息传输间隔出参指针 | 不为NULL |

**出参**

| 名称 | 数据类型 | 输出说明 |
| ---- | ---- | ---- |
| count | uint8_t * | 消息传输次数 |
| interval | uint16_t * | 消息传输间隔 |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| ERRCODE_BLE_MESH_SUCCESS：0 | 执行成功 | 查询成功 |
| ERRCODE_BLE_MESH_PARAM_ERR：0x80006B02 | 参数错误 | count 或 interval 为NULL |

### ble_mesh_set_relay <a id="ble_mesh_set_relay"></a>

```c
errcode_t ble_mesh_set_relay(ble_mesh_feat_state_t state, uint8_t count, uint16_t interval)
```

**声明头文件**

```c
#include "include/middleware/services/bts/ble_mesh/ble_mesh_config.h"
```

**功能说明**

- 设置中继特性使能状态与中继消息重传参数。

**前置条件**

- Mesh协议栈已通过ble_mesh_enable使能。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| state | ble_mesh_feat_state_t | 中继使能状态 | BLE_MESH_FEATURE_DISABLED：0x00；<br>BLE_MESH_FEATURE_ENABLED：0x01；<br>BLE_MESH_FEATURE_UNSUPPORT：0x02。 |
| count | uint8_t | 中继消息重传次数 | 0 ~ 7 |
| interval | uint16_t | 中继消息传输间隔 | - |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| ERRCODE_BLE_MESH_SUCCESS：0 | 执行成功 | 中继参数设置成功 |
| ERRCODE_BLE_MESH_UNSUPPORTED：0x80006B03 | 功能不支持 | 中继特性未开启 |
| ERRCODE_BLE_MESH_NOT_READY：0x80006B01 | 执行状态未就绪 | Mesh协议栈未使能 |
| ERRCODE_BLE_MESH_PARAM_ERR：0x80006B02 | 参数错误 | count 超出取值范围 |

### ble_mesh_set_relay_state <a id="ble_mesh_set_relay_state"></a>

```c
errcode_t ble_mesh_set_relay_state(ble_mesh_feat_state_t state)
```

**声明头文件**

```c
#include "include/middleware/services/bts/ble_mesh/ble_mesh_config.h"
```

**功能说明**

- 设置中继特性使能状态，重传参数保持原值。

**前置条件**

- Mesh协议栈已通过ble_mesh_enable使能。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| state | ble_mesh_feat_state_t | 中继使能状态 | BLE_MESH_FEATURE_DISABLED：0x00；<br>BLE_MESH_FEATURE_ENABLED：0x01；<br>BLE_MESH_FEATURE_UNSUPPORT：0x02。 |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| ERRCODE_BLE_MESH_SUCCESS：0 | 执行成功 | 中继状态设置成功 |
| ERRCODE_BLE_MESH_UNSUPPORTED：0x80006B03 | 功能不支持 | 中继特性未开启 |
| Other | 其他错误码，参考 errcode_ble_mesh_t | 协议栈底层设置失败 |

### ble_mesh_get_relay_transmit <a id="ble_mesh_get_relay_transmit"></a>

```c
errcode_t ble_mesh_get_relay_transmit(uint8_t *count, uint16_t *interval)
```

**声明头文件**

```c
#include "include/middleware/services/bts/ble_mesh/ble_mesh_config.h"
```

**功能说明**

- 获取当前中继消息重传参数。

**前置条件**

- Mesh协议栈已通过ble_mesh_enable使能。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| count | uint8_t * | 中继消息重传次数出参指针 | 不为NULL |
| interval | uint16_t * | 中继消息传输间隔出参指针 | 不为NULL |

**出参**

| 名称 | 数据类型 | 输出说明 |
| ---- | ---- | ---- |
| count | uint8_t * | 中继消息重传次数 |
| interval | uint16_t * | 中继消息传输间隔 |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| ERRCODE_BLE_MESH_SUCCESS：0 | 执行成功 | 查询成功 |
| ERRCODE_BLE_MESH_UNSUPPORTED：0x80006B03 | 功能不支持 | 中继特性未开启 |
| ERRCODE_BLE_MESH_PARAM_ERR：0x80006B02 | 参数错误 | count 或 interval 为NULL |

### ble_mesh_get_mod_sub_list_count <a id="ble_mesh_get_mod_sub_list_count"></a>

```c
errcode_t ble_mesh_get_mod_sub_list_count(uint32_t mod_id, uint16_t *count)
```

**声明头文件**

```c
#include "include/middleware/services/bts/ble_mesh/ble_mesh_config.h"
```

**功能说明**

- 获取指定模型的组订阅地址数量。

**前置条件**

- Mesh协议栈已通过ble_mesh_enable使能。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| mod_id | uint32_t | 模型ID | - |

**出参**

| 名称 | 数据类型 | 输出说明 |
| ---- | ---- | ---- |
| count | uint16_t * | 组订阅地址数量 |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| ERRCODE_BLE_MESH_SUCCESS：0 | 执行成功 | 查询成功 |
| ERRCODE_BLE_MESH_NOT_READY：0x80006B01 | 执行状态未就绪 | Mesh协议栈未使能 |
| ERRCODE_BLE_MESH_PARAM_ERR：0x80006B02 | 参数错误 | count 为NULL |
| ERRCODE_BLE_MESH_MODEL_NOT_FOUND：0x80006B0D | 模型不存在 | mod_id 未匹配到模型 |

### ble_mesh_get_mod_sub_list <a id="ble_mesh_get_mod_sub_list"></a>

```c
errcode_t ble_mesh_get_mod_sub_list(uint32_t mod_id, uint16_t *list, uint16_t *count)
```

**声明头文件**

```c
#include "include/middleware/services/bts/ble_mesh/ble_mesh_config.h"
```

**功能说明**

- 获取指定模型的组订阅地址列表。

**前置条件**

- Mesh协议栈已通过ble_mesh_enable使能。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| mod_id | uint32_t | 模型ID | - |
| list | uint16_t * | 组订阅地址列表出参缓冲区 | 不为NULL |
| count | uint16_t * | 输入时为缓冲区容量，输出时为实际地址数量 | 不为NULL |

**出参**

| 名称 | 数据类型 | 输出说明 |
| ---- | ---- | ---- |
| list | uint16_t * | 组订阅地址列表 |
| count | uint16_t * | 实际组订阅地址数量 |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| ERRCODE_BLE_MESH_SUCCESS：0 | 执行成功 | 查询成功 |
| ERRCODE_BLE_MESH_NOT_READY：0x80006B01 | 执行状态未就绪 | Mesh协议栈未使能 |
| ERRCODE_BLE_MESH_PARAM_ERR：0x80006B02 | 参数错误 | list 或 count 为NULL |
| ERRCODE_BLE_MESH_MODEL_NOT_FOUND：0x80006B0D | 模型不存在 | mod_id 未匹配到模型 |

### ble_mesh_add_mod_sub_by_model_id <a id="ble_mesh_add_mod_sub_by_model_id"></a>

```c
errcode_t ble_mesh_add_mod_sub_by_model_id(uint16_t sub_addr, uint32_t mod_id)
```

**声明头文件**

```c
#include "include/middleware/services/bts/ble_mesh/ble_mesh_config.h"
```

**功能说明**

- 根据模型ID为指定模型添加组订阅地址。

**前置条件**

- Mesh协议栈已通过ble_mesh_enable使能。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| sub_addr | uint16_t | 组订阅地址 | 合法的组地址 |
| mod_id | uint32_t | 模型ID | - |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| ERRCODE_BLE_MESH_SUCCESS：0 | 执行成功 | 组订阅地址添加成功 |
| ERRCODE_BLE_MESH_NOT_READY：0x80006B01 | 执行状态未就绪 | Mesh协议栈未使能 |
| ERRCODE_BLE_MESH_PARAM_ERR：0x80006B02 | 参数错误 | sub_addr 不是合法组地址 |
| ERRCODE_BLE_MESH_MODEL_NOT_FOUND：0x80006B0D | 模型不存在 | mod_id 未匹配到模型 |

### ble_mesh_add_mod_sub_by_elem <a id="ble_mesh_add_mod_sub_by_elem"></a>

```c
errcode_t ble_mesh_add_mod_sub_by_elem(uint16_t sub_addr, uint16_t elem_addr)
```

**声明头文件**

```c
#include "include/middleware/services/bts/ble_mesh/ble_mesh_config.h"
```

**功能说明**

- 为指定元素地址下的所有模型添加组订阅地址。

**前置条件**

- Mesh协议栈已通过ble_mesh_enable使能。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| sub_addr | uint16_t | 组订阅地址 | 合法的组地址 |
| elem_addr | uint16_t | 元素地址 | - |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| ERRCODE_BLE_MESH_SUCCESS：0 | 执行成功 | 组订阅地址添加成功 |
| ERRCODE_BLE_MESH_NOT_READY：0x80006B01 | 执行状态未就绪 | Mesh协议栈未使能 |
| ERRCODE_BLE_MESH_PARAM_ERR：0x80006B02 | 参数错误 | sub_addr 不是合法组地址 |
| Other | 其他错误码，参考 errcode_ble_mesh_t | 元素不存在或添加失败 |

### ble_mesh_del_mod_sub_by_model_id <a id="ble_mesh_del_mod_sub_by_model_id"></a>

```c
errcode_t ble_mesh_del_mod_sub_by_model_id(uint16_t sub_addr, uint32_t mod_id)
```

**声明头文件**

```c
#include "include/middleware/services/bts/ble_mesh/ble_mesh_config.h"
```

**功能说明**

- 根据模型ID删除指定模型的组订阅地址。

**前置条件**

- Mesh协议栈已通过ble_mesh_enable使能。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| sub_addr | uint16_t | 组订阅地址 | 合法的组地址 |
| mod_id | uint32_t | 模型ID | - |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| ERRCODE_BLE_MESH_SUCCESS：0 | 执行成功 | 组订阅地址删除成功 |
| ERRCODE_BLE_MESH_NOT_READY：0x80006B01 | 执行状态未就绪 | Mesh协议栈未使能 |
| ERRCODE_BLE_MESH_PARAM_ERR：0x80006B02 | 参数错误 | sub_addr 不是合法组地址 |
| ERRCODE_BLE_MESH_MODEL_NOT_FOUND：0x80006B0D | 模型不存在 | mod_id 未匹配到模型 |

### ble_mesh_del_mod_sub_by_elem <a id="ble_mesh_del_mod_sub_by_elem"></a>

```c
errcode_t ble_mesh_del_mod_sub_by_elem(uint16_t sub_addr, uint16_t elem_addr)
```

**声明头文件**

```c
#include "include/middleware/services/bts/ble_mesh/ble_mesh_config.h"
```

**功能说明**

- 删除指定元素地址下所有模型的组订阅地址。

**前置条件**

- Mesh协议栈已通过ble_mesh_enable使能。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| sub_addr | uint16_t | 组订阅地址 | 合法的组地址 |
| elem_addr | uint16_t | 元素地址 | - |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| ERRCODE_BLE_MESH_SUCCESS：0 | 执行成功 | 组订阅地址删除成功 |
| ERRCODE_BLE_MESH_NOT_READY：0x80006B01 | 执行状态未就绪 | Mesh协议栈未使能 |
| ERRCODE_BLE_MESH_PARAM_ERR：0x80006B02 | 参数错误 | sub_addr 不是合法组地址 |
| Other | 其他错误码，参考 errcode_ble_mesh_t | 元素不存在或删除失败 |

### ble_mesh_overwrite_mod_sub_by_model_id <a id="ble_mesh_overwrite_mod_sub_by_model_id"></a>

```c
errcode_t ble_mesh_overwrite_mod_sub_by_model_id(uint16_t sub_addr, uint32_t mod_id)
```

**声明头文件**

```c
#include "include/middleware/services/bts/ble_mesh/ble_mesh_config.h"
```

**功能说明**

- 根据模型ID重写指定模型的组订阅地址（清空原有订阅列表后写入新地址）。

**前置条件**

- Mesh协议栈已通过ble_mesh_enable使能。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| sub_addr | uint16_t | 组订阅地址 | 合法的组地址 |
| mod_id | uint32_t | 模型ID | - |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| ERRCODE_BLE_MESH_SUCCESS：0 | 执行成功 | 组订阅地址重写成功 |
| ERRCODE_BLE_MESH_NOT_READY：0x80006B01 | 执行状态未就绪 | Mesh协议栈未使能 |
| ERRCODE_BLE_MESH_PARAM_ERR：0x80006B02 | 参数错误 | sub_addr 不是合法组地址 |
| ERRCODE_BLE_MESH_MODEL_NOT_FOUND：0x80006B0D | 模型不存在 | mod_id 未匹配到模型 |

### ble_mesh_overwrite_mod_sub_by_elem <a id="ble_mesh_overwrite_mod_sub_by_elem"></a>

```c
errcode_t ble_mesh_overwrite_mod_sub_by_elem(uint16_t sub_addr, uint16_t elem_addr)
```

**声明头文件**

```c
#include "include/middleware/services/bts/ble_mesh/ble_mesh_config.h"
```

**功能说明**

- 重写指定元素地址下所有模型的组订阅地址（清空原有订阅列表后写入新地址）。

**前置条件**

- Mesh协议栈已通过ble_mesh_enable使能。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| sub_addr | uint16_t | 组订阅地址 | 合法的组地址 |
| elem_addr | uint16_t | 元素地址 | - |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| ERRCODE_BLE_MESH_SUCCESS：0 | 执行成功 | 组订阅地址重写成功 |
| ERRCODE_BLE_MESH_NOT_READY：0x80006B01 | 执行状态未就绪 | Mesh协议栈未使能 |
| ERRCODE_BLE_MESH_PARAM_ERR：0x80006B02 | 参数错误 | sub_addr 不是合法组地址 |
| Other | 其他错误码，参考 errcode_ble_mesh_t | 元素不存在或重写失败 |

## Enumerations

### ble_mesh_feat_state_t <a id="enum_ble_mesh_feat_state_t"></a>

```c
typedef enum {
    BLE_MESH_FEATURE_DISABLED  = 0x00,
    BLE_MESH_FEATURE_ENABLED   = 0x01,
    BLE_MESH_FEATURE_UNSUPPORT = 0x02,
} ble_mesh_feat_state_t;
```

| 枚举成员 | 取值 | 描述 |
| ------- | ---- | ---- |
| BLE_MESH_FEATURE_DISABLED | 0x00 | 特性去使能 |
| BLE_MESH_FEATURE_ENABLED | 0x01 | 特性使能 |
| BLE_MESH_FEATURE_UNSUPPORT | 0x02 | 特性不支持 |
