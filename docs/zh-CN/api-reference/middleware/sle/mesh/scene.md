# SLE Mesh Scene

SLE Mesh Scene 模块提供 SLE Mesh 网络的场景管理接口，覆盖场景初始化与去初始化、场景触发与响应注册、缺省场景触发与响应添加、场景删除与触发表/响应表查询。

**模块公共头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_sdk_scene.h"
```

## 接口清单

| 接口名称 | 功能简述 |
| -------- | -------- |
| [sle_mesh_scene_callback_register](#sle_mesh_scene_callback_register) | 注册场景管理回调 |
| [sle_mesh_scene_trigger_register](#sle_mesh_scene_trigger_register) | 注册场景触发 |
| [sle_mesh_scene_respond_register](#sle_mesh_scene_respond_register) | 注册场景响应 |
| [sle_mesh_scene_trigger_active](#sle_mesh_scene_trigger_active) | 主动触发场景 |
| [sle_mesh_scene_add_default_trigger](#sle_mesh_scene_add_default_trigger) | 增加缺省场景触发 |
| [sle_mesh_scene_add_default_respond](#sle_mesh_scene_add_default_respond) | 增加缺省场景响应 |
| [sle_mesh_scene_delete](#sle_mesh_scene_delete) | 删除场景 |
| [sle_mesh_scene_query_trigger](#sle_mesh_scene_query_trigger) | 查询场景触发表 |
| [sle_mesh_scene_query_respond](#sle_mesh_scene_query_respond) | 查询场景响应表 |
| [sle_mesh_scene_init](#sle_mesh_scene_init) | 场景初始化 |
| [sle_mesh_scene_deinit](#sle_mesh_scene_deinit) | 场景去初始化 |

## Functions

### sle_mesh_scene_callback_register <a id="sle_mesh_scene_callback_register"></a>

```c
errcode_t sle_mesh_scene_callback_register(sle_mesh_scene_callback_t *func)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_sdk_scene.h"
```

**功能说明**

- 注册场景管理回调，覆盖场景注册结果、删除、触发与响应四类回调。

**前置条件**

- 管理节点同步执行。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| func | [sle_mesh_scene_callback_t](#struct_sle_mesh_scene_callback_t) * | 场景回调 | 不为NULL |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码，参考 errcode_sle_mesh_t（当前实现位于预编译库，无法获取源码） |

### sle_mesh_scene_trigger_register <a id="sle_mesh_scene_trigger_register"></a>

```c
errcode_t sle_mesh_scene_trigger_register(sle_mesh_scene_trigger_t *trigger_info)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_sdk_scene.h"
```

**功能说明**

- 注册场景触发。

**前置条件**

- 管理节点同步执行。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| trigger_info | [sle_mesh_scene_trigger_t](#struct_sle_mesh_scene_trigger_t) * | 场景触发信息 | 不为NULL |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码，参考 errcode_sle_mesh_t（当前实现位于预编译库，无法获取源码） |

### sle_mesh_scene_respond_register <a id="sle_mesh_scene_respond_register"></a>

```c
errcode_t sle_mesh_scene_respond_register(sle_mesh_scene_respond_t *respond_info)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_sdk_scene.h"
```

**功能说明**

- 注册场景响应。

**前置条件**

- 管理节点同步执行。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| respond_info | [sle_mesh_scene_respond_t](#struct_sle_mesh_scene_respond_t) * | 场景响应信息 | 不为NULL |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码，参考 errcode_sle_mesh_t（当前实现位于预编译库，无法获取源码） |

### sle_mesh_scene_trigger_active <a id="sle_mesh_scene_trigger_active"></a>

```c
errcode_t sle_mesh_scene_trigger_active(sle_mesh_scene_active_par_t *trigger_par)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_sdk_scene.h"
```

**功能说明**

- 主动触发场景。

**前置条件**

- 管理节点同步执行。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| trigger_par | [sle_mesh_scene_active_par_t](#struct_sle_mesh_scene_active_par_t) * | 主动触发场景参数 | 不为NULL |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码，参考 errcode_sle_mesh_t（当前实现位于预编译库，无法获取源码） |

### sle_mesh_scene_add_default_trigger <a id="sle_mesh_scene_add_default_trigger"></a>

```c
errcode_t sle_mesh_scene_add_default_trigger(sle_mesh_scene_trigger_t *scene_trigger)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_sdk_scene.h"
```

**功能说明**

- 增加缺省场景触发。

**前置条件**

- 管理节点和端节点需要同时添加。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| scene_trigger | [sle_mesh_scene_trigger_t](#struct_sle_mesh_scene_trigger_t) * | 场景触发信息 | 不为NULL |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码，参考 errcode_sle_mesh_t（当前实现位于预编译库，无法获取源码） |

### sle_mesh_scene_add_default_respond <a id="sle_mesh_scene_add_default_respond"></a>

```c
errcode_t sle_mesh_scene_add_default_respond(sle_mesh_scene_respond_t *scene_resp)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_sdk_scene.h"
```

**功能说明**

- 增加缺省场景响应。

**前置条件**

- 管理节点和端节点需要同时添加。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| scene_resp | [sle_mesh_scene_respond_t](#struct_sle_mesh_scene_respond_t) * | 场景响应信息 | 不为NULL |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码，参考 errcode_sle_mesh_t（当前实现位于预编译库，无法获取源码） |

### sle_mesh_scene_delete <a id="sle_mesh_scene_delete"></a>

```c
errcode_t sle_mesh_scene_delete(sle_mesh_scene_info_t *scene_info)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_sdk_scene.h"
```

**功能说明**

- 删除场景。

**前置条件**

- 管理节点同步执行。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| scene_info | [sle_mesh_scene_info_t](#struct_sle_mesh_scene_info_t) * | 待删除场景信息 | 不为NULL |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码，参考 errcode_sle_mesh_t（当前实现位于预编译库，无法获取源码） |

### sle_mesh_scene_query_trigger <a id="sle_mesh_scene_query_trigger"></a>

```c
errcode_t sle_mesh_scene_query_trigger(sle_mesh_scene_trigger_t *trigger_table, uint8_t *table_size)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_sdk_scene.h"
```

**功能说明**

- 查询场景触发表。

**前置条件**

- 任意节点同步执行。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| trigger_table | [sle_mesh_scene_trigger_t](#struct_sle_mesh_scene_trigger_t) * | 场景触发出参列表 | 不为NULL |
| table_size | uint8_t * | 输入时为触发表容量，输出时为实际大小 | 不为NULL |

**出参**

| 名称 | 数据类型 | 输出说明 |
| ---- | ---- | ---- |
| trigger_table | sle_mesh_scene_trigger_t * | 场景触发表 |
| table_size | uint8_t * | 场景触发表实际大小 |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码，参考 errcode_sle_mesh_t（当前实现位于预编译库，无法获取源码） |

### sle_mesh_scene_query_respond <a id="sle_mesh_scene_query_respond"></a>

```c
errcode_t sle_mesh_scene_query_respond(sle_mesh_scene_respond_t *resp_table, uint8_t *table_size)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_sdk_scene.h"
```

**功能说明**

- 查询场景响应表。

**前置条件**

- 任意节点同步执行。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| resp_table | [sle_mesh_scene_respond_t](#struct_sle_mesh_scene_respond_t) * | 场景响应出参列表 | 不为NULL |
| table_size | uint8_t * | 输入时为响应表容量，输出时为实际大小 | 不为NULL |

**出参**

| 名称 | 数据类型 | 输出说明 |
| ---- | ---- | ---- |
| resp_table | sle_mesh_scene_respond_t * | 场景响应表 |
| table_size | uint8_t * | 场景响应表实际大小 |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码，参考 errcode_sle_mesh_t（当前实现位于预编译库，无法获取源码） |

### sle_mesh_scene_init <a id="sle_mesh_scene_init"></a>

```c
errcode_t sle_mesh_scene_init(uint16_t *scene_id)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_sdk_scene.h"
```

**功能说明**

- 场景初始化，申请场景ID。

**前置条件**

- 管理节点同步执行。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| scene_id | uint16_t * | 申请场景ID出参指针 | 不为NULL |

**出参**

| 名称 | 数据类型 | 输出说明 |
| ---- | ---- | ---- |
| scene_id | uint16_t * | 申请到的场景ID |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码，参考 errcode_sle_mesh_t（当前实现位于预编译库，无法获取源码） |

### sle_mesh_scene_deinit <a id="sle_mesh_scene_deinit"></a>

```c
errcode_t sle_mesh_scene_deinit(const uint16_t scene_id)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_sdk_scene.h"
```

**功能说明**

- 场景去初始化。

**前置条件**

- 管理节点同步执行。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| scene_id | const uint16_t | 申请场景ID | - |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码，参考 errcode_sle_mesh_t（当前实现位于预编译库，无法获取源码） |

## Enumerations

### sle_mesh_scene_trigger_mode_t <a id="enum_sle_mesh_scene_trigger_mode_t"></a>

```c
typedef enum {
    SLE_MESH_TRIGGER_MODE_GT = 0,
    SLE_MESH_TRIGGER_MODE_LT = 1,
    SLE_MESH_TRIGGER_MODE_EQ = 2,
    SLE_MESH_TRIGGER_MODE_GTE = 3,
    SLE_MESH_TRIGGER_MODE_LTE = 4,
} sle_mesh_scene_trigger_mode_t;
```

| 枚举成员 | 取值 | 描述 |
| ------- | ---- | ---- |
| SLE_MESH_TRIGGER_MODE_GT | 0 | 上限阈值（大于时触发） |
| SLE_MESH_TRIGGER_MODE_LT | 1 | 下限阈值（小于时触发） |
| SLE_MESH_TRIGGER_MODE_EQ | 2 | 设定值（等于时触发） |
| SLE_MESH_TRIGGER_MODE_GTE | 3 | 上临界值（大于等于时触发） |
| SLE_MESH_TRIGGER_MODE_LTE | 4 | 下临界值（小于等于时触发） |

### sle_mesh_scene_type_t <a id="enum_sle_mesh_scene_type_t"></a>

```c
typedef enum {
    SLE_MESH_SCENE_TRIGGER_REQ = 1,
    SLE_MESH_SCENE_TRIGGER_RSP = 2,
} sle_mesh_scene_type_t;
```

| 枚举成员 | 取值 | 描述 |
| ------- | ---- | ---- |
| SLE_MESH_SCENE_TRIGGER_REQ | 1 | 场景触发 |
| SLE_MESH_SCENE_TRIGGER_RSP | 2 | 场景响应 |

### sle_mesh_scene_result_t <a id="enum_sle_mesh_scene_result_t"></a>

```c
typedef enum {
    SLE_MESH_SCENE_SUCCESS = 0,
    SLE_MESH_SCENE_FAILED = 1,
    SLE_MESH_SCENE_TIMEOUT = 2,
} sle_mesh_scene_result_t;
```

| 枚举成员 | 取值 | 描述 |
| ------- | ---- | ---- |
| SLE_MESH_SCENE_SUCCESS | 0 | 场景注册/删除成功 |
| SLE_MESH_SCENE_FAILED | 1 | 场景注册/删除失败 |
| SLE_MESH_SCENE_TIMEOUT | 2 | 场景注册/删除超时 |

## Structures

### sle_mesh_scene_info_t <a id="struct_sle_mesh_scene_info_t"></a>

```c
typedef struct {
    uint8_t scene_type;
    uint8_t service_instance;
    uint16_t scene_id;
    uint16_t mesh_id;
    uint16_t reserved;
    sle_uuid_t service_uuid;
    sle_uuid_t property_uuid;
} sle_mesh_scene_info_t;
```

**成员说明**

| 成员名称 | 数据类型 | 描述 |
| ------- | ------- | ---- |
| scene_type | uint8_t | 场景类型位图，参考 sle_mesh_scene_type_t |
| service_instance | uint8_t | 服务管理实例ID |
| scene_id | uint16_t | 场景ID |
| mesh_id | uint16_t | 星闪mesh网内地址 |
| reserved | uint16_t | 保留字段 |
| service_uuid | sle_uuid_t | 服务uuid |
| property_uuid | sle_uuid_t | 服务属性uuid |

### sle_mesh_scene_trigger_t <a id="struct_sle_mesh_scene_trigger_t"></a>

```c
typedef struct {
    sle_mesh_scene_info_t scene_info;
    uint8_t trigger_mode;
    uint8_t reserved[SLE_MESH_SCENE_RESERVED_LEN];
    uint32_t trigger_threshold;
} sle_mesh_scene_trigger_t;
```

**成员说明**

| 成员名称 | 数据类型 | 描述 |
| ------- | ------- | ---- |
| scene_info | sle_mesh_scene_info_t | 场景信息 |
| trigger_mode | uint8_t | 场景触发模式，参考 sle_mesh_scene_trigger_mode_t |
| reserved | uint8_t[SLE_MESH_SCENE_RESERVED_LEN] | 保留字段 |
| trigger_threshold | uint32_t | 场景触发阈值 |

### sle_mesh_scene_respond_t <a id="struct_sle_mesh_scene_respond_t"></a>

```c
typedef struct {
    sle_mesh_scene_info_t scene_info;
    uint32_t expected;
} sle_mesh_scene_respond_t;
```

**成员说明**

| 成员名称 | 数据类型 | 描述 |
| ------- | ------- | ---- |
| scene_info | sle_mesh_scene_info_t | 场景信息 |
| expected | uint32_t | 场景响应预期更改值 |

### sle_mesh_scene_active_par_t <a id="struct_sle_mesh_scene_active_par_t"></a>

```c
typedef struct {
    uint16_t scene_id;
    uint32_t scene_trigger_time;
} sle_mesh_scene_active_par_t;
```

**成员说明**

| 成员名称 | 数据类型 | 描述 |
| ------- | ------- | ---- |
| scene_id | uint16_t | 需要触发的场景id |
| scene_trigger_time | uint32_t | 从当前时刻开始，过 scene_trigger_time 时间以后触发场景，单位：ms |

### sle_mesh_scene_callback_t <a id="struct_sle_mesh_scene_callback_t"></a>

```c
typedef struct {
    sle_mesh_scene_register_callback register_cbk;
    sle_mesh_scene_delete_callback delete_cbk;
    sle_mesh_scene_trigger_callback trigger_cbk;
    sle_mesh_scene_respond_callback respond_cbk;
} sle_mesh_scene_callback_t;
```

**成员说明**

| 成员名称 | 数据类型 | 描述 |
| ------- | ------- | ---- |
| register_cbk | sle_mesh_scene_register_callback | 场景注册结果回调 |
| delete_cbk | sle_mesh_scene_delete_callback | 场景删除回调 |
| trigger_cbk | sle_mesh_scene_trigger_callback | 场景触发回调 |
| respond_cbk | sle_mesh_scene_respond_callback | 场景响应回调 |

## Macros

### SLE_MESH_SCENE_RESERVED_LEN <a id="SLE_MESH_SCENE_RESERVED_LEN"></a>

```c
#define SLE_MESH_SCENE_RESERVED_LEN 3
```
