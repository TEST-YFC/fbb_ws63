# BLE Mesh Errcode

BLE Mesh Errcode（Bluetooth Low Energy Mesh Error Code）定义了 BLE Mesh 协议栈的错误码区间与错误码枚举，覆盖初始化状态、参数校验、密钥管理、内存与资源分配等场景的执行结果。

**模块公共头文件**

```c
#include "include/middleware/services/bts/ble_mesh/ble_mesh_errcode.h"
```

## Enumerations

### errcode_ble_mesh_t <a id="enum_errcode_ble_mesh_t"></a>

```c
typedef enum {
    ERRCODE_BLE_MESH_SUCCESS = 0,
    ERRCODE_BLE_MESH_FAIL = ERRCODE_BLE_MESH_BASE,            /* 执行失败错误码 */
    ERRCODE_BLE_MESH_NOT_READY             = 0x80006B01,      /* 执行状态未就绪错误码 */
    ERRCODE_BLE_MESH_PARAM_ERR             = 0x80006B02,      /* 参数错误。 */
    ERRCODE_BLE_MESH_UNSUPPORTED           = 0x80006B03,      /* 功能不支持。 */
    ERRCODE_BLE_MESH_INITIALIZED           = 0x80006B04,      /* 已经初始化。 */
    ERRCODE_BLE_MESH_EXCEEDS_MAX_LEN       = 0x80006B05,      /* 超出最大长度。 */
    ERRCODE_BLE_MESH_STATUS_ERR            = 0x80006B06,      /* 状态错误。 */
    ERRCODE_BLE_MESH_ITEM_NOT_FOUND        = 0x80006B07,      /* MESH节点未找到。 */
    ERRCODE_BLE_MESH_NOT_PROVISIONED       = 0x80006B08,      /* MESH节点未入网。 */
    ERRCODE_BLE_MESH_MALLOC_FAILED         = 0x80006B09,      /* 堆内存申请失败。 */
    ERRCODE_BLE_MESH_MEMCPY_FAILED         = 0x80006B0A,      /* 拷贝内存失败。 */
    ERRCODE_BLE_MESH_ALLOC_BUFF_FAILED     = 0x80006B0B,      /* 消息缓存申请失败。 */
    ERRCODE_BLE_MESH_RESOURCE_INSUFFICIENT = 0x80006B0C,      /* 资源不足。 */
    ERRCODE_BLE_MESH_MODEL_NOT_FOUND       = 0x80006B0D,      /* 模型不存在。 */
    ERRCODE_BLE_MESH_TTL_NOT_INVALID       = 0x80006B0E,      /* TTL不合法。 */
    ERRCODE_BLE_MESH_NET_KEY_INVALID       = 0x80006B0F,      /* 无效的net key。 */
    ERRCODE_BLE_MESH_APP_KEY_ALREADY_STORED = 0x80006B10,      /* app key已经存在。 */
    ERRCODE_BLE_MESH_APP_KEY_CANNOT_SET    = 0x80006B11,      /* app key无法设置。 */
    ERRCODE_BLE_MESH_BUSY                  = 0x80006B12,      /* 系统繁忙。 */
    ERRCODE_BLE_MESH_MAX = ERRCODE_BLE_MESH_END,
} errcode_ble_mesh_t;
```

| 枚举成员 | 取值 | 描述 |
| ------- | ---- | ---- |
| ERRCODE_BLE_MESH_SUCCESS | 0 | 执行成功 |
| ERRCODE_BLE_MESH_FAIL | 0x80006B00 | 执行失败错误码 |
| ERRCODE_BLE_MESH_NOT_READY | 0x80006B01 | 执行状态未就绪错误码 |
| ERRCODE_BLE_MESH_PARAM_ERR | 0x80006B02 | 参数错误 |
| ERRCODE_BLE_MESH_UNSUPPORTED | 0x80006B03 | 功能不支持 |
| ERRCODE_BLE_MESH_INITIALIZED | 0x80006B04 | 已经初始化 |
| ERRCODE_BLE_MESH_EXCEEDS_MAX_LEN | 0x80006B05 | 超出最大长度 |
| ERRCODE_BLE_MESH_STATUS_ERR | 0x80006B06 | 状态错误 |
| ERRCODE_BLE_MESH_ITEM_NOT_FOUND | 0x80006B07 | MESH节点未找到 |
| ERRCODE_BLE_MESH_NOT_PROVISIONED | 0x80006B08 | MESH节点未入网 |
| ERRCODE_BLE_MESH_MALLOC_FAILED | 0x80006B09 | 堆内存申请失败 |
| ERRCODE_BLE_MESH_MEMCPY_FAILED | 0x80006B0A | 拷贝内存失败 |
| ERRCODE_BLE_MESH_ALLOC_BUFF_FAILED | 0x80006B0B | 消息缓存申请失败 |
| ERRCODE_BLE_MESH_RESOURCE_INSUFFICIENT | 0x80006B0C | 资源不足 |
| ERRCODE_BLE_MESH_MODEL_NOT_FOUND | 0x80006B0D | 模型不存在 |
| ERRCODE_BLE_MESH_TTL_NOT_INVALID | 0x80006B0E | TTL不合法 |
| ERRCODE_BLE_MESH_NET_KEY_INVALID | 0x80006B0F | 无效的net key |
| ERRCODE_BLE_MESH_APP_KEY_ALREADY_STORED | 0x80006B10 | app key已经存在 |
| ERRCODE_BLE_MESH_APP_KEY_CANNOT_SET | 0x80006B11 | app key无法设置 |
| ERRCODE_BLE_MESH_BUSY | 0x80006B12 | 系统繁忙 |
| ERRCODE_BLE_MESH_MAX | 0x80006BFF | 错误码结束边界 |

## Macros

### ERRCODE_BLE_MESH_BASE <a id="ERRCODE_BLE_MESH_BASE"></a>

```c
#define ERRCODE_BLE_MESH_BASE 0x80006B00
```

### ERRCODE_BLE_MESH_END <a id="ERRCODE_BLE_MESH_END"></a>

```c
#define ERRCODE_BLE_MESH_END 0x80006BFF
```
