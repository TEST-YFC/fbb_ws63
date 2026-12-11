# AES Harden Impl

AES Harden Impl 模块提供 AES 硬件加固实现的底层运算接口，覆盖初始化、单分组加解密、CBC/CTR/OFB 工作模式与资源释放。

**模块公共头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/aes_harden_impl.h"
```
## 接口清单

| 接口名称 | 功能简述 |
| -------- | -------- |
| [mbedtls_alt_aes_init](#mbedtls_alt_aes_init) | 初始化 AES 硬件加固运算环境 |
| [mbedtls_alt_aes_deinit](#mbedtls_alt_aes_deinit) | 释放 AES 硬件加固运算环境占用的资源 |
| [mbedtls_alt_aes_encrypt_impl](#mbedtls_alt_aes_encrypt_impl) | 通过硬件加固实现加密单个 16 字节分组 |
| [mbedtls_alt_aes_decrypt_impl](#mbedtls_alt_aes_decrypt_impl) | 通过硬件加固实现解密单个 16 字节分组 |
| [mbedtls_alt_aes_cbc_encrypt_impl](#mbedtls_alt_aes_cbc_encrypt_impl) | 通过硬件加固实现执行 AES CBC 模式加密 |
| [mbedtls_alt_aes_cbc_decrypt_impl](#mbedtls_alt_aes_cbc_decrypt_impl) | 通过硬件加固实现执行 AES CBC 模式解密 |
| [mbedtls_alt_aes_ctr_crypt_impl](#mbedtls_alt_aes_ctr_crypt_impl) | 通过硬件加固实现执行 AES CTR 模式加解密 |
| [mbedtls_alt_aes_ofb_crypt_impl](#mbedtls_alt_aes_ofb_crypt_impl) | 通过硬件加固实现执行 AES OFB 模式加解密 |

## Functions

### mbedtls_alt_aes_init <a id="mbedtls_alt_aes_init"></a>

```c
int mbedtls_alt_aes_init(void)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/aes_harden_impl.h"
```

**功能说明**

- 初始化 AES 硬件加固运算环境。

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| 0 | 执行成功 | 运算成功完成 |
| Other | 其他错误码 | 运算失败，具体值以硬件加固层实现为准 |

### mbedtls_alt_aes_deinit <a id="mbedtls_alt_aes_deinit"></a>

```c
int mbedtls_alt_aes_deinit(void)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/aes_harden_impl.h"
```

**功能说明**

- 释放 AES 硬件加固运算环境占用的资源。

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| 0 | 执行成功 | 运算成功完成 |
| Other | 其他错误码 | 运算失败，具体值以硬件加固层实现为准 |

### mbedtls_alt_aes_encrypt_impl <a id="mbedtls_alt_aes_encrypt_impl"></a>

```c
int mbedtls_alt_aes_encrypt_impl(const unsigned char *key, unsigned int key_len, const unsigned char src[16], unsigned char dst[16])
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/aes_harden_impl.h"
```

**功能说明**

- 通过硬件加固实现加密单个 16 字节分组。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| key | const unsigned char * | 密钥数据 | 不为NULL |
| key_len | unsigned int | 密钥长度，单位：Bytes | - |
| src | const unsigned char[16] | 明文分组 | 不为NULL |
| dst | unsigned char[16] | 密文分组输出缓冲区 | 不为NULL |

**出参**

| 名称 | 数据类型 | 输出说明 |
| ---- | ---- | ---- |
| dst | unsigned char[16] | 密文分组 |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| 0 | 执行成功 | 运算成功完成 |
| Other | 其他错误码 | 运算失败，具体值以硬件加固层实现为准 |

### mbedtls_alt_aes_decrypt_impl <a id="mbedtls_alt_aes_decrypt_impl"></a>

```c
int mbedtls_alt_aes_decrypt_impl(const unsigned char *key, unsigned int key_len, const unsigned char src[16], unsigned char dst[16])
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/aes_harden_impl.h"
```

**功能说明**

- 通过硬件加固实现解密单个 16 字节分组。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| key | const unsigned char * | 密钥数据 | 不为NULL |
| key_len | unsigned int | 密钥长度，单位：Bytes | - |
| src | const unsigned char[16] | 密文分组 | 不为NULL |
| dst | unsigned char[16] | 明文分组输出缓冲区 | 不为NULL |

**出参**

| 名称 | 数据类型 | 输出说明 |
| ---- | ---- | ---- |
| dst | unsigned char[16] | 明文分组 |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| 0 | 执行成功 | 运算成功完成 |
| Other | 其他错误码 | 运算失败，具体值以硬件加固层实现为准 |

### mbedtls_alt_aes_cbc_encrypt_impl <a id="mbedtls_alt_aes_cbc_encrypt_impl"></a>

```c
int mbedtls_alt_aes_cbc_encrypt_impl(const unsigned char *key, unsigned key_len, unsigned char iv[16], const unsigned char *src, unsigned char *dst, unsigned int data_len)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/aes_harden_impl.h"
```

**功能说明**

- 通过硬件加固实现执行 AES CBC 模式加密。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| key | const unsigned char * | 密钥数据 | 不为NULL |
| key_len | unsigned | 密钥长度，单位：Bytes | - |
| iv | unsigned char[16] | 初始向量 | 不为NULL |
| src | const unsigned char * | 明文数据 | 不为NULL |
| dst | unsigned char * | 密文数据输出缓冲区 | 不为NULL |
| data_len | unsigned int | 数据长度，单位：Bytes | - |

**出参**

| 名称 | 数据类型 | 输出说明 |
| ---- | ---- | ---- |
| dst | unsigned char * | 密文数据 |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| 0 | 执行成功 | 运算成功完成 |
| Other | 其他错误码 | 运算失败，具体值以硬件加固层实现为准 |

### mbedtls_alt_aes_cbc_decrypt_impl <a id="mbedtls_alt_aes_cbc_decrypt_impl"></a>

```c
int mbedtls_alt_aes_cbc_decrypt_impl(const unsigned char *key, unsigned key_len, unsigned char iv[16], const unsigned char *src, unsigned char *dst, unsigned int data_len)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/aes_harden_impl.h"
```

**功能说明**

- 通过硬件加固实现执行 AES CBC 模式解密。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| key | const unsigned char * | 密钥数据 | 不为NULL |
| key_len | unsigned | 密钥长度，单位：Bytes | - |
| iv | unsigned char[16] | 初始向量 | 不为NULL |
| src | const unsigned char * | 密文数据 | 不为NULL |
| dst | unsigned char * | 明文数据输出缓冲区 | 不为NULL |
| data_len | unsigned int | 数据长度，单位：Bytes | - |

**出参**

| 名称 | 数据类型 | 输出说明 |
| ---- | ---- | ---- |
| dst | unsigned char * | 明文数据 |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| 0 | 执行成功 | 运算成功完成 |
| Other | 其他错误码 | 运算失败，具体值以硬件加固层实现为准 |

### mbedtls_alt_aes_ctr_crypt_impl <a id="mbedtls_alt_aes_ctr_crypt_impl"></a>

```c
int mbedtls_alt_aes_ctr_crypt_impl(const unsigned char *key, unsigned key_len, unsigned char *nc_off, unsigned char nonce_counter[16], unsigned char stream_block[16], const unsigned char *src, unsigned char *dst, unsigned int data_len)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/aes_harden_impl.h"
```

**功能说明**

- 通过硬件加固实现执行 AES CTR 模式加解密。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| key | const unsigned char * | 密钥数据 | 不为NULL |
| key_len | unsigned | 密钥长度，单位：Bytes | - |
| nc_off | unsigned char * | 计数器偏移出参指针 | 不为NULL |
| nonce_counter | unsigned char[16] | 计数器初始值 | 不为NULL |
| stream_block | unsigned char[16] | 流密码缓存 | 不为NULL |
| src | const unsigned char * | 输入数据 | 不为NULL |
| dst | unsigned char * | 输出数据缓冲区 | 不为NULL |
| data_len | unsigned int | 数据长度，单位：Bytes | - |

**出参**

| 名称 | 数据类型 | 输出说明 |
| ---- | ---- | ---- |
| dst | unsigned char * | 输出数据 |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| 0 | 执行成功 | 运算成功完成 |
| Other | 其他错误码 | 运算失败，具体值以硬件加固层实现为准 |

### mbedtls_alt_aes_ofb_crypt_impl <a id="mbedtls_alt_aes_ofb_crypt_impl"></a>

```c
int mbedtls_alt_aes_ofb_crypt_impl(const unsigned char *key, unsigned key_len, unsigned char *iv_off, unsigned char iv[16], const unsigned char *src, unsigned char *dst, unsigned int data_len)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/aes_harden_impl.h"
```

**功能说明**

- 通过硬件加固实现执行 AES OFB 模式加解密。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| key | const unsigned char * | 密钥数据 | 不为NULL |
| key_len | unsigned | 密钥长度，单位：Bytes | - |
| iv_off | unsigned char * | 初始向量偏移出参指针 | 不为NULL |
| iv | unsigned char[16] | 初始向量 | 不为NULL |
| src | const unsigned char * | 输入数据 | 不为NULL |
| dst | unsigned char * | 输出数据缓冲区 | 不为NULL |
| data_len | unsigned int | 数据长度，单位：Bytes | - |

**出参**

| 名称 | 数据类型 | 输出说明 |
| ---- | ---- | ---- |
| dst | unsigned char * | 输出数据 |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| 0 | 执行成功 | 运算成功完成 |
| Other | 其他错误码 | 运算失败，具体值以硬件加固层实现为准 |
