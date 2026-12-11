# Hash Harden Common

Hash Harden Common 模块提供硬件加固哈希的公共转换接口，覆盖摘要类型映射、HMAC（Hash-based Message Authentication Code）密钥处理与密钥槽引擎获取。

**模块公共头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/hash_harden_common.h"
```
## 接口清单

| 接口名称 | 功能简述 |
| -------- | -------- |
| [get_hash_info](#get_hash_info) | 把 mbedtls 摘要类型映射为硬件哈希类型 |
| [get_hmac_hashed_key](#get_hmac_hashed_key) | 对 HMAC 密钥做哈希预处理 |
| [get_km_keyslot_engine](#get_km_keyslot_engine) | 按硬件哈希类型获取密钥槽引擎类型 |

## Functions

### get_hash_info <a id="get_hash_info"></a>

```c
void get_hash_info(mbedtls_md_type_t md_type, crypto_hash_type *hash_type, unsigned int *olen, unsigned int *block_size)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/hash_harden_common.h"
```

**功能说明**

- 把 mbedtls 摘要类型映射为硬件哈希类型，并输出结果长度与分组长度。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| md_type | mbedtls_md_type_t | mbedtls 摘要类型 | - |
| hash_type | crypto_hash_type * | 硬件哈希类型出参指针 | 不为NULL |
| olen | unsigned int * | 摘要结果长度出参指针，单位：Bytes | 不为NULL |
| block_size | unsigned int * | 分组长度出参指针，单位：Bytes | 不为NULL |

**出参**

| 名称 | 数据类型 | 输出说明 |
| ---- | ---- | ---- |
| hash_type | crypto_hash_type * | 硬件哈希类型 |
| olen | unsigned int * | 摘要结果长度 |
| block_size | unsigned int * | 分组长度 |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| 0 | 执行成功 | 运算成功完成 |
| Other | 其他错误码 | 运算失败，具体值以硬件加固层实现为准 |

### get_hmac_hashed_key <a id="get_hmac_hashed_key"></a>

```c
int get_hmac_hashed_key(crypto_hash_attr *hmac_attr, unsigned char *key, size_t keylen)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/hash_harden_common.h"
```

**功能说明**

- 对 HMAC 密钥做哈希预处理，写入硬件哈希属性结构。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| hmac_attr | crypto_hash_attr * | 硬件哈希属性结构体 | 不为NULL |
| key | unsigned char * | HMAC 密钥数据 | 不为NULL |
| keylen | size_t | HMAC 密钥长度，单位：Bytes | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| 0 | 执行成功 | 运算成功完成 |
| Other | 其他错误码 | 运算失败，具体值以硬件加固层实现为准 |

### get_km_keyslot_engine <a id="get_km_keyslot_engine"></a>

```c
void get_km_keyslot_engine(crypto_hash_type hash_type, km_keyslot_engine *key_engine)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/hash_harden_common.h"
```

**功能说明**

- 按硬件哈希类型获取密钥槽引擎类型。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| hash_type | crypto_hash_type | 硬件哈希类型 | - |
| key_engine | km_keyslot_engine * | 密钥槽引擎出参指针 | 不为NULL |

**出参**

| 名称 | 数据类型 | 输出说明 |
| ---- | ---- | ---- |
| key_engine | km_keyslot_engine * | 密钥槽引擎类型 |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| 0 | 执行成功 | 运算成功完成 |
| Other | 其他错误码 | 运算失败，具体值以硬件加固层实现为准 |
