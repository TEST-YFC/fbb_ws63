# AES Alt

AES Alt 模块定义 AES（Advanced Encryption Standard）硬件加固实现的上下文结构体类型 mbedtls_aes_context 与 XTS 模式上下文 mbedtls_aes_xts_context。

**模块公共头文件**

```c
#include "open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/aes_alt.h"
```

## Structures

### mbedtls_aes_context <a id="struct_mbedtls_aes_context"></a>

```c
typedef struct mbedtls_aes_context {
    uint8_t key[32];
    uint32_t key_len;
}
mbedtls_aes_context;
```

**成员说明**

| 成员名称 | 数据类型 | 描述 |
| ------- | ------- | ---- |
| key | uint8_t[32] | AES 密钥数据 |
| key_len | uint32_t | 密钥长度，单位：Bytes |

### mbedtls_aes_xts_context <a id="struct_mbedtls_aes_xts_context"></a>

```c
typedef struct mbedtls_aes_xts_context {
    mbedtls_aes_context MBEDTLS_PRIVATE(crypt);
    mbedtls_aes_context MBEDTLS_PRIVATE(tweak);
} mbedtls_aes_xts_context;
```

**成员说明**

| 成员名称 | 数据类型 | 描述 |
| ------- | ------- | ---- |
| crypt | mbedtls_aes_context | AES 分组加解密使用的上下文 |
| tweak | mbedtls_aes_context | tweak 计算使用的 AES 上下文 |
