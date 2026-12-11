# MD2

MD2 模块提供 MD2 摘要算法的上下文管理、摘要计算与自测接口。

**模块公共头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/include/mbedtls/md2.h"
```
## 接口清单

| 接口名称 | 功能简述 |
| -------- | -------- |
| [mbedtls_md2_init](#mbedtls_md2_init) | 初始化 MD2（Message Digest 2） 上下文 |
| [mbedtls_md2_free](#mbedtls_md2_free) | 释放 MD2（Message Digest 2） 上下文占用的资源 |
| [mbedtls_md2_clone](#mbedtls_md2_clone) | 把源上下文的运算状态复制到目标上下文 |
| [mbedtls_md2_starts](#mbedtls_md2_starts) | 启动一次 MD2（Message Digest 2） 摘要运算 |
| [mbedtls_md2_update](#mbedtls_md2_update) | 向 MD2（Message Digest 2） 摘要运算追加输入数据 |
| [mbedtls_md2_finish](#mbedtls_md2_finish) | 完成 MD2（Message Digest 2） 摘要运算并输出摘要结果 |
| [mbedtls_internal_md2_process](#mbedtls_internal_md2_process) | MD2（Message Digest 2） 分组压缩函数 |
| [mbedtls_md2](#mbedtls_md2) | 一次完成 MD2（Message Digest 2） 摘要计算 |
| [mbedtls_md2_self_test](#mbedtls_md2_self_test) | 执行 MD2（Message Digest 2） 算法自测 |

## Functions

### mbedtls_md2_init <a id="mbedtls_md2_init"></a>

```c
void mbedtls_md2_init( mbedtls_md2_context *ctx )
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/include/mbedtls/md2.h"
```

**功能说明**

- 初始化 MD2（Message Digest 2） 上下文。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| ctx | mbedtls_md2_context * | MD2（Message Digest 2） 上下文 | 不为NULL |

**返回值**

- 返回类型：void

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |

### mbedtls_md2_free <a id="mbedtls_md2_free"></a>

```c
void mbedtls_md2_free( mbedtls_md2_context *ctx )
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/include/mbedtls/md2.h"
```

**功能说明**

- 释放 MD2（Message Digest 2） 上下文占用的资源。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| ctx | mbedtls_md2_context * | MD2（Message Digest 2） 上下文 | 不为NULL |

**返回值**

- 返回类型：void

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |

### mbedtls_md2_clone <a id="mbedtls_md2_clone"></a>

```c
void mbedtls_md2_clone( mbedtls_md2_context *dst, const mbedtls_md2_context *src )
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/include/mbedtls/md2.h"
```

**功能说明**

- 把源上下文的运算状态复制到目标上下文。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| dst | mbedtls_md2_context * | 目标上下文 | 不为NULL |
| src | const mbedtls_md2_context * | 源上下文 | 不为NULL |

**返回值**

- 返回类型：void

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |

### mbedtls_md2_starts <a id="mbedtls_md2_starts"></a>

```c
int mbedtls_md2_starts( mbedtls_md2_context *ctx )
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/include/mbedtls/md2.h"
```

**功能说明**

- 启动一次 MD2（Message Digest 2） 摘要运算。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| ctx | mbedtls_md2_context * | MD2（Message Digest 2） 上下文 | 不为NULL |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| 0 | 执行成功 | 运算成功完成 |
| Other | 其他错误码 | 运算失败 |

### mbedtls_md2_update <a id="mbedtls_md2_update"></a>

```c
int mbedtls_md2_update( mbedtls_md2_context *ctx, const unsigned char *input, size_t ilen )
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/include/mbedtls/md2.h"
```

**功能说明**

- 向 MD2（Message Digest 2） 摘要运算追加输入数据。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| ctx | mbedtls_md2_context * | MD2（Message Digest 2） 上下文 | 不为NULL |
| input | const unsigned char * | 输入数据 | 可为NULL |
| ilen | size_t | 输入数据长度，单位：Bytes | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| 0 | 执行成功 | 运算成功完成 |
| Other | 其他错误码 | 运算失败 |

### mbedtls_md2_finish <a id="mbedtls_md2_finish"></a>

```c
int mbedtls_md2_finish( mbedtls_md2_context *ctx, unsigned char output[16] )
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/include/mbedtls/md2.h"
```

**功能说明**

- 完成 MD2（Message Digest 2） 摘要运算并输出摘要结果。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| ctx | mbedtls_md2_context * | MD2（Message Digest 2） 上下文 | 不为NULL |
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

### mbedtls_internal_md2_process <a id="mbedtls_internal_md2_process"></a>

```c
int mbedtls_internal_md2_process( mbedtls_md2_context *ctx )
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/include/mbedtls/md2.h"
```

**功能说明**

- MD2（Message Digest 2） 分组压缩函数，处理一个完整分组。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| ctx | mbedtls_md2_context * | MD2（Message Digest 2） 上下文 | 不为NULL |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| 0 | 执行成功 | 运算成功完成 |
| Other | 其他错误码 | 运算失败 |

### mbedtls_md2 <a id="mbedtls_md2"></a>

```c
int mbedtls_md2( const unsigned char *input, size_t ilen, unsigned char output[16] )
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/include/mbedtls/md2.h"
```

**功能说明**

- 一次完成 MD2（Message Digest 2） 摘要计算。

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

### mbedtls_md2_self_test <a id="mbedtls_md2_self_test"></a>

```c
int mbedtls_md2_self_test( int verbose )
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/include/mbedtls/md2.h"
```

**功能说明**

- 执行 MD2（Message Digest 2） 算法自测。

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

### mbedtls_md2_context <a id="struct_mbedtls_md2_context"></a>

```c
typedef struct {

    unsigned char MBEDTLS_PRIVATE(cksum)[16];    /*!< checksum of the data block */
    unsigned char MBEDTLS_PRIVATE(state)[48];    /*!< intermediate digest state  */
    unsigned char MBEDTLS_PRIVATE(buffer)[16];   /*!< data block being processed */
    size_t MBEDTLS_PRIVATE(left);                /*!< amount of data in buffer   */
} mbedtls_md2_context;
```

**成员说明**

| 成员名称 | 数据类型 | 描述 |
| ------- | ------- | ---- |
