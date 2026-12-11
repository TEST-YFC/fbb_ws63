# MbedTLS Harden Adapt API

MbedTLS Harden Adapt API 模块提供硬件加固密码层的统一适配入口，覆盖 AES、哈希、ECC、RSA、模运算与随机数等算法的硬件执行接口。

**模块公共头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/mbedtls_harden_adapt_api.h"
```
## 接口清单

| 接口名称 | 功能简述 |
| -------- | -------- |
| [mbedtls_alt_aes_cbc_decrypt](#mbedtls_alt_aes_cbc_decrypt) | 解密 |
| [mbedtls_alt_aes_cbc_encrypt](#mbedtls_alt_aes_cbc_encrypt) | 加密 |
| [mbedtls_alt_aes_cfb8_decrypt](#mbedtls_alt_aes_cfb8_decrypt) | 解密 |
| [mbedtls_alt_aes_cfb8_encrypt](#mbedtls_alt_aes_cfb8_encrypt) | 加密 |
| [mbedtls_alt_aes_ctr_crypt](#mbedtls_alt_aes_ctr_crypt) | 加解密运算 |
| [mbedtls_alt_aes_decrypt](#mbedtls_alt_aes_decrypt) | 解密 |
| [mbedtls_alt_aes_encrypt](#mbedtls_alt_aes_encrypt) | 加密 |
| [mbedtls_alt_aes_ofb_crypt](#mbedtls_alt_aes_ofb_crypt) | 加解密运算 |
| [mbedtls_alt_aes_register](#mbedtls_alt_aes_register) | 执行 mbedtls_alt_aes_register 接口的功能 |
| [mbedtls_alt_ecdh_compute_shared](#mbedtls_alt_ecdh_compute_shared) | 计算共享密钥 |
| [mbedtls_alt_ecdsa_genkey](#mbedtls_alt_ecdsa_genkey) | 生成密钥 |
| [mbedtls_alt_ecdsa_sign](#mbedtls_alt_ecdsa_sign) | 生成签名 |
| [mbedtls_alt_ecdsa_verify](#mbedtls_alt_ecdsa_verify) | 验证签名 |
| [mbedtls_alt_ecp_mul](#mbedtls_alt_ecp_mul) | 计算标量乘法 |
| [mbedtls_alt_ecp_register](#mbedtls_alt_ecp_register) | 执行 mbedtls_alt_ecp_register 接口的功能 |
| [mbedtls_alt_hash_finish](#mbedtls_alt_hash_finish) | 输出运算结果 |
| [mbedtls_alt_hash_register](#mbedtls_alt_hash_register) | 执行 mbedtls_alt_hash_register 接口的功能 |
| [mbedtls_alt_hash_start](#mbedtls_alt_hash_start) | 开始运算 |
| [mbedtls_alt_hash_update](#mbedtls_alt_hash_update) | 追加输入数据 |
| [mbedtls_alt_hkdf](#mbedtls_alt_hkdf) | 执行 mbedtls_alt_hkdf 接口的功能 |
| [mbedtls_alt_hkdf_expand](#mbedtls_alt_hkdf_expand) | 执行 mbedtls_alt_hkdf_expand 接口的功能 |
| [mbedtls_alt_hkdf_extract](#mbedtls_alt_hkdf_extract) | 执行 mbedtls_alt_hkdf_extract 接口的功能 |
| [mbedtls_alt_pkcs5_pbkdf2_hmac](#mbedtls_alt_pkcs5_pbkdf2_hmac) | 执行 mbedtls_alt_pkcs5_pbkdf2_hmac 接口的功能 |
| [mbedtls_alt_rsa_private_decrypt](#mbedtls_alt_rsa_private_decrypt) | 解密 |
| [mbedtls_alt_rsa_private_sign](#mbedtls_alt_rsa_private_sign) | 生成签名 |
| [mbedtls_alt_rsa_public_encrypt](#mbedtls_alt_rsa_public_encrypt) | 加密 |
| [mbedtls_alt_rsa_public_verify](#mbedtls_alt_rsa_public_verify) | 验证签名 |

## Functions

### mbedtls_alt_aes_cbc_decrypt <a id="mbedtls_alt_aes_cbc_decrypt"></a>

```c
int mbedtls_alt_aes_cbc_decrypt(unsigned char *key, unsigned key_len, unsigned char iv[16], const unsigned char *src, unsigned char *dst, unsigned int data_len)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/mbedtls_harden_adapt_api.h"
```

**功能说明**

- 解密。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| key | unsigned char * | 参考签名 | - |
| key_len | unsigned | 参考签名 | - |
| src | const unsigned char * | 出参指针 | - |
| dst | unsigned char * | 出参指针 | - |
| data_len | unsigned int | 参考签名 | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| - | 以实现为准 | 运算结果或错误码 |

### mbedtls_alt_aes_cbc_encrypt <a id="mbedtls_alt_aes_cbc_encrypt"></a>

```c
int mbedtls_alt_aes_cbc_encrypt(unsigned char *key, unsigned key_len, unsigned char iv[16], const unsigned char *src, unsigned char *dst, unsigned int data_len)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/mbedtls_harden_adapt_api.h"
```

**功能说明**

- 加密。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| key | unsigned char * | 参考签名 | - |
| key_len | unsigned | 参考签名 | - |
| src | const unsigned char * | 出参指针 | - |
| dst | unsigned char * | 出参指针 | - |
| data_len | unsigned int | 参考签名 | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| - | 以实现为准 | 运算结果或错误码 |

### mbedtls_alt_aes_cfb8_decrypt <a id="mbedtls_alt_aes_cfb8_decrypt"></a>

```c
int mbedtls_alt_aes_cfb8_decrypt(unsigned char *key, unsigned key_len, unsigned char iv[16], const unsigned char *src, unsigned char *dst, unsigned int data_len)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/mbedtls_harden_adapt_api.h"
```

**功能说明**

- 解密。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| key | unsigned char * | 参考签名 | - |
| key_len | unsigned | 参考签名 | - |
| src | const unsigned char * | 出参指针 | - |
| dst | unsigned char * | 出参指针 | - |
| data_len | unsigned int | 参考签名 | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| - | 以实现为准 | 运算结果或错误码 |

### mbedtls_alt_aes_cfb8_encrypt <a id="mbedtls_alt_aes_cfb8_encrypt"></a>

```c
int mbedtls_alt_aes_cfb8_encrypt(unsigned char *key, unsigned key_len, unsigned char iv[16], const unsigned char *src, unsigned char *dst, unsigned int data_len)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/mbedtls_harden_adapt_api.h"
```

**功能说明**

- 加密。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| key | unsigned char * | 参考签名 | - |
| key_len | unsigned | 参考签名 | - |
| src | const unsigned char * | 出参指针 | - |
| dst | unsigned char * | 出参指针 | - |
| data_len | unsigned int | 参考签名 | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| - | 以实现为准 | 运算结果或错误码 |

### mbedtls_alt_aes_ctr_crypt <a id="mbedtls_alt_aes_ctr_crypt"></a>

```c
int mbedtls_alt_aes_ctr_crypt(unsigned char *key, unsigned key_len, unsigned char *nc_off, unsigned char nonce_counter[16], unsigned char stream_block[16], const unsigned char *src, unsigned char *dst, unsigned int data_len)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/mbedtls_harden_adapt_api.h"
```

**功能说明**

- 加解密运算。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| key | unsigned char * | 参考签名 | - |
| key_len | unsigned | 参考签名 | - |
| nc_off | unsigned char * | 参考签名 | - |
| src | const unsigned char * | 出参指针 | - |
| dst | unsigned char * | 出参指针 | - |
| data_len | unsigned int | 参考签名 | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| - | 以实现为准 | 运算结果或错误码 |

### mbedtls_alt_aes_decrypt <a id="mbedtls_alt_aes_decrypt"></a>

```c
int mbedtls_alt_aes_decrypt(unsigned char *key, unsigned int key_len, const unsigned char src[16], unsigned char dst[16])
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/mbedtls_harden_adapt_api.h"
```

**功能说明**

- 解密。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| key | unsigned char * | 参考签名 | - |
| key_len | unsigned int | 参考签名 | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| - | 以实现为准 | 运算结果或错误码 |

### mbedtls_alt_aes_encrypt <a id="mbedtls_alt_aes_encrypt"></a>

```c
int mbedtls_alt_aes_encrypt(unsigned char *key, unsigned int key_len, const unsigned char src[16], unsigned char dst[16])
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/mbedtls_harden_adapt_api.h"
```

**功能说明**

- 加密。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| key | unsigned char * | 参考签名 | - |
| key_len | unsigned int | 参考签名 | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| - | 以实现为准 | 运算结果或错误码 |

### mbedtls_alt_aes_ofb_crypt <a id="mbedtls_alt_aes_ofb_crypt"></a>

```c
int mbedtls_alt_aes_ofb_crypt(unsigned char *key, unsigned key_len, unsigned char *iv_off, unsigned char iv[16], const unsigned char *src, unsigned char *dst, unsigned int data_len)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/mbedtls_harden_adapt_api.h"
```

**功能说明**

- 加解密运算。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| key | unsigned char * | 参考签名 | - |
| key_len | unsigned | 参考签名 | - |
| iv_off | unsigned char * | 参考签名 | - |
| src | const unsigned char * | 出参指针 | - |
| dst | unsigned char * | 出参指针 | - |
| data_len | unsigned int | 参考签名 | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| - | 以实现为准 | 运算结果或错误码 |

### mbedtls_alt_aes_register <a id="mbedtls_alt_aes_register"></a>

```c
void mbedtls_alt_aes_register(const mbedtls_alt_aes_harden_func *aes_func)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/mbedtls_harden_adapt_api.h"
```

**功能说明**

- 执行 mbedtls_alt_aes_register 接口的功能。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| aes_func | const mbedtls_alt_aes_harden_func * | 出参指针 | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| - | 以实现为准 | 运算结果或错误码 |

### mbedtls_alt_ecdh_compute_shared <a id="mbedtls_alt_ecdh_compute_shared"></a>

```c
int mbedtls_alt_ecdh_compute_shared(mbedtls_alt_ecp_curve_type curve_type, const mbedtls_alt_ecp_point *input_pub_key, const mbedtls_alt_ecp_data *input_priv_key, const mbedtls_alt_ecp_data *output_shared_key)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/mbedtls_harden_adapt_api.h"
```

**功能说明**

- 计算共享密钥。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| curve_type | mbedtls_alt_ecp_curve_type | 参考签名 | - |
| input_pub_key | const mbedtls_alt_ecp_point * | 参考签名 | - |
| input_priv_key | const mbedtls_alt_ecp_data * | 出参指针 | - |
| output_shared_key | const mbedtls_alt_ecp_data * | 出参指针 | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| - | 以实现为准 | 运算结果或错误码 |

### mbedtls_alt_ecdsa_genkey <a id="mbedtls_alt_ecdsa_genkey"></a>

```c
int mbedtls_alt_ecdsa_genkey(mbedtls_alt_ecp_curve_type curve_type, const mbedtls_alt_ecp_data *output_priv_key, const mbedtls_alt_ecp_point *output_pub_key)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/mbedtls_harden_adapt_api.h"
```

**功能说明**

- 生成密钥。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| curve_type | mbedtls_alt_ecp_curve_type | 参考签名 | - |
| output_priv_key | const mbedtls_alt_ecp_data * | 出参指针 | - |
| output_pub_key | const mbedtls_alt_ecp_point * | 出参指针 | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| - | 以实现为准 | 运算结果或错误码 |

### mbedtls_alt_ecdsa_sign <a id="mbedtls_alt_ecdsa_sign"></a>

```c
int mbedtls_alt_ecdsa_sign(mbedtls_alt_ecp_curve_type curve_type, const mbedtls_alt_ecp_data *priv_key, const mbedtls_alt_ecp_data *hash_data, const mbedtls_alt_ecp_data *r_data, const mbedtls_alt_ecp_data *s_data)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/mbedtls_harden_adapt_api.h"
```

**功能说明**

- 生成签名。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| curve_type | mbedtls_alt_ecp_curve_type | 参考签名 | - |
| priv_key | const mbedtls_alt_ecp_data * | 出参指针 | - |
| hash_data | const mbedtls_alt_ecp_data * | 出参指针 | - |
| r_data | const mbedtls_alt_ecp_data * | 出参指针 | - |
| s_data | const mbedtls_alt_ecp_data * | 出参指针 | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| - | 以实现为准 | 运算结果或错误码 |

### mbedtls_alt_ecdsa_verify <a id="mbedtls_alt_ecdsa_verify"></a>

```c
int mbedtls_alt_ecdsa_verify(mbedtls_alt_ecp_curve_type curve_type, const mbedtls_alt_ecp_point *pub_key, const mbedtls_alt_ecp_data *hash_data, const mbedtls_alt_ecp_data *r_data, const mbedtls_alt_ecp_data *s_data)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/mbedtls_harden_adapt_api.h"
```

**功能说明**

- 验证签名。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| curve_type | mbedtls_alt_ecp_curve_type | 参考签名 | - |
| pub_key | const mbedtls_alt_ecp_point * | 参考签名 | - |
| hash_data | const mbedtls_alt_ecp_data * | 出参指针 | - |
| r_data | const mbedtls_alt_ecp_data * | 出参指针 | - |
| s_data | const mbedtls_alt_ecp_data * | 出参指针 | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| - | 以实现为准 | 运算结果或错误码 |

### mbedtls_alt_ecp_mul <a id="mbedtls_alt_ecp_mul"></a>

```c
int mbedtls_alt_ecp_mul(mbedtls_alt_ecp_curve_type curve_type, const mbedtls_alt_ecp_data *k, const mbedtls_alt_ecp_point *p, const mbedtls_alt_ecp_point *r)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/mbedtls_harden_adapt_api.h"
```

**功能说明**

- 计算标量乘法。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| curve_type | mbedtls_alt_ecp_curve_type | 参考签名 | - |
| k | const mbedtls_alt_ecp_data * | 参考签名 | - |
| p | const mbedtls_alt_ecp_point * | 参考签名 | - |
| r | const mbedtls_alt_ecp_point * | 出参指针 | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| - | 以实现为准 | 运算结果或错误码 |

### mbedtls_alt_ecp_register <a id="mbedtls_alt_ecp_register"></a>

```c
void mbedtls_alt_ecp_register(const mbedtls_alt_ecp_harden_func *ecp_func)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/mbedtls_harden_adapt_api.h"
```

**功能说明**

- 执行 mbedtls_alt_ecp_register 接口的功能。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| ecp_func | const mbedtls_alt_ecp_harden_func * | 参考签名 | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| - | 以实现为准 | 运算结果或错误码 |

### mbedtls_alt_hash_finish <a id="mbedtls_alt_hash_finish"></a>

```c
int mbedtls_alt_hash_finish(mbedtls_alt_hash_clone_ctx *clone_ctx, unsigned char *out, unsigned int out_len)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/mbedtls_harden_adapt_api.h"
```

**功能说明**

- 输出运算结果。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| clone_ctx | mbedtls_alt_hash_clone_ctx * | 出参指针 | - |
| out | unsigned char * | 出参指针 | - |
| out_len | unsigned int | 参考签名 | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| - | 以实现为准 | 运算结果或错误码 |

### mbedtls_alt_hash_register <a id="mbedtls_alt_hash_register"></a>

```c
void mbedtls_alt_hash_register(const mbedtls_alt_hash_harden_func *hash_func)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/mbedtls_harden_adapt_api.h"
```

**功能说明**

- 执行 mbedtls_alt_hash_register 接口的功能。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| hash_func | const mbedtls_alt_hash_harden_func * | 出参指针 | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| - | 以实现为准 | 运算结果或错误码 |

### mbedtls_alt_hash_start <a id="mbedtls_alt_hash_start"></a>

```c
int mbedtls_alt_hash_start(mbedtls_alt_hash_clone_ctx *clone_ctx, mbedtls_alt_hash_type hash_type)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/mbedtls_harden_adapt_api.h"
```

**功能说明**

- 开始运算。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| clone_ctx | mbedtls_alt_hash_clone_ctx * | 出参指针 | - |
| hash_type | mbedtls_alt_hash_type | 参考签名 | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| - | 以实现为准 | 运算结果或错误码 |

### mbedtls_alt_hash_update <a id="mbedtls_alt_hash_update"></a>

```c
int mbedtls_alt_hash_update(mbedtls_alt_hash_clone_ctx *clone_ctx, const unsigned char *data, unsigned int data_len)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/mbedtls_harden_adapt_api.h"
```

**功能说明**

- 追加输入数据。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| clone_ctx | mbedtls_alt_hash_clone_ctx * | 出参指针 | - |
| data | const unsigned char * | 参考签名 | - |
| data_len | unsigned int | 参考签名 | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| - | 以实现为准 | 运算结果或错误码 |

### mbedtls_alt_hkdf <a id="mbedtls_alt_hkdf"></a>

```c
int mbedtls_alt_hkdf(mbedtls_alt_hash_type hmac_type, const unsigned char *salt, unsigned int salt_len, const unsigned char *ikm, unsigned int ikm_len, const unsigned char *info, unsigned int info_len, unsigned char *okm, unsigned int okm_len)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/mbedtls_harden_adapt_api.h"
```

**功能说明**

- 执行 mbedtls_alt_hkdf 接口的功能。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| hmac_type | mbedtls_alt_hash_type | 参考签名 | - |
| salt | const unsigned char * | 出参指针 | - |
| salt_len | unsigned int | 参考签名 | - |
| ikm | const unsigned char * | 参考签名 | - |
| ikm_len | unsigned int | 参考签名 | - |
| info | const unsigned char * | 参考签名 | - |
| info_len | unsigned int | 参考签名 | - |
| okm | unsigned char * | 参考签名 | - |
| okm_len | unsigned int | 参考签名 | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| - | 以实现为准 | 运算结果或错误码 |

### mbedtls_alt_hkdf_expand <a id="mbedtls_alt_hkdf_expand"></a>

```c
int mbedtls_alt_hkdf_expand(mbedtls_alt_hash_type hmac_type, const unsigned char *prk, unsigned int prk_len, const unsigned char *info, unsigned int info_len, unsigned char *okm, unsigned int okm_len)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/mbedtls_harden_adapt_api.h"
```

**功能说明**

- 执行 mbedtls_alt_hkdf_expand 接口的功能。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| hmac_type | mbedtls_alt_hash_type | 参考签名 | - |
| prk | const unsigned char * | 出参指针 | - |
| prk_len | unsigned int | 参考签名 | - |
| info | const unsigned char * | 参考签名 | - |
| info_len | unsigned int | 参考签名 | - |
| okm | unsigned char * | 参考签名 | - |
| okm_len | unsigned int | 参考签名 | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| - | 以实现为准 | 运算结果或错误码 |

### mbedtls_alt_hkdf_extract <a id="mbedtls_alt_hkdf_extract"></a>

```c
int mbedtls_alt_hkdf_extract(mbedtls_alt_hash_type hmac_type, const unsigned char *salt, unsigned int salt_len, const unsigned char *ikm, unsigned int ikm_len, unsigned char *prk)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/mbedtls_harden_adapt_api.h"
```

**功能说明**

- 执行 mbedtls_alt_hkdf_extract 接口的功能。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| hmac_type | mbedtls_alt_hash_type | 参考签名 | - |
| salt | const unsigned char * | 出参指针 | - |
| salt_len | unsigned int | 参考签名 | - |
| ikm | const unsigned char * | 参考签名 | - |
| ikm_len | unsigned int | 参考签名 | - |
| prk | unsigned char * | 出参指针 | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| - | 以实现为准 | 运算结果或错误码 |

### mbedtls_alt_pkcs5_pbkdf2_hmac <a id="mbedtls_alt_pkcs5_pbkdf2_hmac"></a>

```c
int mbedtls_alt_pkcs5_pbkdf2_hmac(mbedtls_alt_hash_type hmac_type, const unsigned char *password, unsigned int plen, const unsigned char *salt, unsigned int slen, unsigned int iteration_count, unsigned int key_length, unsigned char *output)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/mbedtls_harden_adapt_api.h"
```

**功能说明**

- 执行 mbedtls_alt_pkcs5_pbkdf2_hmac 接口的功能。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| hmac_type | mbedtls_alt_hash_type | 参考签名 | - |
| password | const unsigned char * | 出参指针 | - |
| plen | unsigned int | 参考签名 | - |
| salt | const unsigned char * | 出参指针 | - |
| slen | unsigned int | 参考签名 | - |
| iteration_count | unsigned int | 参考签名 | - |
| key_length | unsigned int | 参考签名 | - |
| output | unsigned char * | 出参指针 | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| - | 以实现为准 | 运算结果或错误码 |

### mbedtls_alt_rsa_private_decrypt <a id="mbedtls_alt_rsa_private_decrypt"></a>

```c
int mbedtls_alt_rsa_private_decrypt(const mbedtls_rsa_context *ctx, const unsigned char *label, unsigned int label_len, const unsigned char *input, unsigned int ilen, unsigned char *output, unsigned int olen_max, unsigned int *olen)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/mbedtls_harden_adapt_api.h"
```

**功能说明**

- 解密。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| ctx | const mbedtls_rsa_context * | 出参指针 | - |
| label | const unsigned char * | 参考签名 | - |
| label_len | unsigned int | 参考签名 | - |
| input | const unsigned char * | 参考签名 | - |
| ilen | unsigned int | 参考签名 | - |
| output | unsigned char * | 出参指针 | - |
| olen_max | unsigned int | 参考签名 | - |
| olen | unsigned int * | 参考签名 | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| - | 以实现为准 | 运算结果或错误码 |

### mbedtls_alt_rsa_private_sign <a id="mbedtls_alt_rsa_private_sign"></a>

```c
int mbedtls_alt_rsa_private_sign(const mbedtls_rsa_context *ctx, const unsigned char *hash, unsigned int hashlen, unsigned char *sig, unsigned int olen)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/mbedtls_harden_adapt_api.h"
```

**功能说明**

- 生成签名。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| ctx | const mbedtls_rsa_context * | 出参指针 | - |
| hash | const unsigned char * | 出参指针 | - |
| hashlen | unsigned int | 参考签名 | - |
| sig | unsigned char * | 出参指针 | - |
| olen | unsigned int | 参考签名 | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| - | 以实现为准 | 运算结果或错误码 |

### mbedtls_alt_rsa_public_encrypt <a id="mbedtls_alt_rsa_public_encrypt"></a>

```c
int mbedtls_alt_rsa_public_encrypt(const mbedtls_rsa_context *ctx, const unsigned char *label, unsigned int label_len, const unsigned char *input, unsigned int ilen, unsigned char *output, unsigned int olen)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/mbedtls_harden_adapt_api.h"
```

**功能说明**

- 加密。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| ctx | const mbedtls_rsa_context * | 出参指针 | - |
| label | const unsigned char * | 参考签名 | - |
| label_len | unsigned int | 参考签名 | - |
| input | const unsigned char * | 参考签名 | - |
| ilen | unsigned int | 参考签名 | - |
| output | unsigned char * | 出参指针 | - |
| olen | unsigned int | 参考签名 | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| - | 以实现为准 | 运算结果或错误码 |

### mbedtls_alt_rsa_public_verify <a id="mbedtls_alt_rsa_public_verify"></a>

```c
int mbedtls_alt_rsa_public_verify(const mbedtls_rsa_context *ctx, const unsigned char *hash, unsigned int hashlen, const unsigned char *sig, unsigned int olen)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/mbedtls_harden_adapt_api.h"
```

**功能说明**

- 验证签名。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| ctx | const mbedtls_rsa_context * | 出参指针 | - |
| hash | const unsigned char * | 出参指针 | - |
| hashlen | unsigned int | 参考签名 | - |
| sig | const unsigned char * | 出参指针 | - |
| olen | unsigned int | 参考签名 | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| - | 以实现为准 | 运算结果或错误码 |
