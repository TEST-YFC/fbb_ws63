# Hash Harden Impl

Hash Harden Impl 模块提供哈希硬件加固实现的底层运算接口，覆盖初始化、运算启动、数据更新与摘要结果输出。

**模块公共头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/hash_harden_impl.h"
```
## 接口清单

| 接口名称 | 功能简述 |
| -------- | -------- |
| [mbedtls_alt_hash_init](#mbedtls_alt_hash_init) | 初始化哈希硬件加固运算环境 |
| [mbedtls_alt_hash_deinit](#mbedtls_alt_hash_deinit) | 释放哈希硬件加固运算环境占用的资源 |
| [mbedtls_alt_hash_start_impl](#mbedtls_alt_hash_start_impl) | 以指定算法类型启动一次哈希运算 |
| [mbedtls_alt_hash_update_impl](#mbedtls_alt_hash_update_impl) | 向哈希运算追加输入数据 |
| [mbedtls_alt_hash_finish_impl](#mbedtls_alt_hash_finish_impl) | 完成哈希运算并输出摘要结果 |

## Functions

### mbedtls_alt_hash_init <a id="mbedtls_alt_hash_init"></a>

```c
int mbedtls_alt_hash_init(void)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/hash_harden_impl.h"
```

**功能说明**

- 初始化哈希硬件加固运算环境。

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| 0 | 执行成功 | 运算成功完成 |
| Other | 其他错误码 | 运算失败，具体值以硬件加固层实现为准 |

### mbedtls_alt_hash_deinit <a id="mbedtls_alt_hash_deinit"></a>

```c
int mbedtls_alt_hash_deinit(void)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/hash_harden_impl.h"
```

**功能说明**

- 释放哈希硬件加固运算环境占用的资源。

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| 0 | 执行成功 | 运算成功完成 |
| Other | 其他错误码 | 运算失败，具体值以硬件加固层实现为准 |

### mbedtls_alt_hash_start_impl <a id="mbedtls_alt_hash_start_impl"></a>

```c
int mbedtls_alt_hash_start_impl(mbedtls_alt_hash_clone_ctx *clone_ctx, mbedtls_alt_hash_type hash_type)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/hash_harden_impl.h"
```

**功能说明**

- 以指定算法类型启动一次哈希运算。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| clone_ctx | mbedtls_alt_hash_clone_ctx * | 哈希上下文 | 不为NULL |
| hash_type | mbedtls_alt_hash_type | 哈希算法类型 | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| 0 | 执行成功 | 运算成功完成 |
| Other | 其他错误码 | 运算失败，具体值以硬件加固层实现为准 |

### mbedtls_alt_hash_update_impl <a id="mbedtls_alt_hash_update_impl"></a>

```c
int mbedtls_alt_hash_update_impl(mbedtls_alt_hash_clone_ctx *clone_ctx, const unsigned char *data, unsigned int data_len)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/hash_harden_impl.h"
```

**功能说明**

- 向哈希运算追加输入数据。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| clone_ctx | mbedtls_alt_hash_clone_ctx * | 哈希上下文 | 不为NULL |
| data | const unsigned char * | 输入数据 | 不为NULL |
| data_len | unsigned int | 输入数据长度，单位：Bytes | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| 0 | 执行成功 | 运算成功完成 |
| Other | 其他错误码 | 运算失败，具体值以硬件加固层实现为准 |

### mbedtls_alt_hash_finish_impl <a id="mbedtls_alt_hash_finish_impl"></a>

```c
int mbedtls_alt_hash_finish_impl(mbedtls_alt_hash_clone_ctx *clone_ctx, unsigned char *out, unsigned int out_len)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/hash_harden_impl.h"
```

**功能说明**

- 完成哈希运算并输出摘要结果。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| clone_ctx | mbedtls_alt_hash_clone_ctx * | 哈希上下文 | 不为NULL |
| out | unsigned char * | 摘要结果输出缓冲区 | 不为NULL |
| out_len | unsigned int | 摘要结果长度，单位：Bytes | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| 0 | 执行成功 | 运算成功完成 |
| Other | 其他错误码 | 运算失败，具体值以硬件加固层实现为准 |
