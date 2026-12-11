# MbedTLS Harden Struct

MbedTLS Harden Struct 模块定义硬件加固密码适配层的公共结构体与算法类型枚举，覆盖哈希上下文、椭圆曲线类型、曲线数据与曲线点结构。

**模块公共头文件**

```c
#include "open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/mbedtls_harden_struct.h"
```

## Enumerations

### mbedtls_alt_hash_type <a id="enum_mbedtls_alt_hash_type"></a>

```c
typedef enum {
    MBEDTLS_ALT_HASH_TYPE_SHA1 = 0xf690a0,
    MBEDTLS_ALT_HASH_TYPE_SHA224 = 0x10690e0,
    MBEDTLS_ALT_HASH_TYPE_SHA256 = 0x1169100,
    MBEDTLS_ALT_HASH_TYPE_SHA384 = 0x127a180,
    MBEDTLS_ALT_HASH_TYPE_SHA512 = 0x137a200,
    MBEDTLS_ALT_HASH_TYPE_SM3 = 0x2169100,
    MBEDTLS_ALT_HASH_TYPE_HMAC_SHA1 = 0x10f690a0,
    MBEDTLS_ALT_HASH_TYPE_HMAC_SHA224 = 0x110690e0,
    MBEDTLS_ALT_HASH_TYPE_HMAC_SHA256 = 0x11169100,
    MBEDTLS_ALT_HASH_TYPE_HMAC_SHA384 = 0x1127a180,
    MBEDTLS_ALT_HASH_TYPE_HMAC_SHA512 = 0x1137a200,
    MBEDTLS_ALT_HASH_TYPE_HMAC_SM3 = 0x12169100,
    MBEDTLS_ALT_HASH_TYPE_INVALID = 0xffffffff,
} mbedtls_alt_hash_type;
```

| 枚举成员 | 取值 | 描述 |
| ------- | ---- | ---- |
| MBEDTLS_ALT_HASH_TYPE_SHA1 | 0xf690a0 | SHA1 摘要算法 |
| MBEDTLS_ALT_HASH_TYPE_SHA224 | 0x10690e0 | SHA224 摘要算法 |
| MBEDTLS_ALT_HASH_TYPE_SHA256 | 0x1169100 | SHA256 摘要算法 |
| MBEDTLS_ALT_HASH_TYPE_SHA384 | 0x127a180 | SHA384 摘要算法 |
| MBEDTLS_ALT_HASH_TYPE_SHA512 | 0x137a200 | SHA512 摘要算法 |
| MBEDTLS_ALT_HASH_TYPE_SM3 | 0x2169100 | SM3 摘要算法 |
| MBEDTLS_ALT_HASH_TYPE_HMAC_SHA1 | 0x10f690a0 | HMAC-SHA1 算法 |
| MBEDTLS_ALT_HASH_TYPE_HMAC_SHA224 | 0x110690e0 | HMAC-SHA224 算法 |
| MBEDTLS_ALT_HASH_TYPE_HMAC_SHA256 | 0x11169100 | HMAC-SHA256 算法 |
| MBEDTLS_ALT_HASH_TYPE_HMAC_SHA384 | 0x1127a180 | HMAC-SHA384 算法 |
| MBEDTLS_ALT_HASH_TYPE_HMAC_SHA512 | 0x1137a200 | HMAC-SHA512 算法 |
| MBEDTLS_ALT_HASH_TYPE_HMAC_SM3 | 0x12169100 | HMAC-SM3 算法 |
| MBEDTLS_ALT_HASH_TYPE_INVALID | 0xffffffff | 非法算法类型 |

### mbedtls_alt_ecp_curve_type <a id="enum_mbedtls_alt_ecp_curve_type"></a>

```c
typedef enum {
    MBEDTLS_ALT_ECP_CURVE_TYPE_RFC5639_P256 = 0,
    MBEDTLS_ALT_ECP_CURVE_TYPE_RFC5639_P384,
    MBEDTLS_ALT_ECP_CURVE_TYPE_RFC5639_P512,
    MBEDTLS_ALT_ECP_CURVE_TYPE_FIPS_P256K,
    MBEDTLS_ALT_ECP_CURVE_TYPE_FIPS_P192R,
    MBEDTLS_ALT_ECP_CURVE_TYPE_FIPS_P224R,
    MBEDTLS_ALT_ECP_CURVE_TYPE_FIPS_P256R,
    MBEDTLS_ALT_ECP_CURVE_TYPE_FIPS_P384R,
    MBEDTLS_ALT_ECP_CURVE_TYPE_FIPS_P521R,
    MBEDTLS_ALT_ECP_CURVE_TYPE_RFC7748,
    MBEDTLS_ALT_ECP_CURVE_TYPE_RFC7748_448,
    MBEDTLS_ALT_ECP_CURVE_TYPE_RFC8032,
    MBEDTLS_ALT_ECP_CURVE_TYPE_SM2,
    MBEDTLS_ALT_ECP_CURVE_TYPE_MAX,
    MBEDTLS_ALT_ECP_CURVE_TYPE_INVALID = 0xffffffff,
} mbedtls_alt_ecp_curve_type;
```

| 枚举成员 | 取值 | 描述 |
| ------- | ---- | ---- |
| MBEDTLS_ALT_ECP_CURVE_TYPE_RFC5639_P256 | 0 | RFC 5639 Brainpool P256 曲线 |
| MBEDTLS_ALT_ECP_CURVE_TYPE_RFC5639_P384 | 1 | RFC 5639 Brainpool P384 曲线 |
| MBEDTLS_ALT_ECP_CURVE_TYPE_RFC5639_P512 | 2 | RFC 5639 Brainpool P512 曲线 |
| MBEDTLS_ALT_ECP_CURVE_TYPE_FIPS_P256K | 3 | NIST FIPS 186-4 P256K 曲线 |
| MBEDTLS_ALT_ECP_CURVE_TYPE_FIPS_P192R | 4 | NIST FIPS 186-4 P192R 曲线 |
| MBEDTLS_ALT_ECP_CURVE_TYPE_FIPS_P224R | 5 | NIST FIPS 186-4 P224R 曲线 |
| MBEDTLS_ALT_ECP_CURVE_TYPE_FIPS_P256R | 6 | NIST FIPS 186-4 P256R 曲线 |
| MBEDTLS_ALT_ECP_CURVE_TYPE_FIPS_P384R | 7 | NIST FIPS 186-4 P384R 曲线 |
| MBEDTLS_ALT_ECP_CURVE_TYPE_FIPS_P521R | 8 | NIST FIPS 186-4 P521R 曲线 |
| MBEDTLS_ALT_ECP_CURVE_TYPE_RFC7748 | 9 | RFC 7748 Curve25519 曲线 |
| MBEDTLS_ALT_ECP_CURVE_TYPE_RFC7748_448 | 10 | RFC 7748 Curve448 曲线 |
| MBEDTLS_ALT_ECP_CURVE_TYPE_RFC8032 | 11 | RFC 8032 ED25519 曲线 |
| MBEDTLS_ALT_ECP_CURVE_TYPE_SM2 | 12 | GMT 0003.2-2012 SM2 曲线 |
| MBEDTLS_ALT_ECP_CURVE_TYPE_MAX | 13 | 曲线类型边界值 |
| MBEDTLS_ALT_ECP_CURVE_TYPE_INVALID | 0xffffffff | 非法曲线类型 |

## Structures

### mbedtls_alt_hash_clone_ctx <a id="struct_mbedtls_alt_hash_clone_ctx"></a>

```c
typedef struct {
    unsigned int length[2];
    unsigned int state[MBEDTLS_ALT_HASH_RESULT_SIZE_MAX_IN_WORD];
    unsigned int tail_len;
    mbedtls_alt_hash_type hash_type;
    unsigned char tail[MBEDTLS_ALT_HASH_BLOCK_SIZE_MAX];
} mbedtls_alt_hash_clone_ctx;
```

**成员说明**

| 成员名称 | 数据类型 | 描述 |
| ------- | ------- | ---- |
| length | unsigned int[2] | 已处理数据长度 |
| state | unsigned int[MBEDTLS_ALT_HASH_RESULT_SIZE_MAX_IN_WORD] | 哈希运算中间状态 |
| tail_len | unsigned int | 尾部数据长度 |
| hash_type | mbedtls_alt_hash_type | 哈希算法类型 |
| tail | unsigned char[MBEDTLS_ALT_HASH_BLOCK_SIZE_MAX] | 尾部数据缓存 |

### mbedtls_alt_ecp_data <a id="struct_mbedtls_alt_ecp_data"></a>

```c
typedef struct {
    unsigned int length;
    unsigned char *data;
} mbedtls_alt_ecp_data;
```

**成员说明**

| 成员名称 | 数据类型 | 描述 |
| ------- | ------- | ---- |
| length | unsigned int | 数据长度 |
| data | unsigned char * | 数据内容 |

### mbedtls_alt_ecp_point <a id="struct_mbedtls_alt_ecp_point"></a>

```c
typedef struct {
    unsigned char *x;
    unsigned char *y;
    unsigned int length;
} mbedtls_alt_ecp_point;
```

**成员说明**

| 成员名称 | 数据类型 | 描述 |
| ------- | ------- | ---- |
| x | unsigned char * | 曲线点 X 坐标 |
| y | unsigned char * | 曲线点 Y 坐标 |
| length | unsigned int | 坐标长度 |

## Macros

### MBEDTLS_ALT_HASH_RESULT_SIZE_MAX_IN_WORD <a id="MBEDTLS_ALT_HASH_RESULT_SIZE_MAX_IN_WORD"></a>

```c
#define MBEDTLS_ALT_HASH_RESULT_SIZE_MAX_IN_WORD 16      // for SHA-512
```

### MBEDTLS_ALT_HASH_BLOCK_SIZE_MAX <a id="MBEDTLS_ALT_HASH_BLOCK_SIZE_MAX"></a>

```c
#define MBEDTLS_ALT_HASH_BLOCK_SIZE_MAX 128              // for SHA-512
```
