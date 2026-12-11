# SHA256 Alt

SHA256 Alt 模块定义 SHA256 与 SHA224（Secure Hash Algorithm 256/224）摘要运算共用的硬件加固上下文结构体类型 mbedtls_sha256_context。

**模块公共头文件**

```c
#include "open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/sha256_alt.h"
```

## Structures

### mbedtls_sha256_context <a id="struct_mbedtls_sha256_context"></a>

```c
typedef struct mbedtls_sha256_context {
    mbedtls_alt_hash_clone_ctx clone_ctx;
    unsigned int result_size;
} mbedtls_sha256_context;
```

**成员说明**

| 成员名称 | 数据类型 | 描述 |
| ------- | ------- | ---- |
| clone_ctx | mbedtls_alt_hash_clone_ctx | 哈希运算上下文，保存当前 SHA256 或 SHA224 摘要运算的中间状态与算法类型 |
| result_size | unsigned int | 摘要结果长度，单位：Bytes，<br>SHA256 运算：32；<br>SHA224 运算：28。 |
