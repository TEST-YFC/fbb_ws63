# Harden Crypto Cipher Common Struct

Harden Crypto Cipher Common Struct 模块定义硬件加固对称密码公共层的长度常量宏，覆盖初始向量长度与哈希结果/分组缓存的最大长度。

**模块公共头文件**

```c
#include "open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/crypto_cipher_common_struct.h"
```

## Macros

### CRYPTO_IV_LEN_IN_BYTES <a id="CRYPTO_IV_LEN_IN_BYTES"></a>

```c
#define CRYPTO_IV_LEN_IN_BYTES      16
```

### CRYPTO_HASH_RESULT_SIZE_MAX_IN_WORD <a id="CRYPTO_HASH_RESULT_SIZE_MAX_IN_WORD"></a>

```c
#define CRYPTO_HASH_RESULT_SIZE_MAX_IN_WORD 16      // for SHA-512
```

### CRYPTO_HASH_BLOCK_SIZE_MAX <a id="CRYPTO_HASH_BLOCK_SIZE_MAX"></a>

```c
#define CRYPTO_HASH_BLOCK_SIZE_MAX 128              // for SHA-512
```
