# BLE Mesh Prov

BLE Mesh Prov 模块提供 BLE Mesh 配网管理接口，覆盖未配网设备初始化、配网器初始化、配网链路管理、远程配网扫描、节点离网、未入网 beacon 收发控制、入网状态与主地址查询、链路 ID 与配网方式设置。

**模块公共头文件**

```c
#include "include/middleware/services/bts/ble_mesh/ble_mesh_prov.h"
```

## 接口清单

| 接口名称 | 功能简述 |
| -------- | -------- |
| [ble_mesh_prov_enable](#ble_mesh_prov_enable) | 未配网设备初始化 |
| [ble_mesh_provisioner_enable](#ble_mesh_provisioner_enable) | 配网器初始化 |
| [ble_mesh_pb_adv_open](#ble_mesh_pb_adv_open) | 打开配网链路 |
| [ble_mesh_set_prov_addr](#ble_mesh_set_prov_addr) | 配网器指定待入网设备的mac地址 |
| [ble_mesh_pb_start_rmt_scan](#ble_mesh_pb_start_rmt_scan) | 开始远程配网扫描 |
| [ble_mesh_pb_start_rmt_ex_scan](#ble_mesh_pb_start_rmt_ex_scan) | 开始远程配网扩展扫描 |
| [ble_mesh_pb_rmt_adv_open](#ble_mesh_pb_rmt_adv_open) | 打开远程配网服务端和未入网节点的链路 |
| [ble_mesh_node_reset](#ble_mesh_node_reset) | 将已入网的mesh节点离网 |
| [ble_mesh_prov_start_unprov_beacon_send](#ble_mesh_prov_start_unprov_beacon_send) | 启动待入网设备发送未入网beacon |
| [ble_mesh_prov_stop_unprov_beacon_send](#ble_mesh_prov_stop_unprov_beacon_send) | 停止待入网设备发送未入网beacon |
| [ble_mesh_device_is_provisioned](#ble_mesh_device_is_provisioned) | 获取设备的入网状态 |
| [ble_mesh_get_primary_addr](#ble_mesh_get_primary_addr) | 获取设备的mesh主地址 |
| [ble_mesh_set_prov_link_id](#ble_mesh_set_prov_link_id) | 设置用于配网报文交互的链路ID |
| [ble_mesh_set_local_net_info](#ble_mesh_set_local_net_info) | 设置设备的本地网络信息 |
| [ble_mesh_set_prov_type](#ble_mesh_set_prov_type) | 设置设备的配网方式 |
| [ble_mesh_pb_stop_rmt_scan_local](#ble_mesh_pb_stop_rmt_scan_local) | 在远程配网服务节点停止远程配网扫描 |
| [ble_mesh_pb_start_rmt_scan_local](#ble_mesh_pb_start_rmt_scan_local) | 在远程配网服务节点启动远程配网扫描 |

## Functions

### ble_mesh_prov_enable <a id="ble_mesh_prov_enable"></a>

```c
errcode_t ble_mesh_prov_enable(ble_mesh_prov_bearer_t bearers)
```

**声明头文件**

```c
#include "include/middleware/services/bts/ble_mesh/ble_mesh_prov.h"
```

**功能说明**

- 未配网设备初始化，按指定承载类型开启配网能力。

**前置条件**

- BLE协议栈已使能。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| bearers | ble_mesh_prov_bearer_t | 配网承载类型 | BLE_MESH_PROV_ADV：BIT(0)；<br>BLE_MESH_PROV_GATT：BIT(1)。 |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| ERRCODE_BLE_MESH_SUCCESS：0 | 执行成功 | 配网初始化成功 |
| Other | 其他错误码，参考 errcode_ble_mesh_t | 初始化失败 |

### ble_mesh_provisioner_enable <a id="ble_mesh_provisioner_enable"></a>

```c
errcode_t ble_mesh_provisioner_enable(uint16_t addr, uint16_t net_idx, uint8_t flags, uint32_t iv_index)
```

**声明头文件**

```c
#include "include/middleware/services/bts/ble_mesh/ble_mesh_prov.h"
```

**功能说明**

- 配网器初始化，设置本端地址、网络密钥索引、配网标志与 IV 索引。

**前置条件**

- BLE协议栈已使能。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| addr | uint16_t | 本端地址 | - |
| net_idx | uint16_t | 网络密钥索引 | - |
| flags | uint8_t | 配网flags参数 | BLE_MESH_PROV_KEY_REFRESH_PHASE2：1（密钥刷新阶段2）；<br>BLE_MESH_PROV_IV_UPDATE_IN_PROGRESS：2（IV 更新中）。 |
| iv_index | uint32_t | IV索引 | - |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| ERRCODE_BLE_MESH_SUCCESS：0 | 执行成功 | 配网器初始化成功 |
| Other | 其他错误码，参考 errcode_ble_mesh_t | 初始化失败 |

### ble_mesh_pb_adv_open <a id="ble_mesh_pb_adv_open"></a>

```c
errcode_t ble_mesh_pb_adv_open(const uint8_t uuid[BLE_MESH_UUID_LEN], uint16_t net_idx, uint16_t addr)
```

**声明头文件**

```c
#include "include/middleware/services/bts/ble_mesh/ble_mesh_prov.h"
```

**功能说明**

- 打开与待入网设备的配网链路。

**前置条件**

- 配网器已通过[ble_mesh_provisioner_enable](#ble_mesh_provisioner_enable)初始化。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| uuid | const uint8_t[BLE_MESH_UUID_LEN] | 待入网设备UUID | 长度 BLE_MESH_UUID_LEN（16）字节 |
| net_idx | uint16_t | 网络密钥索引 | - |
| addr | uint16_t | mesh网络地址 | - |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| ERRCODE_BLE_MESH_SUCCESS：0 | 执行成功 | 配网链路打开成功 |
| Other | 其他错误码，参考 errcode_ble_mesh_t | 打开失败 |

### ble_mesh_set_prov_addr <a id="ble_mesh_set_prov_addr"></a>

```c
errcode_t ble_mesh_set_prov_addr(const bd_addr_t *addr)
```

**声明头文件**

```c
#include "include/middleware/services/bts/ble_mesh/ble_mesh_prov.h"
```

**功能说明**

- 配网器指定待入网设备的 MAC 地址。

**前置条件**

- 配网器已通过[ble_mesh_provisioner_enable](#ble_mesh_provisioner_enable)初始化。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| addr | const bd_addr_t * | 待入网设备的MAC地址 | 不为NULL |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| ERRCODE_BLE_MESH_SUCCESS：0 | 执行成功 | MAC地址设置成功 |
| Other | 其他错误码，参考 errcode_ble_mesh_t | 设置失败 |

### ble_mesh_pb_start_rmt_scan <a id="ble_mesh_pb_start_rmt_scan"></a>

```c
errcode_t ble_mesh_pb_start_rmt_scan(uint16_t net_idx, uint16_t addr, const uint8_t uuid[BLE_MESH_UUID_LEN], uint8_t items_limit, uint8_t timeout)
```

**声明头文件**

```c
#include "include/middleware/services/bts/ble_mesh/ble_mesh_prov.h"
```

**功能说明**

- 开始远程配网扫描，由远程配网服务端代为扫描待入网设备。

**前置条件**

- 远程配网服务端与配网器均已完成初始化。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| net_idx | uint16_t | 网络密钥索引 | - |
| addr | uint16_t | 远程配网服务端的mesh网络地址 | - |
| uuid | const uint8_t[BLE_MESH_UUID_LEN] | 待入网设备UUID | 长度 BLE_MESH_UUID_LEN（16）字节 |
| items_limit | uint8_t | 扫描结果个数限制 | - |
| timeout | uint8_t | 扫描超时时间 | - |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| ERRCODE_BLE_MESH_SUCCESS：0 | 执行成功 | 扫描启动成功 |
| Other | 其他错误码，参考 errcode_ble_mesh_t | 启动失败 |

### ble_mesh_pb_start_rmt_ex_scan <a id="ble_mesh_pb_start_rmt_ex_scan"></a>

```c
errcode_t ble_mesh_pb_start_rmt_ex_scan(uint16_t net_idx, uint16_t addr, const uint8_t *uuid, uint8_t timeout, ble_mesh_rmt_prov_ex_scan_t *ad_filter)
```

**声明头文件**

```c
#include "include/middleware/services/bts/ble_mesh/ble_mesh_prov.h"
```

**功能说明**

- 开始远程配网扩展扫描，支持按 AD 类型过滤扫描结果。

**前置条件**

- 远程配网服务端与配网器均已完成初始化。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| net_idx | uint16_t | 网络密钥索引 | - |
| addr | uint16_t | 远程配网服务端的mesh网络地址 | - |
| uuid | const uint8_t * | 待入网设备UUID | - |
| timeout | uint8_t | 扫描超时时间 | - |
| ad_filter | ble_mesh_rmt_prov_ex_scan_t * | ad过滤结构体 | 可为NULL |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| ERRCODE_BLE_MESH_SUCCESS：0 | 执行成功 | 扫描启动成功 |
| Other | 其他错误码，参考 errcode_ble_mesh_t | 启动失败 |

### ble_mesh_pb_rmt_adv_open <a id="ble_mesh_pb_rmt_adv_open"></a>

```c
errcode_t ble_mesh_pb_rmt_adv_open(
    const uint8_t uuid[BLE_MESH_UUID_LEN], uint16_t net_idx, uint16_t rmt_addr, uint16_t prov_addr, uint8_t nppi)
```

**声明头文件**

```c
#include "include/middleware/services/bts/ble_mesh/ble_mesh_prov.h"
```

**功能说明**

- 打开远程配网服务端和未入网节点的配网链路。

**前置条件**

- 远程配网服务端已完成初始化。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| uuid | const uint8_t[BLE_MESH_UUID_LEN] | 待入网设备UUID | 指定了 uuid 时 nppi 不生效；uuid 为NULL时 nppi 必选 |
| net_idx | uint16_t | 网络密钥索引 | - |
| rmt_addr | uint16_t | 远程配网服务端的mesh网络地址 | - |
| prov_addr | uint16_t | 未入网节点分配的mesh地址 | - |
| nppi | uint8_t | 节点配网协议接口 | BLE_MESH_RMT_PROV_NODE_REFRESH_DEVKEY：0x00（设备密钥刷新流程）；<br>BLE_MESH_RMT_PROV_NODE_REFRESH_ADDR：0x01（节点地址刷新流程）；<br>BLE_MESH_RMT_PROV_NODE_REFRESH_COMPOSITION：0x02（节点composition刷新流程）。 |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| ERRCODE_BLE_MESH_SUCCESS：0 | 执行成功 | 链路打开成功 |
| Other | 其他错误码，参考 errcode_ble_mesh_t | 打开失败 |

### ble_mesh_node_reset <a id="ble_mesh_node_reset"></a>

```c
errcode_t ble_mesh_node_reset(void)
```

**声明头文件**

```c
#include "include/middleware/services/bts/ble_mesh/ble_mesh_prov.h"
```

**功能说明**

- 将已入网的 mesh 节点离网。

**前置条件**

- 本设备已入网。

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| ERRCODE_BLE_MESH_SUCCESS：0 | 执行成功 | 离网请求发起成功，离网结果通过注册的节点重置回调上报 |
| Other | 其他错误码，参考 errcode_ble_mesh_t | 请求失败 |

### ble_mesh_prov_start_unprov_beacon_send <a id="ble_mesh_prov_start_unprov_beacon_send"></a>

```c
errcode_t ble_mesh_prov_start_unprov_beacon_send(void)
```

**声明头文件**

```c
#include "include/middleware/services/bts/ble_mesh/ble_mesh_prov.h"
```

**功能说明**

- 启动待入网设备发送未入网 beacon。

**前置条件**

- 本设备已完成未配网设备初始化。

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| ERRCODE_BLE_MESH_SUCCESS：0 | 执行成功 | beacon 发送启动成功 |
| Other | 其他错误码，参考 errcode_ble_mesh_t | 启动失败 |

### ble_mesh_prov_stop_unprov_beacon_send <a id="ble_mesh_prov_stop_unprov_beacon_send"></a>

```c
errcode_t ble_mesh_prov_stop_unprov_beacon_send(void)
```

**声明头文件**

```c
#include "include/middleware/services/bts/ble_mesh/ble_mesh_prov.h"
```

**功能说明**

- 停止待入网设备发送未入网 beacon。

**前置条件**

- 已通过[ble_mesh_prov_start_unprov_beacon_send](#ble_mesh_prov_start_unprov_beacon_send)启动 beacon 发送。

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| ERRCODE_BLE_MESH_SUCCESS：0 | 执行成功 | beacon 发送停止成功 |
| Other | 其他错误码，参考 errcode_ble_mesh_t | 停止失败 |

### ble_mesh_device_is_provisioned <a id="ble_mesh_device_is_provisioned"></a>

```c
bool ble_mesh_device_is_provisioned(void)
```

**声明头文件**

```c
#include "include/middleware/services/bts/ble_mesh/ble_mesh_prov.h"
```

**功能说明**

- 获取设备的入网状态。

**前置条件**

- BLE协议栈已使能。

**返回值**

- 返回类型：bool

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| true | 已入网 | 设备已完成配网 |
| false | 未配网 | 设备尚未入网 |

### ble_mesh_get_primary_addr <a id="ble_mesh_get_primary_addr"></a>

```c
uint16_t ble_mesh_get_primary_addr(void)
```

**声明头文件**

```c
#include "include/middleware/services/bts/ble_mesh/ble_mesh_prov.h"
```

**功能说明**

- 获取设备的 mesh 主地址。

**前置条件**

- 本设备已入网。

**返回值**

- 返回类型：uint16_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| - | 设备mesh主地址 | - |

### ble_mesh_set_prov_link_id <a id="ble_mesh_set_prov_link_id"></a>

```c
errcode_t ble_mesh_set_prov_link_id(uint32_t link_id, bool is_filter)
```

**声明头文件**

```c
#include "include/middleware/services/bts/ble_mesh/ble_mesh_prov.h"
```

**功能说明**

- 设置用于配网报文交互的链路ID。设置后只会接收对应链路ID的配网广播。

**前置条件**

- 配网流程尚未开始。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| link_id | uint32_t | 链路ID | - |
| is_filter | bool | 是否过滤配网广播数据 | true：只接收对应链路ID的配网广播；false：不过滤 |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| ERRCODE_BLE_MESH_SUCCESS：0 | 执行成功 | 链路ID设置成功 |
| Other | 其他错误码，参考 errcode_ble_mesh_t | 设置失败 |

### ble_mesh_set_local_net_info <a id="ble_mesh_set_local_net_info"></a>

```c
errcode_t ble_mesh_set_local_net_info(ble_mesh_local_net_info_t *net_info)
```

**声明头文件**

```c
#include "include/middleware/services/bts/ble_mesh/ble_mesh_prov.h"
```

**功能说明**

- 设置设备的本地网络信息，包含地址、密钥与 IV 索引。

**前置条件**

- BLE协议栈已使能。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| net_info | [ble_mesh_local_net_info_t](#struct_ble_mesh_local_net_info_t) * | 设备的本地网络信息 | 不为NULL |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| ERRCODE_BLE_MESH_SUCCESS：0 | 执行成功 | 本地网络信息设置成功 |
| Other | 其他错误码，参考 errcode_ble_mesh_t | 设置失败 |

### ble_mesh_set_prov_type <a id="ble_mesh_set_prov_type"></a>

```c
errcode_t ble_mesh_set_prov_type(ble_mesh_prov_type_t prov_type)
```

**声明头文件**

```c
#include "include/middleware/services/bts/ble_mesh/ble_mesh_prov.h"
```

**功能说明**

- 设置设备的配网方式。

**前置条件**

- 配网流程尚未开始。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| prov_type | ble_mesh_prov_type_t | 配网方式 | BLE_MESH_PROV_TYPE_SIG_MESH：1（Sig mesh标准配网）；<br>BLE_MESH_PROV_TYPE_CUSTOM：2（用户自定义配网）。 |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| ERRCODE_BLE_MESH_SUCCESS：0 | 执行成功 | 配网方式设置成功 |
| Other | 其他错误码，参考 errcode_ble_mesh_t | 设置失败 |

### ble_mesh_pb_stop_rmt_scan_local <a id="ble_mesh_pb_stop_rmt_scan_local"></a>

```c
errcode_t ble_mesh_pb_stop_rmt_scan_local(void)
```

**声明头文件**

```c
#include "include/middleware/services/bts/ble_mesh/ble_mesh_prov.h"
```

**功能说明**

- 在远程配网服务节点，停止远程配网扫描。

**前置条件**

- 本机为远程配网服务节点，且已通过[ble_mesh_pb_start_rmt_scan_local](#ble_mesh_pb_start_rmt_scan_local)启动扫描。

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| ERRCODE_BLE_MESH_SUCCESS：0 | 执行成功 | 扫描停止成功 |
| Other | 其他错误码，参考 errcode_ble_mesh_t | 停止失败 |

### ble_mesh_pb_start_rmt_scan_local <a id="ble_mesh_pb_start_rmt_scan_local"></a>

```c
errcode_t ble_mesh_pb_start_rmt_scan_local(uint16_t net_index, uint16_t addr, const uint8_t uuid[BLE_MESH_UUID_LEN], uint8_t items_limit, uint8_t timeout)
```

**声明头文件**

```c
#include "include/middleware/services/bts/ble_mesh/ble_mesh_prov.h"
```

**功能说明**

- 在远程配网服务节点，启动远程配网扫描；UUID 为全 0 时扫描全部未入网设备。

**前置条件**

- 本机为远程配网服务节点。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| net_index | uint16_t | 网络密钥索引 | - |
| addr | uint16_t | 远程配网客户端的mesh网络地址 | - |
| uuid | const uint8_t[BLE_MESH_UUID_LEN] | 待入网设备UUID | 全 0 表示扫描全部未入网设备 |
| items_limit | uint8_t | 扫描结果个数限制 | - |
| timeout | uint8_t | 扫描超时时间 | - |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| ERRCODE_BLE_MESH_SUCCESS：0 | 执行成功 | 扫描启动成功 |
| Other | 其他错误码，参考 errcode_ble_mesh_t | 启动失败 |
## Enumerations

### ble_mesh_prov_bearer_t <a id="enum_ble_mesh_prov_bearer_t"></a>

```c
typedef enum {
    BLE_MESH_PROV_ADV = BIT(0),
    BLE_MESH_PROV_GATT = BIT(1),
} ble_mesh_prov_bearer_t;
```

| 枚举成员 | 取值 | 描述 |
| ------- | ---- | ---- |
| BLE_MESH_PROV_ADV | BIT(0) | 广播承载 |
| BLE_MESH_PROV_GATT | BIT(1) | GATT承载 |

### ble_mesh_prov_flags_t <a id="enum_ble_mesh_prov_flags_t"></a>

```c
typedef enum {
    BLE_MESH_PROV_KEY_REFRESH_PHASE2 = 1,
    BLE_MESH_PROV_IV_UPDATE_IN_PROGRESS = 2,
} ble_mesh_prov_flags_t;
```

| 枚举成员 | 取值 | 描述 |
| ------- | ---- | ---- |
| BLE_MESH_PROV_KEY_REFRESH_PHASE2 | 1 | 密钥刷新阶段2 |
| BLE_MESH_PROV_IV_UPDATE_IN_PROGRESS | 2 | IV 更新中 |

### ble_mesh_rmt_prov_node_refresh_t <a id="enum_ble_mesh_rmt_prov_node_refresh_t"></a>

```c
typedef enum {
    BLE_MESH_RMT_PROV_NODE_REFRESH_DEVKEY = 0x00,
    BLE_MESH_RMT_PROV_NODE_REFRESH_ADDR = 0x01,
    BLE_MESH_RMT_PROV_NODE_REFRESH_COMPOSITION = 0x02,
} ble_mesh_rmt_prov_node_refresh_t;
```

| 枚举成员 | 取值 | 描述 |
| ------- | ---- | ---- |
| BLE_MESH_RMT_PROV_NODE_REFRESH_DEVKEY | 0x00 | 设备密钥刷新流程 |
| BLE_MESH_RMT_PROV_NODE_REFRESH_ADDR | 0x01 | 节点地址刷新流程 |
| BLE_MESH_RMT_PROV_NODE_REFRESH_COMPOSITION | 0x02 | 节点composition刷新流程 |

### ble_mesh_prov_type_t <a id="enum_ble_mesh_prov_type_t"></a>

```c
typedef enum {
    BLE_MESH_PROV_TYPE_SIG_MESH = 1,
    BLE_MESH_PROV_TYPE_CUSTOM = 2,
} ble_mesh_prov_type_t;
```

| 枚举成员 | 取值 | 描述 |
| ------- | ---- | ---- |
| BLE_MESH_PROV_TYPE_SIG_MESH | 1 | Sig mesh标准配网 |
| BLE_MESH_PROV_TYPE_CUSTOM | 2 | 用户自定义配网 |

## Structures

### ble_mesh_rmt_prov_ex_scan_t <a id="struct_ble_mesh_rmt_prov_ex_scan_t"></a>

```c
typedef struct ble_mesh_rmt_prov_ex_scan {
    uint8_t ad_count;
    uint8_t ad_type[BLE_MESH_RMT_PROV_EX_SCAN_AD_TYPE_LEN];
} ble_mesh_rmt_prov_ex_scan_t;
```

**成员说明**

| 成员名称 | 数据类型 | 描述 |
| ------- | ------- | ---- |
| ad_count | uint8_t | 远程配网扩展扫描的AD数量 |
| ad_type | uint8_t[BLE_MESH_RMT_PROV_EX_SCAN_AD_TYPE_LEN] | 远程配网扩展扫描的AD类型 |

### ble_mesh_local_net_info_t <a id="struct_ble_mesh_local_net_info_t"></a>

```c
typedef struct {
    uint16_t addr;
    uint16_t net_idx;
    uint8_t net_key[BLE_MESH_NET_KEY_LEN];
    uint8_t dev_key[BLE_MESH_DEV_KEY_LEN];
    uint32_t iv_idx;
    uint8_t flags;
} ble_mesh_local_net_info_t;
```

**成员说明**

| 成员名称 | 数据类型 | 描述 |
| ------- | ------- | ---- |
| addr | uint16_t | 本地单播地址 |
| net_idx | uint16_t | 本地网络Key索引 |
| net_key | uint8_t[BLE_MESH_NET_KEY_LEN] | 本地网络key |
| dev_key | uint8_t[BLE_MESH_DEV_KEY_LEN] | 本地设备key |
| iv_idx | uint32_t | 本地当前IV索引 |
| flags | uint8_t | 本地密钥更新标志和IV更新标志 |

### ble_mesh_prov_t <a id="struct_ble_mesh_prov_t"></a>

```c
typedef struct ble_mesh_prov {
    uint8_t static_value_len;
    uint8_t *static_auth_value;
    const char *uri;
    ble_mesh_unprov_beacon_recv_callback unprovisioned_beacon_recv;
    ble_mesh_rmt_unprov_beacon_recv_callback rmt_unprovisioned_beacon_recv;
    ble_mesh_link_open_callback  link_open;
    ble_mesh_link_close_callback link_close;
    ble_mesh_prov_complete_callback provisioned_complete;
    ble_mesh_node_reset_callback reset;
    ble_mesh_node_added_callback node_added;
} ble_mesh_prov_t;
```

**成员说明**

| 成员名称 | 数据类型 | 描述 |
| ------- | ------- | ---- |
| static_value_len | uint8_t | 静态OOB鉴权数据长度 |
| static_auth_value | uint8_t * | 静态OOB鉴权数据 |
| uri | const char * | uri hash 值 |
| unprovisioned_beacon_recv | ble_mesh_unprov_beacon_recv_callback | 收到未入网beacon报文回调函数；回调运行于 mesh_service 线程，不能阻塞或长时间等待 |
| rmt_unprovisioned_beacon_recv | ble_mesh_rmt_unprov_beacon_recv_callback | 收到远程配网设备未入网beacon报文回调函数；回调运行于 mesh_service 线程，不能阻塞或长时间等待 |
| link_open | ble_mesh_link_open_callback | mesh 链路打开回调 |
| link_close | ble_mesh_link_close_callback | mesh 链路关闭回调 |
| provisioned_complete | ble_mesh_prov_complete_callback | 配网完成回调 |
| reset | ble_mesh_node_reset_callback | mesh节点重置回调函数 |
| node_added | ble_mesh_node_added_callback | mesh节点增加回调函数 |

## Macros

### BLE_MESH_RMT_PROV_EX_SCAN_AD_TYPE_LEN <a id="BLE_MESH_RMT_PROV_EX_SCAN_AD_TYPE_LEN"></a>

```c
#define BLE_MESH_RMT_PROV_EX_SCAN_AD_TYPE_LEN (16)
```
