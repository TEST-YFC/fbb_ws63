# PBKDF2 HMAC Harden

PBKDF2 HMAC Harden 模块提供 PBKDF2（Password-Based Key Derivation Function 2）密钥派生的硬件加固实现接口。

**模块公共头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/pbkdf2_hmac_harden.h"
```
## 接口清单

| 接口名称 | 功能简述 |
| -------- | -------- |
| [pbkdf2_hmac_harden](#pbkdf2_hmac_harden) | 基于口令与盐值 |
| [pbkdf2_hmac_harden_can_do](#pbkdf2_hmac_harden_can_do) | 判断当前硬件加固实现是否支持按指定迭代次数执行 PBKDF2 密钥派生 |

## Functions

### pbkdf2_hmac_harden <a id="pbkdf2_hmac_harden"></a>

```c
int pbkdf2_hmac_harden(mbedtls_md_context_t *ctx, const unsigned char *password, size_t plen, const unsigned char *salt, size_t slen, unsigned int iteration_count, uint32_t key_length, unsigned char *output)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/pbkdf2_hmac_harden.h"
```

**功能说明**

- 基于口令与盐值，按指定迭代次数派生指定长度的密钥写入 output。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| ctx | mbedtls_md_context_t * | 消息摘要上下文 | 不为NULL |
| password | const unsigned char * | 口令数据 | 不为NULL |
| plen | size_t | 口令数据长度，单位：Bytes | - |
| salt | const unsigned char * | 盐值数据 | 不为NULL |
| slen | size_t | 盐值数据长度，单位：Bytes | - |
| iteration_count | unsigned int | 迭代次数 | - |
| key_length | uint32_t | 派生密钥长度，单位：Bytes | - |
| output | unsigned char * | 派生密钥输出缓冲区 | 不为NULL |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| 0 | 执行成功 | 运算成功完成 |
| Other | 其他错误码 | 运算失败，具体值以硬件加固层实现为准 |

### pbkdf2_hmac_harden_can_do <a id="pbkdf2_hmac_harden_can_do"></a>

```c
int pbkdf2_hmac_harden_can_do(mbedtls_md_context_t *ctx, unsigned int iteration_count)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/pbkdf2_hmac_harden.h"
```

**功能说明**

- 判断当前硬件加固实现是否支持按指定迭代次数执行 PBKDF2 密钥派生。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| ctx | mbedtls_md_context_t * | 消息摘要上下文 | 不为NULL |
| iteration_count | unsigned int | 迭代次数 | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| 0 | 执行成功 | 运算成功完成 |
| Other | 其他错误码 | 运算失败，具体值以硬件加固层实现为准 |
