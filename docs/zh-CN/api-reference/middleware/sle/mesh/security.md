# SLE Mesh Security

SLE Mesh Security 模块提供 SLE Mesh 网络的密钥安全管理接口，支持设置网络密钥定时更新周期与主动更新网络密钥，并定义认证加密、完整性保护、密钥协商与密钥派生的算法类型。

**模块公共头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_sdk_security.h"
```

## 接口清单

| 接口名称 | 功能简述 |
| -------- | -------- |
| [sle_mesh_set_netkey_periodic_update](#sle_mesh_set_netkey_periodic_update) | 设置网络密钥定时更新周期 |
| [sle_mesh_update_netkey](#sle_mesh_update_netkey) | 更新网络密钥 |

## Functions

### sle_mesh_set_netkey_periodic_update <a id="sle_mesh_set_netkey_periodic_update"></a>

```c
errcode_t sle_mesh_set_netkey_periodic_update(uint32_t update_time)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_sdk_security.h"
```

**功能说明**

- 设置网络密钥定时更新周期。
- 到达设定周期后由管理节点发起网络密钥更新。

**前置条件**

- 本接口在管理节点上同步执行。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| update_time | uint32_t | 更新网络密钥周期，单位：分钟 | 正整数 |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码，参考 errcode_sle_mesh_t（当前实现位于预编译库，无法获取源码） |

### sle_mesh_update_netkey <a id="sle_mesh_update_netkey"></a>

```c
errcode_t sle_mesh_update_netkey(uint8_t *key, uint8_t key_len)
```

**声明头文件**

```c
#include "include/middleware/services/bts/sle_mesh/sle_mesh_sdk_security.h"
```

**功能说明**

- 主动更新网络密钥。

**前置条件**

- 本接口在管理节点上同步执行。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| key | uint8_t * | 网络密钥 | 不为NULL |
| key_len | uint8_t | 网络密钥长度，单位：Bytes | 固定 16 |

**返回值**

- 返回类型：errcode_t

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| errcode_t | - | 执行结果错误码，参考 errcode_sle_mesh_t（当前实现位于预编译库，无法获取源码） |

## Enumerations

### sle_mesh_auth_algo_t <a id="enum_sle_mesh_auth_algo_t"></a>

```c
typedef enum {
    SLE_MESH_AUTH_ALGO_SM4_GCM = 1,
    SLE_MESH_AUTH_ALGO_AES_GCM = 2
} sle_mesh_auth_algo_t;
```

| 枚举成员 | 取值 | 描述 |
| ------- | ---- | ---- |
| SLE_MESH_AUTH_ALGO_SM4_GCM | 1 | 国密算法SM4 GCM模式 |
| SLE_MESH_AUTH_ALGO_AES_GCM | 2 | 算法AES GCM模式 |

### sle_mesh_complete_algo_t <a id="enum_sle_mesh_complete_algo_t"></a>

```c
typedef enum {
    SLE_MESH_COMPLETE_PROTECT_ALGO_SM4_GCM = 1,
    SLE_MESH_COMPLETE_PROTECT_ALGO_AES_GCM = 2
} sle_mesh_complete_algo_t;
```

| 枚举成员 | 取值 | 描述 |
| ------- | ---- | ---- |
| SLE_MESH_COMPLETE_PROTECT_ALGO_SM4_GCM | 1 | 国密算法SM4 GCM模式 |
| SLE_MESH_COMPLETE_PROTECT_ALGO_AES_GCM | 2 | AES算法GCM模式 |

### sle_mesh_key_nego_algo_t <a id="enum_sle_mesh_key_nego_algo_t"></a>

```c
typedef enum {
    SLE_MESH_KEY_NEGO_ALGO_SM2 = 1,
    SLE_MESH_KEY_NEGO_ALGO_ECDH = 2
} sle_mesh_key_nego_algo_t;
```

| 枚举成员 | 取值 | 描述 |
| ------- | ---- | ---- |
| SLE_MESH_KEY_NEGO_ALGO_SM2 | 1 | 国密密钥协商算法SM2 |
| SLE_MESH_KEY_NEGO_ALGO_ECDH | 2 | ECDH P-256密钥协商算法 |

### sle_mesh_key_derivation_algo_t <a id="enum_sle_mesh_key_derivation_algo_t"></a>

```c
typedef enum {
    SLE_MESH_KEY_DERIVATE_ALGO_SM3_HMAC = 1,
    SLE_MESH_KEY_DERIVATE_ALGO_AES_CMAC = 2
} sle_mesh_key_derivation_algo_t;
```

| 枚举成员 | 取值 | 描述 |
| ------- | ---- | ---- |
| SLE_MESH_KEY_DERIVATE_ALGO_SM3_HMAC | 1 | 国密密钥派生算法SM3-HMAC |
| SLE_MESH_KEY_DERIVATE_ALGO_AES_CMAC | 2 | AES-CMAC密钥派生算法 |
