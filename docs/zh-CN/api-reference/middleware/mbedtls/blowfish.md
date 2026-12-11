# Blowfish

Blowfish 模块提供 Blowfish 分组密码算法的上下文管理、密钥设置与 ECB（Electronic Codebook） 模式加解密接口。

**模块公共头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/include/mbedtls/blowfish.h"
```
## 接口清单

| 接口名称 | 功能简述 |
| -------- | -------- |
| [mbedtls_blowfish_init](#mbedtls_blowfish_init) | 初始化 Blowfish 上下文 |
| [mbedtls_blowfish_free](#mbedtls_blowfish_free) | 释放 Blowfish 上下文占用的资源 |
| [mbedtls_blowfish_setkey](#mbedtls_blowfish_setkey) | 为 Blowfish 上下文设置密钥 |
| [mbedtls_blowfish_crypt_ecb](#mbedtls_blowfish_crypt_ecb) | 执行 Blowfish ECB 模式的单分组加解密 |

## Functions

### mbedtls_blowfish_init <a id="mbedtls_blowfish_init"></a>

```c
void mbedtls_blowfish_init( mbedtls_blowfish_context *ctx )
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/include/mbedtls/blowfish.h"
```

**功能说明**

- 初始化 Blowfish 上下文。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| ctx | mbedtls_blowfish_context * | Blowfish 上下文 | 不为NULL |

**返回值**

- 返回类型：void

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |

### mbedtls_blowfish_free <a id="mbedtls_blowfish_free"></a>

```c
void mbedtls_blowfish_free( mbedtls_blowfish_context *ctx )
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/include/mbedtls/blowfish.h"
```

**功能说明**

- 释放 Blowfish 上下文占用的资源。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| ctx | mbedtls_blowfish_context * | Blowfish 上下文 | 不为NULL |

**返回值**

- 返回类型：void

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |

### mbedtls_blowfish_setkey <a id="mbedtls_blowfish_setkey"></a>

```c
int mbedtls_blowfish_setkey( mbedtls_blowfish_context *ctx, const unsigned char *key, unsigned int keybits )
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/include/mbedtls/blowfish.h"
```

**功能说明**

- 为 Blowfish 上下文设置密钥。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| ctx | mbedtls_blowfish_context * | Blowfish 上下文 | 不为NULL |
| key | const unsigned char * | 密钥数据 | 不为NULL |
| keybits | unsigned int | 密钥长度，单位：bit | 32 ~ 448 |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| 0 | 执行成功 | 运算成功完成 |
| Other | 其他错误码 | 运算失败 |

### mbedtls_blowfish_crypt_ecb <a id="mbedtls_blowfish_crypt_ecb"></a>

```c
int mbedtls_blowfish_crypt_ecb( mbedtls_blowfish_context *ctx, int mode, const unsigned char input[MBEDTLS_BLOWFISH_BLOCKSIZE], unsigned char output[MBEDTLS_BLOWFISH_BLOCKSIZE] )
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/include/mbedtls/blowfish.h"
```

**功能说明**

- 执行 Blowfish ECB 模式的单分组加解密。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| ctx | mbedtls_blowfish_context * | Blowfish 上下文 | 不为NULL |
| mode | int | 运算模式（加密或解密） | - |
| input | const unsigned char[MBEDTLS_BLOWFISH_BLOCKSIZE] | 输入分组 | 不为NULL |
| output | unsigned char[MBEDTLS_BLOWFISH_BLOCKSIZE] | 输出分组缓冲区 | 不为NULL |

**出参**

| 名称 | 数据类型 | 输出说明 |
| ---- | ---- | ---- |
| output | unsigned char[MBEDTLS_BLOWFISH_BLOCKSIZE] | 输出分组 |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| 0 | 执行成功 | 运算成功完成 |
| Other | 其他错误码 | 运算失败 |

## Structures

### mbedtls_blowfish_context <a id="struct_mbedtls_blowfish_context"></a>

```c
typedef struct {
    uint32_t P[MBEDTLS_BLOWFISH_ROUNDS + 2];
    uint32_t S[4][256];
} mbedtls_blowfish_context;
```

**成员说明**

| 成员名称 | 数据类型 | 描述 |
| ------- | ------- | ---- |
| P | uint32_t[MBEDTLS_BLOWFISH_ROUNDS + 2] | 子密钥 P 数组 |
| S | uint32_t[4][256] | 子密钥 S 盒 |
