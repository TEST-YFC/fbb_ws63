# SLE Mesh Service

SLE Mesh Service 模块提供 SLE Mesh 网络的服务管理接口，覆盖服务实例注册、服务订阅组的创建与释放、订阅成员管理、服务属性值变更（本节点/单播/组播）、发布订阅关系配置、服务信息查询与回调注册。

**模块公共头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_sdk_service.h"
```

## 接口清单

| 接口名称 | 功能简述 |
| -------- | -------- |
| [sle_mesh_register_service_instance](#sle_mesh_register_service_instance) | 注册服务实例 |
| [sle_mesh_create_subscribe_group](#sle_mesh_create_subscribe_group) | 创建服务订阅组 |
| [sle_mesh_release_subscribe_group](#sle_mesh_release_subscribe_group) | 释放服务订阅组 |
| [sle_mesh_add_subscribe_member](#sle_mesh_add_subscribe_member) | 向订阅组添加成员 |
| [sle_mesh_del_subscribe_member](#sle_mesh_del_subscribe_member) | 从订阅组删除成员 |
| [sle_mesh_service_property_write](#sle_mesh_service_property_write) | 服务实例属性值变更 |
| [sle_mesh_property_change_unicast](#sle_mesh_property_change_unicast) | 服务实例属性值变更单播消息 |
| [sle_mesh_property_change_multicast](#sle_mesh_property_change_multicast) | 服务实例属性值变更多播消息 |
| [sle_mesh_publish_config_unicast](#sle_mesh_publish_config_unicast) | 配置单播服务发布、订阅关系 |
| [sle_mesh_publish_config_multicast](#sle_mesh_publish_config_multicast) | 配置组播服务发布、订阅关系 |
| [sle_mesh_sdk_service_query](#sle_mesh_sdk_service_query) | 查询服务信息 |
| [sle_mesh_sdk_service_callback_register](#sle_mesh_sdk_service_callback_register) | 注册服务订阅组相关回调 |

## Functions

### sle_mesh_register_service_instance <a id="sle_mesh_register_service_instance"></a>

```c
errcode_t sle_mesh_register_service_instance(sle_mesh_service_instance_t *service)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_sdk_service.h"
```

**功能说明**

- 注册服务实例。

**前置条件**

- 任意服务节点同步执行。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| service | [sle_mesh_service_instance_t](#struct_sle_mesh_service_instance_t) * | 服务实例信息 | 不为NULL |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码，参考 errcode_sle_mesh_t（当前实现位于预编译库，无法获取源码） |

### sle_mesh_create_subscribe_group <a id="sle_mesh_create_subscribe_group"></a>

```c
errcode_t sle_mesh_create_subscribe_group(char *group_name, uint16_t cfg_mesh_id)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_sdk_service.h"
```

**功能说明**

- 创建服务订阅组。

**前置条件**

- 管理节点同步执行。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| group_name | char * | 订阅组名称 | 名称最大长度 SLE_MESH_SERVICE_DESCRIPT_LEN |
| cfg_mesh_id | uint16_t | 配置订阅的节点网络地址 | - |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码，参考 errcode_sle_mesh_t（当前实现位于预编译库，无法获取源码） |

### sle_mesh_release_subscribe_group <a id="sle_mesh_release_subscribe_group"></a>

```c
errcode_t sle_mesh_release_subscribe_group(uint16_t group_id, uint16_t cfg_mesh_id)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_sdk_service.h"
```

**功能说明**

- 释放服务订阅组。

**前置条件**

- 管理节点同步执行。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| group_id | uint16_t | 订阅组ID | - |
| cfg_mesh_id | uint16_t | 配置订阅的节点网络地址 | - |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码，参考 errcode_sle_mesh_t（当前实现位于预编译库，无法获取源码） |

### sle_mesh_add_subscribe_member <a id="sle_mesh_add_subscribe_member"></a>

```c
errcode_t sle_mesh_add_subscribe_member(uint16_t group_id, sle_mesh_subscribe_t *subscribe, uint16_t cfg_mesh_id)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_sdk_service.h"
```

**功能说明**

- 向订阅组添加成员。

**前置条件**

- 管理节点同步执行。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| group_id | uint16_t | 服务订阅组ID | - |
| subscribe | [sle_mesh_subscribe_t](#struct_sle_mesh_subscribe_t) * | 订阅信息 | 不为NULL |
| cfg_mesh_id | uint16_t | 配置订阅的节点网络地址 | - |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码，参考 errcode_sle_mesh_t（当前实现位于预编译库，无法获取源码） |

### sle_mesh_del_subscribe_member <a id="sle_mesh_del_subscribe_member"></a>

```c
errcode_t sle_mesh_del_subscribe_member(uint16_t group_id, sle_mesh_subscribe_t *subscribe, uint16_t cfg_mesh_id)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_sdk_service.h"
```

**功能说明**

- 从订阅组删除成员。

**前置条件**

- 管理节点同步执行。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| group_id | uint16_t | 服务订阅组ID | - |
| subscribe | [sle_mesh_subscribe_t](#struct_sle_mesh_subscribe_t) * | 订阅信息 | 不为NULL |
| cfg_mesh_id | uint16_t | 配置订阅的节点网络地址 | - |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码，参考 errcode_sle_mesh_t（当前实现位于预编译库，无法获取源码） |

### sle_mesh_service_property_write <a id="sle_mesh_service_property_write"></a>

```c
errcode_t sle_mesh_service_property_write(sle_uuid_t service, uint8_t instance, sle_mesh_property_t *property)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_sdk_service.h"
```

**功能说明**

- 服务实例属性值变更，变更本节点实例以及发布关系对应节点实例属性值。

**前置条件**

- 服务所在节点执行。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| service | sle_uuid_t | 服务实例唯一标识 | - |
| instance | uint8_t | 服务实例ID | - |
| property | [sle_mesh_property_t](#struct_sle_mesh_property_t) * | 待写入的服务实例属性值 | 不为NULL |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码，参考 errcode_sle_mesh_t（当前实现位于预编译库，无法获取源码） |

### sle_mesh_property_change_unicast <a id="sle_mesh_property_change_unicast"></a>

```c
errcode_t sle_mesh_property_change_unicast(uint16_t mesh_id, sle_uuid_t service, uint8_t instance, sle_mesh_property_t *property)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_sdk_service.h"
```

**功能说明**

- 服务实例属性值变更单播消息，变更目标节点实例以及发布关系对应节点实例属性值。

**前置条件**

- 管理节点同步执行。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| mesh_id | uint16_t | 目标设备网络地址 | - |
| service | sle_uuid_t | 服务唯一标识 | - |
| instance | uint8_t | 服务实例ID | - |
| property | [sle_mesh_property_t](#struct_sle_mesh_property_t) * | 待变更的服务属性 | 不为NULL |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码，参考 errcode_sle_mesh_t（当前实现位于预编译库，无法获取源码） |

### sle_mesh_property_change_multicast <a id="sle_mesh_property_change_multicast"></a>

```c
errcode_t sle_mesh_property_change_multicast(uint16_t group_id, sle_mesh_property_t *property)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_sdk_service.h"
```

**功能说明**

- 服务实例属性值变更多播消息，变更订阅了该订阅组的属性以及发布关系对应节点实例属性值。

**前置条件**

- 管理节点同步执行。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| group_id | uint16_t | 订阅组ID | - |
| property | [sle_mesh_property_t](#struct_sle_mesh_property_t) * | 待变更的服务属性 | 不为NULL |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码，参考 errcode_sle_mesh_t（当前实现位于预编译库，无法获取源码） |

### sle_mesh_publish_config_unicast <a id="sle_mesh_publish_config_unicast"></a>

```c
errcode_t sle_mesh_publish_config_unicast(sle_mesh_publish_subscribe_t *sub, sle_mesh_publish_subscribe_t *pub)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_sdk_service.h"
```

**功能说明**

- 配置单播服务发布、订阅关系。

**前置条件**

- 管理节点同步执行。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| sub | [sle_mesh_publish_subscribe_t](#struct_sle_mesh_publish_subscribe_t) * | 服务订阅信息 | 不为NULL |
| pub | [sle_mesh_publish_subscribe_t](#struct_sle_mesh_publish_subscribe_t) * | 服务发布信息 | 不为NULL |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码，参考 errcode_sle_mesh_t（当前实现位于预编译库，无法获取源码） |

### sle_mesh_publish_config_multicast <a id="sle_mesh_publish_config_multicast"></a>

```c
errcode_t sle_mesh_publish_config_multicast(uint16_t group_id, sle_mesh_publish_subscribe_t *pub)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_sdk_service.h"
```

**功能说明**

- 配置组播服务发布、订阅关系。

**前置条件**

- 管理节点同步执行。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| group_id | uint16_t | 服务发布、订阅组ID | - |
| pub | [sle_mesh_publish_subscribe_t](#struct_sle_mesh_publish_subscribe_t) * | 服务发布信息 | 不为NULL |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码，参考 errcode_sle_mesh_t（当前实现位于预编译库，无法获取源码） |

### sle_mesh_sdk_service_query <a id="sle_mesh_sdk_service_query"></a>

```c
errcode_t sle_mesh_sdk_service_query(uint16_t mesh_id)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_sdk_service.h"
```

**功能说明**

- 查询服务信息。

**前置条件**

- 管理节点同步执行。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| mesh_id | uint16_t | 查询目标设备的网络地址 | - |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码，参考 errcode_sle_mesh_t（当前实现位于预编译库，无法获取源码） |

### sle_mesh_sdk_service_callback_register <a id="sle_mesh_sdk_service_callback_register"></a>

```c
errcode_t sle_mesh_sdk_service_callback_register(const sle_mesh_service_management_callback_t *cbk)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_sdk_service.h"
```

**功能说明**

- 注册服务订阅组相关回调。

**前置条件**

- 管理节点同步执行。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| cbk | const [sle_mesh_service_management_callback_t](#struct_sle_mesh_service_management_callback_t) * | 回调函数 | 不为NULL |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码，参考 errcode_sle_mesh_t（当前实现位于预编译库，无法获取源码） |

## Enumerations

### sle_mesh_property_value_type_t <a id="enum_sle_mesh_property_value_type_t"></a>

```c
typedef enum {
    SLE_MESH_PROPERTY_VALUE_TYPE_UINT32 = 0,
    SLE_MESH_PROPERTY_VALUE_TYPE_ARRAY = 1,
} sle_mesh_property_value_type_t;
```

| 枚举成员 | 取值 | 描述 |
| ------- | ---- | ---- |
| SLE_MESH_PROPERTY_VALUE_TYPE_UINT32 | 0 | 服务属性值类型：unsigned int |
| SLE_MESH_PROPERTY_VALUE_TYPE_ARRAY | 1 | 服务属性值类型：数组 |

### sle_mesh_service_result_t <a id="enum_sle_mesh_service_result_t"></a>

```c
typedef enum {
    SLE_MESH_SERVICE_SUCCESS = 0,
    SLE_MESH_SERVICE_FAILED = 1,
} sle_mesh_service_result_t;
```

| 枚举成员 | 取值 | 描述 |
| ------- | ---- | ---- |
| SLE_MESH_SERVICE_SUCCESS | 0 | 服务注册成功 |
| SLE_MESH_SERVICE_FAILED | 1 | 服务注册失败 |

### sle_mesh_service_type_t <a id="enum_sle_mesh_service_type_t"></a>

```c
typedef enum {
    SLE_MESH_SERVICE_TYPE_CONTROL = 0,
    SLE_MESH_SERVICE_TYPE_CONTROLLED = 1,
} sle_mesh_service_type_t;
```

| 枚举成员 | 取值 | 描述 |
| ------- | ---- | ---- |
| SLE_MESH_SERVICE_TYPE_CONTROL | 0 | 控制类服务 |
| SLE_MESH_SERVICE_TYPE_CONTROLLED | 1 | 受控制类服务 |

## Structures

### sle_mesh_publish_subscribe_t <a id="struct_sle_mesh_publish_subscribe_t"></a>

```c
typedef struct {
    uint16_t mesh_id;
    sle_uuid_t service_uuid;
    uint8_t service_instance;
} sle_mesh_publish_subscribe_t;
```

**成员说明**

| 成员名称 | 数据类型 | 描述 |
| ------- | ------- | ---- |
| mesh_id | uint16_t | 发布方或订阅方网络地址 |
| service_uuid | sle_uuid_t | 发布服务或订阅服务的唯一标识 |
| service_instance | uint8_t | 服务实例ID |

### sle_mesh_property_t <a id="struct_sle_mesh_property_t"></a>

```c
typedef struct {
    sle_uuid_t property_uuid;
    sle_mesh_property_value_type_t value_type;
    uint8_t *value;
    uint16_t value_len;
    uint32_t value_min;
    uint32_t value_max;
} sle_mesh_property_t;
```

**成员说明**

| 成员名称 | 数据类型 | 描述 |
| ------- | ------- | ---- |
| property_uuid | sle_uuid_t | 服务属性唯一标识 |
| value_type | sle_mesh_property_value_type_t | 服务属性值类型 |
| value | uint8_t * | 服务属性值 |
| value_len | uint16_t | 服务属性值长度 |
| value_min | uint32_t | 服务属性值下限阈值 |
| value_max | uint32_t | 服务属性值上限阈值 |

### sle_mesh_service_callback_t <a id="struct_sle_mesh_service_callback_t"></a>

```c
typedef struct {
    sle_mesh_subscribe_callback sub_cbk;
    sle_mesh_service_register_callback result_cbk;
} sle_mesh_service_callback_t;
```

**成员说明**

| 成员名称 | 数据类型 | 描述 |
| ------- | ------- | ---- |
| sub_cbk | sle_mesh_subscribe_callback | 服务订阅回调 |
| result_cbk | sle_mesh_service_register_callback | 服务注册结果上报 |

### sle_mesh_service_instance_t <a id="struct_sle_mesh_service_instance_t"></a>

```c
typedef struct {
    sle_uuid_t uuid;
    uint8_t description[SLE_MESH_SERVICE_DESCRIPT_LEN + 1];
    sle_mesh_service_callback_t ckb_fun;
    uint8_t ctrl_type;
    uint8_t property_num;
    sle_mesh_property_t *property_list;
} sle_mesh_service_instance_t;
```

**成员说明**

| 成员名称 | 数据类型 | 描述 |
| ------- | ------- | ---- |
| uuid | sle_uuid_t | 服务唯一标识 |
| description | uint8_t[SLE_MESH_SERVICE_DESCRIPT_LEN + 1] | 服务实例描述 |
| ckb_fun | sle_mesh_service_callback_t | 服务实例回调 |
| ctrl_type | uint8_t | 服务控制类型，参考 sle_mesh_service_type_t |
| property_num | uint8_t | 服务包含的属性总数 |
| property_list | sle_mesh_property_t * | 服务包含的属性列表 |

### sle_mesh_subscribe_t <a id="struct_sle_mesh_subscribe_t"></a>

```c
typedef struct {
    uint16_t mesh_id;
    uint8_t instance;
    sle_uuid_t service_uuid;
} sle_mesh_subscribe_t;
```

**成员说明**

| 成员名称 | 数据类型 | 描述 |
| ------- | ------- | ---- |
| mesh_id | uint16_t | 服务订阅方的网络地址 |
| instance | uint8_t | 服务订阅方关联的本地服务实例 |
| service_uuid | sle_uuid_t | 服务订阅方关联的本地服务唯一标识 |

### sle_mesh_instance_query_info_t <a id="struct_sle_mesh_instance_query_info_t"></a>

```c
typedef struct {
    uint8_t instance;
    uint8_t property_num;
    sle_mesh_property_t *property_list;
} sle_mesh_instance_query_info_t;
```

**成员说明**

| 成员名称 | 数据类型 | 描述 |
| ------- | ------- | ---- |
| instance | uint8_t | 服务实例ID |
| property_num | uint8_t | 服务包含的属性总数 |
| property_list | sle_mesh_property_t * | 服务包含的属性列表 |

### sle_mesh_service_query_info_t <a id="struct_sle_mesh_service_query_info_t"></a>

```c
typedef struct {
    sle_uuid_t uuid;
    uint8_t inst_num;
    sle_mesh_instance_query_info_t *inst_list;
} sle_mesh_service_query_info_t;
```

**成员说明**

| 成员名称 | 数据类型 | 描述 |
| ------- | ------- | ---- |
| uuid | sle_uuid_t | 服务唯一标识 |
| inst_num | uint8_t | 服务包含的实例总数 |
| inst_list | sle_mesh_instance_query_info_t * | 服务包含的实例列表 |

### sle_mesh_service_management_callback_t <a id="struct_sle_mesh_service_management_callback_t"></a>

```c
typedef struct {
    sle_mesh_group_add_callback group_add_cbk;
    sle_mesh_group_rmv_callback group_rmv_cbk;
    sle_mesh_group_subscribe_add_callback subscribe_add_cbk;
    sle_mesh_group_subscribe_rmv_callback subscribe_rmv_cbk;
    sle_mesh_service_query_callback service_query_cbk;
} sle_mesh_service_management_callback_t;
```

**成员说明**

| 成员名称 | 数据类型 | 描述 |
| ------- | ------- | ---- |
| group_add_cbk | sle_mesh_group_add_callback | 组地址添加回调 |
| group_rmv_cbk | sle_mesh_group_rmv_callback | 组地址删除回调 |
| subscribe_add_cbk | sle_mesh_group_subscribe_add_callback | 服务实例组地址订阅回调 |
| subscribe_rmv_cbk | sle_mesh_group_subscribe_rmv_callback | 服务实例取消组地址订阅回调 |
| service_query_cbk | sle_mesh_service_query_callback | 服务查询结果回调 |
