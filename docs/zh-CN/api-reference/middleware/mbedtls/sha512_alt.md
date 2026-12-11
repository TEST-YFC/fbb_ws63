# SHA512 Alt

SHA512 Alt（Secure Hash Algorithm 512 Alternate）定义 SHA512 与 SHA384（Secure Hash Algorithm 384）摘要运算共用的上下文结构体类型 mbedtls_sha512_context。该上下文由哈希运算上下文与摘要结果长度两个成员组成。

**模块公共头文件**

```c
#include "open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/sha512_alt.h"
```

## Structures

### mbedtls_sha512_context <a id="struct_mbedtls_sha512_context"></a>

```c
typedef struct mbedtls_sha512_context {
    mbedtls_alt_hash_clone_ctx clone_ctx;
    unsigned int result_size;
} mbedtls_sha512_context;
```

**成员说明**

| 成员名称 | 数据类型 | 描述 |
| ------- | ------- | ---- |
| clone_ctx | mbedtls_alt_hash_clone_ctx | 哈希运算上下文，保存当前 SHA512 或 SHA384 摘要运算的中间状态与算法类型。 |
| result_size | unsigned int | 摘要结果长度，单位 Bytes：<br>SHA512 运算：64；<br>SHA384 运算：48。 |
