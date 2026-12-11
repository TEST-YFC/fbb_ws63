# Harden Cipher Adapt

Harden Cipher Adapt 模块提供对称密码硬件加固实现的适配接口，覆盖初始化、密钥设置、分组与流模式的加解密运算及资源释放。

**模块公共头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/cipher_adapt.h"
```
## 接口清单

| 接口名称 | 功能简述 |
| -------- | -------- |
| [mbedtls_cipher_adapt_register_func](#mbedtls_cipher_adapt_register_func) | 执行 mbedtls_cipher_adapt_register_func 接口的功能 |
| [mbedtls_km_adapt_register_func](#mbedtls_km_adapt_register_func) | 执行 mbedtls_km_adapt_register_func 接口的功能 |
| [mbedtls_mem_adapt_register_func](#mbedtls_mem_adapt_register_func) | 执行 mbedtls_mem_adapt_register_func 接口的功能 |

## Functions

### mbedtls_cipher_adapt_register_func <a id="mbedtls_cipher_adapt_register_func"></a>

```c
td_void mbedtls_cipher_adapt_register_func(mbedtls_harden_cipher_func *harden_cipher_func)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/cipher_adapt.h"
```

**功能说明**

- 执行 mbedtls_cipher_adapt_register_func 接口的功能。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| harden_cipher_func | mbedtls_harden_cipher_func * | 出参指针 | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| - | 以实现为准 | 运算结果或错误码 |

### mbedtls_km_adapt_register_func <a id="mbedtls_km_adapt_register_func"></a>

```c
td_void mbedtls_km_adapt_register_func(mbedtls_harden_km_func *harden_km_func)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/cipher_adapt.h"
```

**功能说明**

- 执行 mbedtls_km_adapt_register_func 接口的功能。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| harden_km_func | mbedtls_harden_km_func * | 出参指针 | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| - | 以实现为准 | 运算结果或错误码 |

### mbedtls_mem_adapt_register_func <a id="mbedtls_mem_adapt_register_func"></a>

```c
td_void mbedtls_mem_adapt_register_func(mbedtls_harden_mem_func *harden_mem_func)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/cipher_adapt.h"
```

**功能说明**

- 执行 mbedtls_mem_adapt_register_func 接口的功能。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| harden_mem_func | mbedtls_harden_mem_func * | 出参指针 | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| - | 以实现为准 | 运算结果或错误码 |
