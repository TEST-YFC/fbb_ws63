# ECC Harden Common

ECC Harden Common 模块提供椭圆曲线硬件加固实现的公共辅助接口，覆盖可执行性检查、曲线类型解析与公私钥数据的创建与释放。

**模块公共头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/ecc_harden_common.h"
```
## 接口清单

| 接口名称 | 功能简述 |
| -------- | -------- |
| [check_ecc_harden_can_do](#check_ecc_harden_can_do) | 检查指定曲线是否可由硬件加固实现执行运算 |
| [get_curve_type](#get_curve_type) | 把 mbedtls 曲线组 ID 映射为硬件曲线类型与密钥长度 |
| [ecp_priv_key_alloc](#ecp_priv_key_alloc) | 为硬件私钥数据分配内存 |
| [ecp_priv_key_create](#ecp_priv_key_create) | 把 mbedtls 私钥大数转换为硬件私钥数据 |
| [ecp_priv_key_free](#ecp_priv_key_free) | 释放硬件私钥数据占用的内存 |
| [ecp_pub_key_alloc](#ecp_pub_key_alloc) | 为硬件公钥点分配内存 |
| [ecp_pub_key_create](#ecp_pub_key_create) | 把 mbedtls 公钥点转换为硬件公钥数据 |
| [ecp_pub_key_free](#ecp_pub_key_free) | 释放硬件公钥点占用的内存 |

## Functions

### check_ecc_harden_can_do <a id="check_ecc_harden_can_do"></a>

```c
int check_ecc_harden_can_do(mbedtls_ecp_group *grp, int (*f_rng)(void *, unsigned char *, size_t))
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/ecc_harden_common.h"
```

**功能说明**

- 检查指定曲线是否可由硬件加固实现执行运算。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| grp | mbedtls_ecp_group * | 椭圆曲线群信息 | 不为NULL |
| f_rng | int (\*)(void *, unsigned char *, size_t) | 随机数生成回调 | 可为NULL |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| 0 | 执行成功 | 运算成功完成 |
| Other | 其他错误码 | 运算失败，具体值以硬件加固层实现为准 |

### get_curve_type <a id="get_curve_type"></a>

```c
void get_curve_type(mbedtls_ecp_group_id grp_id, mbedtls_alt_ecp_curve_type *curve_type, unsigned int *klen)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/ecc_harden_common.h"
```

**功能说明**

- 把 mbedtls 曲线组 ID 映射为硬件曲线类型与密钥长度。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| grp_id | mbedtls_ecp_group_id | mbedtls 曲线组 ID | - |
| curve_type | mbedtls_alt_ecp_curve_type * | 硬件曲线类型出参指针 | 不为NULL |
| klen | unsigned int * | 密钥长度出参指针，单位：Bytes | 不为NULL |

**出参**

| 名称 | 数据类型 | 输出说明 |
| ---- | ---- | ---- |
| curve_type | mbedtls_alt_ecp_curve_type * | 硬件曲线类型 |
| klen | unsigned int * | 密钥长度 |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| 0 | 执行成功 | 运算成功完成 |
| Other | 其他错误码 | 运算失败，具体值以硬件加固层实现为准 |

### ecp_priv_key_alloc <a id="ecp_priv_key_alloc"></a>

```c
int ecp_priv_key_alloc(const unsigned int klen, drv_pke_data *priv_key)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/ecc_harden_common.h"
```

**功能说明**

- 为硬件私钥数据分配内存。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| klen | const unsigned int | 密钥长度，单位：Bytes | - |
| priv_key | drv_pke_data * | 私钥数据结构体 | 不为NULL |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| 0 | 执行成功 | 运算成功完成 |
| Other | 其他错误码 | 运算失败，具体值以硬件加固层实现为准 |

### ecp_priv_key_create <a id="ecp_priv_key_create"></a>

```c
int ecp_priv_key_create(mbedtls_alt_ecp_curve_type ecc_type, unsigned int klen, const mbedtls_mpi *d, drv_pke_data *priv_key)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/ecc_harden_common.h"
```

**功能说明**

- 把 mbedtls 私钥大数转换为硬件私钥数据。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| ecc_type | mbedtls_alt_ecp_curve_type | 椭圆曲线类型 | - |
| klen | unsigned int | 密钥长度，单位：Bytes | - |
| d | const mbedtls_mpi * | mbedtls 私钥大数 | 不为NULL |
| priv_key | drv_pke_data * | 硬件私钥数据出参指针 | 不为NULL |

**出参**

| 名称 | 数据类型 | 输出说明 |
| ---- | ---- | ---- |
| priv_key | drv_pke_data * | 硬件私钥数据 |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| 0 | 执行成功 | 运算成功完成 |
| Other | 其他错误码 | 运算失败，具体值以硬件加固层实现为准 |

### ecp_priv_key_free <a id="ecp_priv_key_free"></a>

```c
void ecp_priv_key_free(drv_pke_data *priv_key)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/ecc_harden_common.h"
```

**功能说明**

- 释放硬件私钥数据占用的内存。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| priv_key | drv_pke_data * | 硬件私钥数据 | 不为NULL |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| 0 | 执行成功 | 运算成功完成 |
| Other | 其他错误码 | 运算失败，具体值以硬件加固层实现为准 |

### ecp_pub_key_alloc <a id="ecp_pub_key_alloc"></a>

```c
int ecp_pub_key_alloc(const unsigned int klen, drv_pke_ecc_point *pub_key)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/ecc_harden_common.h"
```

**功能说明**

- 为硬件公钥点分配内存。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| klen | const unsigned int | 密钥长度，单位：Bytes | - |
| pub_key | drv_pke_ecc_point * | 公钥点结构体 | 不为NULL |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| 0 | 执行成功 | 运算成功完成 |
| Other | 其他错误码 | 运算失败，具体值以硬件加固层实现为准 |

### ecp_pub_key_create <a id="ecp_pub_key_create"></a>

```c
int ecp_pub_key_create(mbedtls_alt_ecp_curve_type ecc_type, unsigned int klen, const mbedtls_ecp_point *pub, drv_pke_ecc_point *pub_key)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/ecc_harden_common.h"
```

**功能说明**

- 把 mbedtls 公钥点转换为硬件公钥数据。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| ecc_type | mbedtls_alt_ecp_curve_type | 椭圆曲线类型 | - |
| klen | unsigned int | 密钥长度，单位：Bytes | - |
| pub | const mbedtls_ecp_point * | mbedtls 公钥点 | 不为NULL |
| pub_key | drv_pke_ecc_point * | 硬件公钥点出参指针 | 不为NULL |

**出参**

| 名称 | 数据类型 | 输出说明 |
| ---- | ---- | ---- |
| pub_key | drv_pke_ecc_point * | 硬件公钥点 |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| 0 | 执行成功 | 运算成功完成 |
| Other | 其他错误码 | 运算失败，具体值以硬件加固层实现为准 |

### ecp_pub_key_free <a id="ecp_pub_key_free"></a>

```c
void ecp_pub_key_free(drv_pke_ecc_point *pub_key)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/mbedtls_harden_adapt/include/ecc_harden_common.h"
```

**功能说明**

- 释放硬件公钥点占用的内存。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| pub_key | drv_pke_ecc_point * | 硬件公钥点 | 不为NULL |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| 0 | 执行成功 | 运算成功完成 |
| Other | 其他错误码 | 运算失败，具体值以硬件加固层实现为准 |
