# CCM Harden

CCM Harden 模块提供 CCM（Counter with CBC-MAC）分组密码运算的硬件加固实现接口，覆盖初始化、密钥设置、长度设定、数据更新与认证标签输出。

**模块公共头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/ccm_harden.h"
```
## 接口清单

| 接口名称 | 功能简述 |
| -------- | -------- |
| [mbedtls_ccm_init_harden](#mbedtls_ccm_init_harden) | 初始化 CCM 硬件加固上下文 |
| [mbedtls_ccm_free_harden](#mbedtls_ccm_free_harden) | 释放 CCM 硬件加固上下文占用的资源 |
| [mbedtls_ccm_setkey_harden](#mbedtls_ccm_setkey_harden) | 为 CCM 上下文设置加密算法与密钥 |
| [mbedtls_ccm_set_lengths_harden](#mbedtls_ccm_set_lengths_harden) | 设定 CCM 运算的附加数据总长、明文总长与标签长度 |
| [mbedtls_ccm_starts_harden](#mbedtls_ccm_starts_harden) | 以指定运算模式与初始向量开始 CCM 运算 |
| [mbedtls_ccm_update_ad_harden](#mbedtls_ccm_update_ad_harden) | 向 CCM 运算追加附加认证数据 |
| [mbedtls_ccm_update_harden](#mbedtls_ccm_update_harden) | 向 CCM 运算追加明文或密文数据并输出对应结果 |
| [mbedtls_ccm_finish_harden](#mbedtls_ccm_finish_harden) | 输出 CCM 运算的认证标签 |

## Functions

### mbedtls_ccm_init_harden <a id="mbedtls_ccm_init_harden"></a>

```c
void mbedtls_ccm_init_harden(mbedtls_ccm_context *ctx)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/ccm_harden.h"
```

**功能说明**

- 初始化 CCM 硬件加固上下文。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| ctx | mbedtls_ccm_context * | CCM 上下文 | 不为NULL |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| 0 | 执行成功 | 运算成功完成 |
| Other | 其他错误码 | 运算失败，具体值以硬件加固层实现为准 |

### mbedtls_ccm_free_harden <a id="mbedtls_ccm_free_harden"></a>

```c
void mbedtls_ccm_free_harden(mbedtls_ccm_context *ctx)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/ccm_harden.h"
```

**功能说明**

- 释放 CCM 硬件加固上下文占用的资源。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| ctx | mbedtls_ccm_context * | CCM 上下文 | 不为NULL |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| 0 | 执行成功 | 运算成功完成 |
| Other | 其他错误码 | 运算失败，具体值以硬件加固层实现为准 |

### mbedtls_ccm_setkey_harden <a id="mbedtls_ccm_setkey_harden"></a>

```c
int mbedtls_ccm_setkey_harden(mbedtls_ccm_context *ctx, mbedtls_cipher_id_t cipher, const unsigned char *key, unsigned int keybits)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/ccm_harden.h"
```

**功能说明**

- 为 CCM 上下文设置加密算法与密钥。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| ctx | mbedtls_ccm_context * | CCM 上下文 | 不为NULL |
| cipher | mbedtls_cipher_id_t | 加密算法 ID | - |
| key | const unsigned char * | 密钥数据 | 不为NULL |
| keybits | unsigned int | 密钥长度，单位：bit | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| 0 | 执行成功 | 运算成功完成 |
| Other | 其他错误码 | 运算失败，具体值以硬件加固层实现为准 |

### mbedtls_ccm_set_lengths_harden <a id="mbedtls_ccm_set_lengths_harden"></a>

```c
int mbedtls_ccm_set_lengths_harden(mbedtls_ccm_context *ctx, size_t total_ad_len, size_t plaintext_len, size_t tag_len)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/ccm_harden.h"
```

**功能说明**

- 设定 CCM 运算的附加数据总长、明文总长与标签长度。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| ctx | mbedtls_ccm_context * | CCM 上下文 | 不为NULL |
| total_ad_len | size_t | 附加认证数据总长度，单位：Bytes | - |
| plaintext_len | size_t | 明文总长度，单位：Bytes | - |
| tag_len | size_t | 认证标签长度，单位：Bytes | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| 0 | 执行成功 | 运算成功完成 |
| Other | 其他错误码 | 运算失败，具体值以硬件加固层实现为准 |

### mbedtls_ccm_starts_harden <a id="mbedtls_ccm_starts_harden"></a>

```c
int mbedtls_ccm_starts_harden(mbedtls_ccm_context *ctx, int mode, const unsigned char *iv, size_t iv_len)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/ccm_harden.h"
```

**功能说明**

- 以指定运算模式与初始向量开始 CCM 运算。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| ctx | mbedtls_ccm_context * | CCM 上下文 | 不为NULL |
| mode | int | 运算模式（加密或解密） | - |
| iv | const unsigned char * | 初始向量 | 不为NULL |
| iv_len | size_t | 初始向量长度，单位：Bytes | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| 0 | 执行成功 | 运算成功完成 |
| Other | 其他错误码 | 运算失败，具体值以硬件加固层实现为准 |

### mbedtls_ccm_update_ad_harden <a id="mbedtls_ccm_update_ad_harden"></a>

```c
int mbedtls_ccm_update_ad_harden(mbedtls_ccm_context *ctx, const unsigned char *add, size_t add_len)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/ccm_harden.h"
```

**功能说明**

- 向 CCM 运算追加附加认证数据。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| ctx | mbedtls_ccm_context * | CCM 上下文 | 不为NULL |
| add | const unsigned char * | 附加认证数据 | 可为NULL |
| add_len | size_t | 附加认证数据长度，单位：Bytes | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| 0 | 执行成功 | 运算成功完成 |
| Other | 其他错误码 | 运算失败，具体值以硬件加固层实现为准 |

### mbedtls_ccm_update_harden <a id="mbedtls_ccm_update_harden"></a>

```c
int mbedtls_ccm_update_harden(mbedtls_ccm_context *ctx, const unsigned char *input, size_t input_len, unsigned char *output, size_t output_size, size_t *output_len)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/ccm_harden.h"
```

**功能说明**

- 向 CCM 运算追加明文或密文数据并输出对应结果。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| ctx | mbedtls_ccm_context * | CCM 上下文 | 不为NULL |
| input | const unsigned char * | 输入数据 | 不为NULL |
| input_len | size_t | 输入数据长度，单位：Bytes | - |
| output | unsigned char * | 输出数据缓冲区 | 不为NULL |
| output_size | size_t | 输出缓冲区容量，单位：Bytes | - |
| output_len | size_t * | 实际输出长度出参指针 | 不为NULL |

**出参**

| 名称 | 数据类型 | 输出说明 |
| ---- | ---- | ---- |
| output | unsigned char * | 输出数据 |
| output_len | size_t * | 实际输出长度 |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| 0 | 执行成功 | 运算成功完成 |
| Other | 其他错误码 | 运算失败，具体值以硬件加固层实现为准 |

### mbedtls_ccm_finish_harden <a id="mbedtls_ccm_finish_harden"></a>

```c
int mbedtls_ccm_finish_harden(mbedtls_ccm_context *ctx, unsigned char *tag, size_t tag_len)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/ccm_harden.h"
```

**功能说明**

- 输出 CCM 运算的认证标签。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| ctx | mbedtls_ccm_context * | CCM 上下文 | 不为NULL |
| tag | unsigned char * | 认证标签输出缓冲区 | 不为NULL |
| tag_len | size_t | 认证标签长度，单位：Bytes | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| 0 | 执行成功 | 运算成功完成 |
| Other | 其他错误码 | 运算失败，具体值以硬件加固层实现为准 |
