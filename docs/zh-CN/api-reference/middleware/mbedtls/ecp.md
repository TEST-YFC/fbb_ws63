# ECP

ECP 模块提供 mbedtls 椭圆曲线点运算接口，覆盖曲线组与曲线点的初始化释放、点运算、坐标转换与密钥读写。

**模块公共头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/include/mbedtls/ecp.h"
```
## 接口清单

| 接口名称 | 功能简述 |
| -------- | -------- |
| [mbedtls_ecp_check_budget](#mbedtls_ecp_check_budget) | 执行 mbedtls_ecp_check_budget 接口的功能 |
| [mbedtls_ecp_check_privkey](#mbedtls_ecp_check_privkey) | 执行 mbedtls_ecp_check_privkey 接口的功能 |
| [mbedtls_ecp_check_pub_priv](#mbedtls_ecp_check_pub_priv) | 执行 mbedtls_ecp_check_pub_priv 接口的功能 |
| [mbedtls_ecp_check_pubkey](#mbedtls_ecp_check_pubkey) | 检查公钥点的合法性 |
| [mbedtls_ecp_copy](#mbedtls_ecp_copy) | 复制内容 |
| [mbedtls_ecp_curve_info_from_grp_id](#mbedtls_ecp_curve_info_from_grp_id) | 执行 mbedtls_ecp_curve_info_from_grp_id 接口的功能 |
| [mbedtls_ecp_curve_info_from_name](#mbedtls_ecp_curve_info_from_name) | 执行 mbedtls_ecp_curve_info_from_name 接口的功能 |
| [mbedtls_ecp_curve_info_from_tls_id](#mbedtls_ecp_curve_info_from_tls_id) | 执行 mbedtls_ecp_curve_info_from_tls_id 接口的功能 |
| [mbedtls_ecp_curve_list](#mbedtls_ecp_curve_list) | 执行 mbedtls_ecp_curve_list 接口的功能 |
| [mbedtls_ecp_export](#mbedtls_ecp_export) | 执行 mbedtls_ecp_export 接口的功能 |
| [mbedtls_ecp_gen_key](#mbedtls_ecp_gen_key) | 执行 mbedtls_ecp_gen_key 接口的功能 |
| [mbedtls_ecp_gen_keypair](#mbedtls_ecp_gen_keypair) | 执行 mbedtls_ecp_gen_keypair 接口的功能 |
| [mbedtls_ecp_gen_keypair_base](#mbedtls_ecp_gen_keypair_base) | 执行 mbedtls_ecp_gen_keypair_base 接口的功能 |
| [mbedtls_ecp_gen_privkey](#mbedtls_ecp_gen_privkey) | 执行 mbedtls_ecp_gen_privkey 接口的功能 |
| [mbedtls_ecp_get_type](#mbedtls_ecp_get_type) | 执行 mbedtls_ecp_get_type 接口的功能 |
| [mbedtls_ecp_group_copy](#mbedtls_ecp_group_copy) | 复制内容 |
| [mbedtls_ecp_group_free](#mbedtls_ecp_group_free) | 释放 |
| [mbedtls_ecp_group_init](#mbedtls_ecp_group_init) | 初始化 |
| [mbedtls_ecp_group_load](#mbedtls_ecp_group_load) | 执行 mbedtls_ecp_group_load 接口的功能 |
| [mbedtls_ecp_grp_id_list](#mbedtls_ecp_grp_id_list) | 执行 mbedtls_ecp_grp_id_list 接口的功能 |
| [mbedtls_ecp_is_zero](#mbedtls_ecp_is_zero) | 执行 mbedtls_ecp_is_zero 接口的功能 |
| [mbedtls_ecp_keypair_calc_public](#mbedtls_ecp_keypair_calc_public) | 执行 mbedtls_ecp_keypair_calc_public 接口的功能 |
| [mbedtls_ecp_keypair_free](#mbedtls_ecp_keypair_free) | 释放 |
| [mbedtls_ecp_keypair_get_group_id](#mbedtls_ecp_keypair_get_group_id) | 执行 mbedtls_ecp_keypair_get_group_id 接口的功能 |
| [mbedtls_ecp_keypair_init](#mbedtls_ecp_keypair_init) | 初始化 |
| [mbedtls_ecp_mul](#mbedtls_ecp_mul) | 计算标量乘法 |
| [mbedtls_ecp_mul_restartable](#mbedtls_ecp_mul_restartable) | 执行 mbedtls_ecp_mul_restartable 接口的功能 |
| [mbedtls_ecp_muladd](#mbedtls_ecp_muladd) | 执行 mbedtls_ecp_muladd 接口的功能 |
| [mbedtls_ecp_muladd_restartable](#mbedtls_ecp_muladd_restartable) | 执行 mbedtls_ecp_muladd_restartable 接口的功能 |
| [mbedtls_ecp_point_cmp](#mbedtls_ecp_point_cmp) | 比较 |
| [mbedtls_ecp_point_free](#mbedtls_ecp_point_free) | 释放曲线点 |
| [mbedtls_ecp_point_init](#mbedtls_ecp_point_init) | 初始化曲线点 |
| [mbedtls_ecp_point_read_binary](#mbedtls_ecp_point_read_binary) | 从二进制数据读取曲线点 |
| [mbedtls_ecp_point_read_string](#mbedtls_ecp_point_read_string) | 从字符串读取 |
| [mbedtls_ecp_point_write_binary](#mbedtls_ecp_point_write_binary) | 把曲线点输出为二进制数据 |
| [mbedtls_ecp_read_key](#mbedtls_ecp_read_key) | 执行 mbedtls_ecp_read_key 接口的功能 |
| [mbedtls_ecp_restart_free](#mbedtls_ecp_restart_free) | 释放 |
| [mbedtls_ecp_restart_init](#mbedtls_ecp_restart_init) | 初始化 |
| [mbedtls_ecp_restart_is_enabled](#mbedtls_ecp_restart_is_enabled) | 执行 mbedtls_ecp_restart_is_enabled 接口的功能 |
| [mbedtls_ecp_self_test](#mbedtls_ecp_self_test) | 执行自测 |
| [mbedtls_ecp_set_max_ops](#mbedtls_ecp_set_max_ops) | 执行 mbedtls_ecp_set_max_ops 接口的功能 |
| [mbedtls_ecp_set_public_key](#mbedtls_ecp_set_public_key) | 执行 mbedtls_ecp_set_public_key 接口的功能 |
| [mbedtls_ecp_set_zero](#mbedtls_ecp_set_zero) | 执行 mbedtls_ecp_set_zero 接口的功能 |
| [mbedtls_ecp_tls_read_group](#mbedtls_ecp_tls_read_group) | 执行 mbedtls_ecp_tls_read_group 接口的功能 |
| [mbedtls_ecp_tls_read_group_id](#mbedtls_ecp_tls_read_group_id) | 从 TLS 格式数据中解析曲线组 ID |
| [mbedtls_ecp_tls_read_point](#mbedtls_ecp_tls_read_point) | 从 TLS 格式数据中解析曲线点 |
| [mbedtls_ecp_tls_write_group](#mbedtls_ecp_tls_write_group) | 执行 mbedtls_ecp_tls_write_group 接口的功能 |
| [mbedtls_ecp_tls_write_point](#mbedtls_ecp_tls_write_point) | 执行 mbedtls_ecp_tls_write_point 接口的功能 |
| [mbedtls_ecp_write_key](#mbedtls_ecp_write_key) | 执行 mbedtls_ecp_write_key 接口的功能 |
| [mbedtls_ecp_write_key_ext](#mbedtls_ecp_write_key_ext) | 执行 mbedtls_ecp_write_key_ext 接口的功能 |
| [mbedtls_ecp_write_public_key](#mbedtls_ecp_write_public_key) | 执行 mbedtls_ecp_write_public_key 接口的功能 |

## Functions

### mbedtls_ecp_check_budget <a id="mbedtls_ecp_check_budget"></a>

```c
int mbedtls_ecp_check_budget(const mbedtls_ecp_group *grp, mbedtls_ecp_restart_ctx *rs_ctx, unsigned ops)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/include/mbedtls/ecp.h"
```

**功能说明**

- 执行 mbedtls_ecp_check_budget 接口的功能。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| grp | const mbedtls_ecp_group * | 出参指针 | - |
| rs_ctx | mbedtls_ecp_restart_ctx * | 出参指针 | - |
| ops | unsigned | 参考签名 | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| - | 以实现为准 | 运算结果或错误码 |

### mbedtls_ecp_check_privkey <a id="mbedtls_ecp_check_privkey"></a>

```c
int mbedtls_ecp_check_privkey(const mbedtls_ecp_group *grp, const mbedtls_mpi *d)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/include/mbedtls/ecp.h"
```

**功能说明**

- 执行 mbedtls_ecp_check_privkey 接口的功能。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| grp | const mbedtls_ecp_group * | 出参指针 | - |
| d | const mbedtls_mpi * | 参考签名 | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| - | 以实现为准 | 运算结果或错误码 |

### mbedtls_ecp_check_pub_priv <a id="mbedtls_ecp_check_pub_priv"></a>

```c
int mbedtls_ecp_check_pub_priv( const mbedtls_ecp_keypair *pub, const mbedtls_ecp_keypair *prv, int (*f_rng)(void *, unsigned char *, size_t), void *p_rng)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/include/mbedtls/ecp.h"
```

**功能说明**

- 执行 mbedtls_ecp_check_pub_priv 接口的功能。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| pub | const mbedtls_ecp_keypair * | 参考签名 | - |
| prv | const mbedtls_ecp_keypair * | 出参指针 | - |
| f_rng | fnptr | 参考签名 | - |
| p_rng | void * | 出参指针 | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| - | 以实现为准 | 运算结果或错误码 |

### mbedtls_ecp_check_pubkey <a id="mbedtls_ecp_check_pubkey"></a>

```c
int mbedtls_ecp_check_pubkey(const mbedtls_ecp_group *grp, const mbedtls_ecp_point *pt)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/include/mbedtls/ecp.h"
```

**功能说明**

- 检查公钥点的合法性。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| grp | const mbedtls_ecp_group * | 出参指针 | - |
| pt | const mbedtls_ecp_point * | 参考签名 | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| - | 以实现为准 | 运算结果或错误码 |

### mbedtls_ecp_copy <a id="mbedtls_ecp_copy"></a>

```c
int mbedtls_ecp_copy(mbedtls_ecp_point *P, const mbedtls_ecp_point *Q)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/include/mbedtls/ecp.h"
```

**功能说明**

- 复制内容。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| P | mbedtls_ecp_point * | 参考签名 | - |
| Q | const mbedtls_ecp_point * | 出参指针 | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| - | 以实现为准 | 运算结果或错误码 |

### mbedtls_ecp_curve_info_from_grp_id <a id="mbedtls_ecp_curve_info_from_grp_id"></a>

```c
const mbedtls_ecp_curve_info *mbedtls_ecp_curve_info_from_grp_id(mbedtls_ecp_group_id grp_id)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/include/mbedtls/ecp.h"
```

**功能说明**

- 执行 mbedtls_ecp_curve_info_from_grp_id 接口的功能。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| grp_id | mbedtls_ecp_group_id | 参考签名 | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| - | 以实现为准 | 运算结果或错误码 |

### mbedtls_ecp_curve_info_from_name <a id="mbedtls_ecp_curve_info_from_name"></a>

```c
const mbedtls_ecp_curve_info *mbedtls_ecp_curve_info_from_name(const char *name)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/include/mbedtls/ecp.h"
```

**功能说明**

- 执行 mbedtls_ecp_curve_info_from_name 接口的功能。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| name | const char * | 参考签名 | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| - | 以实现为准 | 运算结果或错误码 |

### mbedtls_ecp_curve_info_from_tls_id <a id="mbedtls_ecp_curve_info_from_tls_id"></a>

```c
const mbedtls_ecp_curve_info *mbedtls_ecp_curve_info_from_tls_id(uint16_t tls_id)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/include/mbedtls/ecp.h"
```

**功能说明**

- 执行 mbedtls_ecp_curve_info_from_tls_id 接口的功能。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| tls_id | uint16_t | 参考签名 | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| - | 以实现为准 | 运算结果或错误码 |

### mbedtls_ecp_curve_list <a id="mbedtls_ecp_curve_list"></a>

```c
const mbedtls_ecp_curve_info *mbedtls_ecp_curve_list(void)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/include/mbedtls/ecp.h"
```

**功能说明**

- 执行 mbedtls_ecp_curve_list 接口的功能。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| void | - | 参考签名 | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| - | 以实现为准 | 运算结果或错误码 |

### mbedtls_ecp_export <a id="mbedtls_ecp_export"></a>

```c
int mbedtls_ecp_export(const mbedtls_ecp_keypair *key, mbedtls_ecp_group *grp, mbedtls_mpi *d, mbedtls_ecp_point *Q)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/include/mbedtls/ecp.h"
```

**功能说明**

- 执行 mbedtls_ecp_export 接口的功能。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| key | const mbedtls_ecp_keypair * | 参考签名 | - |
| grp | mbedtls_ecp_group * | 出参指针 | - |
| d | mbedtls_mpi * | 参考签名 | - |
| Q | mbedtls_ecp_point * | 出参指针 | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| - | 以实现为准 | 运算结果或错误码 |

### mbedtls_ecp_gen_key <a id="mbedtls_ecp_gen_key"></a>

```c
int mbedtls_ecp_gen_key(mbedtls_ecp_group_id grp_id, mbedtls_ecp_keypair *key, int (*f_rng)(void *, unsigned char *, size_t), void *p_rng)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/include/mbedtls/ecp.h"
```

**功能说明**

- 执行 mbedtls_ecp_gen_key 接口的功能。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| grp_id | mbedtls_ecp_group_id | 参考签名 | - |
| key | mbedtls_ecp_keypair * | 参考签名 | - |
| f_rng | fnptr | 参考签名 | - |
| p_rng | void * | 出参指针 | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| - | 以实现为准 | 运算结果或错误码 |

### mbedtls_ecp_gen_keypair <a id="mbedtls_ecp_gen_keypair"></a>

```c
int mbedtls_ecp_gen_keypair(mbedtls_ecp_group *grp, mbedtls_mpi *d, mbedtls_ecp_point *Q, int (*f_rng)(void *, unsigned char *, size_t), void *p_rng)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/include/mbedtls/ecp.h"
```

**功能说明**

- 执行 mbedtls_ecp_gen_keypair 接口的功能。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| grp | mbedtls_ecp_group * | 出参指针 | - |
| d | mbedtls_mpi * | 参考签名 | - |
| Q | mbedtls_ecp_point * | 出参指针 | - |
| f_rng | fnptr | 参考签名 | - |
| p_rng | void * | 出参指针 | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| - | 以实现为准 | 运算结果或错误码 |

### mbedtls_ecp_gen_keypair_base <a id="mbedtls_ecp_gen_keypair_base"></a>

```c
int mbedtls_ecp_gen_keypair_base(mbedtls_ecp_group *grp, const mbedtls_ecp_point *G, mbedtls_mpi *d, mbedtls_ecp_point *Q, int (*f_rng)(void *, unsigned char *, size_t), void *p_rng)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/include/mbedtls/ecp.h"
```

**功能说明**

- 执行 mbedtls_ecp_gen_keypair_base 接口的功能。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| grp | mbedtls_ecp_group * | 出参指针 | - |
| G | const mbedtls_ecp_point * | 参考签名 | - |
| d | mbedtls_mpi * | 参考签名 | - |
| Q | mbedtls_ecp_point * | 出参指针 | - |
| f_rng | fnptr | 参考签名 | - |
| p_rng | void * | 出参指针 | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| - | 以实现为准 | 运算结果或错误码 |

### mbedtls_ecp_gen_privkey <a id="mbedtls_ecp_gen_privkey"></a>

```c
int mbedtls_ecp_gen_privkey(const mbedtls_ecp_group *grp, mbedtls_mpi *d, int (*f_rng)(void *, unsigned char *, size_t), void *p_rng)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/include/mbedtls/ecp.h"
```

**功能说明**

- 执行 mbedtls_ecp_gen_privkey 接口的功能。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| grp | const mbedtls_ecp_group * | 出参指针 | - |
| d | mbedtls_mpi * | 参考签名 | - |
| f_rng | fnptr | 参考签名 | - |
| p_rng | void * | 出参指针 | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| - | 以实现为准 | 运算结果或错误码 |

### mbedtls_ecp_get_type <a id="mbedtls_ecp_get_type"></a>

```c
mbedtls_ecp_curve_type mbedtls_ecp_get_type(const mbedtls_ecp_group *grp)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/include/mbedtls/ecp.h"
```

**功能说明**

- 执行 mbedtls_ecp_get_type 接口的功能。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| grp | const mbedtls_ecp_group * | 出参指针 | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| - | 以实现为准 | 运算结果或错误码 |

### mbedtls_ecp_group_copy <a id="mbedtls_ecp_group_copy"></a>

```c
int mbedtls_ecp_group_copy(mbedtls_ecp_group *dst, const mbedtls_ecp_group *src)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/include/mbedtls/ecp.h"
```

**功能说明**

- 复制内容。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| dst | mbedtls_ecp_group * | 出参指针 | - |
| src | const mbedtls_ecp_group * | 出参指针 | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| - | 以实现为准 | 运算结果或错误码 |

### mbedtls_ecp_group_free <a id="mbedtls_ecp_group_free"></a>

```c
void mbedtls_ecp_group_free(mbedtls_ecp_group *grp)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/include/mbedtls/ecp.h"
```

**功能说明**

- 释放。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| grp | mbedtls_ecp_group * | 出参指针 | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| - | 以实现为准 | 运算结果或错误码 |

### mbedtls_ecp_group_init <a id="mbedtls_ecp_group_init"></a>

```c
void mbedtls_ecp_group_init(mbedtls_ecp_group *grp)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/include/mbedtls/ecp.h"
```

**功能说明**

- 初始化。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| grp | mbedtls_ecp_group * | 出参指针 | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| - | 以实现为准 | 运算结果或错误码 |

### mbedtls_ecp_group_load <a id="mbedtls_ecp_group_load"></a>

```c
int mbedtls_ecp_group_load(mbedtls_ecp_group *grp, mbedtls_ecp_group_id id)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/include/mbedtls/ecp.h"
```

**功能说明**

- 执行 mbedtls_ecp_group_load 接口的功能。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| grp | mbedtls_ecp_group * | 出参指针 | - |
| id | mbedtls_ecp_group_id | 参考签名 | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| - | 以实现为准 | 运算结果或错误码 |

### mbedtls_ecp_grp_id_list <a id="mbedtls_ecp_grp_id_list"></a>

```c
const mbedtls_ecp_group_id *mbedtls_ecp_grp_id_list(void)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/include/mbedtls/ecp.h"
```

**功能说明**

- 执行 mbedtls_ecp_grp_id_list 接口的功能。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| void | - | 参考签名 | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| - | 以实现为准 | 运算结果或错误码 |

### mbedtls_ecp_is_zero <a id="mbedtls_ecp_is_zero"></a>

```c
int mbedtls_ecp_is_zero(mbedtls_ecp_point *pt)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/include/mbedtls/ecp.h"
```

**功能说明**

- 执行 mbedtls_ecp_is_zero 接口的功能。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| pt | mbedtls_ecp_point * | 参考签名 | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| - | 以实现为准 | 运算结果或错误码 |

### mbedtls_ecp_keypair_calc_public <a id="mbedtls_ecp_keypair_calc_public"></a>

```c
int mbedtls_ecp_keypair_calc_public( mbedtls_ecp_keypair *key, int (*f_rng)(void *, unsigned char *, size_t), void *p_rng)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/include/mbedtls/ecp.h"
```

**功能说明**

- 执行 mbedtls_ecp_keypair_calc_public 接口的功能。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| key | mbedtls_ecp_keypair * | 参考签名 | - |
| f_rng | fnptr | 参考签名 | - |
| p_rng | void * | 出参指针 | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| - | 以实现为准 | 运算结果或错误码 |

### mbedtls_ecp_keypair_free <a id="mbedtls_ecp_keypair_free"></a>

```c
void mbedtls_ecp_keypair_free(mbedtls_ecp_keypair *key)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/include/mbedtls/ecp.h"
```

**功能说明**

- 释放。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| key | mbedtls_ecp_keypair * | 参考签名 | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| - | 以实现为准 | 运算结果或错误码 |

### mbedtls_ecp_keypair_get_group_id <a id="mbedtls_ecp_keypair_get_group_id"></a>

```c
mbedtls_ecp_group_id mbedtls_ecp_keypair_get_group_id( const mbedtls_ecp_keypair *key)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/include/mbedtls/ecp.h"
```

**功能说明**

- 执行 mbedtls_ecp_keypair_get_group_id 接口的功能。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| key | const mbedtls_ecp_keypair * | 参考签名 | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| - | 以实现为准 | 运算结果或错误码 |

### mbedtls_ecp_keypair_init <a id="mbedtls_ecp_keypair_init"></a>

```c
void mbedtls_ecp_keypair_init(mbedtls_ecp_keypair *key)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/include/mbedtls/ecp.h"
```

**功能说明**

- 初始化。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| key | mbedtls_ecp_keypair * | 参考签名 | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| - | 以实现为准 | 运算结果或错误码 |

### mbedtls_ecp_mul <a id="mbedtls_ecp_mul"></a>

```c
int mbedtls_ecp_mul(mbedtls_ecp_group *grp, mbedtls_ecp_point *R, const mbedtls_mpi *m, const mbedtls_ecp_point *P, int (*f_rng)(void *, unsigned char *, size_t), void *p_rng)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/include/mbedtls/ecp.h"
```

**功能说明**

- 计算标量乘法。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| grp | mbedtls_ecp_group * | 出参指针 | - |
| R | mbedtls_ecp_point * | 出参指针 | - |
| m | const mbedtls_mpi * | 参考签名 | - |
| P | const mbedtls_ecp_point * | 参考签名 | - |
| f_rng | fnptr | 参考签名 | - |
| p_rng | void * | 出参指针 | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| - | 以实现为准 | 运算结果或错误码 |

### mbedtls_ecp_mul_restartable <a id="mbedtls_ecp_mul_restartable"></a>

```c
int mbedtls_ecp_mul_restartable(mbedtls_ecp_group *grp, mbedtls_ecp_point *R, const mbedtls_mpi *m, const mbedtls_ecp_point *P, int (*f_rng)(void *, unsigned char *, size_t), void *p_rng, mbedtls_ecp_restart_ctx *rs_ctx)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/include/mbedtls/ecp.h"
```

**功能说明**

- 执行 mbedtls_ecp_mul_restartable 接口的功能。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| grp | mbedtls_ecp_group * | 出参指针 | - |
| R | mbedtls_ecp_point * | 出参指针 | - |
| m | const mbedtls_mpi * | 参考签名 | - |
| P | const mbedtls_ecp_point * | 参考签名 | - |
| f_rng | fnptr | 参考签名 | - |
| p_rng | void * | 出参指针 | - |
| rs_ctx | mbedtls_ecp_restart_ctx * | 出参指针 | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| - | 以实现为准 | 运算结果或错误码 |

### mbedtls_ecp_muladd <a id="mbedtls_ecp_muladd"></a>

```c
int mbedtls_ecp_muladd(mbedtls_ecp_group *grp, mbedtls_ecp_point *R, const mbedtls_mpi *m, const mbedtls_ecp_point *P, const mbedtls_mpi *n, const mbedtls_ecp_point *Q)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/include/mbedtls/ecp.h"
```

**功能说明**

- 执行 mbedtls_ecp_muladd 接口的功能。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| grp | mbedtls_ecp_group * | 出参指针 | - |
| R | mbedtls_ecp_point * | 出参指针 | - |
| m | const mbedtls_mpi * | 参考签名 | - |
| P | const mbedtls_ecp_point * | 参考签名 | - |
| n | const mbedtls_mpi * | 参考签名 | - |
| Q | const mbedtls_ecp_point * | 出参指针 | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| - | 以实现为准 | 运算结果或错误码 |

### mbedtls_ecp_muladd_restartable <a id="mbedtls_ecp_muladd_restartable"></a>

```c
int mbedtls_ecp_muladd_restartable( mbedtls_ecp_group *grp, mbedtls_ecp_point *R, const mbedtls_mpi *m, const mbedtls_ecp_point *P, const mbedtls_mpi *n, const mbedtls_ecp_point *Q, mbedtls_ecp_restart_ctx *rs_ctx)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/include/mbedtls/ecp.h"
```

**功能说明**

- 执行 mbedtls_ecp_muladd_restartable 接口的功能。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| grp | mbedtls_ecp_group * | 出参指针 | - |
| R | mbedtls_ecp_point * | 出参指针 | - |
| m | const mbedtls_mpi * | 参考签名 | - |
| P | const mbedtls_ecp_point * | 参考签名 | - |
| n | const mbedtls_mpi * | 参考签名 | - |
| Q | const mbedtls_ecp_point * | 出参指针 | - |
| rs_ctx | mbedtls_ecp_restart_ctx * | 出参指针 | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| - | 以实现为准 | 运算结果或错误码 |

### mbedtls_ecp_point_cmp <a id="mbedtls_ecp_point_cmp"></a>

```c
int mbedtls_ecp_point_cmp(const mbedtls_ecp_point *P, const mbedtls_ecp_point *Q)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/include/mbedtls/ecp.h"
```

**功能说明**

- 比较。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| P | const mbedtls_ecp_point * | 参考签名 | - |
| Q | const mbedtls_ecp_point * | 出参指针 | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| - | 以实现为准 | 运算结果或错误码 |

### mbedtls_ecp_point_free <a id="mbedtls_ecp_point_free"></a>

```c
void mbedtls_ecp_point_free(mbedtls_ecp_point *pt)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/include/mbedtls/ecp.h"
```

**功能说明**

- 释放曲线点。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| pt | mbedtls_ecp_point * | 参考签名 | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| - | 以实现为准 | 运算结果或错误码 |

### mbedtls_ecp_point_init <a id="mbedtls_ecp_point_init"></a>

```c
void mbedtls_ecp_point_init(mbedtls_ecp_point *pt)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/include/mbedtls/ecp.h"
```

**功能说明**

- 初始化曲线点。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| pt | mbedtls_ecp_point * | 参考签名 | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| - | 以实现为准 | 运算结果或错误码 |

### mbedtls_ecp_point_read_binary <a id="mbedtls_ecp_point_read_binary"></a>

```c
int mbedtls_ecp_point_read_binary(const mbedtls_ecp_group *grp, mbedtls_ecp_point *P, const unsigned char *buf, size_t ilen)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/include/mbedtls/ecp.h"
```

**功能说明**

- 从二进制数据读取曲线点。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| grp | const mbedtls_ecp_group * | 出参指针 | - |
| P | mbedtls_ecp_point * | 参考签名 | - |
| buf | const unsigned char * | 出参指针 | - |
| ilen | size_t | 参考签名 | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| - | 以实现为准 | 运算结果或错误码 |

### mbedtls_ecp_point_read_string <a id="mbedtls_ecp_point_read_string"></a>

```c
int mbedtls_ecp_point_read_string(mbedtls_ecp_point *P, int radix, const char *x, const char *y)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/include/mbedtls/ecp.h"
```

**功能说明**

- 从字符串读取。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| P | mbedtls_ecp_point * | 参考签名 | - |
| radix | int | 参考签名 | - |
| x | const char * | 出参指针 | - |
| y | const char * | 参考签名 | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| - | 以实现为准 | 运算结果或错误码 |

### mbedtls_ecp_point_write_binary <a id="mbedtls_ecp_point_write_binary"></a>

```c
int mbedtls_ecp_point_write_binary(const mbedtls_ecp_group *grp, const mbedtls_ecp_point *P, int format, size_t *olen, unsigned char *buf, size_t buflen)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/include/mbedtls/ecp.h"
```

**功能说明**

- 把曲线点输出为二进制数据。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| grp | const mbedtls_ecp_group * | 出参指针 | - |
| P | const mbedtls_ecp_point * | 参考签名 | - |
| format | int | 参考签名 | - |
| olen | size_t * | 参考签名 | - |
| buf | unsigned char * | 出参指针 | - |
| buflen | size_t | 参考签名 | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| - | 以实现为准 | 运算结果或错误码 |

### mbedtls_ecp_read_key <a id="mbedtls_ecp_read_key"></a>

```c
int mbedtls_ecp_read_key(mbedtls_ecp_group_id grp_id, mbedtls_ecp_keypair *key, const unsigned char *buf, size_t buflen)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/include/mbedtls/ecp.h"
```

**功能说明**

- 执行 mbedtls_ecp_read_key 接口的功能。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| grp_id | mbedtls_ecp_group_id | 参考签名 | - |
| key | mbedtls_ecp_keypair * | 参考签名 | - |
| buf | const unsigned char * | 出参指针 | - |
| buflen | size_t | 参考签名 | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| - | 以实现为准 | 运算结果或错误码 |

### mbedtls_ecp_restart_free <a id="mbedtls_ecp_restart_free"></a>

```c
void mbedtls_ecp_restart_free(mbedtls_ecp_restart_ctx *ctx)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/include/mbedtls/ecp.h"
```

**功能说明**

- 释放。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| ctx | mbedtls_ecp_restart_ctx * | 出参指针 | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| - | 以实现为准 | 运算结果或错误码 |

### mbedtls_ecp_restart_init <a id="mbedtls_ecp_restart_init"></a>

```c
void mbedtls_ecp_restart_init(mbedtls_ecp_restart_ctx *ctx)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/include/mbedtls/ecp.h"
```

**功能说明**

- 初始化。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| ctx | mbedtls_ecp_restart_ctx * | 出参指针 | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| - | 以实现为准 | 运算结果或错误码 |

### mbedtls_ecp_restart_is_enabled <a id="mbedtls_ecp_restart_is_enabled"></a>

```c
int mbedtls_ecp_restart_is_enabled(void)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/include/mbedtls/ecp.h"
```

**功能说明**

- 执行 mbedtls_ecp_restart_is_enabled 接口的功能。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| void | - | 参考签名 | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| - | 以实现为准 | 运算结果或错误码 |

### mbedtls_ecp_self_test <a id="mbedtls_ecp_self_test"></a>

```c
int mbedtls_ecp_self_test(int verbose)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/include/mbedtls/ecp.h"
```

**功能说明**

- 执行自测。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| verbose | int | 参考签名 | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| - | 以实现为准 | 运算结果或错误码 |

### mbedtls_ecp_set_max_ops <a id="mbedtls_ecp_set_max_ops"></a>

```c
void mbedtls_ecp_set_max_ops(unsigned max_ops)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/include/mbedtls/ecp.h"
```

**功能说明**

- 执行 mbedtls_ecp_set_max_ops 接口的功能。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| max_ops | unsigned | 参考签名 | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| - | 以实现为准 | 运算结果或错误码 |

### mbedtls_ecp_set_public_key <a id="mbedtls_ecp_set_public_key"></a>

```c
int mbedtls_ecp_set_public_key(mbedtls_ecp_group_id grp_id, mbedtls_ecp_keypair *key, const mbedtls_ecp_point *Q)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/include/mbedtls/ecp.h"
```

**功能说明**

- 执行 mbedtls_ecp_set_public_key 接口的功能。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| grp_id | mbedtls_ecp_group_id | 参考签名 | - |
| key | mbedtls_ecp_keypair * | 参考签名 | - |
| Q | const mbedtls_ecp_point * | 出参指针 | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| - | 以实现为准 | 运算结果或错误码 |

### mbedtls_ecp_set_zero <a id="mbedtls_ecp_set_zero"></a>

```c
int mbedtls_ecp_set_zero(mbedtls_ecp_point *pt)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/include/mbedtls/ecp.h"
```

**功能说明**

- 执行 mbedtls_ecp_set_zero 接口的功能。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| pt | mbedtls_ecp_point * | 参考签名 | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| - | 以实现为准 | 运算结果或错误码 |

### mbedtls_ecp_tls_read_group <a id="mbedtls_ecp_tls_read_group"></a>

```c
int mbedtls_ecp_tls_read_group(mbedtls_ecp_group *grp, const unsigned char **buf, size_t len)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/include/mbedtls/ecp.h"
```

**功能说明**

- 执行 mbedtls_ecp_tls_read_group 接口的功能。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| grp | mbedtls_ecp_group * | 出参指针 | - |
| buf | const unsigned char ** | 出参指针 | - |
| len | size_t | 参考签名 | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| - | 以实现为准 | 运算结果或错误码 |

### mbedtls_ecp_tls_read_group_id <a id="mbedtls_ecp_tls_read_group_id"></a>

```c
int mbedtls_ecp_tls_read_group_id(mbedtls_ecp_group_id *grp, const unsigned char **buf, size_t len)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/include/mbedtls/ecp.h"
```

**功能说明**

- 从 TLS 格式数据中解析曲线组 ID。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| grp | mbedtls_ecp_group_id * | 出参指针 | - |
| buf | const unsigned char ** | 出参指针 | - |
| len | size_t | 参考签名 | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| - | 以实现为准 | 运算结果或错误码 |

### mbedtls_ecp_tls_read_point <a id="mbedtls_ecp_tls_read_point"></a>

```c
int mbedtls_ecp_tls_read_point(const mbedtls_ecp_group *grp, mbedtls_ecp_point *pt, const unsigned char **buf, size_t len)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/include/mbedtls/ecp.h"
```

**功能说明**

- 从 TLS 格式数据中解析曲线点。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| grp | const mbedtls_ecp_group * | 出参指针 | - |
| pt | mbedtls_ecp_point * | 参考签名 | - |
| buf | const unsigned char ** | 出参指针 | - |
| len | size_t | 参考签名 | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| - | 以实现为准 | 运算结果或错误码 |

### mbedtls_ecp_tls_write_group <a id="mbedtls_ecp_tls_write_group"></a>

```c
int mbedtls_ecp_tls_write_group(const mbedtls_ecp_group *grp, size_t *olen, unsigned char *buf, size_t blen)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/include/mbedtls/ecp.h"
```

**功能说明**

- 执行 mbedtls_ecp_tls_write_group 接口的功能。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| grp | const mbedtls_ecp_group * | 出参指针 | - |
| olen | size_t * | 参考签名 | - |
| buf | unsigned char * | 出参指针 | - |
| blen | size_t | 参考签名 | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| - | 以实现为准 | 运算结果或错误码 |

### mbedtls_ecp_tls_write_point <a id="mbedtls_ecp_tls_write_point"></a>

```c
int mbedtls_ecp_tls_write_point(const mbedtls_ecp_group *grp, const mbedtls_ecp_point *pt, int format, size_t *olen, unsigned char *buf, size_t blen)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/include/mbedtls/ecp.h"
```

**功能说明**

- 执行 mbedtls_ecp_tls_write_point 接口的功能。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| grp | const mbedtls_ecp_group * | 出参指针 | - |
| pt | const mbedtls_ecp_point * | 参考签名 | - |
| format | int | 参考签名 | - |
| olen | size_t * | 参考签名 | - |
| buf | unsigned char * | 出参指针 | - |
| blen | size_t | 参考签名 | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| - | 以实现为准 | 运算结果或错误码 |

### mbedtls_ecp_write_key <a id="mbedtls_ecp_write_key"></a>

```c
int MBEDTLS_DEPRECATED mbedtls_ecp_write_key(mbedtls_ecp_keypair *key, unsigned char *buf, size_t buflen)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/include/mbedtls/ecp.h"
```

**功能说明**

- 执行 mbedtls_ecp_write_key 接口的功能。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| key | mbedtls_ecp_keypair * | 参考签名 | - |
| buf | unsigned char * | 出参指针 | - |
| buflen | size_t | 参考签名 | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| - | 以实现为准 | 运算结果或错误码 |

### mbedtls_ecp_write_key_ext <a id="mbedtls_ecp_write_key_ext"></a>

```c
int mbedtls_ecp_write_key_ext(const mbedtls_ecp_keypair *key, size_t *olen, unsigned char *buf, size_t buflen)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/include/mbedtls/ecp.h"
```

**功能说明**

- 执行 mbedtls_ecp_write_key_ext 接口的功能。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| key | const mbedtls_ecp_keypair * | 参考签名 | - |
| olen | size_t * | 参考签名 | - |
| buf | unsigned char * | 出参指针 | - |
| buflen | size_t | 参考签名 | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| - | 以实现为准 | 运算结果或错误码 |

### mbedtls_ecp_write_public_key <a id="mbedtls_ecp_write_public_key"></a>

```c
int mbedtls_ecp_write_public_key(const mbedtls_ecp_keypair *key, int format, size_t *olen, unsigned char *buf, size_t buflen)
```

**声明头文件**

```c
#include "src/open_source/mbedtls/mbedtls_v3.6.0/include/mbedtls/ecp.h"
```

**功能说明**

- 执行 mbedtls_ecp_write_public_key 接口的功能。

**入参**

| 名称 | 参数类型 | 说明 | 约束取值范围 |
| ---- | ---- | ---- | ---- |
| key | const mbedtls_ecp_keypair * | 参考签名 | - |
| format | int | 参考签名 | - |
| olen | size_t * | 参考签名 | - |
| buf | unsigned char * | 出参指针 | - |
| buflen | size_t | 参考签名 | - |

**返回值**

- 返回类型：int

| 返回值 | 文字含义 | 触发场景 |
| -------- | -------- | -------- |
| - | 以实现为准 | 运算结果或错误码 |
