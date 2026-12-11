# MD4

MD4 模块提供 MD4 摘要算法的上下文管理、摘要计算与自测接口。

**模块公共头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/include/mbedtls/md4.h"
```
## 接口清单

| 接口名称 | 功能简述 |
| -------- | -------- |
| [mbedtls_md4_init](#mbedtls_md4_init) | 初始化 MD4（Message Digest 4） 上下文 |
| [mbedtls_md4_free](#mbedtls_md4_free) | 释放 MD4（Message Digest 4） 上下文占用的资源 |
| [mbedtls_md4_clone](#mbedtls_md4_clone) | 把源上下文的运算状态复制到目标上下文 |
| [mbedtls_md4_starts](#mbedtls_md4_starts) | 启动一次 MD4（Message Digest 4） 摘要运算 |
| [mbedtls_md4_update](#mbedtls_md4_update) | 向 MD4（Message Digest 4） 摘要运算追加输入数据 |
| [mbedtls_md4_finish](#mbedtls_md4_finish) | 完成 MD4（Message Digest 4） 摘要运算并输出摘要结果 |
| [mbedtls_internal_md4_process](#mbedtls_internal_md4_process) | MD4（Message Digest 4） 分组压缩函数 |
| [mbedtls_md4](#mbedtls_md4) | 一次完成 MD4（Message Digest 4） 摘要计算 |
| [mbedtls_md4_self_test](#mbedtls_md4_self_test) | 执行 MD4（Message Digest 4） 算法自测 |

## Functions

### mbedtls_md4_init <a id="mbedtls_md4_init"></a>

```c
void mbedtls_md4_init( mbedtls_md4_context *ctx )
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/include/mbedtls/md4.h"
```

**功能说明**

- 初始化 MD4（Message Digest 4） 上下文。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| ctx | mbedtls_md4_context * | MD4（Message Digest 4） 上下文 | 不为NULL |

**返回值**

- 返回类型：void

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |

### mbedtls_md4_free <a id="mbedtls_md4_free"></a>

```c
void mbedtls_md4_free( mbedtls_md4_context *ctx )
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/include/mbedtls/md4.h"
```

**功能说明**

- 释放 MD4（Message Digest 4） 上下文占用的资源。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| ctx | mbedtls_md4_context * | MD4（Message Digest 4） 上下文 | 不为NULL |

**返回值**

- 返回类型：void

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |

### mbedtls_md4_clone <a id="mbedtls_md4_clone"></a>

```c
void mbedtls_md4_clone( mbedtls_md4_context *dst, const mbedtls_md4_context *src )
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/include/mbedtls/md4.h"
```

**功能说明**

- 把源上下文的运算状态复制到目标上下文。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| dst | mbedtls_md4_context * | 目标上下文 | 不为NULL |
| src | const mbedtls_md4_context * | 源上下文 | 不为NULL |

**返回值**

- 返回类型：void

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |

### mbedtls_md4_starts <a id="mbedtls_md4_starts"></a>

```c
int mbedtls_md4_starts( mbedtls_md4_context *ctx )
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/include/mbedtls/md4.h"
```

**功能说明**

- 启动一次 MD4（Message Digest 4） 摘要运算。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| ctx | mbedtls_md4_context * | MD4（Message Digest 4） 上下文 | 不为NULL |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| 0 | 执行成功 | 运算成功完成 |
| Other | 其他错误码 | 运算失败 |

### mbedtls_md4_update <a id="mbedtls_md4_update"></a>

```c
int mbedtls_md4_update( mbedtls_md4_context *ctx, const unsigned char *input, size_t ilen )
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/include/mbedtls/md4.h"
```

**功能说明**

- 向 MD4（Message Digest 4） 摘要运算追加输入数据。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| ctx | mbedtls_md4_context * | MD4（Message Digest 4） 上下文 | 不为NULL |
| input | const unsigned char * | 输入数据 | 可为NULL |
| ilen | size_t | 输入数据长度，单位：Bytes | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| 0 | 执行成功 | 运算成功完成 |
| Other | 其他错误码 | 运算失败 |

### mbedtls_md4_finish <a id="mbedtls_md4_finish"></a>

```c
int mbedtls_md4_finish( mbedtls_md4_context *ctx, unsigned char output[16] )
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/include/mbedtls/md4.h"
```

**功能说明**

- 完成 MD4（Message Digest 4） 摘要运算并输出摘要结果。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| ctx | mbedtls_md4_context * | MD4（Message Digest 4） 上下文 | 不为NULL |
| output | unsigned char[16] | 摘要输出缓冲区 | 不为NULL |

**出参**

| 名称 | 数据类型 | 输出说明 |
| ---- | ---- | ---- |
| output | unsigned char[16] | 摘要结果 |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| 0 | 执行成功 | 运算成功完成 |
| Other | 其他错误码 | 运算失败 |

### mbedtls_internal_md4_process <a id="mbedtls_internal_md4_process"></a>

```c
int mbedtls_internal_md4_process( mbedtls_md4_context *ctx, const unsigned char data[64] )
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/include/mbedtls/md4.h"
```

**功能说明**

- MD4（Message Digest 4） 分组压缩函数，处理一个完整分组。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| ctx | mbedtls_md4_context * | MD4（Message Digest 4） 上下文 | 不为NULL |
| data | const unsigned char data[64] | 分组数据 | 不为NULL |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| 0 | 执行成功 | 运算成功完成 |
| Other | 其他错误码 | 运算失败 |

### mbedtls_md4 <a id="mbedtls_md4"></a>

```c
int mbedtls_md4( const unsigned char *input, size_t ilen, unsigned char output[16] )
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/include/mbedtls/md4.h"
```

**功能说明**

- 一次完成 MD4（Message Digest 4） 摘要计算。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| input | const unsigned char * | 输入数据 | 可为NULL |
| ilen | size_t | 输入数据长度，单位：Bytes | - |
| output | unsigned char[16] | 摘要输出缓冲区 | 不为NULL |

**出参**

| 名称 | 数据类型 | 输出说明 |
| ---- | ---- | ---- |
| output | unsigned char[16] | 摘要结果 |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| 0 | 执行成功 | 运算成功完成 |
| Other | 其他错误码 | 运算失败 |

### mbedtls_md4_self_test <a id="mbedtls_md4_self_test"></a>

```c
int mbedtls_md4_self_test( int verbose )
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/include/mbedtls/md4.h"
```

**功能说明**

- 执行 MD4（Message Digest 4） 算法自测。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| verbose | int | 是否输出自测过程信息 | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| 0 | 执行成功 | 运算成功完成 |
| Other | 其他错误码 | 运算失败 |

## Structures

### mbedtls_md4_context <a id="struct_mbedtls_md4_context"></a>

```c
typedef struct {

    uint32_t MBEDTLS_PRIVATE(total)[2];          /*!< number of bytes processed  */
    uint32_t MBEDTLS_PRIVATE(state)[4];          /*!< intermediate digest state  */
    unsigned char MBEDTLS_PRIVATE(buffer)[64];   /*!< data block being processed */
} mbedtls_md4_context;
```

**成员说明**

| 成员名称 | 数据类型 | 描述 |
| ------- | ------- | ---- |
