# CMAC Harden

CMAC Harden 模块提供 CMAC（Cipher-based Message Authentication Code）运算的硬件加固实现接口，覆盖初始化、密钥设置、数据更新、结果输出与运算复位。

**模块公共头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/cmac_harden.h"
```
## 接口清单

| 接口名称 | 功能简述 |
| -------- | -------- |
| [mbedtls_cipher_cmac_starts_harden](#mbedtls_cipher_cmac_starts_harden) | 以指定密钥与算法类型开始 CMAC 运算 |
| [mbedtls_cipher_cmac_update_harden](#mbedtls_cipher_cmac_update_harden) | 向 CMAC 运算追加输入数据 |
| [mbedtls_cipher_cmac_finish_harden](#mbedtls_cipher_cmac_finish_harden) | 输出 CMAC 运算的认证标签 |
| [mbedtls_cipher_cmac_reset_harden](#mbedtls_cipher_cmac_reset_harden) | 复位 CMAC 运算上下文 |

## Functions

### mbedtls_cipher_cmac_starts_harden <a id="mbedtls_cipher_cmac_starts_harden"></a>

```c
int mbedtls_cipher_cmac_starts_harden(mbedtls_cipher_context_t *ctx, const unsigned char *key, size_t keybits, mbedtls_cipher_type_t type)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/cmac_harden.h"
```

**功能说明**

- 以指定密钥与算法类型开始 CMAC 运算。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| ctx | mbedtls_cipher_context_t * | 密码运算上下文 | 不为NULL |
| key | const unsigned char * | CMAC 密钥 | 不为NULL |
| keybits | size_t | 密钥长度，单位：bit | - |
| type | mbedtls_cipher_type_t | 密码算法类型 | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| 0 | 执行成功 | 运算成功完成 |
| Other | 其他错误码 | 运算失败，具体值以硬件加固层实现为准 |

### mbedtls_cipher_cmac_update_harden <a id="mbedtls_cipher_cmac_update_harden"></a>

```c
int mbedtls_cipher_cmac_update_harden(mbedtls_cipher_context_t *ctx, const unsigned char *input, size_t ilen)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/cmac_harden.h"
```

**功能说明**

- 向 CMAC 运算追加输入数据。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| ctx | mbedtls_cipher_context_t * | 密码运算上下文 | 不为NULL |
| input | const unsigned char * | 输入数据 | 不为NULL |
| ilen | size_t | 输入数据长度，单位：Bytes | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| 0 | 执行成功 | 运算成功完成 |
| Other | 其他错误码 | 运算失败，具体值以硬件加固层实现为准 |

### mbedtls_cipher_cmac_finish_harden <a id="mbedtls_cipher_cmac_finish_harden"></a>

```c
int mbedtls_cipher_cmac_finish_harden(mbedtls_cipher_context_t *ctx, unsigned char *output)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/cmac_harden.h"
```

**功能说明**

- 输出 CMAC 运算的认证标签。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| ctx | mbedtls_cipher_context_t * | 密码运算上下文 | 不为NULL |
| output | unsigned char * | 认证标签输出缓冲区 | 不为NULL |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| 0 | 执行成功 | 运算成功完成 |
| Other | 其他错误码 | 运算失败，具体值以硬件加固层实现为准 |

### mbedtls_cipher_cmac_reset_harden <a id="mbedtls_cipher_cmac_reset_harden"></a>

```c
int mbedtls_cipher_cmac_reset_harden(mbedtls_cipher_context_t *ctx)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/cmac_harden.h"
```

**功能说明**

- 复位 CMAC 运算上下文，允许以同一密钥开始新运算。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| ctx | mbedtls_cipher_context_t * | 密码运算上下文 | 不为NULL |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| 0 | 执行成功 | 运算成功完成 |
| Other | 其他错误码 | 运算失败，具体值以硬件加固层实现为准 |
