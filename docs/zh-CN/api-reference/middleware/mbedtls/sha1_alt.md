# SHA1 Alt

SHA1 Alt 模块定义 SHA1（Secure Hash Algorithm 1）摘要运算的硬件加固上下文结构体类型 mbedtls_sha1_context。

**模块公共头文件**

```c
#include "open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/sha1_alt.h"
```

## Structures

### mbedtls_sha1_context <a id="struct_mbedtls_sha1_context"></a>

```c
typedef struct mbedtls_sha1_context {
    mbedtls_alt_hash_clone_ctx clone_ctx;
    unsigned int result_size;
} mbedtls_sha1_context;
```

**成员说明**

| 成员名称 | 数据类型 | 描述 |
| ------- | ------- | ---- |
| clone_ctx | mbedtls_alt_hash_clone_ctx | 哈希运算上下文，保存当前 SHA1 摘要运算的中间状态与算法类型 |
| result_size | unsigned int | 摘要结果长度，单位：Bytes，SHA1 运算为 20 |
